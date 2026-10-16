# Configuration

Everything lives in `config/wallet.php`. Publish it with `php artisan vendor:publish --tag=wallet-config` to edit it (see [[Installation]]); until you do, the package's own defaults apply via `mergeConfigFrom()`.

## `default_currency`

```php
'default_currency' => env('WALLET_DEFAULT_CURRENCY', 'EGP'),
```

The ISO 4217 code used when a wallet is created without an explicit currency — i.e. every call to `$holder->wallet()` (no currency parameter exists there) and `$holder->createWallet($name)` without a `currency` argument. Must be a 3-letter uppercase code (`WalletAttributes::assertCurrency()` rejects anything else, lowercase included — it is never case-folded for you).

## `default_wallet`

```php
'default_wallet' => 'default',
```

The wallet name `$holder->wallet()` resolves to when you don't pass one. Changing it does **not** rename any wallet already created under the old name — it only changes which name a future, name-less `wallet()` call looks up/creates.

## `scale`

```php
'scale' => 2,
```

Decimal places (`2` or `3`) for any currency not listed in `currency_scales`. This — and `currency_scales` below — is **only read once, at wallet creation**: the chosen value is copied onto the wallet's own `scale` column and the wallet reads that column forever after. See [[Amounts and Currencies]] for why this matters and [[Wallets]] for the "fixed at creation" rule in general.

```php
// Today:
'scale' => 2, // a wallet created now gets scale 2

// Tomorrow, after changing this to 3 and deploying:
// - the wallet created yesterday still has scale 2 (its own column says so)
// - a wallet created from now on gets scale 3
```

## `currency_scales`

```php
'currency_scales' => [
    'KWD' => 3,
    'BHD' => 3,
    'OMR' => 3,
    'JOD' => 3,
    'TND' => 3,
    'LYD' => 3,
    'IQD' => 3,
],
```

Per-currency overrides of `scale`, for the handful of real-world currencies with 3 decimal places. Add your own:

```php
'currency_scales' => [
    'KWD' => 3,
    // ...
    'XYZ' => 3, // your own 3-decimal currency code
],
```

Every entry is validated (must be `2` or `3`) whenever *any* wallet is created, not only when the currency being used is looked up — a typo anywhere in the map throws `InvalidConfiguration` immediately rather than silently misconfiguring a currency nobody's tested yet.

## `models`

```php
'models' => [
    'wallet' => Wallet::class,
    'transaction' => WalletTransaction::class,
],
```

Point these at your own subclasses to add relations, scopes, or casts:

```php
// App\Models\Wallet.php
use Anabil\Wallet\Models\Wallet as BaseWallet;

class Wallet extends BaseWallet
{
    public function owner(): BelongsTo
    {
        return $this->holder(); // an app-friendly alias, say
    }
}
```

```php
'models' => [
    'wallet' => App\Models\Wallet::class,
    'transaction' => Anabil\Wallet\Models\WalletTransaction::class,
],
```

Your subclass **must extend** the package's model (`Support\Models::resolve()` checks this with `is_a($class, $base, true)` and throws `WalletException` otherwise) — that's what guarantees every protection (immutability, guarded writes, the query builder swap) is inherited automatically, with nothing left for you to reimplement.

## `types`

```php
'types' => null,
```

`null` (the default) accepts any lowercase string type matching `/^[a-z][a-z0-9_.:-]{0,31}$/` (at most 32 characters) — `'cashback'`, `'fee.card'`, `'bonus-2024'`. Point it at your own string-backed enum implementing `Anabil\Wallet\Contracts\TransactionType` to restrict `deposit()`/`withdraw()` to a closed set and get typed reads back:

```php
enum AppType: string implements TransactionType
{
    case Purchase = 'purchase';
    case Cashback = 'cashback';

    public function label(): string
    {
        return match ($this) {
            self::Purchase => 'Purchase',
            self::Cashback => 'Cashback',
        };
    }
}
```

```php
'types' => App\Enums\AppType::class,
```

Validated on every read (`Types::configuredEnum()`): it must be a *string-backed* enum, it must implement `TransactionType`, and none of its values may collide with a core type (`deposit`, `withdraw`, `transfer_in`, `transfer_out`, `reversal`) or fail the same pattern as the unconfigured case. See [[Transaction Types and Operations]] for the full picture, including `CoreType` and `WalletOperation`.

## `holders`

```php
'holders' => [
    // 'user' => App\Models\User::class,
    // 'admin' => App\Models\Admin::class,
    // 'merchant' => App\Models\Merchant::class,
],
```

Short, stable aliases for your holder models, merged into Laravel's morph map at boot (`WalletServiceProvider::registerHolderMorphMap()`) so `holder_type` stores `'user'` instead of `App\Models\User` — letting you rename or move the class later without rewriting rows. The merge is one-directional and non-destructive: `array_diff_key($holders, Relation::morphMap())` means an alias your application already registered (through its own `Relation::morphMap()` or `enforceMorphMap()` call) wins over this config, not the other way round. See [[Holders and Guards]].

## `guards`

```php
'guards' => ['web'],
```

The guards `Wallets::holder()` (the `WalletManager` facade) checks, in order, to find "whoever is logged in" — see [[Holders and Guards]]. List every guard whose users hold wallets, e.g. `['web', 'merchant', 'admin']`. A guard listed here that isn't defined in `config('auth.guards')` is **skipped silently** — this list may safely mention a guard your application hasn't wired up yet (useful if you ship this config before the corresponding auth guard).

Validated as a list of non-empty strings on every call (`WalletManager::configuredGuards()`); a plain string, an empty string in the list, or a non-string entry throws `InvalidConfiguration`.

## `tables`

```php
'tables' => [
    'wallets' => 'wallets',
    'transactions' => 'wallet_transactions',
],
```

Rename either table. Change this **before** running the migrations for the first time — the published migration files read `config('wallet.tables.wallets', 'wallets')` / `config('wallet.tables.transactions', 'wallet_transactions')` at migration time, including for the indexes and foreign keys they create (which are named from the configured table name, so two renamed instances of this package's tables in the same schema — unlikely, but possible with a package that's installed twice under different connections — never collide on index names).

## `morph_keys`

```php
'morph_keys' => [
    'holder' => 'int',        // int | uuid | ulid
    'reference' => 'int',
    'performed_by' => 'int',
],
```

The key type of the model on the other side of each polymorphic relation:

| Key | Relation | Use `uuid`/`ulid` when... |
|---|---|---|
| `holder` | who owns a wallet (`wallets.holder_id`) | your holder models use `HasUuids`/`HasUlids` |
| `reference` | what a ledger entry is about (`wallet_transactions.reference_id`) | the models you pass as `reference:` do |
| `performed_by` | who/what triggered a ledger entry (`wallet_transactions.performed_by_id`) | the actor models you pass as `performedBy:` do |

**Read only at migration time** — it decides whether `*_id` is `unsignedBigInteger`, `uuid`, or `ulid` when the column is created. See [[Installation]]'s "before migrating" warning: get this right up front, because changing it afterwards needs a migration of your own to alter the column type, which this package does not provide for you.

The three are independent — UUID holders with auto-increment references is a completely normal combination.

## Next

[[Holders and Guards]] puts `holders` and `guards` into practice. [[Wallets]] covers what `scale`/`currency_scales` mean for a wallet day to day. [[Transaction Types and Operations]] covers `types` in depth.
