# laravel-wallet

**Race-safe wallets, balances and an immutable ledger for Laravel** — exact decimal amounts, multi-guard holders, transfers, reversals and idempotent writes.

Package: [`anabil/laravel-wallet`](https://github.com/anabiiil/laravel-wallet) · Namespace: `Anabil\Wallet` · Requires PHP ^8.2 and Laravel ^12.0.

## What it is

Most "wallet" packages are a `balance` column and a transactions table you're trusted to keep in sync yourself. This package instead makes the balance a *derived, enforced* fact: every change is one guarded SQL statement, every change is logged as an immutable ledger row, and a command exists to prove the two never drifted apart.

## Key guarantees

- **Exact decimal amounts.** You pass and read decimal strings (`"250.50"`). Nothing is ever rounded — see [[Amounts and Currencies]].
- **No overdraw, ever.** A withdrawal is one `UPDATE ... WHERE balance + delta >= min_balance`, checked by the database at the instant it runs, not by PHP reading a balance and hoping it's still true. See [[How It Works]].
- **An immutable ledger.** Ledger rows can't be created, changed or deleted through Eloquent, by any path — see [[Database Schema]].
- **Idempotency keys.** A redelivered webhook or a resubmitted form replays the original result instead of double-processing — see [[Idempotency]].
- **Deadlock-free transfers.** Two wallets always have their locks taken in the same order, whichever direction the money moves — see [[Transfers]].
- **Reversals, not edits.** Mistakes are undone with a new, linked, opposite entry — see [[Reversals]].
- **Freeze and close**, enforced by the same guarded `UPDATE` that moves money — see [[Wallet Status]].
- **Any holder, any guard.** Put `HasWallet` on users, merchants, admins, anything — see [[Holders and Guards]].
- **An audit command.** `wallet:check` proves the ledger's invariants still hold — see [[Auditing]].

## 2-minute quick start

Install it:

```bash
composer require anabil/laravel-wallet
php artisan vendor:publish --tag=wallet-migrations
php artisan migrate
```

Let a model hold a wallet:

```php
use Anabil\Wallet\Concerns\HasWallet;
use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    use HasWallet;
}
```

Move money. `$user->wallet()` creates the holder's default wallet the first time it's touched — there's no setup step to forget:

```php
$user = User::create(['name' => 'Ada']);
$merchant = Merchant::create(['name' => 'Acme Shop']);

$user->wallet()->deposit(100);
$user->balance();              // "100.00"

$user->wallet()->withdraw(20);
$user->balance();              // "80.00"

$user->transferTo($merchant, 50);
$user->balance();              // "30.00"
$merchant->balance();          // "50.00"
```

That's it — a holder, a balance, a ledger entry for every move, and nothing above can ever push a wallet below zero or lose a transaction.

## Where to go next

| If you want to... | Read |
|---|---|
| Install and configure the package | [[Installation]], [[Configuration]] |
| Let several kinds of model hold wallets, or find "whoever is logged in" | [[Holders and Guards]] |
| Understand named wallets, credit lines, scale | [[Wallets]] |
| Understand exact decimals, minor units, multi-currency | [[Amounts and Currencies]] |
| Move money in and out | [[Deposits and Withdrawals]] |
| Tag entries with your own types, or bundle a recurring operation | [[Transaction Types and Operations]] |
| Query the ledger efficiently | [[Querying the Ledger]] |
| Make retries and redelivered webhooks safe | [[Idempotency]] |
| Move money between two holders | [[Transfers]] |
| Undo a mistake, or handle a chargeback/refund | [[Reversals]] |
| Freeze or close a wallet | [[Wallet Status]] |
| React to what happened, or handle failures | [[Events]], [[Exceptions]] |
| Prove the ledger is still correct | [[Auditing]] |
| See the exact table layout | [[Database Schema]] |
| Understand the internals (locking, SQL, concurrency) | [[How It Works]] |
| Copy a working end-to-end example | [[Recipes]] |
| Get a quick answer | [[FAQ]] |
| See what's coming | [[Roadmap]] |

## License

MIT. See the [LICENSE](https://github.com/anabiiil/laravel-wallet/blob/main/LICENSE.md) and the [README](https://github.com/anabiiil/laravel-wallet#readme).
