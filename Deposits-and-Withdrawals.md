# Deposits and Withdrawals

## Signature and parameters

```php
$tx = $wallet->deposit(
    amount: 250,
    type: 'topup',               // optional; defaults to CoreType::Deposit / CoreType::Withdraw
    reference: $invoice,          // any saved Eloquent model
    description: 'Top-up via card',
    meta: ['provider' => 'stripe'],
    performedBy: $admin,          // who/what triggered it
    idempotencyKey: 'evt_123',    // see [[Idempotency]]
);
```

`withdraw()` has the identical signature. Everything after `$amount` is best passed by name — the positional order exists mainly so `$wallet->deposit(250)` and `$wallet->withdraw(50, 'fee')` read naturally.

| Parameter | Type | Notes |
|---|---|---|
| `amount` | `int\|float\|string` | Positive, major units. See [[Amounts and Currencies]] for exact rules. |
| `type` | `string\|BackedEnum\|WalletOperation\|null` | A lowercase string, a `CoreType`/configured-enum case, or a `WalletOperation` (see [[Transaction Types and Operations]]). `null` defaults to `CoreType::Deposit`/`Withdraw`. |
| `reference` | `?Model` | Any **saved** Eloquent model this entry is "about" — an order, an invoice. Stored as a polymorphic relation; unsaved models throw `InvalidTransaction`. |
| `description` | `?string` | At most 255 characters; blank/whitespace-only is stored as `null`. |
| `meta` | `array` | Any JSON-encodable array. |
| `performedBy` | `?Model` | Any **saved** Eloquent model that triggered the entry — a staff user, a system actor, `null` for "nobody in particular" (an automated job, say). |
| `idempotencyKey` | `?string` | At most 128 characters, UTF-8, unique per wallet. See [[Idempotency]]. |

Both methods return the recorded `WalletTransaction` (see [[Querying the Ledger]] for what you can read off it) and dispatch `TransactionRecorded` after commit (see [[Events]]).

```php
$wallet->withdraw(50, 'fee', description: 'Monthly fee');
```

## Return value

```php
$tx = $wallet->deposit(250, 'topup', reference: $order, description: 'Top-up via card', meta: ['provider' => 'stripe'], performedBy: $admin);

$tx->amount;              // "250.00"
$tx->type;                // "topup" (a raw string here, since wallet.types is unset)
$tx->reference->is($order);     // true
$tx->performedBy->is($admin);   // true
$tx->description;         // "Top-up via card"
$tx->meta;                 // ["provider" => "stripe"]
```

## `InsufficientFunds`

A withdrawal that would take the balance below the wallet's minimum balance throws `InsufficientFunds`, which carries everything you need to show the user — read from the database at the moment of the refusal, not from a possibly-stale instance:

```php
try {
    $wallet->withdraw(500);
} catch (\Anabil\Wallet\Exceptions\InsufficientFunds $e) {
    $e->wallet;      // the Wallet
    $e->requested;   // "500.00"
    $e->balance;     // "100.00"
    $e->minBalance;  // "0.00"
    $e->available;   // "100.00"
}
```

All four string properties are decimal strings in major units, formatted with the wallet's scale — ready to interpolate into an error message with no further conversion.

## A deposit never checks the floor

```php
$wallet = $merchant->wallet(); // min_balance -100.00 (a credit line)

$wallet->withdraw(100);
$wallet->balance; // "-100.00"

$wallet->setMinBalance(0);  // the credit line is reduced after the money was already spent
$wallet->deposit(1);         // still succeeds — deposits don't check the floor

$wallet->balance; // "-99.00" — below the (new) minimum, and that's fine
```

This is deliberate: a wallet that's already below its minimum balance — most commonly because its credit line was reduced *after* money was spent against the old one — must still be able to *receive* money (a repayment, say). If deposits respected the floor, a wallet in that state could never recover. `wallet:check`'s `below_floor` issue code exists precisely to flag this situation as worth a human look, without treating it as corruption — see [[Auditing]].

`spendable()` and `canWithdraw()` are read from the instance and are advisory only — the real check happens against the database row at the moment you call `withdraw()`. See [[Wallets]].

## Next

[[Transaction Types and Operations]] covers the `type` parameter and `WalletOperation` in depth. [[Idempotency]] covers `idempotencyKey`. [[Querying the Ledger]] covers what to do with the returned `WalletTransaction`.
