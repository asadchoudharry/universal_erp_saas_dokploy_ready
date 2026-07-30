# Business Workflows

## Purchase to stock

```text
Purchase Order Draft -> Approval -> Partial/Full GRN -> Stock Ledger In -> PO Partial/Received
```

## Order to cash

```text
Sales Order Draft -> Credit Validation -> Approval -> Invoice -> Stock Ledger Out
-> Accounts Receivable Voucher -> Collection Allocation -> Receipt Voucher
```

## Sales return

```text
Return Request -> Return Posting -> Stock Ledger In -> Credit/reversal extension point
```

## Distribution

```text
Route/PJP -> Secondary Order -> Approved Orders -> Van Load (next extension)
-> Delivery -> Invoice -> Collection -> Route Closing
```

## Claims

```text
Claim Draft -> Documents -> Approval -> Principal Submission -> Settlement -> Ledger Adjustment
```
