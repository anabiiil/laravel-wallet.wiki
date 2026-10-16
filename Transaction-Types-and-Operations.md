# Transaction Types and Operations

## `CoreType` and the reserved types

`Anabil\Wallet\Enums\CoreType` is the package's own string-backed enum, implementing `TransactionType`:

```php
enum CoreType: string implements TransactionType
{
    case Deposit = 'deposit';
    case Withdraw = 'withdraw';
    case TransferIn = 'transfer_in';
    case TransferOut = 'transfer_out';
    case Reversal = 'reversal';
}
```

`TransferIn`, `TransferOut` and `Reversal` are **reserved**: `deposit()`/`withdraw()` refuse them outright.

```php
$wallet->deposit(10, CoreType::TransferIn); // throws InvalidTransaction — reserved type
```

Only the package's own internals write these three, for `transferTo()` and `reverse()` respectively (see [[Transfers]] and [[Reversals]]) — this is what stops application code from, say, writing a fake `transfer_in` entry that the ledger would then treat as half of a transfer with no matching counterpart.

`$each->label()` gives a human string (`'Deposit'`, `'Withdrawal'`, `'Incoming transfer'`, `'Outgoing transfer'`, `'Reversal'`) — handy for a generic "render any entry" view that doesn't know in advance whether it's showing a `CoreType` or your own app enum.

## Free-form strings (the default)

With `wallet.types` left at `null`, `deposit()`/`withdraw()` accept any lowercase string matching `/^[a-z][a-z0-9_.:-]{0,31}$/` — at most 32 characters, starting with a lowercase letter:

```php
$wallet->deposit(10, 'cashback');
$wallet->deposit(10, 'fee.card');
$wallet->withdraw(10, 'bonus-2024');
```

This is enough for a lot of applications and needs no configuration — just pick consistent strings.

## Your own typed enum

Implement `TransactionType` on a string-backed enum and point `wallet.types` at it to get a closed, typed set instead:

```php
use Anabil\Wallet\Contracts\TransactionType;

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
// config/wallet.php
'types' => App\Enums\AppType::class,
```

Once configured, only `CoreType`'s cases and your enum's cases are accepted — a plain string that isn't one of either throws `InvalidTransaction`. Reading an entry's `type` back gives you a typed case, not a string:

```php
$tx = $wallet->deposit(10, AppType::Cashback);

$tx->type;          // AppType::Cashback
$tx->type->label();  // "Cashback"
```

If the stored value matches neither `CoreType` nor the (currently) configured enum — most likely because you retired a case after writing entries with it — `type` falls back to the raw string rather than throwing, so old data stays readable. `getRawOriginal('type')` always gives you the stored string regardless.

The configured enum is validated whenever it's read: it must be string-backed, implement `TransactionType`, and none of its values may collide with a `CoreType` value or fail the format check above — a misconfiguration throws `InvalidConfiguration` immediately rather than failing mysteriously on the first write.

## `WalletOperation`: bundling a recurring operation

Repeating the same type, reference, description and meta at every call site invites drift. Implement `WalletOperation` once and pass an instance as `$type` instead:

```php
use Anabil\Wallet\Contracts\WalletOperation;
use BackedEnum;

final class OrderPayment implements WalletOperation
{
    public function __construct(private readonly Order $order) {}

    public function type(): string|BackedEnum
    {
        return AppType::Purchase;
    }

    public function reference(): Order
    {
        return $this->order;
    }

    public function description(): string
    {
        return 'Payment for order #'.$this->order->id;
    }

    public function meta(): array
    {
        return ['order_id' => $this->order->id];
    }
}
```

```php
$tx = $wallet->withdraw(99.99, new OrderPayment($order));

$tx->type;             // AppType::Purchase
$tx->reference->is($order); // true
$tx->description;      // "Payment for order #42"
$tx->meta;              // ["order_id" => 42]
```

### The one rule: don't pass what the operation already supplies

When `$type` is a `WalletOperation`, its `reference()`, `description()` and `meta()` already determine the entry — passing `reference:`, `description:` or `meta:` *as well* throws `InvalidTransaction`:

```php
$wallet->withdraw(99.99, new OrderPayment($order), reference: $order); // throws InvalidTransaction
```

`performedBy` is call-site context (who triggered *this* call, not an intrinsic property of "paying for order 42"), so it may still be passed alongside an operation:

```php
$wallet->withdraw(99.99, new OrderPayment($order), performedBy: $admin); // fine
```

A `WalletOperation`'s `reserved`-ness is checked the same way a raw type would be — an operation whose `type()` returns a reserved `CoreType` case is refused for the same reason a literal `CoreType::TransferIn` is.

## Next

[[Querying the Ledger]] shows `ofType()` and the other builder helpers for filtering by type. [[Recipes]] has several complete `WalletOperation` and plain-type examples end to end.
