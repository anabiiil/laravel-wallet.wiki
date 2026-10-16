# Wallet Status

A wallet is born `active`. `freeze()`, `unfreeze()` and `close()` change it — enforced by the **same guarded `UPDATE`** that moves money, never by a possibly-stale instance's idea of the current status. See [[How It Works]] for the SQL.

## The rules

| Status | Credits in | Debits out |
|---|---|---|
| `active` | allowed | allowed (subject to the minimum balance) |
| `frozen` | allowed | refused (`WalletFrozen`) — except a forced reversal (chargeback) |
| `closed` | refused (`WalletClosed`) | refused (`WalletClosed`), even a forced reversal |

```php
$wallet->freeze('Suspicious activity', performedBy: $admin);
$wallet->unfreeze('Cleared', performedBy: $admin);
$wallet->close('Account closed'); // only an empty wallet (balance exactly 0) can close

$wallet->isActive();
$wallet->isFrozen();
$wallet->isClosed();
```

`isActive()`/`isFrozen()`/`isClosed()` read the **instance's** attributes — like `spendable()`/`canWithdraw()` (see [[Wallets]]), they're advisory: the actual status may have changed in the database since this instance was loaded. Every write path (`deposit()`, `withdraw()`, `transferTo()`, `reverse()`) checks the database row itself, never these methods.

## Transitions

```
active  --freeze()-->   frozen
frozen  --unfreeze()--> active
active  --close()-->    closed   (only if balance == 0)
frozen  --close()-->    closed   (only if balance == 0)
closed  -- nothing -->  (terminal)
```

- **Freezing** stops money from *leaving* — withdrawals, outgoing transfers, and a non-forced reversal's debit side. Credits still land normally (see the FAQ's "why would a frozen wallet receive money" for the reasoning).
- **Closing** requires the wallet's balance to be **exactly zero**, checked against the database row by the same `UPDATE` (`WHERE ... AND balance = 0`), not against the instance — move the money out (or settle a debt down to zero) first. Attempting to close a non-empty wallet throws `InvalidStatusTransition`, carrying the wallet and the attempted target status.
- **Closing is terminal.** A closed wallet can never be reopened, and `freeze()`/`unfreeze()`/`close()` on an already-closed wallet all throw `InvalidStatusTransition` — closing isn't just "another status", it's the end of the wallet's ability to move money at all.
- `freeze()`, `unfreeze()` and `close()` are **no-ops** (no write, no event) when the wallet already has the requested status — calling `freeze()` on an already-frozen wallet does nothing, successfully.

## `WalletStatusChanged`

Every *real* status change (not a no-op) dispatches `WalletStatusChanged` after the outermost transaction commits:

```php
final class WalletStatusChanged implements ShouldDispatchAfterCommit
{
    public function __construct(
        public readonly Wallet $wallet,
        public readonly WalletStatus $from,
        public readonly WalletStatus $to,
        public readonly ?string $reason = null,
        public readonly ?Model $performedBy = null,
    ) {}
}
```

A forced reversal debiting a frozen wallet does **not** itself change the wallet's status — it's money moving on a frozen wallet via the forced-debit exception path (see [[Reversals]]), not a freeze/unfreeze/close call, so no `WalletStatusChanged` fires for it.

### Example: recording a status history table in your app

The package itself keeps no history of *why* a wallet changed status beyond what you pass to the event — if your application wants an audit trail of every freeze/unfreeze/close with its reason, build it as a listener writing to your own table:

```php
// database/migrations/..._create_wallet_status_history_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('wallet_status_history', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('wallet_id')->constrained()->cascadeOnDelete();
            $table->string('from_status', 16);
            $table->string('to_status', 16);
            $table->string('reason', 255)->nullable();
            $table->nullableMorphs('performed_by');
            $table->timestamp('created_at')->useCurrent();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('wallet_status_history');
    }
};
```

```php
// app/Listeners/RecordWalletStatusChange.php
namespace App\Listeners;

use Anabil\Wallet\Events\WalletStatusChanged;
use Illuminate\Support\Facades\DB;

final class RecordWalletStatusChange
{
    public function handle(WalletStatusChanged $event): void
    {
        DB::table('wallet_status_history')->insert([
            'wallet_id' => $event->wallet->id,
            'from_status' => $event->from->value,
            'to_status' => $event->to->value,
            'reason' => $event->reason,
            'performed_by_type' => $event->performedBy?->getMorphClass(),
            'performed_by_id' => $event->performedBy?->getKey(),
            'created_at' => now(),
        ]);
    }
}
```

```php
// app/Providers/AppServiceProvider.php
use Anabil\Wallet\Events\WalletStatusChanged;
use App\Listeners\RecordWalletStatusChange;
use Illuminate\Support\Facades\Event;

public function boot(): void
{
    Event::listen(WalletStatusChanged::class, RecordWalletStatusChange::class);
}
```

Because `WalletStatusChanged` implements `ShouldDispatchAfterCommit`, this listener only ever runs for a status change that's genuinely durable — never for one that was part of a transaction that later rolled back.

## Query scopes

```php
Wallet::query()->active()->get();
Wallet::query()->frozen()->get();
$user->wallets()->closed()->get();
```

## Next

[[Reversals]]' force flag is the one place status rules bend. [[Events]] has the complete event table. [[Exceptions]] covers `InvalidStatusTransition`, `WalletFrozen` and `WalletClosed` in full.
