# Installation

## Requirements

- PHP ^8.2
- Laravel (`illuminate/*`) ^12.0
- MySQL, PostgreSQL, or SQLite

## Install the package

```bash
composer require anabil/laravel-wallet
```

The service provider (`Anabil\Wallet\WalletServiceProvider`) is auto-discovered — nothing to register by hand.

## Publish and run the migrations

```bash
php artisan vendor:publish --tag=wallet-migrations
php artisan migrate
```

This creates two tables: `wallets` and `wallet_transactions` (see [[Database Schema]] for every column). You can rename either table before migrating — see [[Configuration]]'s `tables` key.

## Publish the config file (optional)

```bash
php artisan vendor:publish --tag=wallet-config
```

This copies `config/wallet.php` into your application so you can edit every key described in [[Configuration]]. If you skip this step the package's own defaults apply.

## If your holders use UUIDs or ULIDs: set `morph_keys` *before* migrating

The `wallets` table's `holder_id` column (and the `wallet_transactions` table's `reference_id` / `performed_by_id` columns) are created with the column type that `wallet.morph_keys` says at the moment the migration runs — `unsignedBigInteger` for `int`, `uuid` for `uuid`, `ulid` for `ulid`:

```php
// config/wallet.php
'morph_keys' => [
    'holder' => 'uuid',       // your User model uses HasUuids
    'reference' => 'int',    // Order, Invoice... use normal auto-increment ids
    'performed_by' => 'int',
],
```

This is **the one setting you cannot change your mind about later** without writing your own migration: if your holder model uses `HasUuids` or `HasUlids`, publish the config and set `morph_keys.holder` accordingly *before* running `php artisan migrate` for the first time. Changing it afterwards means the `holder_id` column already has the wrong type — you'd need a follow-up migration to alter it, which is outside the scope of what this package manages for you.

The three keys are independent: it's entirely normal to have UUID users (`holder` → `uuid`) referencing auto-increment orders (`reference` → `int`).

See [[Holders and Guards]] for `HasWallet` itself and [[Configuration]] for every other key.

## Upgrading (pre-1.0)

This package is **pre-1.0**: minor version bumps (`0.x` → `0.y`) may contain breaking changes to the public API, not only patch releases. Until a `1.0` release:

- Pin a specific minor version in `composer.json` (e.g. `"anabil/laravel-wallet": "0.3.*"`) rather than a broad `^0.1` range, and read the changelog before bumping.
- Watch for migration changes specifically: a new column or index ships as an *additional* migration file, never an edit to one you've already run, so `php artisan migrate` after an upgrade is always safe to run — but always diff the package's `database/migrations` directory against what you've already published if you had customized the published copies.
- The idempotency fingerprint (used to detect "same key, different operation" — see [[Idempotency]]) is versioned internally. If a release notes a fingerprint version bump, a retry of a request made before the upgrade, using a key first written before it, will be reported as `IdempotencyConflict` rather than replayed — this is intentional (the alternative is risking a false replay) but worth knowing about if you deploy mid-retry-window for a long-lived idempotency key.

Once `1.0` ships, this section will be replaced with normal semver guidance.

## Next

[[Configuration]] walks through every config key. [[Holders and Guards]] shows `HasWallet` in practice.
