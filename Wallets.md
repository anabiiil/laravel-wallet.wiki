# Wallets

## Default and named wallets

Every holder has a default wallet (named by `wallet.default_wallet`, `'default'` out of the box), created the first time it's touched, plus any number of additional named wallets:

```php
$wallet = $user->wallet();          // the default wallet, created on first use
$savings = $user->wallet('savings'); // a named wallet, created on first use

$user->hasWallet('savings'); // false until wallet('savings') or createWallet() runs
```

`wallet()` is safe to call concurrently from two requests: if both race to create the same (holder, name) pair, the unique index on `(holder_type, holder_id, name)` makes the loser's insert fail, and it simply returns the winner's row instead of throwing.

### `createWallet()`

Use this when you want to control the currency or minimum balance explicitly, or to fail loudly if the wallet already exists:

```php
$wallet = $user->createWallet('gift-cards', currency: 'USD', minBalance: 0, meta: ['source' => 'promo']);

$wallet->currency; // "USD"
$wallet->meta;     // ["source" => "promo"]
```

Unlike `wallet()`, `createWallet()` throws `WalletAlreadyExists` if the holder already has a wallet with that name — it's an explicit "create", not "get-or-create".

### `balance()` never creates a wallet

```php
$user->balance();           // "0.00" — no wallet created, nothing in the database yet
$user->wallet()->deposit(250);
$user->balance();           // "250.00"
```

Reading `$user->balance()` on a holder with no wallet of that name yet returns `"0.00"` (or `"0.000"` for a 3-decimal currency), formatted using the scale the holder's *default currency* would get if a wallet were created now — not a database read, just a cheap default. This is why `balance()` takes no `currency` argument: it's describing what you'd see, not creating anything.

## Currency and scale are fixed at creation

`scale` (2 or 3 decimal places) is resolved from `wallet.scale` / `wallet.currency_scales` **once**, when the wallet row is inserted, and stored on the wallet's own `scale` column — it never changes afterwards, even if the config does:

```php
$wallet = $user->createWallet('dinars', currency: 'KWD'); // scale 3, from currency_scales

$wallet->scale; // 3

config(['wallet.scale' => 2, 'wallet.currency_scales' => []]); // config changes later

$wallet->scale(); // still 3 — the wallet's own column, not the (changed) config
```

The same is true of `currency` and `holder_type`/`holder_id`/`name`: all are **protected columns** (see [[Database Schema]]) that Eloquent refuses to change on an existing row, by design — a wallet's identity is fixed the moment it's created. If you need a different currency, create a different wallet.

## Minimum balance and credit lines

`min_balance` defaults to `0` (no overdraft) but may be negative — a credit line:

```php
$merchant = Merchant::create(['name' => 'Shop']); // walletMinBalance() returns -100
$wallet = $merchant->wallet();

$wallet->min_balance; // "-100.00"
```

The *only* supported way to change it later is `setMinBalance()`, in major units:

```php
$wallet->setMinBalance(-50); // reduce the credit line to 50.00
$wallet->min_balance; // "-50.00"
```

A query-level write to `min_balance` (`Wallet::query()->whereKey($id)->update(['min_balance' => ...])`) is refused with `ImmutableWallet` — not because `min_balance` is protected in the same sense as `balance`, but because a raw query would write minor units while every other part of the API speaks major units; going through `setMinBalance()` keeps that one conversion in one place.

## `spendable()` and `canWithdraw()` are advisory only

```php
$wallet->spendable();        // "60.00" — balance minus min_balance, as a decimal string
$wallet->canWithdraw(60);     // true
$wallet->canWithdraw(60.01);  // false
```

Both read from **this instance's** attributes, which may be stale by the time you act on them — another request might spend the money first. The real check happens against the database row at the exact moment you call `withdraw()` (see [[How It Works]]); always be ready to catch `InsufficientFunds` (see [[Deposits and Withdrawals]]) rather than relying on `canWithdraw()` to make that catch unnecessary. They're useful for *displaying* "you can withdraw up to X" in a UI, not for deciding whether a concurrent-safe operation will succeed.

## What you can and cannot update

| You want to... | Do this |
|---|---|
| Store arbitrary extra data | `$wallet->meta = [...]; $wallet->save();` — `meta` is the only mass-assignable, freely-updatable column |
| Change the minimum balance / credit line | `$wallet->setMinBalance($value)` |
| Freeze, unfreeze or close | `$wallet->freeze()`, `unfreeze()`, `close()` — see [[Wallet Status]] |
| Change the balance | Never directly — record a ledger entry: `deposit()`, `withdraw()`, `transferTo()`, or `reverse()` |
| Change currency, scale, name, or holder | Never — these are fixed at creation; create a new wallet instead |

Attempting any of the "never" column — through Eloquent, `saveQuietly()`, `Model::withoutEvents()`, or a query builder bulk write — throws `ImmutableWallet`. See [[Exceptions]] and [[How It Works]] for exactly what's blocked and why.

## Next

[[Amounts and Currencies]] goes deep on the decimal/minor-unit conversion this page glossed over. [[Deposits and Withdrawals]] covers every parameter of `deposit()`/`withdraw()`. [[Wallet Status]] covers `freeze()`/`close()` in full.
