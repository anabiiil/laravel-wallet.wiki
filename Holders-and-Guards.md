# Holders and Guards

## Any Eloquent model can hold a wallet

Add the `HasWallet` trait to any model — users, merchants, admins, teams, anything that should be able to own money:

```php
use Anabil\Wallet\Concerns\HasWallet;
use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    use HasWallet;
}

class Merchant extends Authenticatable
{
    use HasWallet;
}

class Admin extends Authenticatable
{
    use HasWallet;
}
```

Each gets `wallet()`, `wallets()`, `hasWallet()`, `createWallet()`, `balance()`, `deposit()`, `withdraw()` and `transferTo()` — see [[Wallets]] and [[Deposits and Withdrawals]].

## Morph aliases

Without configuration, a wallet's `holder_type` column stores the fully-qualified class name (`App\Models\User`). Alias it in `config/wallet.php`:

```php
'holders' => [
    'user' => App\Models\User::class,
    'merchant' => App\Models\Merchant::class,
    'admin' => App\Models\Admin::class,
],
```

```php
$user->wallet()->deposit(10);

DB::table('wallets')->where('holder_id', $user->id)->value('holder_type'); // "user", not "App\Models\User"
```

This is merged into Laravel's morph map when the package boots (`WalletServiceProvider::registerHolderMorphMap()`); if your application already registered an alias for the same class through its own `Relation::morphMap()` call, that one wins — the package only fills in aliases that aren't already taken.

## Per-holder defaults

Override `walletCurrency()` and/or `walletMinBalance()` on a holder model to change what `wallet()` uses the *first* time it creates that holder's default wallet (named wallets created through `createWallet()` can also take explicit `currency`/`minBalance` arguments that override these — see [[Wallets]]):

```php
class Merchant extends Authenticatable
{
    use HasWallet;

    public function walletMinBalance(): int|float|string
    {
        return -100; // a credit line of 100.00
    }
}

class Admin extends Authenticatable
{
    use HasWallet;

    public function walletCurrency(): string
    {
        return 'USD';
    }
}
```

```php
$merchant = Merchant::create(['name' => 'Shop']);
$merchant->wallet()->min_balance; // "-100.00"

$admin = Admin::create(['name' => 'Root']);
$admin->wallet()->currency; // "USD"
```

Both default to the package's own config defaults (`default_currency`, and `0` for the minimum balance) when not overridden — only the two methods above exist; there's no third hook for, say, the default wallet *name* (that's `wallet.default_wallet`, package-wide).

## Finding "whoever is logged in" across guards

An application with several kinds of holder usually has several auth guards too (a `web` guard for customers, a `merchant` guard for merchant portal logins, an `admin` guard for staff). Rather than every call site asking "which guard is this?", the `Wallets` facade (backed by `WalletManager`) checks the guards listed in `wallet.guards`, in order, and returns whichever one is actually authenticated:

```php
use Anabil\Wallet\Facades\Wallets;

Wallets::holder();        // the authenticated holder (Model&HasWallet), or null
Wallets::guard();         // which guard it came from ('web', 'merchant'...), or null
Wallets::check();         // bool
Wallets::holderOrFail();  // throws NoAuthenticatedHolder, naming every guard checked
Wallets::wallet();        // the holder's default wallet, created on first use, or null
Wallets::walletOrFail();
```

```php
// config/wallet.php: 'guards' => ['web', 'merchant', 'admin']

Auth::guard('merchant')->login($merchant);

Wallets::holder()?->is($merchant); // true
Wallets::guard();                   // "merchant"
```

A guard listed in `wallet.guards` that isn't defined in `config('auth.guards')` is skipped without error — handy if this config ships ahead of the guard being wired up. An authenticated user on a checked guard that *doesn't* use `HasWallet` is skipped too (treated the same as nobody being logged in on that guard).

### One specific guard, regardless of `wallet.guards`

```php
Wallets::forGuard('admin'); // bypasses [wallet.guards] entirely
```

Unlike `holder()`, `forGuard()` is explicit about which guard you mean, so an undefined one is treated as a caller mistake rather than silently skipped: it throws `UnknownGuard` if `'admin'` isn't in `config('auth.guards')`.

## Octane note

`WalletManager` is bound as a container **singleton** (`WalletServiceProvider::register()`), which would be a classic Octane memory-leak trap *if* it cached anything per request. It doesn't: every method re-reads `wallet.guards` from the config repository and asks the auth factory for the current user fresh, each call — nothing is memoized on the instance. The same shared instance is correct across every request Octane reuses the worker for, and a `logout()` between two calls in the same request is reflected immediately (there's no stale cached holder to invalidate).

## Next

[[Wallets]] covers named wallets and the money side in depth. [[Configuration]] has every key in full detail.
