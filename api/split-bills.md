# Split Bills API

Manage shared expenses and group payments.

## Create Split Bill

Create a new split bill with participants.

{% hint style="info" %}
**Authentication Required:** This endpoint requires a valid JWT token in the Authorization header.
{% endhint %}

```http
POST /api/split-bills
```

### Request Body

```json
{
  "title": "Electricity Bill",
  "description": "Monthly electricity for apartment",
  "total_amount": 100.50,
  "asset_type": "ALGO",
  "participants": [
    { "username": "alice" },
    { "username": "bob" }
  ]
}
```

### Response

```json
{
  "message": "Split bill created",
  "bill": {
    "id": 1,
    "creator_id": 1,
    "title": "Electricity Bill",
    "description": "Monthly electricity for apartment",
    "total_amount": "100.500000",
    "asset_type": "ALGO",
    "status": "active",
    "created_at": "2026-03-08T10:00:00.000Z",
    "creator": {
      "id": 1,
      "username": "john",
      "display_name": "John Doe"
    },
    "participants": [
      {
        "id": 1,
        "user_id": 1,
        "is_admin": true,
        "share_amount": "0.000000",
        "paid_amount": "0.000000",
        "status": "pending"
      }
    ]
  }
}
```

## List Split Bills

Get all split bills for the authenticated user.

```http
GET /api/split-bills
```

### Response

```json
{
  "bills": [
    {
      "id": 1,
      "title": "Electricity Bill",
      "total_amount": "100.500000",
      "status": "active",
      "creator": {
        "username": "john"
      },
      "participants": [...]
    }
  ]
}
```

## Get Split Bill Details

Get detailed information about a specific split bill.

```http
GET /api/split-bills/:id
```

### Response

```json
{
  "bill": {
    "id": 1,
    "title": "Electricity Bill",
    "total_amount": "100.500000",
    "status": "active",
    "creator": {...},
    "participants": [...],
    "expenses": [
      {
        "id": 1,
        "description": "Monthly electricity",
        "amount": "100.500000",
        "paid_by_user_id": 1,
        "split_among": [1, 2, 3],
        "created_at": "2026-03-08T10:00:00.000Z"
      }
    ]
  }
}
```

## Add Members

Add new members to an existing split bill.

```http
POST /api/split-bills/:id/members
```

### Request Body

```json
{
  "members": [
    { "username": "charlie", "is_admin": false },
    { "username": "david", "is_admin": false }
  ]
}
```

### Response

```json
{
  "message": "Added 2 members",
  "added": ["charlie", "david"],
  "bill": {...}
}
```

## Add Expense

Record a new expense for the split bill.

```http
POST /api/split-bills/:id/expenses
```

### Request Body

```json
{
  "description": "Grocery shopping",
  "amount": 50.25,
  "paid_by_user_id": 1,
  "split_among": [1, 2, 3]
}
```

**Note:** If `paid_by_user_id` is omitted, defaults to current user. If `split_among` is omitted, splits among all participants.

### Response

```json
{
  "message": "Expense recorded",
  "expense": {
    "id": 2,
    "split_bill_id": 1,
    "description": "Grocery shopping",
    "amount": "50.250000",
    "paid_by_user_id": 1,
    "split_among": [1, 2, 3]
  },
  "bill": {...}
}
```

## Get Balances

Calculate who owes whom with optimized settlement paths.

```http
GET /api/split-bills/:id/balances
```

### Response

```json
{
  "balances": [
    {
      "user_id": 1,
      "username": "john",
      "net_balance": 50.25,
      "share_amount": 50.25,
      "paid_amount": 100.50
    },
    {
      "user_id": 2,
      "username": "alice",
      "net_balance": -25.125,
      "share_amount": 50.25,
      "paid_amount": 25.125
    }
  ],
  "settlements": [
    {
      "from_user_id": 2,
      "from_username": "alice",
      "to_user_id": 1,
      "to_username": "john",
      "amount": 25.125
    }
  ]
}
```

{% hint style="success" %}
**Balance Interpretation:**
* `net_balance > 0`: Others owe this user
* `net_balance < 0`: This user owes others
* `net_balance = 0`: All settled
{% endhint %}

## Settle Payment

Record a settlement payment for the split bill.

```http
POST /api/split-bills/:id/settle
```

### Request Body

```json
{
  "txn_id": "ALGORAND_TXN_ID",
  "to_user_id": 1,
  "amount": 25.125
}
```

### Response

```json
{
  "message": "Settlement recorded",
  "settled_amount": 25.125,
  "bill_status": "active",
  "bill": {...}
}
```

**Note:** When all debts are settled, `bill_status` automatically changes to "settled".

## Error Responses

{% tabs %}
{% tab title="400 Bad Request" %}
```json
{
  "error": "title is required"
}
```
{% endtab %}

{% tab title="403 Forbidden" %}
```json
{
  "error": "Only admins can add members"
}
```
{% endtab %}

{% tab title="404 Not Found" %}
```json
{
  "error": "Split bill not found"
}
```
{% endtab %}
{% endtabs %}

## Business Logic

### Share Calculation

Shares are recalculated after each expense:

```javascript
sharePerPerson = expenseAmount / numberOfParticipants
```

### Debt Optimization

The system uses a greedy algorithm to minimize transactions:

```mermaid
flowchart TD
    A[Calculate net balances] --> B[Separate debtors & creditors]
    B --> C{Any debts remaining?}
    C -->|Yes| D[Match largest debtor with largest creditor]
    D --> E[Create settlement transaction]
    E --> C
    C -->|No| F[Optimization complete]
    
    style A fill:#e3f2fd
    style D fill:#fff3e0
    style F fill:#c8e6c9
```

### Settlement Status

Participant status updates automatically:
* `pending`: No payment made
* `partial`: Some payment made
* `paid`: Full share paid

## Next Steps

* [Transactions API](transactions.md)
* [Wallet API](wallet.md)
* [Split Bills Guide](../guides/split-bills.md)
