# Querying the Ledger

`$wallet->transactions()` and `WalletTransaction::query()` both carry the same query helpers — they're builder methods (on `WalletTransactionBuilder`), not model scopes, so they work identically from either starting point and none collides with a relation name.

## Builder helpers

```php
$wallet->transactions()->credits()->count();          // entries that added money (amount > 0)
$wallet->transactions()->debits()->get();              // entries that took money out (amount < 0)
$wallet->transactions()->ofType(CoreType::Deposit, AppType::Cashback)->get();
$wallet->transactions()->whereReference($order)->get();
$wallet->transactions()->wherePerformedBy($admin)->get();
$wallet->transactions()->latestFirst()->first();       // newest first, ordered by id

$wallet->transactions()->transfers()->get();            // transfer_in and transfer_out entries
$wallet->transactions()->reversals()->get();             // type = reversal
$wallet->transactions()->whereReversed()->get();         // entries that have a reversal
$wallet->transactions()->whereNotReversed()->get();
```

`ofType()` accepts any mix of `CoreType` cases, your configured enum's cases, or raw strings — strings are matched exactly as stored, so you can query for a reserved or retired type too, not only ones `deposit()`/`withdraw()` would currently accept. `latestFirst()` orders by `id`, the ledger's stable insertion order — `created_at` can tie between entries written in the same transaction (a transfer's two legs, say), `id` never does.

## Relations

```php
$tx->wallet;      // BelongsTo Wallet
$tx->reference;   // MorphTo — the model it's about (an order, an invoice...)
$tx->performedBy; // MorphTo — who/what triggered it
$tx->reverses;    // BelongsTo WalletTransaction — the entry this one undoes
$tx->reversal;    // HasOne WalletTransaction — the entry that undoes this one, if any

$tx->isCredit();   // amount > 0
$tx->isDebit();    // amount < 0
$tx->isReversal(); // type === CoreType::Reversal
$tx->isReversed(); // has a loaded reversal relation
```

`counterpart()` gives you the other side of a grouped entry without you having to know in advance which side you're holding: the recipient's `transfer_in` from a sender's `transfer_out` (or vice-versa), or the other leg's reversal from one leg's reversal. It returns `null` for an entry that isn't part of any group (a plain deposit or withdrawal) and runs a fresh query each call — it's not cached, and it's not eager-loadable the way `wallet`/`reference`/`performedBy` are, so avoid it inside a tight loop over many rows.

```php
$result = $wallet->transferTo($merchant->wallet(), 20);
$reversalOut = $result->out->reverse();
$reversalOut->counterpart(); // the reversal of the merchant's transfer_in leg
```

## Keyset pagination by id

Ledgers grow forever and are append-only, which makes **keyset pagination by `id`** — rather than offset-based `LIMIT`/`OFFSET` paging — both the natural and the efficient choice: every page's `WHERE id > :last_id ORDER BY id LIMIT :n` hits the same `(wallet_id, id)` index this package's migration already creates, with no cost that grows with how deep into the ledger you've paged.

```php
$lastId = 0;

do {
    $page = $wallet->transactions()
        ->where('id', '>', $lastId)
        ->orderBy('id')
        ->limit(500)
        ->get();

    foreach ($page as $entry) {
        // process $entry
    }

    $lastId = $page->last()?->id ?? $lastId;
} while ($page->count() === 500);
```

This is exactly the strategy `WalletAuditor` uses internally to keep memory flat over an arbitrarily large table (see [[Auditing]] and [[How It Works]]) — reach for it any time you're iterating "every entry of this wallet/this reference/this performer" rather than showing one page in a UI (where a simple Eloquent paginator, offset-based, is usually fine at normal page-one-through-ten depths).

## Totals without loading models

```php
// Per-reference total (minor units — see [[Amounts and Currencies]])
WalletTransaction::query()->whereReference($order)->sum('amount'); // e.g. 15000

// Performer audit: how many entries did this admin trigger?
WalletTransaction::query()->wherePerformedBy($admin)->count();
```

Both run as a single aggregate query, hydrating nothing — the right default for "what's the total against this order" rather than loading every row to add them up in PHP.

## Avoiding N+1

`WalletTransaction::$with = ['wallet']` is set on the model itself, because every amount accessor (`amount`, `balance_after`) needs the wallet's `scale` to format correctly — see [[Amounts and Currencies]]. This means a plain `WalletTransaction::query()->get()` over many rows that don't share a wallet would eager-load `wallet` efficiently (one extra query, not N), which is already the right behavior out of the box.

`$wallet->transactions()` goes one step further: it's defined with `->without('wallet')->chaperone('wallet')`, which **attaches the wallet instance you already have** to every entry it returns instead of eager-loading a fresh copy — zero extra queries, and every entry's `wallet` relation is literally the same object as `$wallet` (handy if you've already made other changes to that instance in the same request).

```php
// $wallet->transactions() -- no extra query for ->wallet at all, it's chaperoned
$wallet->transactions()->get()->each(fn ($tx) => $tx->amount); // no N+1

// WalletTransaction::query() across many wallets -- one extra query for the distinct wallets
WalletTransaction::query()->latest()->limit(100)->get(); // $with eager-loads wallet automatically
```

### The `pluck()` caveat

`pluck()` on a column that has an **Eloquent accessor** — which `amount` and `balance_after` both are, as `Attribute`-based mutators reading the wallet's scale — doesn't just read the raw column. Eloquent detects the accessor and tries to *apply* it, by constructing a bare, partial model instance from just that one column and reading the attribute off it:

```php
$wallet->transactions()->pluck('amount'); // throws WalletException
```

This throws, because that bare instance has no `wallet_id` and no loaded `wallet` relation, and the accessor needs the wallet to know the scale to format with (see `WalletTransaction::scale()`). It is **not** a shortcut to raw minor units the way you might expect from the README's note that aggregates return raw integers — `sum()`/`avg()` never hydrate a model at all, so they never hit the accessor; `pluck()` on an accessor column does, and that's exactly where it breaks.

Go around the accessor entirely with the query builder to get the raw minor-unit integer safely:

```php
$wallet->transactions()->toBase()->pluck('amount'); // raw minor-unit integers, fine
```

`pluck('type')` and `pluck('id')` are unaffected — `type`'s accessor (`Types::resolveForRead()`) only needs the raw string itself, not the wallet, so it runs fine on a bare, partial instance; `id` has no accessor at all. It's specifically `amount` and `balance_after` — the two columns whose accessor needs the *wallet's* scale — that break.

> **Note:** the underlying mechanism (`Builder::pluck()` mutates the result whenever `hasGetMutator()`/`hasCast()` is true for the plucked column) is general Eloquent behavior, not something this package adds — but `amount`/`balance_after` are exactly the columns on `WalletTransaction` it bites, so it's worth knowing before you reach for `pluck('amount')` as a quick total.

## Next

[[Idempotency]] and [[Transfers]] cover the entries you'll most often query by group/key. [[Auditing]] shows the same keyset-pagination idea used over the whole ledger.
