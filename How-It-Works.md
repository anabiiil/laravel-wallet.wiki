# How It Works

This page is for understanding *why* the guarantees in [[Home]] hold, not for anything you need to call directly — `Anabil\Wallet\Ledger\LedgerWriter` and `Anabil\Wallet\Ledger\StatusWriter` are both marked `@internal`.

## The core idea: a read-then-write race is impossible because there's no read-then-write

The classic way to get this wrong is: read the balance, check it in PHP, write the new balance. Between the read and the write, another request can do the same thing, and both can pass the check using a balance that's no longer true by the time either writes. This package never does that. Every balance change is **one guarded `UPDATE`** whose `WHERE` clause re-checks everything — the minimum balance, the wallet's status — against the row **as the database sees it at that exact instant**, not against anything read earlier in PHP.

## The guarded `UPDATE` shapes

These come straight from `LedgerWriter::apply()`:

```sql
-- a withdrawal (debit, floor enforced)
UPDATE wallets
SET balance = balance - :amount, updated_at = :now
WHERE id = :id
  AND status IN ('active')
  AND balance + (-:amount) >= min_balance

-- a forced reversal's debit (no floor, frozen wallets allowed)
UPDATE wallets
SET balance = balance - :amount, updated_at = :now
WHERE id = :id
  AND status IN ('active', 'frozen')
  AND balance >= :smallest_storable_value

-- a deposit or transfer_in (credit)
UPDATE wallets
SET balance = balance + :amount, updated_at = :now
WHERE id = :id
  AND status IN ('active', 'frozen')
  AND balance <= :largest_storable_value
```

If **zero rows match**, nothing happened: the row is read again (a second, ordinary `SELECT`) purely to work out *which* guard failed — closed, frozen, below the floor, would overflow — and throw the matching exception ([[Exceptions]]). That second read is for producing a good error message; the refusal itself already happened at the `UPDATE`.

Because the `WHERE` clause is evaluated by the database against the live row, and the `UPDATE` holds that row's lock until commit, two concurrent debits against the same wallet are **serialized by the database itself**: whichever commits first "wins" cleanly, and the second one's `WHERE` clause is then evaluated against the balance the first one just committed — never against a value either of them read earlier. There's no window in which both can believe they're the one spending the last of the money.

## Status changes go through the identical mechanism

```sql
UPDATE wallets
SET status = :to, updated_at = :now
WHERE id = :id
  AND status = :from
  -- and, only when closing:
  AND balance = 0
```

(`StatusWriter::transition()`.) This is why a freeze and a debit can never race each other into an inconsistent state: both take the **same row lock**. If a debit commits first, a subsequent `close()` attempt re-reads a non-zero balance and fails cleanly; if a `freeze()` commits first, every debit attempted afterward re-checks `status IN ('active')` against the committed `'frozen'` and fails cleanly. Whichever order they actually happen in, the result is the one you'd expect from that order — never a torn state where both "succeeded" against stale assumptions.

When a status `UPDATE` matches no row because the status changed concurrently between the `UPDATE` and the explanatory re-read (not because of a real conflict), `StatusWriter` simply **retries from whatever the row now says**, up to `StatusWriter::ATTEMPTS` (5) times, before giving up with `InvalidStatusTransition::contended()`.

## Lock ordering (why transfers can't deadlock)

A transfer's two `UPDATE`s run inside **one database transaction**, always in **ascending wallet id order** — regardless of which direction the money is moving (`LedgerWriter::write()`'s `usort()` by `wallet->getKey()`). A transfer A→B and a transfer B→A therefore always acquire the same two row locks in the same order: whichever one gets the lower-id row first simply makes the other wait for it, in a strict queue, rather than each holding one lock while waiting on the other — the classic deadlock shape. On the rare occasion the database still reports a deadlock (genuinely concurrent transactions touching more than these two rows, say), the whole transfer attempt is retried automatically, up to `LedgerWriter::TRANSFER_ATTEMPTS` (3) times, before the exception is allowed to surface.

Ledger rows are inserted **after** every `UPDATE` of a posting, in leg order (sender's entry, then recipient's, for a transfer) — so their `id`s follow the order the legs were given in, which is what keeps `balance_after`'s running-sum chain ([[Database Schema]]) meaningful even though the `UPDATE`s themselves ran in id order, not leg order.

## Savepoints and rollback restore

