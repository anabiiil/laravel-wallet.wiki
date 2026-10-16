# FAQ

### Why decimal strings instead of floats or integers?

Floats can't represent most decimal fractions exactly (`0.1 + 0.2 !== 0.3` in IEEE-754), and silently rounding money is worse than refusing an ambiguous input. Plain integers (minor units) are exact but awkward to work with directly in application code and easy to get wrong by a factor of 100. Decimal strings (`"250.50"`) are exact, human-readable, and JSON-safe — the package does the integer math internally and only ever hands you the string. See [[Amounts and Currencies]].

### Why is there no `--fix` for `wallet:check`?

Because a mismatch it finds only exists if something wrote to the tables *outside* the package, and the data alone can't say which side of the mismatch is the truth. An automated fix would have to guess — and guessing wrong corrupts the ledger further, which defeats the entire point of having an immutable, auditable ledger. See [[Auditing]]'s full explanation and how to correct drift properly (as a new entry, by hand).

### Why can't I update a wallet's balance directly?

Because "the balance" isn't really a fact you store — it's the *sum of the ledger*, enforced to stay that way by construction. If you could set it directly, the whole guarantee ("the ledger and the balance never disagree") would depend on every caller remembering never to do that, forever. See [[Wallets]] for what you *can* change, and [[How It Works]] for exactly how the lockdown is implemented (it covers `saveQuietly()` and `withoutEvents()` too, not just the obvious path).

### Can one holder have wallets in multiple currencies?

Yes — named wallets aren't tied to a single currency per holder. The default wallet uses the holder's default currency; create others explicitly:

```php
$egp = $user->wallet();                                   // "EGP" (the app's default_currency)
$usd = $user->createWallet('usd-savings', currency: 'USD'); // "USD"
```

Each is a fully independent wallet with its own balance, scale, and status — see [[Wallets]].

### My holder models use UUIDs. Does that work?

Yes — set `wallet.morph_keys.holder` to `'uuid'` (or `'ulid'`) **before running the migration for the first time**:

```php
'morph_keys' => [
    'holder' => 'uuid',
],
```

This decides the column type of `wallets.holder_id` at migration time; see [[Installation]]'s warning about changing it afterwards, and [[Configuration]] for the `reference`/`performed_by` keys, which are independent and may use a different key type than `holder`.

### Can a frozen wallet receive money?

Yes, deliberately. Freezing is about stopping money from *leaving* a wallet under suspicious or disputed circumstances — it's not the same thing as the wallet being unable to participate in commerce at all. A frozen wallet can still be paid (a legitimate incoming payment someone else is sending it shouldn't bounce just because *this* wallet is under review), and a forced reversal can still debit it (a chargeback doesn't wait for an unfreeze). See [[Wallet Status]].

### How do I test my application's code that uses this package?

Run against a real database in your tests — SQLite's in-memory mode (`':memory:'`) is fast enough for normal, non-concurrency tests and is exactly what this package's own test suite uses by default. Because every write goes through a real guarded `UPDATE`, there's no meaningful way to "mock" a wallet's behavior without reimplementing the guarantees yourself — test against the real models and assert on `$wallet->balance`, the thrown exception, or the recorded `WalletTransaction`, the same way the examples throughout this wiki do. If your application has its own business logic *around* the package (a checkout flow, a payout batch), that's the part worth unit-testing in isolation; the package's own concurrency and locking behavior is already covered by its own suite (see [[How It Works]]) and doesn't need re-proving in yours.

### Does this work with Laravel Octane?

Yes. `WalletManager` and `WalletAuditor` are both registered as container **singletons**, which is only safe under Octane (where a singleton survives across requests served by the same worker) because neither caches anything per-request on the instance — every method re-reads config and re-queries the database fresh each call. See [[Holders and Guards]]'s Octane note and [[Auditing]]'s note on `WalletAuditor`.

### Why does `deposit()` accept `int|float|string` instead of just one type?

Because callers legitimately have amounts in all three shapes depending on where the value came from — a literal in code (`250`), a form input or an external API's string (`"100.50"`), or arithmetic already done elsewhere (`$unitPrice * $quantity`, a float). Rather than forcing every caller to convert first (and risk converting *incorrectly*, e.g. through float arithmetic before the string conversion), the package accepts all three and does the exact conversion itself — refusing, not rounding, anything it can't represent precisely. See [[Amounts and Currencies]].

### I retired an app-specific transaction type. Will old entries break?

No. Reading `$tx->type` for a stored value that matches neither `CoreType` nor your *currently* configured enum falls back to the raw string rather than throwing — see [[Transaction Types and Operations]]. `getRawOriginal('type')` always gives you the exact stored string regardless of configuration.

## Next

[[Roadmap]] lists what's deliberately *not* here yet. [[Recipes]] has these questions answered in the form of complete, working code rather than prose.
