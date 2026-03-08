# Quick Start

Get up and running with DormPay in 5 minutes.

```mermaid
graph LR
    A[Create Account] --> B[Connect Wallet]
    B --> C[Send Payment]
    C --> D[View Analytics]
    
    style A fill:#e3f2fd
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D fill:#c8e6c9
```

{% hint style="success" %}
**Prerequisites:** Make sure you have [Pera Wallet](https://perawallet.app/) installed on your mobile device before starting.
{% endhint %}

## Step 1: Create Account

1. Navigate to `http://localhost:5173`
2. Click "Sign Up" button
3. Complete Auth0 registration
4. You'll be redirected to the dashboard

## Step 2: Connect Wallet

1. Click "Connect Wallet" in the sidebar
2. Select Pera Wallet
3. Approve connection in Pera Wallet app
4. Your wallet address will be displayed

{% hint style="info" %}
**Auto-funding:** The system automatically funds your TestNet wallet with 5 ALGO for testing purposes.
{% endhint %}

## Step 3: Send Your First Payment

1. Navigate to "Send" page
2. Enter recipient address or scan QR code
3. Enter amount in ALGO
4. Add optional note
5. Click "Send Payment"
6. Approve transaction in Pera Wallet

## Step 4: Create Split Bill

1. Navigate to "Split Bills" page
2. Click "Create New Bill"
3. Enter bill details:
   * Title: "Electricity Bill"
   * Total Amount: 100 ALGO
4. Add participants by username
5. Click "Create"

## Step 5: Add Expenses

1. Open your split bill
2. Click "Add Expense"
3. Enter expense details:
   * Description: "Monthly electricity"
   * Amount: 100 ALGO
4. Select who paid
5. Select who splits the cost
6. Click "Add"

The system automatically calculates each person's share.

## Step 6: Settle Payment

1. View "Balances" tab in split bill
2. See who owes whom
3. Click "Settle" next to your debt
4. Approve blockchain transaction
5. Payment is recorded automatically

## Step 7: Try AI Chat

1. Navigate to "AI Chat" page
2. Ask questions like:
   * "What's my total spending this month?"
   * "Show me my split bills"
   * "Who do I owe money to?"
3. Get instant AI-powered responses

## Step 8: View Analytics

1. Navigate to "Analytics" page
2. View spending charts
3. See category breakdown
4. Track transaction history

## Common Tasks

### Receive Payment

1. Go to "Receive" page
2. Share your QR code or address
3. Wait for transaction confirmation

### Check Balance

Your balance is always visible in the sidebar.

### View Transaction History

Navigate to "History" page to see all transactions.

### Manage Notifications

Click bell icon to view notifications about:
* Split bill invites
* Payment requests
* Settlement confirmations

## Next Steps

* [Detailed Configuration](configuration.md)
* [API Reference](../api/authentication.md)
* [Blockchain Guide](../blockchain/wallet-integration.md)
