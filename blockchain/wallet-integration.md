# Wallet Integration

Learn how to integrate Pera Wallet with DormPay.

## Overview

DormPay uses Pera Wallet for Algorand blockchain integration, providing secure transaction signing and wallet management.

```mermaid
graph LR
    A[DormPay App] -->|Connect| B[Pera Wallet]
    B -->|Sign| C[Transaction]
    C -->|Submit| D[Algorand Network]
    D -->|Confirm| E[Blockchain]
    
    style A fill:#e3f2fd
    style B fill:#f3e5f5
    style D fill:#fff3e0
    style E fill:#c8e6c9
```

{% hint style="warning" %}
**Security:** Private keys never leave the Pera Wallet. All transaction signing happens within the wallet app.
{% endhint %}

## Installation

```bash
npm install @perawallet/connect algosdk
```

## Basic Setup

### Initialize Pera Wallet

```javascript
import { PeraWalletConnect } from '@perawallet/connect';

const peraWallet = new PeraWalletConnect();
```

### Connect Wallet

```javascript
const connect = async () => {
  try {
    const accounts = await peraWallet.connect();
    const address = accounts[0];
    console.log('Connected:', address);
    return address;
  } catch (error) {
    console.error('Connection failed:', error);
  }
};
```

### Reconnect Session

```javascript
useEffect(() => {
  peraWallet.reconnectSession()
    .then((accounts) => {
      if (accounts.length) {
        setConnectedAddress(accounts[0]);
      }
    })
    .catch(() => {
      console.log('No active session');
    });
}, []);
```

### Disconnect Wallet

```javascript
const disconnect = () => {
  peraWallet.disconnect();
  setConnectedAddress(null);
};
```

## Transaction Signing

### Build Transaction

```javascript
import algosdk from 'algosdk';

const algodClient = new algosdk.Algodv2(
  '',
  'https://testnet-api.algonode.cloud',
  443
);

const suggestedParams = await algodClient.getTransactionParams().do();

const txn = algosdk.makePaymentTxnWithSuggestedParamsFromObject({
  sender: senderAddress,
  receiver: receiverAddress,
  amount: 1000000, // 1 ALGO in microAlgos
  suggestedParams,
  note: new Uint8Array(Buffer.from('Payment note'))
});
```

### Sign with Pera Wallet

```javascript
const singleTxnGroups = [{
  txn: txn,
  signers: [senderAddress]
}];

const signedTxn = await peraWallet.signTransaction([singleTxnGroups]);
```

### Submit Transaction

```javascript
const { txId } = await algodClient.sendRawTransaction(signedTxn).do();
console.log('Transaction ID:', txId);

// Wait for confirmation
const result = await algosdk.waitForConfirmation(algodClient, txId, 4);
console.log('Confirmed in round:', result.confirmedRound);
```

## Complete Example

```javascript
const sendPayment = async (to, amount, note) => {
  try {
    // Get transaction params
    const suggestedParams = await algodClient.getTransactionParams().do();
    
    // Build transaction
    const txn = algosdk.makePaymentTxnWithSuggestedParamsFromObject({
      sender: connectedAddress,
      receiver: to,
      amount: amount * 1000000,
      suggestedParams,
      note: new Uint8Array(Buffer.from(note || ''))
    });
    
    // Sign transaction
    const singleTxnGroups = [{ txn, signers: [connectedAddress] }];
    const signedTxn = await peraWallet.signTransaction([singleTxnGroups]);
    
    // Submit transaction
    const { txId } = await algodClient.sendRawTransaction(signedTxn).do();
    
    // Wait for confirmation
    await algosdk.waitForConfirmation(algodClient, txId, 4);
    
    return txId;
  } catch (error) {
    console.error('Payment failed:', error);
    throw error;
  }
};
```

## Event Handling

### Listen for Disconnect

```javascript
peraWallet.connector?.on('disconnect', () => {
  console.log('Wallet disconnected');
  setConnectedAddress(null);
});
```

## Best Practices

{% tabs %}
{% tab title="Session Management" %}
Always attempt to reconnect on page load:

```javascript
useEffect(() => {
  reconnectSession();
}, []);
```
{% endtab %}

{% tab title="Error Handling" %}
Handle user rejection gracefully:

```javascript
try {
  await peraWallet.connect();
} catch (error) {
  if (error.message.includes('rejected')) {
    showToast('Connection cancelled');
  }
}
```
{% endtab %}

{% tab title="Balance Checks" %}
Verify sufficient balance before transactions:

```javascript
const accountInfo = await algodClient
  .accountInformation(address)
  .do();
  
const balance = accountInfo.amount / 1000000;
if (balance < amount) {
  throw new Error('Insufficient balance');
}
```
{% endtab %}
{% endtabs %}

{% hint style="success" %}
**Pro Tip:** Always check the user's balance before attempting a transaction to provide better error messages.
{% endhint %}

## Next Steps

* [Transaction Guide](transactions.md)
* [TestNet Setup](testnet.md)
* [Algorand Setup](algorand-setup.md)