Creating a holder's wallet (`HasWallet::insertWallet()`) runs inside a savepoint when a transaction is already open, specifically so that a concurrent insert of the *same* (holder, name) pair — caught via the unique index — only rolls back that savepoint, not the whole surrounding transaction. This matters most on PostgreSQL, where a failed statement otherwise poisons the entire enclosing transaction until it's rolled back.

More generally: after a successful write, every involved `Wallet` instance is updated in memory to its new, committed balance (and `updated_at`). If that write happened **inside an outer transaction that later rolls back**, a rollback callback restores the instance's in-memory balance (and `updated_at`) to what it was before — by *subtracting* the delta, not by snapshotting and overwriting, so several writes to the same instance inside one transaction unwind correctly regardless of what order Laravel fires their callbacks in:

```php
DB::transaction(function () use ($wallet) {
    $wallet->deposit(50);     // $wallet->balance is now higher, in memory and in the DB
    throw new RuntimeException('something else in this transaction failed');
});
// Caught above: $wallet->balance is back to what it was before the deposit() call,
// in memory AND in the database (the whole transaction rolled back).
```

Laravel only runs rollback callbacks for the transaction that's actually rolled back (and its still-open parents) — if the deposit above ran inside its own **savepoint** that *commits*, and a transaction further out rolls back *later*, the instance keeps the new value (the savepoint's callback never fires, because the savepoint didn't roll back). `refresh()` the instance in that specific case if you need certainty.

## Eloquent lockdown: what's blocked, and what isn't (by design)

Blocked through Eloquent, whatever path is used — including `saveQuietly()`, `createQuietly()`, and `Model::withoutEvents()`, because the checks live in the model's own persistence internals (`performInsert`/`performUpdate`/`performDeleteOnModel`) and in the custom query builders (`WalletBuilder`, `WalletTransactionBuilder`), **not** in model events a listener could be bypassed around:

- Changing a wallet's `balance`, `holder_type`/`holder_id`, `name`, `currency`, `scale`, or `status` directly.
- Deleting a wallet.
- Any bulk write to wallets through a query builder: `insert()`, `upsert()`, `insertOrIgnore()`, `update()`/`increment()`/`decrement()` on a protected column or on `min_balance`, `delete()`, `truncate()`.
- Creating, updating, or deleting a `WalletTransaction` through Eloquent, in any form, including every bulk-write method on its query builder.

```php
Wallet::query()->where('id', $wallet->id)->update(['balance' => 999999]); // throws ImmutableWallet
```

**Not blocked — by design:** raw SQL and `DB::table()` writes.

```php
DB::table('wallets')->where('id', $wallet->id)->update(['balance' => 999999]); // succeeds -- outside Eloquent entirely
```

This isn't an oversight: the package's **own internals** use exactly that path — `LedgerWriter`/`StatusWriter` write through `$connection->table(...)`, the connection's plain query builder, specifically so that *their own* guarded writes aren't subject to the Eloquent-level guards meant for application code. Eloquent is one specific, commonly-used door into the database; raw SQL and `DB::table()` are the loading dock around the back that only the package's own trucks are supposed to use. `wallet:check` ([[Auditing]]) exists precisely to catch anything — a bug, a careless migration, a DBA's one-off fix — that goes through that back door incorrectly.

## The concurrency test suite

The guarantees above aren't just argued for in docblocks — `tests/Concurrency` (grouped `concurrency`, run with `vendor/bin/pest --group=concurrency` or as part of the full suite) forks real **child processes** with `pcntl_fork()` so that several requests genuinely overlap at the database level, not merely interleave within one PHP process sharing a connection. Each child opens its own fresh database connection (a forked process must never inherit a live PDO handle — closing an inherited MySQL/PostgreSQL connection in a child would end the *parent's* session on the shared socket), reports its result through a temp file, and exits via `pcntl_exec()` so none of the test runner's own shutdown handlers run twice. On SQLite specifically, the suite uses a real temporary **file** in WAL mode with a busy timeout (an in-memory SQLite database can't be shared between processes at all) so concurrent writers queue behind each other instead of failing outright with "database is locked".

This suite needs the `pcntl` extension and is **skipped automatically** (not failed) when it's unavailable — `composer test` on a machine without `pcntl` simply runs everything else.

## Next

[[Database Schema]] is the schema these mechanisms are built against. [[Auditing]] is what you run to catch anything that went around them. [[Wallet Status]] and [[Transfers]] are the two places this page's lock ordering matters most in practice.
