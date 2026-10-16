# Database Schema

Two tables, named by `wallet.tables.wallets`/`wallet.tables.transactions` (`wallets`/`wallet_transactions` by default — see [[Configuration]]).

## `wallets`

| Column | Type | Constraints | Meaning |
|---|---|---|---|
| `id` | `bigint` (unsigned, auto-increment) | PK | |
| `holder_type` | `string` | not null | Polymorphic type of the owning model (a morph alias if configured — see [[Holders and Guards]]). |
| `holder_id` | `unsignedBigInteger` \| `uuid` \| `ulid` | not null | The owning model's key. Column type set by `wallet.morph_keys.holder` **at migration time** — see [[Installation]]. |
| `name` | `string(64)` | not null, exact-match collation on MySQL | The wallet's name within its holder (`'default'`, `'savings'`...). |
| `currency` | `char(3)` | not null | ISO 4217 code, fixed at creation. |
| `scale` | `unsignedTinyInteger` | not null | `2` or `3` decimal places, fixed at creation — see [[Amounts and Currencies]]. |
| `balance` | `bigint` (signed) | not null, default `0` | The balance, in minor units. Never written directly — only through a ledger entry. |
| `min_balance` | `bigint` (signed) | not null, default `0` | The floor, in minor units. May be negative (a credit line). Written only via `setMinBalance()`. |
| `status` | `string(16)` | not null, default `'active'` | `active` \| `frozen` \| `closed`. |
| `meta` | `json` | nullable | Free-form data. The only column a normal `save()` can change. |
| `created_at`, `updated_at` | `timestamp` | nullable | Standard Eloquent timestamps. |

**Unique index:** `(holder_type, holder_id, name)` — this single index both enforces "one wallet per name per holder" and serves every lookup by holder, so no separate `morphs()`-style index is added on top of it.

## `wallet_transactions`

| Column | Type | Constraints | Meaning |
|---|---|---|---|
| `id` | `bigint` (unsigned, auto-increment) | PK | The ledger's stable insertion order — see [[Querying the Ledger]]. |
| `wallet_id` | `unsignedBigInteger` | not null, FK → `wallets.id`, `RESTRICT` on delete | Which wallet this entry belongs to. |
| `type` | `string(32)` | not null | `deposit` \| `withdraw` \| `transfer_in` \| `transfer_out` \| `reversal`, or your app's own type string — see [[Transaction Types and Operations]]. |
| `amount` | `bigint` (signed) | not null | The signed movement, in minor units: positive credit, negative debit. |
| `balance_after` | `bigint` (signed) | not null | The wallet's balance immediately after this entry, in minor units — the running-balance "chain" `wallet:check`'s `broken_chain` check verifies. |
| `reference_type`, `reference_id` | `string` / `unsignedBigInteger`\|`uuid`\|`ulid` | both nullable | Polymorphic "what this is about" (an order, an invoice). Column type set by `wallet.morph_keys.reference`. |
| `performed_by_type`, `performed_by_id` | `string` / `unsignedBigInteger`\|`uuid`\|`ulid` | both nullable | Polymorphic "who/what triggered it". Column type set by `wallet.morph_keys.performed_by`. |
| `description` | `string(255)` | nullable | |
| `meta` | `json` | nullable | |
| `idempotency_key` | `string(128)` | nullable, exact-match collation on MySQL | See [[Idempotency]]. |
| `idempotency_hash` | `char(64)` | nullable | The SHA-256 fingerprint stored alongside the key — not itself exposed as public API; read via `getRawOriginal('idempotency_hash')` only by the package's own conflict detection. |
| `group_uuid` | `uuid` | nullable | Shared by both legs of a transfer, or both legs of a transfer's reversal. UUIDv7 (time-ordered). |
| `reverses_id` | `unsignedBigInteger` | nullable, FK → `wallet_transactions.id`, `RESTRICT` on delete | The entry this one undoes, if it's a reversal. |
| `created_at` | `timestamp`, `useCurrent()` | not null | **No `updated_at`** — the ledger is append-only; see [[Database Schema]]'s immutability note below and [[How It Works]]. |

**Indexes:**

| Index | Columns | Purpose |
|---|---|---|
| `{table}_wallet_id_id_index` | `(wallet_id, id)` | Every per-wallet query (`transactions()`, keyset pagination) and `WalletAuditor`'s chunking. |
| `{table}_reference_index` | `(reference_type, reference_id)` | `whereReference()`. |
| `{table}_performed_by_index` | `(performed_by_type, performed_by_id)` | `wherePerformedBy()`. |
| `{table}_idempotency_unique` **(unique)** | `(wallet_id, idempotency_key)` | The idempotency guarantee itself — see [[Idempotency]]. |
| `{table}_group_uuid_index` | `(group_uuid)` | Finding a transfer's/reversal's counterpart leg. |
| `{table}_reverses_id_unique` **(unique)** | `(reverses_id)` | "An entry can be reversed at most once" — enforced here, not merely in application code. |

Index names are built from the *configured* table name, so a renamed table (see [[Configuration]]) never collides with another renamed instance of these tables elsewhere in the same schema.

## The invariants `wallet:check` proves

Every issue code in [[Auditing]] corresponds to one of these facts, which only hold because of how the package itself writes — and which can therefore only be *false* if something wrote outside it:

- `wallets.balance` equals the sum of that wallet's `wallet_transactions.amount` (`balance_mismatch`).
- `wallets.balance` equals the `balance_after` of that wallet's highest-`id` row (`last_balance_after_mismatch`).
- Each row's `balance_after` equals the running sum of `amount` up to and including it, in `id` order (`broken_chain`).
- `wallets.scale` is `2` or `3` (`invalid_scale`); `wallets.status` is a valid status (`invalid_status`).
- A `closed` wallet's balance is `0` (`closed_with_balance`).
- Every group sharing a `group_uuid` sums to zero (`unbalanced_group`), and a *transfer* group has exactly one `transfer_out` and one `transfer_in` row (`malformed_transfer`); no `transfer_out`/`transfer_in` row exists without a `group_uuid` (`transfer_without_group`).
- Every row with a `reverses_id` genuinely negates the entry it points at — same wallet, exactly the opposite amount, type `reversal` (`invalid_reversal`); no `reversal`-type row exists without a `reverses_id` (`reversal_without_link`).

## The MySQL binary-collation note

MySQL's (and MariaDB's) default collations compare strings **case-insensitively and padding-insensitively** — `'ABC'`, `'abc'` and `'abc '` would all equal each other in a `WHERE` clause or a unique index. That's wrong for two columns here: a wallet `name` and an `idempotency_key` are both meant to be compared **exactly**, byte for byte — `'Evt_123'` and `'evt_123'` must be treated as two different idempotency keys, not a collision.

`Anabil\Wallet\Support\ExactMatch::apply()` sets these two columns' collation to `{charset}_bin` (e.g. `utf8mb4_bin`) **only when the connection's driver is `mysql` or `mariadb`** — PostgreSQL and SQLite already compare strings exactly by default, so nothing needs to change there. If you're on MySQL/MariaDB and ever inspect these columns directly (outside the package), remember their collation deliberately differs from the rest of your schema's default.

## Next

[[How It Works]] shows the exact guarded `UPDATE` statements these columns are built to support. [[Auditing]] is the operational half of this page.
