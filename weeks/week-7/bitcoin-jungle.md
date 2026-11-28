[← Back to Weeks 7–8](README.md)

# ₿ Accept bitcoin in your project

Want your project to take payments or donations? Both go straight into your **Bitcoin Jungle wallet**. Pick one option, copy its prompt, fill in the `<BRACKETS>`, and paste it into your AI tool.

![Accept bitcoin on your website, straight into your Bitcoin Jungle wallet: Option A, Lightning donations and payments; Option B, full checkout with BTCPay Server](images/bitcoin-jungle-payments.png)

**Which one?** Most builders want **Option A**: all you need is your Bitcoin Jungle username, with no server and no keys. Option B is for shops and bookings with prices in colones or dollars.

> 🔑 **Option B uses secret keys.** Never put them in your code or in a public repo. Ask your mentor before you start.

## Option A · Simple: Lightning donations and payments

```
Add a "Pay with Bitcoin Lightning" / donation widget to my website that pays directly into my Bitcoin Jungle wallet.

My Bitcoin Jungle username: <YOUR_USERNAME>

How the Bitcoin Jungle API works (public GraphQL, no API key, CORS open, so it can be called straight from the browser):
Endpoint: https://api.mainnet.bitcoinjungle.app/graphql (POST, content-type: application/json)

1. Look up my wallet ID once (you can cache it):
   query { userDefaultWalletId(username: "<YOUR_USERNAME>") }
   → { "data": { "userDefaultWalletId": "<uuid>" } }

2. Create an invoice for the amount the visitor picks (amount is an integer in satoshis, minimum 1):
   mutation($i: LnInvoiceCreateOnBehalfOfRecipientInput!) {
     lnInvoiceCreateOnBehalfOfRecipient(input: $i) {
       errors { message }
       invoice { paymentRequest paymentHash }
     }
   }
   variables: { "i": { "recipientWalletId": "<uuid>", "amount": 1000, "memo": "Donation to <site name>" } }
   If errors is non-empty, show the message and stop.

3. Detect payment over WebSocket: wss://api.mainnet.bitcoinjungle.app/graphql
   It uses the legacy subscriptions-transport-ws protocol (subprotocol "graphql-ws"). Do not use the  graphql-ws  npm package; it speaks a different protocol and will not connect. Use a plain WebSocket:
     ws = new WebSocket(url, "graphql-ws")
     send {"type":"connection_init","payload":{}}
     send {"id":"1","type":"start","payload":{"query":"subscription($i: LnInvoicePaymentStatusInput!){ lnInvoicePaymentStatus(input:$i){ status errors{message} } }","variables":{"i":{"paymentRequest":"<bolt11>"}}}}
     wait for {"type":"data", ..., "payload":{"data":{"lnInvoicePaymentStatus":{"status":"PAID"}}}}
   Then close the socket and show a thank-you state. If the socket drops before PAID, reconnect and resubscribe with the same invoice. The invoice is still valid.

UI requirements:
•  Preset amount buttons (e.g. 1,000 / 5,000 / 21,000 sats) plus a custom amount field.
•  Show the invoice as a QR code (render the uppercase "LIGHTNING:" + bolt11 for better QR density), a "Copy invoice" button and an "Open in wallet" link (href="lightning:<bolt11>").
•  States: choose amount → waiting for payment → paid (thank you) → error with retry.
•  Invoices expire (~24h). If the visitor leaves and comes back, create a new one.
•  Also display my Lightning Address <YOUR_USERNAME>@pay.bitcoinjungle.app as a fallback that any Lightning wallet can pay with no QR needed.
•  Self-contained: no backend required, no API keys. Match my site's existing styling and framework. Use a small, well-maintained QR library.

Before writing code, look at my project to pick the right place and framework for the widget, then implement it and tell me where it lives and how to put it on other pages.
```

## Option B · Advanced: BTCPay Server checkout

```
Integrate BTCPay Server checkout into my website so customers can pay orders in bitcoin (Lightning + on-chain), with prices in my local currency, settling to my Bitcoin Jungle wallet.

My BTCPay Server: https://btcpayserver.bitcoinjungle.app
Store ID: <STORE_ID>
API key: set as a SERVER-SIDE environment variable BTCPAY_API_KEY
Webhook secret: set as a SERVER-SIDE environment variable BTCPAY_WEBHOOK_SECRET

Hard rule: the API key and webhook secret must never reach the browser. No NEXT_PUBLIC_/VITE_/REACT_APP_ prefixes, and no client bundles. All BTCPay API calls happen on my server.

Flow (BTCPay Greenfield API, docs: https://docs.btcpayserver.org/API/Greenfield/v1/):
1. Server endpoint (e.g. POST /api/checkout/bitcoin): build the order from my own data (never trust a price sent by the client) and call
   POST {BTCPAY_URL}/api/v1/stores/{STORE_ID}/invoices
   Authorization: token {BTCPAY_API_KEY}
   body: { "amount": "<decimal string>", "currency": "<CRC|USD|...>", "metadata": { "orderId": "<my order id>", "buyerEmail": "...", "itemDesc": "..." },
           "checkout": { "redirectURL": "<my order confirmation URL>", "redirectAutomatically": true } }
   Save the invoice id against the order and mark the order "awaiting_payment".
2. Client: either redirect to the invoice's  checkoutLink , or open it as a modal by loading
   {BTCPAY_URL}/modal/btcpay.js and calling window.btcpay.showInvoice(invoiceId).
   The redirect/modal is only UX. Never mark an order paid from client-side events.
3. Webhook endpoint (e.g. POST /api/webhooks/btcpay) is the only thing that changes order payment state:
   - Read the raw request body (before JSON parsing) and verify the  BTCPay-Sig  header: it equals
     "sha256=" + hex(HMAC_SHA256(BTCPAY_WEBHOOK_SECRET, rawBody)). Compare in constant time and reject on mismatch.
   - Handle InvoiceSettled → paid, InvoiceExpired / InvoiceInvalid → cancelled/failed, InvoiceProcessing → "payment detected, confirming".
   - Make it idempotent (BTCPay retries deliveries). Re-fetch GET /api/v1/stores/{STORE_ID}/invoices/{invoiceId} to confirm status before fulfilling.
4. Confirmation page: show status from my database (poll my own server), not from query params.

Look at my project first, then implement it in my existing framework and order model. Add a short README section listing the env vars, the webhook URL to register, and how to test end to end with a small real payment.
```

## Remember

- You're the boss: read what the AI builds, and test it with a small real payment
- Explain every part on Demo Day, including what the AI wrote

---

[← Back to Weeks 7–8](README.md)
