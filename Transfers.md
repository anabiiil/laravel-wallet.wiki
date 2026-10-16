# Transfers

## Any holder to any holder

Move money between any two wallets, or straight between two holders' default wallets:

```php
$result = $user->wallet()->transferTo(
    $merchant->wallet(),
    amount: 100.50,
    reference: $order,
    description: 'Paid for order #'.$order->id,              // the sender's entry
    recipientDescription: 'Payment from order #'.$order->id, // defaults to $description
);

// or straight from one holder to another's default wallet:
$user->transferTo($merchant, 100.50, reference: $order);
```

`$reference`, `$meta` and `$performedBy` apply to **both** legs; `$description` is the sender's own entry and `$recipientDescription` (defaulting to `$description` when omitted) is the recipient's — this is how you get a transfer to read as "Paid for order #42" on the payer's statement and "Payment for order #42" on the payee's, from a single call.

The holder-level `transferTo($recipient, ...)` accepts either a `Wallet` or any model using `HasWallet` (in which case its *default* wallet is used); passing a model that doesn't use `HasWallet` throws `InvalidTransfer`.

## `TransferResult`

```php
$result->out;        // the sender's transfer_out entry (negative amount)
$result->in;         // the recipient's transfer_in entry (positive amount)
$result->amount();   // "100.50"
$result->group;      // a uuid shared by both entries
$result->replayed();  // true only if this returned an earlier, idempotent write
```

`$result->amount()` reads `$result->in->amount` — always positive, since it's the recipient's credit. `$result->group` is a UUIDv7 (time-ordered, so the index backing lookups by group stays append-mostly as the ledger grows) shared by exactly these two rows; see [[Querying the Ledger]]'s `counterpart()` for finding one leg from the other, and [[Reversals]] for how a transfer's reversal gets its own, new group.

## Rules, checked before anything is written

A transfer refuses outright (`InvalidTransfer`, nothing written) when:

- The sender and recipient are the **same wallet**.
- The wallets use **different currencies** (and so, almost always, different scales — see [[Amounts and Currencies]]).
- The wallets use **different scales** even with the same currency — only possible if a currency's configured scale changed between when the two wallets were created (see [[Wallets]]'s "fixed at creation" rule).
- The wallets live on **different database connections**.

```php
$user->wallet()->transferTo($adminWithUsdWallet->wallet(), 10); // throws InvalidTransfer -- EGP vs USD
```

Beyond those structural checks, a transfer is subject to the same money rules as a withdrawal plus a deposit: `InsufficientFunds` if the sender would drop below its minimum balance, `BalanceOverflow` if the recipient's balance would overflow, `WalletFrozen` if the sender is frozen (the recipient may be frozen too — frozen wallets still accept credits, see [[Wallet Status]]), `WalletClosed` if either side is closed.

## Atomicity and lock ordering

Both legs are written in **one database transaction**: either both entries land and both balances change, or neither does. The two `UPDATE`s always run in **ascending wallet id order**, regardless of which way the money moves — a transfer A→B and a transfer B→A always lock the same two rows in the same order, so they can never deadlock each other (one simply waits for the row lock the other is already holding, then proceeds; neither is ever stuck waiting on a lock the other needs next). See [[How It Works]] for the exact SQL and retry behavior under a detected deadlock.

## Events

`TransactionRecorded` fires once per leg (twice total — the sender's `transfer_out`, then the recipient's `transfer_in`), followed by one `TransferCompleted` for the transfer as a whole. Both only fire after the outermost transaction commits, and never on a replayed (idempotent) transfer. See [[Events]].

## Next

[[Reversals]] covers undoing a transfer (and why it undoes the whole thing, not one leg). [[Idempotency]]'s sender-leg rule is specific to transfers. [[Recipes]] has a checkout-paying-a-merchant example end to end.
