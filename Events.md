# Events

Every event implements `Illuminate\Contracts\Events\ShouldDispatchAfterCommit`: a listener only runs once the **outermost** database transaction commits, and never if it rolls back — including never on a write that turned out to be a replayed idempotency key (see [[Idempotency]]), since a replay changes nothing to commit.

| Event | Fired | Properties |
|---|---|---|
| `TransactionRecorded` | Once per ledger entry written (a deposit/withdrawal is one event, a transfer two — sender leg then recipient leg). Never on replay. | `$transaction` |
| `TransactionReversed` | Once per entry reversed (twice for a transfer: once per leg). Never on replay. | `$original`, `$reversal` |
| `TransferCompleted` | Once per transfer, after both legs' `TransactionRecorded`. Never on replay. | `$transfer` (a `TransferResult`) |
| `WalletStatusChanged` | Once per status change that actually happened. Never for a no-op call (e.g. `freeze()` on an already-frozen wallet). | `$wallet`, `$from`, `$to`, `$reason`, `$performedBy` |

## Ordering within one call

For a transfer: `TransactionRecorded` (sender's `transfer_out`) → `TransactionRecorded` (recipient's `transfer_in`) → `TransferCompleted`.

For a reversal of a transfer: `TransactionReversed` (sender leg) → `TransactionReversed` (recipient leg) — **no separate `TransferCompleted`** fires for a transfer's reversal; the two `TransactionReversed` events are the whole picture.

## Example listeners

### Logging every movement

```php
// app/Listeners/LogWalletMovement.php
namespace App\Listeners;

use Anabil\Wallet\Events\TransactionRecorded;
use Illuminate\Support\Facades\Log;

final class LogWalletMovement
{
    public function handle(TransactionRecorded $event): void
    {
        $tx = $event->transaction;

        Log::info('wallet.transaction.recorded', [
            'id' => $tx->id,
            'wallet_id' => $tx->wallet_id,
            'type' => is_string($tx->type) ? $tx->type : $tx->type->value,
            'amount' => $tx->amount,
        ]);
    }
}
```

### Notifying on a completed transfer

```php
// app/Listeners/NotifyRecipientOfTransfer.php
namespace App\Listeners;

use Anabil\Wallet\Events\TransferCompleted;
use App\Notifications\MoneyReceived;

final class NotifyRecipientOfTransfer
{
    public function handle(TransferCompleted $event): void
    {
        $recipient = $event->transfer->in->wallet->holder;

        $recipient->notify(new MoneyReceived($event->transfer->amount()));
    }
}
```

### Alerting on a freeze

```php
// app/Listeners/AlertOnWalletFreeze.php
namespace App\Listeners;

use Anabil\Wallet\Enums\WalletStatus;
use Anabil\Wallet\Events\WalletStatusChanged;
use App\Notifications\WalletFrozenAlert;

final class AlertOnWalletFreeze
{
    public function handle(WalletStatusChanged $event): void
    {
        if ($event->to !== WalletStatus::Frozen) {
            return;
        }

        $event->wallet->holder?->notify(new WalletFrozenAlert($event->reason));
    }
}
```

Register listeners the usual Laravel way (`Event::listen()` in a service provider's `boot()`, or auto-discovery if you use it). See [[Wallet Status]] for a fuller status-history example.

## Next

[[Exceptions]] covers what to catch when something refuses instead of succeeding. [[Idempotency]] explains exactly which calls skip events entirely (replays).
