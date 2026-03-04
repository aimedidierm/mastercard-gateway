# Mastercard Gateway – Hosted Checkout Integration

A complete guide for integrating Mastercard Gateway's Hosted Checkout using the `INITIATE_CHECKOUT` API and a custom frontend page served via ngrok for local testing.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Step-by-Step Setup](#step-by-step-setup)
  - [1. Get Your Credentials](#1-get-your-credentials)
  - [2. Create a Session via Postman](#2-create-a-session-via-postman)
  - [3. Serve the Payment Page Locally](#3-serve-the-payment-page-locally)
  - [4. Expose Locally with ngrok](#4-expose-locally-with-ngrok)
  - [5. Update the HTML File](#5-update-the-html-file)
  - [6. Test the Payment Flow](#6-test-the-payment-flow)
- [API Reference](#api-reference)
  - [INITIATE_CHECKOUT Request](#initiate_checkout-request)
  - [Successful Response](#successful-response)
- [Frontend: payment.html](#frontend-paymenthtml)
  - [Key Concepts](#key-concepts)
  - [Checkout.configure()](#checkoutconfigure)
  - [Payment Methods](#payment-methods)
  - [Callbacks](#callbacks)
- [Common Errors & Fixes](#common-errors--fixes)
- [Test Cards](#test-cards)
- [Important Rules](#important-rules)
- [Useful Links](#useful-links)

---

## Overview

This integration uses **Mastercard Gateway's Hosted Checkout** method. The gateway fully hosts the payment form — you only need to:

1. Call the `INITIATE_CHECKOUT` API server-side to create a session
2. Load `checkout.min.js` on your frontend
3. Configure it with the session ID
4. Trigger the payment page or embedded form

```
[Your Server]                    [Browser]                    [Mastercard Gateway]
     │                               │                                │
     │── INITIATE_CHECKOUT ─────────────────────────────────────────>│
     │<─ session.id + successIndicator ───────────────────────────────│
     │                               │                                │
     │                               │── Checkout.configure(session) ─│
     │                               │── Checkout.showPaymentPage() ──│
     │                               │<─ Payment Form ────────────────│
     │                               │── Payer submits card ──────────│
     │<─ returnUrl?resultIndicator= ─────────────────────────────────│
     │── Verify resultIndicator == successIndicator                   │
```

---

## Prerequisites

- [Postman](https://www.postman.com/) — for making API calls
- [ngrok](https://ngrok.com/) — for exposing localhost to the internet
- A local HTTP server — Python, Node.js, or any static file server
- Mastercard Gateway test merchant credentials (`merchant ID` + `API password`)

---

## Project Structure

```
/
├── payment.html       # Frontend checkout page
└── README.md          # This file
```

---

## How It Works

The Hosted Checkout flow has two distinct parts:

**Server-side (Postman / your backend):**

- Calls `INITIATE_CHECKOUT` with order details, amount, currency, returnUrl, and merchant name
- Receives a `session.id` and `successIndicator` in the response

**Client-side (payment.html in browser):**

- Loads `checkout.min.js` from the Mastercard Gateway CDN
- Calls `Checkout.configure({ session: { id: '<session_id>' } })` — session ID only, nothing else
- Triggers `Checkout.showPaymentPage()` or `Checkout.showEmbeddedPage()`
- After payment, verifies `resultIndicator` matches `successIndicator`

> **Important:** From API version 67+, `Checkout.configure()` only accepts `session.id`. All other fields (amount, currency, returnUrl, merchant name) must be passed in the `INITIATE_CHECKOUT` API call.

---

## Step-by-Step Setup

### 1. Get Your Credentials

You need:

- **Merchant ID** — e.g. `BOK000***`
- **API Username** — format: `merchant.BOK000***`
- **API Password** — from your Mastercard Gateway dashboard

These are used as **Basic Auth** in Postman.

---

### 2. Create a Session via Postman

**Method:** `POST`

**URL:**

```
https://test-gateway.mastercard.com/api/rest/version/100/merchant/BOK000***/session
```

**Authorization:** Basic Auth

- Username: `merchant.BOK000***`
- Password: `<your_api_password>`

**Headers:**

```
Content-Type: application/json
```

**Body:**

```json
{
  "apiOperation": "INITIATE_CHECKOUT",
  "interaction": {
    "operation": "PURCHASE",
    "returnUrl": "https://YOUR-NGROK-URL.ngrok-free.app/payment.html",
    "merchant": {
      "name": "Your Store Name"
    }
  },
  "order": {
    "id": "ORDER12372",
    "amount": "100.00",
    "currency": "USD",
    "description": "Test Payment"
  }
}
```

> ⚠️ Use a **new unique `order.id`** every time you test. Reusing an order ID will cause errors.

**Expected Response:**

```json
{
  "checkoutMode": "WEBSITE",
  "merchant": "BOK000***",
  "result": "SUCCESS",
  "session": {
    "id": "SESSIONXXXXXXXXXXXXXXXXXXXXXXX",
    "updateStatus": "SUCCESS",
    "version": "543c56d101"
  },
  "successIndicator": "3166ded6da2b426f"
}
```

Save both `session.id` and `successIndicator` — you need both.

---

### 3. Serve the Payment Page Locally

Place `payment.html` in a folder and start a local HTTP server:

**Using Python:**

```bash
cd /path/to/your/folder
python3 -m http.server 8080
```

**Using Node.js:**

```bash
npx serve . -p 8080
```

Your page is now at: `http://localhost:8080/payment.html`

---

### 4. Expose Locally with ngrok

ngrok creates a public HTTPS tunnel to your local server. This is required because:

- The Mastercard Gateway needs a real public HTTPS `returnUrl` to redirect back to
- `localhost` URLs are not accepted

**Start ngrok:**

```bash
ngrok http 8080
```

You'll see output like:

```
Forwarding   https://abc123.ngrok-free.app -> http://localhost:8080
```

Copy your ngrok HTTPS URL: `https://abc123.ngrok-free.app`

> ⚠️ The ngrok URL **changes every time** you restart ngrok (on the free plan). Always update `returnUrl` in your Postman body with the current ngrok URL before generating a new session.

---

### 5. Build the Payment Page URL

No need to edit the HTML file at all. All sensitive values are passed as **URL parameters** — nothing is hardcoded in the file.

After getting a successful Postman response, build your URL like this:

```
https://YOUR-NGROK-URL.ngrok-free.app/payment.html
  ?session=SESSIONXXXXXXXXXXXXXXXXXXXXXXX
  &indicator=3166ded6da2b426f
  &amount=100.00
  &currency=USD
  &orderid=ORDER12372
```

| Parameter   | Source                                | Description                      |
| ----------- | ------------------------------------- | -------------------------------- |
| `session`   | Postman response → `session.id`       | The checkout session ID          |
| `indicator` | Postman response → `successIndicator` | Used to verify payment success   |
| `amount`    | Your order value                      | Displayed on the page (optional) |
| `currency`  | Your order currency                   | Displayed on the page (optional) |
| `orderid`   | Your order ID                         | Displayed on the page (optional) |

> ✅ The `session` and `indicator` values are **never hardcoded** in the HTML. They live only in memory during the session and are passed via URL only.

---

### 6. Test the Payment Flow

1. In Postman, run `INITIATE_CHECKOUT` → copy `session.id` and `successIndicator`
2. Build your payment URL with those values as parameters (see Step 5)
3. Open the full URL in your browser — the page auto-loads the session
4. Click **Pay Now (Full Page)** — redirects to Mastercard-hosted payment form
   — OR —
   Click **Pay Here (Embedded)** — loads the payment form inline on the page
5. Enter test card details (see [Test Cards](#test-cards) below)
6. Complete the payment
7. You will be redirected back to your `returnUrl` with a `resultIndicator` parameter
8. The page verifies `resultIndicator === successIndicator` and shows success or failure

---

## API Reference

### INITIATE_CHECKOUT Request

| Field                       | Type   | Required | Description                                |
| --------------------------- | ------ | -------- | ------------------------------------------ |
| `apiOperation`              | string | ✅       | Must be `"INITIATE_CHECKOUT"`              |
| `interaction.operation`     | string | ✅       | `"PURCHASE"` or `"AUTHORIZE"`              |
| `interaction.returnUrl`     | string | ✅       | Public HTTPS URL to redirect after payment |
| `interaction.merchant.name` | string | ✅       | Your store/merchant display name           |
| `order.id`                  | string | ✅       | Unique order identifier — never reuse      |
| `order.amount`              | string | ✅       | Payment amount e.g. `"100.00"`             |
| `order.currency`            | string | ✅       | ISO 4217 currency code e.g. `"USD"`        |
| `order.description`         | string | ❌       | Optional order description                 |

### Successful Response

| Field              | Description                                      |
| ------------------ | ------------------------------------------------ |
| `result`           | `"SUCCESS"` if session was created               |
| `session.id`       | The session ID to pass to `Checkout.configure()` |
| `successIndicator` | Token to verify payment success server-side      |
| `checkoutMode`     | `"WEBSITE"` for browser-based checkout           |

---

## Frontend: payment.html

### Key Concepts

The HTML file does three things:

1. Loads `checkout.min.js` from the Mastercard Gateway CDN
2. Configures the Checkout object with only the session ID
3. Triggers the payment UI via a button click

### Checkout.configure()

```javascript
Checkout.configure({
  session: {
    id: "SESSIONXXXXXXXXXXXXXXXXXXXXXXX",
  },
});
```

> From API v67+, **only** `session.id` is allowed here. Do not pass `order`, `amount`, `currency`, or `interaction` fields — these must all be in the server-side `INITIATE_CHECKOUT` call.

### Payment Methods

| Method                                 | Description                                              |
| -------------------------------------- | -------------------------------------------------------- |
| `Checkout.showPaymentPage()`           | Redirects payer to a full Mastercard-hosted payment page |
| `Checkout.showEmbeddedPage('#target')` | Renders the payment form inside a `div` on your page     |

### Callbacks

Defined via `data-*` attributes on the `<script>` tag:

```html
<script
  src="https://test-gateway.mastercard.com/static/checkout/checkout.min.js"
  data-error="errorCallback"
  data-cancel="cancelCallback"
  data-complete="completeCallback"
></script>
```

| Callback                                            | Trigger                                 |
| --------------------------------------------------- | --------------------------------------- |
| `errorCallback(error)`                              | An error occurred during payment        |
| `cancelCallback()`                                  | Payer cancelled the payment             |
| `completeCallback(resultIndicator, sessionVersion)` | Payer completed the payment interaction |

**Verifying payment success:**

```javascript
function completeCallback(resultIndicator, sessionVersion) {
  if (resultIndicator === SUCCESS_INDICATOR) {
    // ✅ Payment successful
  } else {
    // ❌ Payment failed or incomplete
  }
}
```

---

## Common Errors & Fixes

| Error                                      | Cause                                        | Fix                                                                       |
| ------------------------------------------ | -------------------------------------------- | ------------------------------------------------------------------------- |
| `Unexpected parameter 'order.amount'`      | Using API version below 67                   | Change URL to use `/version/100/`                                         |
| `Checkout is not defined`                  | Wrong `checkout.min.js` URL                  | Use `https://test-gateway.mastercard.com/static/checkout/checkout.min.js` |
| `Missing parameters: interaction.merchant` | `merchant.name` not in API call              | Add `interaction.merchant.name` to Postman body                           |
| `Missing parameters: order`                | `order` fields missing from API call         | Add `order.id`, `order.amount`, `order.currency` to Postman body          |
| `Sorry, unable to complete your payment`   | Expired session OR merchant misconfiguration | Generate a fresh session and open URL immediately                         |
| `returnUrl` redirect fails                 | URL not publicly accessible                  | Use ngrok to expose your local server                                     |

---

## Test Cards

Use these cards on the test gateway. Do **not** use real card numbers.

| Card Type  | Number             | Expiry  | CVV    |
| ---------- | ------------------ | ------- | ------ |
| Mastercard | `5123450000000008` | `01/39` | `100`  |
| Visa       | `4508750015741019` | `01/39` | `100`  |
| Amex       | `345678901234564`  | `01/39` | `1000` |

For 3DS test cards, refer to:
`https://ap-gateway.mastercard.com/api/documentation/integrationGuidelines/supportedFeatures/pickAdditionalFunctionality/authentication/3DS/test_your_integration.html`

---

## Important Rules

- Always use **API version 100** (or 78+) — older versions are deprecated
- Always use a **new unique `order.id`** per transaction — reusing causes errors
- Sessions **expire** — generate a fresh session and use it within ~15 minutes
- The `returnUrl` must be a **public HTTPS URL** — use ngrok for local testing
- **Never pass order/interaction fields** in `Checkout.configure()` — session ID only
- Always verify `resultIndicator === successIndicator` **server-side** before fulfilling an order

---

## Useful Links

| Resource                      | URL                                                                                                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Integration Guide             | https://test-gateway.mastercard.com/api/documentation/integrationGuidelines/index.html                                                                                |
| Hosted Checkout Docs          | https://ap-gateway.mastercard.com/api/documentation/integrationGuidelines/hostedCheckout/integrationModelHostedCheckout.html                                          |
| Implementing the Payment Page | https://ap-gateway.mastercard.com/api/documentation/integrationGuidelines/hostedCheckout/implementingTheHostedPaymentPage.html                                        |
| API Reference (latest)        | https://ap-gateway.mastercard.com/api/documentation/apiDocumentation/rest-json/index.html                                                                             |
| Test Cards                    | https://ap.gateway.mastercard.com/api/documentation/integrationGuidelines/supportedFeatures/testAndGoLive.html                                                        |
| 3DS Test Cards                | https://ap-gateway.mastercard.com/api/documentation/integrationGuidelines/supportedFeatures/pickAdditionalFunctionality/authentication/3DS/test_your_integration.html |
| Sample Code Downloads         | https://ap-gateway.mastercard.com/api/documentation/downloads/index.html                                                                                              |
| ngrok                         | https://ngrok.com                                                                                                                                                     |
