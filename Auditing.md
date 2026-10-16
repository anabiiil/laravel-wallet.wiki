# Auditing

`wallet:check` proves the ledger's invariants still hold — things that can only be true through the package's own writes, so a violation means something wrote outside it (raw SQL, a manual edit, a bug). Through Eloquent alone, nothing can break these invariants; see [[How It Works]] for exactly what's locked down and what isn't.

## Running it

```bash
php artisan wallet:check                        # every wallet
php artisan wallet:check --wallet=5 --wallet=9  # only these wallets (and the transfer groups touching them)
php artisan wallet:check --chunk=1000           # wallets per batch (default 500)
php artisan wallet:check --json                 # machine-readable report
```

`--wallet` can be repeated to check a specific set; when given, group-level checks (unbalanced/malformed transfers) still look at **every leg of a touched group**, even a leg sitting on a wallet outside the given set — a transfer isn't "half audited" just because you only named one side of it.

Human output:

```
Checked 42 wallet(s) and 7 group(s): 0 error(s), 0 warning(s).
```

Each issue is printed on its own line, tagged by severity, before the summary:

```
[balance_mismatch] (wallet 5) Wallet 5 balance 10.00 EGP does not match the sum of its ledger rows (12.00 EGP).
Checked 42 wallet(s) and 7 group(s): 1 error(s), 0 warning(s).
```

## Every issue code

| Code | Severity | Means |
|---|---|---|
| `balance_mismatch` | error | `wallets.balance` doesn't equal the sum of that wallet's ledger rows. |
| `last_balance_after_mismatch` | error | The wallet's `balance` doesn't equal the `balance_after` of its latest ledger row. |
| `broken_chain` | error | Some ledger row's `balance_after` doesn't equal the running sum of amounts up to and including it. |
| `below_floor` | **warning** | The balance is below `min_balance` — expected once a credit line is reduced after money was already spent. |
| `invalid_scale` | error | The wallet's `scale` is neither 2 nor 3. |
| `invalid_status` | error | The wallet's `status` isn't a valid `WalletStatus` value. |
| `closed_with_balance` | error | The wallet is closed but its balance isn't zero. |
| `unbalanced_group` | error | A transfer's (or a transfer reversal's) legs don't sum to zero. |
| `malformed_transfer` | error | A transfer group doesn't have exactly one `transfer_out` and one `transfer_in` row. |
| `transfer_without_group` | error | A `transfer_out`/`transfer_in` row has no `group_uuid`. |
| `invalid_reversal` | error | A row's `reverses_id` doesn't actually point at an entry it correctly undoes (wrong amount, wrong wallet, wrong type, or the entry doesn't exist). |
| `reversal_without_link` | error | A `reversal`-type row has no `reverses_id`. |

Only `below_floor` is a warning; every other code fails `$report->passed()`. Exit codes: `0` clean (warnings allowed), `1` at least one error, `2` invalid command options (e.g. `--chunk=abc`, `--wallet=xyz`).

## JSON output

`--json` prints `Report::toArray()`:

```json
{
    "wallets_checked": 42,
    "groups_checked": 7,
    "passed": true,
    "error_count": 0,
    "warning_count": 0,
    "issues": []
}
```

Each issue, when present, serializes as:

```json
{
    "code": "balance_mismatch",
    "severity": "error",
    "wallet_id": 5,
    "group_uuid": null,
    "transaction_id": null,
    "message": "Wallet 5 balance 10.00 EGP does not match the sum of its ledger rows (12.00 EGP).",
    "context": { "balance": 1000, "sum_amount": 1200, "difference": -200 }
}
```

`message` is for a human, with amounts already formatted using the relevant wallet's scale and currency. `context` carries the raw minor-unit numbers the message was built from, for anything that wants to act on them programmatically rather than parse the message string.

## Running it programmatically

```php
use Anabil\Wallet\Audit\WalletAuditor;

$report = app(WalletAuditor::class)->audit(walletIds: null, chunk: 500);

$report->passed();     // no errors (warnings still pass)
$report->errors();     // list<Issue>
$report->warnings();   // list<Issue>

foreach ($report->issues as $issue) {
    $issue->code;         // IssueCode
    $issue->severity();   // Severity::Error | Severity::Warning
    $issue->message;      // human-readable, amounts already formatted
    $issue->context;      // raw minor-unit numbers, for programmatic use
}
```

`WalletAuditor` is bound as a container singleton — it holds no per-call state, only reading the connection and table names fresh each call — so resolving it repeatedly (as `app(WalletAuditor::class)` does above) is cheap and Octane-safe, same as `WalletManager` (see [[Holders and Guards]]).

## Scheduling and alerting

```php
// routes/console.php
use Illuminate\Support\Facades\Schedule;

Schedule::command('wallet:check')->daily()->emailOutputOnFailure('ops@example.com');
```

For a richer alert than "the command's own output in an email" — posting to Slack, paging someone, filtering out `below_floor` warnings you've already triaged — call `WalletAuditor` directly from a scheduled job instead of the Artisan command:

```php
// app/Console/Commands/NightlyWalletAudit.php (or an invokable job)
namespace App\Console\Commands;

use Anabil\Wallet\Audit\Severity;
use Anabil\Wallet\Audit\WalletAuditor;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Notification;

class NightlyWalletAudit extends Command
{
    protected $signature = 'app:nightly-wallet-audit';

    public function handle(WalletAuditor $auditor): int
    {
        $report = $auditor->audit();

        $errors = array_filter($report->issues, fn ($issue) => $issue->severity() === Severity::Error);

        if ($errors !== []) {
            Notification::route('slack', config('services.slack.ops_webhook'))
                ->notify(new \App\Notifications\WalletAuditFailed($errors));

            return self::FAILURE;
        }

        return self::SUCCESS;
    }
}
```

```php
// routes/console.php
Schedule::command('app:nightly-wallet-audit')->daily();
```

## `WalletAuditor` in code: how it stays fast and memory-flat

`audit()` never loads the whole ledger into memory. Wallets are processed in **chunks of ids** (`--chunk`, default 500) — the id list itself is the only thing held in full; everything else (balances, ledger aggregates, reversal checks) is read and discarded a chunk at a time via a small number of single SQL statements per chunk (a join to a grouped aggregate, a window-function pass for the running-balance chain, a join for reversal validity). Transfer/reversal **groups** are streamed with a cursor rather than loaded at once. This is the same pattern worth reusing for your own large exports — see [[Querying the Ledger]]'s keyset pagination section.

## Why there's no `--fix`

A mismatch `wallet:check` can find only exists because something wrote to the tables **outside the package** — raw SQL, a manual database edit, a bug in code that reached for `DB::table()` instead of the package's API. Which side of a mismatch is "correct" is not something the data alone can answer: maybe the ledger rows are right and the stored balance drifted, or maybe a ledger row itself was tampered with and the balance is the one telling the truth. An automated `--fix` would have to guess, and guessing wrong would silently corrupt the ledger further — in a system whose entire value proposition is "the ledger is the auditable source of truth," that's an unacceptable trade.

Fix it by hand, as its **own new, auditable ledger entry** — a deposit, withdrawal, or reversal with a description of what actually happened and why — never as an unattended `UPDATE` against `wallets.balance` or a raw edit of a `wallet_transactions` row. That new entry is itself subject to every guarantee the rest of the package provides, and the next `wallet:check` run will show a ledger that is, once again, internally consistent (even if the entries now include one labelled "manual correction for incident #123").

## Next

[[Database Schema]] lists exactly the columns/constraints these checks exist to prove. [[How It Works]] explains why Eloquent alone can never produce the kind of drift this command looks for.
