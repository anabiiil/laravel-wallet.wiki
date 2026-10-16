# Exceptions

Every exception extends `Anabil\Wallet\Exceptions\WalletException` (itself a `RuntimeException`), so you can catch everything the package throws with one type when you just need to know "something went wrong" without caring exactly what.

| Exception | Thrown when |
|---|---|
| `InvalidAmount` | An amount is zero, negative where positive is required, malformed, not finite, too precise for the wallet's scale, or too large to store exactly. |
| `InsufficientFunds` | A debit would take the balance below the minimum balance. |
| `BalanceOverflow` | A credit would overflow a 64-bit integer, or a forced debit would go below the smallest storable value. |
| `WalletFrozen` | A debit (withdrawal, outgoing transfer, or non-forced reversal) hits a frozen wallet. |
| `WalletClosed` | Any movement, in either direction, hits a closed wallet. |
| `InvalidTransaction` | The type, description, meta, idempotency key, or an unsaved reference/actor model are invalid; or a reserved type was used directly; or a `WalletOperation` was combined with an explicit `reference`/`description`/`meta`. |
| `InvalidTransfer` | The sender and recipient are the same wallet, or differ in currency, scale, or database connection; or the recipient model doesn't use `HasWallet`. |
| `InvalidReversal` | The entry is unsaved, is itself a reversal, is already reversed, or is a transfer leg whose counterpart is missing. |
| `IdempotencyConflict` | A key was reused on the same wallet for a different operation. |
| `ImmutableWallet` | Code tried to change a protected wallet attribute, delete a wallet, or bulk-write wallets through a query. |
| `ImmutableTransaction` | Code tried to create, update, delete, or bulk-write a ledger entry through Eloquent. |
| `InvalidWalletAttribute` | A wallet's name, currency, or scale is invalid, or its `scale` column wasn't loaded when needed. |
| `InvalidStatusTransition` | A status change is invalid: the wallet is closed, a close was attempted on a non-zero balance, or the reason/actor given are invalid. |
| `WalletAlreadyExists` | `createWallet()` is called with a name the holder already has. |
| `NoAuthenticatedHolder` | `holderOrFail()` / `walletOrFail()` find no authenticated holder on any configured guard. |
| `UnknownGuard` | `forGuard()` is asked for a guard not defined in `[auth.guards]`. |
| `InvalidConfiguration` | `wallet.types`, `wallet.scale`, `wallet.currency_scales`, or `wallet.guards` are misconfigured. |

In every case above, **nothing is written** — these are all refusals before (or instead of) a database write, never a partial write you need to clean up. The one apparent exception, a transient deadlock during a transfer, is retried internally up to `LedgerWriter::TRANSFER_ATTEMPTS` (3) times before anything is reported to you at all — see [[How It Works]].

## Handling exceptions in your application

Most of the package's exceptions are things you *expect* to happen in normal operation (a customer trying to overdraw, a frozen wallet rejecting a withdrawal) and want to turn into a clean API response rather than a 500. In Laravel 12's `bootstrap/app.php`:

```php
use Anabil\Wallet\Exceptions\InsufficientFunds;
use Anabil\Wallet\Exceptions\WalletClosed;
use Anabil\Wallet\Exceptions\WalletFrozen;
use Anabil\Wallet\Exceptions\WalletException;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Http\Request;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InsufficientFunds $e, Request $request) {
        if ($request->expectsJson()) {
            return response()->json([
                'message' => 'Insufficient funds.',
                'available' => $e->available,
                'requested' => $e->requested,
            ], 422);
        }
    });

    $exceptions->render(function (WalletFrozen|WalletClosed $e, Request $request) {
        if ($request->expectsJson()) {
            return response()->json(['message' => $e->getMessage()], 422);
        }
    });

    // Anything else from the package that you haven't handled specifically:
    // still a 4xx, not a 500 -- these are domain refusals, not server bugs.
    $exceptions->render(function (WalletException $e, Request $request) {
        if ($request->expectsJson()) {
            return response()->json(['message' => $e->getMessage()], 422);
        }
    });
})
```

Register more specific handlers (`InsufficientFunds`, `WalletFrozen`) *before* the catch-all `WalletException` one — Laravel's exception renderer tries them in the order they were registered and uses the first match, so the catch-all needs to be last to avoid shadowing the specific, richer responses above it.

A handful of exceptions are closer to **programmer errors** than user-facing conditions — `InvalidConfiguration`, `InvalidWalletAttribute`, `UnknownGuard` — these generally indicate something wrong in your own config or code (a typo in `wallet.types`, calling `forGuard()` with a guard name you misspelled) and are reasonable to let surface as a 500 in development rather than catching defensively.

## Next

[[Deposits and Withdrawals]], [[Transfers]], [[Reversals]] and [[Wallet Status]] each cover the specific exceptions relevant to that operation, with the data each one carries.
