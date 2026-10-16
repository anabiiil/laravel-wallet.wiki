# Recipes

End-to-end examples, each one a complete, working pattern rather than an isolated method call. Every snippet below runs against this package's own test fixtures as part of writing this wiki.

## Payment gateway top-up webhook (idempotent)

Webhooks get redelivered — by design, from the gateway's point of view, since it can't know whether your last response actually landed. Key the deposit on the gateway's own event id so a redelivery is a no-op rather than a double credit:

```php
// app/Http/Controllers/StripeWebhookController.php
use Anabil\Wallet\Models\WalletTransaction;

public function handleChargeSucceeded(Request $request): Response
{
    $event = $request->toArray(); // already verified by your webhook signature middleware
    $user = User::findOrFail($event['data']['object']['metadata']['user_id']);
    $amountMajor = $event['data']['object']['amount'] / 100; // gateway sends cents; convert once, here

    $tx = $user->wallet()->deposit(
        $amountMajor,
        'topup',
        description: 'Top-up via card',
        idempotencyKey: 'stripe_'.$event['id'],
    );

    return response()->noContent();
}
```

```php
// First delivery:
$tx = $user->wallet()->deposit('49.99', 'topup', idempotencyKey: 'stripe_evt_A1');
$tx->wasRecentlyCreated; // true

// Gateway redelivers the same event (network hiccup on your end):
$retry = $user->wallet()->deposit('49.99', 'topup', idempotencyKey: 'stripe_evt_A1');
$retry->wasRecentlyCreated; // false -- same row, balance only moved once
```

See [[Idempotency]] for exactly what counts as "the same operation" for replay purposes.

## Checkout: paying a merchant for an order

```php
$result = $user->wallet()->transferTo(
    $merchant->wallet(),
    amount: $order->total, // e.g. "149.99"
    reference: $order,
    description: 'Paid for order #'.$order->id,
    recipientDescription: 'Payment for order #'.$order->id,
    idempotencyKey: 'order_'.$order->id.'_pay',
);

$order->update(['status' => 'paid']);
```

Keying the transfer on the order's own id (rather than, say, a request id) means a user double-clicking "Pay" — or your checkout job being retried after a timeout whose request actually succeeded — can never charge them twice for the same order. Keep `$result->out` (or its id) somewhere on the order: it's what you reverse if the order is later cancelled.

## Order cancellation: full refund via reversal

```php
// $paymentOut is $result->out from the checkout above, looked up again
// (e.g. by its id, stored on the order) rather than held across requests.
$paymentOut = WalletTransaction::query()->whereReference($order)->ofType(CoreType::TransferOut)->firstOrFail();

$refund = $paymentOut->reverse(
    description: 'Order #'.$order->id.' cancelled',
    idempotencyKey: 'order_'.$order->id.'_refund',
);

$order->update(['status' => 'cancelled']);
```

`reverse()` on the sender's leg reverses the **whole transfer** — the customer gets their money back and the merchant's wallet is debited in one atomic step. See [[Reversals]].

## Order cancellation: partial refund

A reversal always undoes the *entire* amount — for a partial refund, record a normal deposit instead, keyed so a retry doesn't double-refund:

```php
$partial = $user->wallet()->deposit(
    30, // less than the order's full 90.00
    'refund',
    reference: $order,
    description: 'Partial refund: shipping cost',
    idempotencyKey: 'order_'.$order->id.'_partial_refund',
);
```

See [[Reversals]]'s "refunds vs. reversals" section for why this is the right shape, not a workaround.

## Admin manual adjustment with `performedBy`

```php
$wallet = $user->wallet();

$tx = $wallet->deposit(
    25,
    'adjustment',
    description: 'Goodwill credit: late delivery',
    performedBy: $admin, // the staff member who approved it, from your own auth
    idempotencyKey: 'adj_'.(string) Str::uuid(), // a fresh key per adjustment -- this is a one-off action, not a retryable request
);
```

Querying every adjustment a given admin made later is a single, index-backed query (see [[Querying the Ledger]]):

```php
WalletTransaction::query()->wherePerformedBy($admin)->ofType('adjustment')->get();
```

## Merchant payout withdrawal

```php
$wallet = $merchant->wallet();

$payout = $wallet->withdraw(
    $amount,
    'payout',
    description: 'Payout to bank account ****1234',
    idempotencyKey: 'payout_batch_'.$batch->id.'_'.$merchant->id,
);
```

Catch `InsufficientFunds` around a payout run the same way you would any withdrawal — a merchant's balance can legitimately change between when a payout batch is assembled and when it's executed:

```php
try {
    $wallet->withdraw($amount, 'payout', idempotencyKey: $key);
} catch (InsufficientFunds $e) {
    // skip this merchant in this batch; their balance dropped since the batch was built
    Log::warning('payout skipped: insufficient funds', ['merchant_id' => $merchant->id, 'available' => $e->available]);
}
```

## Monthly statement export

```php
$start = now()->startOfMonth();
$end = now()->endOfMonth();

$statement = $wallet->transactions()
    ->whereBetween('created_at', [$start, $end])
    ->orderBy('id')
    ->get()
    ->map(fn (WalletTransaction $tx) => [
        'date' => $tx->created_at->toDateString(),
        'type' => is_string($tx->type) ? $tx->type : $tx->type->label(),
        'amount' => $tx->amount,
        'balance_after' => $tx->balance_after,
        'description' => $tx->description,
    ]);
```

For a wallet with a genuinely large history, page through with keyset pagination instead of one `get()` — see [[Querying the Ledger]]. `$wallet->transactions()` already chaperones the wallet relation, so this loop touches the database exactly once regardless of how many rows the month contains.

## Nightly audit job

```php
// routes/console.php
use Illuminate\Support\Facades\Schedule;

Schedule::command('wallet:check')->daily()->emailOutputOnFailure('ops@example.com');
```

For an alert that filters out `below_floor` (expected after a credit-line reduction, not an incident) and pages someone instead of just emailing a command's output, see [[Auditing]]'s fuller `WalletAuditor`-in-code example.

## Next

[[Idempotency]], [[Transfers]] and [[Reversals]] cover the building blocks used above in full. [[FAQ]] answers the questions that come up once you start writing recipes like these for your own app.
