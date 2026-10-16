# Reversals

The ledger is append-only (see [[Database Schema]]) — there is no "edit" or "delete" for a mistake. Instead, you undo an entry with `reverse()`, which appends a new, linked entry of the opposite amount.

## Full reversal

```php
$deposit = $wallet->deposit(49.99, reference: $order);

// later: the charge needs to be undone
$refund = $deposit->reverse(description: 'Refund: item returned');

$refund->amount;          // "-49.99"
$refund->reverses;        // the original deposit
$deposit->reversal;       // the refund entry
$refund->reference;       // the order -- copied from the original entry
```

There is **no partial reversal** — `reverse()` always undoes the entry's full amount. For a partial refund, record a normal entry instead; see the recipe below.

### An entry's reference is copied, not re-derived

`$refund->reference` is the **same reference** `$deposit` had, copied onto the new row directly (not re-resolved by looking the model up again, and not something you pass to `reverse()` — it has no `reference` parameter). This is what keeps "every entry tied to order #42" netting to zero after a refund: querying `whereReference($order)` finds both the original and its reversal.

## Transfer reversal

Reversing one leg of a transfer reverses the **whole transfer**, atomically — both legs, written together, sharing a **new** group UUID of their own (distinct from the original transfer's group):

```php
$result = $user->wallet()->transferTo($merchant->wallet(), 20);

$reversalOut = $result->out->reverse(description: 'Undo transfer');
$reversalIn = $reversalOut->counterpart(); // the recipient-side reversal

$reversalOut->amount; // "20.00"  -- money coming back to the original sender
$reversalIn->amount;  // "-20.00" -- taken back from the original recipient
```

You can call `reverse()` on either leg — `reverse()` returns the reversal of whichever leg you called it on, but both reversals are always written together. If the transfer is somehow incomplete (its counterpart row is missing or doesn't actually match, which should only be possible after an external write bypassed the package — see [[Auditing]]), `reverse()` throws `InvalidReversal` rather than reversing half a transfer.

## Force: chargebacks through a frozen wallet

The debit side of a reversal (taking money back) respects the wallet's minimum balance and needs an **active** wallet — exactly like a withdrawal — unless you pass `force: true`:

```php
$wallet->freeze('Suspicious activity');

$payment->reverse(description: 'Chargeback'); // throws WalletFrozen

$chargeback = $payment->reverse(description: 'Chargeback', force: true); // goes through
```

`force` does two things, and no more:

- Skips the **minimum balance check** (the balance may end up below its floor — `wallet:check`'s `below_floor` warning will flag this, correctly, as expected).
- Lets the debit through on a **frozen** wallet.

It never bypasses the **overflow guard** (a debit still can't go below the smallest storable 64-bit value), and it never applies to a **closed** wallet — closing is absolute, even for a forced reversal. This is the right shape for a real chargeback: the card network is telling you the money is coming back whether the merchant's wallet likes it or not, but "closed" still means closed.

## Refusals

| Situation | Exception |
|---|---|
| The entry hasn't been saved | `InvalidReversal` |
| The entry is itself a reversal | `InvalidReversal` — a reversal of a reversal is not supported; record a new entry instead |
| The entry has already been reversed | `InvalidReversal`, carrying both the original entry and the existing reversal |
| A transfer leg's counterpart is missing/broken | `InvalidReversal` |
| The debit side would drop below the minimum balance (`force: false`) | `InsufficientFunds` |
| The debit side hits a frozen wallet (`force: false`) | `WalletFrozen` |
| Either side is closed | `WalletClosed` — even with `force: true` |
| A balance would overflow | `BalanceOverflow` |

An entry can be reversed **at most once** — enforced by a unique index on `reverses_id` at the database level, not merely by the "already reversed?" check `reverse()` does first (that check exists to avoid a pointless write in the common case; the index is what actually guarantees it under concurrency — see [[How It Works]]).

## Refunds vs. reversals: a partial refund recipe

A **reversal** always undoes an entry's *entire* amount and is specifically "this movement should not have happened." A **refund** that's only partial isn't a reversal at all — record it as a normal `deposit()` with your own type and the order as reference:

```php
// Customer paid 90.00 for order #42; they're refunded 30.00 for one damaged item.
$wallet->deposit(
    30,
    'refund',
    reference: $order,
    description: 'Partial refund: 1 of 3 items returned',
);
```

This reads naturally in [[Querying the Ledger]] (`whereReference($order)` shows the original payment and the partial refund together) without claiming the original payment "didn't happen" — which a reversal would, incorrectly, imply.

## Race guarantees

Two concurrent attempts to reverse the same entry (or to reverse it under an idempotency key while a plain concurrent reversal is also racing) can't both succeed: whichever commits first wins the unique index on `reverses_id` (or, if its debit already took the money first, makes the loser's own guarded `UPDATE` fail before it even reaches that index). The loser's write rolls back completely and it is handed back the winner's reversal — as a replay if it used the same idempotency key, or as an `InvalidReversal::alreadyReversed()` refusal if it didn't. See [[How It Works]] for exactly how this is implemented, and [[Idempotency]] for the key-scoping rule a transfer's reversal follows.

## Next

[[Wallet Status]] covers freeze/close in full, including how a status change interacts with a pending reversal. [[Events]] lists `TransactionReversed`. [[Recipes]] has a full order-cancellation-and-refund example.
