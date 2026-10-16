# Amounts and Currencies

## Major units in, decimal strings out

Every amount you pass to the package — `deposit()`, `withdraw()`, `transferTo()`, `createWallet()`'s `minBalance`, `setMinBalance()` — is in **major units**: an `int`, a `float`, or a decimal string (`250`, `100.5`, `"100.50"`). Everything you read back — `$wallet->balance`, `$wallet->min_balance`, `$transaction->amount`, `$transaction->balance_after` — is a **decimal string with exactly the wallet's scale**: `"250.50"` on a 2-decimal wallet, `"250.500"` on a 3-decimal one, never `"250.5"` or `250.50` (a float).

```php
$wallet->deposit(250);        // int
$wallet->deposit(100.5);      // float
$wallet->deposit('100.50');   // string — all three are 250.00 / 100.50 / 100.50 in minor units

$wallet->balance; // always a string, e.g. "250.50"
```

## Why: exact decimal arithmetic, never floats

Internally, every amount is stored as a **signed 64-bit integer in minor units** (cents, fils...). `Anabil\Wallet\Support\Amount` converts between the two representations using only string and integer operations — floats are never used to do arithmetic on money, only (optionally) as an input format that gets converted exactly or rejected.

### Nothing is ever rounded

If an amount can't be represented exactly at the wallet's scale, it's refused — never silently rounded or truncated:

```php
$wallet->deposit('100.501'); // throws InvalidAmount — too precise for a 2-decimal wallet
$wallet->deposit('abc');     // throws InvalidAmount — malformed
$wallet->deposit(NAN);       // throws InvalidAmount — not finite
$wallet->deposit(1.0e20);    // throws InvalidAmount — too large to hold exactly
```

### The float case that trips people up: `0.1 + 0.2`

```php
$wallet->deposit(0.1 + 0.2); // throws InvalidAmount
```

This isn't a rounding bug in the package — `0.1 + 0.2` genuinely is `0.30000000000000004` in IEEE-754 double precision, and the package refuses to guess which digits you meant to keep. Concretely, `Amount::toMinor()` reads a float through its **shortest round-trip decimal representation**: the fewest significant digits that, parsed back as a float, reproduce exactly the same value (the same digits PHP's `serialize_precision = -1` would print, computed independently of your `ini` settings so this behavior doesn't change between environments). For `100.5` that's `"100.5"` — a clean round number survives. For `0.1 + 0.2` that's `"0.30000000000000004"` — seventeen significant digits, because that's genuinely how many it takes to pin down that particular double — and seventeen digits is far more precision than a 2-decimal wallet can accept, so it's rejected with the same `InvalidAmount::tooPrecise()` a human typo would get.

The fix is the one you'd want anyway: do decimal arithmetic in decimal, not float.

```php
$wallet->deposit('0.30'); // fine — you meant thirty cents; say so as a string
```

A float close to PHP's exact-integer limit (`2**53`) is rejected outright with `InvalidAmount::floatTooLarge()` rather than silently losing precision — pass large amounts as strings.

## 2 vs. 3 decimal currencies

Most currencies use 2 decimal places; a handful of real-world currencies (Kuwaiti dinar, Bahraini dinar, Omani rial, Jordanian dinar, Tunisian dinar, Libyan dinar, Iraqi dinar) use 3. The package ships `KWD`, `BHD`, `OMR`, `JOD`, `TND`, `LYD`, `IQD` pre-configured at scale 3 in `wallet.currency_scales`; every other currency uses `wallet.scale` (`2` by default) unless you add it to the map yourself. The scale is resolved once, at wallet creation — see [[Wallets]] and [[Configuration]].

```php
$wallet = $user->createWallet('dinars', currency: 'KWD');

$wallet->deposit('10.123');
$wallet->balance; // "10.123" — three decimal places

$wallet->deposit('0.0001'); // throws InvalidAmount — four decimals, this wallet only holds three
```

A transfer between wallets of different scales is refused outright (`InvalidTransfer`) before anything is written — see [[Transfers]].

## Raw minor units: the `*InMinor` helpers

For math you want to do in integers (totals, exports, comparisons against a threshold), bypass the decimal-string formatting:

```php
// balance is "250.50"
$wallet->balanceInMinor();    // 25050
$wallet->minBalanceInMinor(); // 0
$wallet->formatted();         // "250.50 EGP"
$wallet->toDecimal(3000);     // "30.00" — formats any minor-unit integer with THIS wallet's scale

$tx = $wallet->withdraw(30);

$tx->amountInMinor();         // -3000
$tx->balanceAfterInMinor();   // 22050
```

`toDecimal()` is handy for formatting a number you already have in minor units (say, from an aggregate query below) without re-deriving the scale yourself.

## Aggregates bypass the model's accessor — they return minor units

Any query that returns a raw scalar rather than hydrated models — `sum()`, `avg()`, `pluck()` — reads the stored integer column directly. It never runs the Eloquent accessor that formats `amount`/`balance_after` as decimal strings, because there's no model instance (and therefore no wallet relation to get the scale from) involved:

```php
WalletTransaction::query()->where('wallet_id', $wallet->id)->sum('amount'); // 25050, an int — not "250.50"
```

Format it yourself once you know which wallet's scale applies:

```php
$wallet->toDecimal(
    (int) WalletTransaction::query()->where('wallet_id', $wallet->id)->sum('amount')
); // "250.50"
```

`pluck('amount')` specifically has a sharper edge — see the caveat in [[Querying the Ledger]].

## JSON / API output

Because `balance`, `min_balance`, `amount` and `balance_after` are all plain decimal strings, serializing a `Wallet` or `WalletTransaction` to JSON (`toJson()`, a Laravel API Resource, a queued job's payload) gives you exact strings a frontend or a third party can display or re-parse without floating-point surprises of their own — there's no risk of `250.50` becoming `250.5` or `250.49999999999997` on the way out. If a consumer insists on a JSON number, parse the string with a fixed-point/decimal library on their end rather than casting to float.

## Next

[[Deposits and Withdrawals]] and [[Transfers]] put these amounts to work. [[Database Schema]] shows exactly how `balance`/`amount` are stored (`bigint`).
