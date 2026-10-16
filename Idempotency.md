# Idempotency

Pass `idempotencyKey` to `deposit()`, `withdraw()`, `transferTo()` or `reverse()` and a retry with the **same key on the same wallet** returns the entry recorded the first time instead of writing again:

```php
// A payment webhook may be redelivered; the event id makes retries safe.
$tx = $wallet->deposit(49.99, 'topup', reference: $invoice, idempotencyKey: 'stripe_evt_'.$event->id);

$tx->wasRecentlyCreated; // true the first time, false on every replay
```

## Semantics

| Situation | What happens |
|---|---|
| New key | Writes normally; `wasRecentlyCreated` is `true`. |
| Same key, **same** operation (same amount, direction, type, reference, actor, description, meta, and — for a transfer — recipient) | **Replay.** Returns the original entry. Nothing is written, no event is dispatched, no wallet instance is touched (`wasRecentlyCreated` is `false`). |
| Same key, **different** operation | Throws `IdempotencyConflict`. Nothing is written. |
| A failed attempt under a key (e.g. `InsufficientFunds`, `WalletFrozen`) | **The key is not consumed.** The same key can be retried once the condition that failed no longer applies. |
| Two concurrent requests, same new key | Both reach the write; the unique index on `(wallet_id, idempotency_key)` lets exactly one insert succeed, the loser's transaction (or savepoint) rolls back entirely, and the loser is handed the winner's row as its own return value — functionally identical to a replay, just decided by the database instead of an earlier lookup. |

```php
$tx = $wallet->deposit(49.99, 'topup', idempotencyKey: 'evt_1');
$tx->wasRecentlyCreated; // true

$replay = $wallet->deposit(49.99, 'topup', idempotencyKey: 'evt_1'); // identical call
$replay->wasRecentlyCreated; // false
$replay->is($tx); // true -- same row

$wallet->deposit(10, 'topup', idempotencyKey: 'evt_1'); // different amount, same key
// throws IdempotencyConflict
```

```php
// Insufficient funds doesn't burn the key:
$wallet->withdraw(100, idempotencyKey: 'k1'); // throws InsufficientFunds -- balance is 0

$wallet->deposit(100);
$wallet->withdraw(100, idempotencyKey: 'k1'); // succeeds -- same key, first successful write
```

## What the fingerprint covers

A replay isn't decided by the key alone — a stored **fingerprint** (a SHA-256 hash, `Anabil\Wallet\Ledger\Fingerprint`) is compared too, covering everything that defines the operation: direction (credit/debit), amount, type, reference (morph type + id), performer (morph type + id), description, meta, and — for a transfer or a reversal — extra context (the recipient wallet and its description for a transfer; the reversed entry's id and `force` for a reversal). Two calls with the same key and an identical fingerprint are "the same operation" and get a replay; any difference throws `IdempotencyConflict`, which carries the wallet, the key, and the transaction id of the entry the key already points to, so you can log exactly what collided.

## Key scope

The key is scoped **per wallet** — the unique index is on `(wallet_id, idempotency_key)`, not on the key alone:

```php
$walletA->deposit(10, idempotencyKey: 'same-key'); // fine
$walletB->deposit(10, idempotencyKey: 'same-key'); // also fine -- a different wallet entirely
```

### The transfer sender-leg rule

For a transfer, the key lives on the **sender's** entry only — the recipient's `transfer_in` entry has no idempotency key of its own at all. This means two different senders may reuse the same key towards the same recipient without conflicting:

```php
$sender1->wallet()->transferTo($recipient->wallet(), 10, idempotencyKey: 'tx-key'); // fine
$sender2->wallet()->transferTo($recipient->wallet(), 10, idempotencyKey: 'tx-key'); // also fine -- different sender wallet
```

A reversal's key, correspondingly, is stored on the reversal of the transfer's **sender leg** (the original `transfer_out`) even when you call `reverse()` on the recipient's `transfer_in` leg — `reverse()` still returns the reversal of whichever leg you called it on, but internally the key always resolves against the sender side so retrying the same reversal from either leg behaves consistently.

## Recommended key formats

Build keys from an id your upstream system already guarantees is unique and stable across retries — don't invent your own, and don't derive one from data that could legitimately repeat (two unrelated $10 deposits on the same day would collide on a date-based key):

| Source | Suggested key |
|---|---|
| Payment gateway webhook | `'stripe_evt_'.$event->id` (the gateway's own event id) |
| Your own request, retried client-side | A UUID generated once by the client and sent with the request |
| An internal job that might be retried by the queue | `'order_'.$order->id.'_capture'` (deterministic from data that's unique per logical operation) |
| A scheduled/batch job | `'payout_batch_'.$batch->id.'_'.$merchant->id` |

Avoid reusing the *literal* key across logically different operations even if you're confident they'll never collide in practice — `IdempotencyConflict` exists to catch exactly that mistake before it silently merges two unrelated transactions.

## Next

[[Transfers]] and [[Reversals]] show idempotency keys in the contexts they matter most. [[Recipes]] has a full idempotent webhook handler.
