---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
description: Simulate an inbound static CVU deposit in the sandbox environment, without a real bank transfer.
---

# CVU deposit simulator

{% hint style="warning" %}
**Sandbox only.** This endpoint is not available in production. It exists so you can test your static CVU top-up integration end-to-end without needing a real bank transfer.
{% endhint %}

{% columns fullWidth="true" %}
{% column %}
`POST /simulate/cvu-deposit` creates an inbound deposit exactly as if a real payer had transferred funds to one of your static [CVU](../../payments/origins-and-destinations/cvu.md) codes — no pre-created payment attempt required.

It runs through the same pipeline as a real deposit: compliance checks, auto-assignment rules, fee calculation, and webhook dispatch. The only difference is the money never actually moves at the provider — everything downstream of that (transaction state, balances, webhooks) behaves identically to production.

Use it to test:

* Static CVU top-up reconciliation
* `payment.created` / `payment.settled` webhook handling
* Below-minimum and requires-review flows
* Compliance blocks on inactive customers
{% endcolumn %}

{% column %}
{% code title="Endpoint" overflow="wrap" %}
```http
POST /simulate/cvu-deposit
```
{% endcode %}

**Base URL (sandbox):**

```
https://api.conomyhq.com/sandbox
```
{% endcolumn %}
{% endcolumns %}

---

## Authentication

Same as every other sandbox endpoint — see [Authentication](../authentication.md):

| Header | Required | Description |
| --- | --- | --- |
| `x-api-key` | Yes | Your sandbox API key. |
| `Authorization` | Yes | `Bearer <accessToken>` obtained from `POST /auth`. |
| `Content-Type` | Yes | `application/json` |
| `User-Agent` | Yes | Identifies your application. |

The deposit is always credited to the `clientId` tied to your session. You cannot simulate a deposit into another tenant's account — there is no field in the request body to target a different client.

---

## Request body

```json
{
  "amount": "15000.00",
  "currency": "ARS",
  "cvuCode": "0000003100012345678901",
  "payer": {
    "firstName": "Maria",
    "lastName": "Gomez",
    "documentNumber": "27123456789",
    "bankAccount": "0110599520000001234567",
    "email": "maria.gomez@example.com"
  }
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `amount` | `string` | Yes | Deposit amount as a plain decimal string, at most 2 decimal places (e.g. `"15000.00"`). Must be `> 0` and `<= 10,000,000`. |
| `currency` | `string` | No | Defaults to `"ARS"`. `"ARS"` is currently the only accepted value — the CVU rail is Argentina-only. |
| `cvuCode` | `string` | No | The static CVU code the deposit is addressed to. Used to route the deposit exactly like a real static CVU top-up. |
| `payer.firstName` | `string` | Yes | Originante's first name. |
| `payer.lastName` | `string` | No | Originante's last name. |
| `payer.documentNumber` | `string` | Yes | Originante's document number (CUIT). |
| `payer.bankAccount` | `string` | No | Originante's CBU/bank account. Defaults to a synthetic CBU if omitted. |
| `payer.email` | `string` | No | Originante's email. |

{% hint style="info" %}
`amount` must not be sent as a JSON number — send it as a **string** with plain decimal digits. Values like `"1e4"`, `"1_000"`, `"NaN"`, or a leading `+`/`-` sign are rejected.
{% endhint %}

---

## Response

`201 Created`

```json
{
  "ok": true,
  "paymentId": "66f1a2b3c4d5e6f7a8b9c0d1",
  "status": "CREATED",
  "idempotent": false,
  "requiresReview": false,
  "simulatedReference": "sandbox-sim-1234567890123-004521",
  "message": "Deposit simulated. Webhooks fire asynchronously; poll GET /payments/{id} for the final status."
}
```

| Field | Type | Description |
| --- | --- | --- |
| `ok` | `boolean` | Always `true` on success. |
| `paymentId` | `string` | ID of the resulting transaction. Use it to fetch or poll the payment via `GET /payments/{id}`. |
| `status` | `string` | Current [payment status](../../payments/transaction-status.md) — same states as a real CVU deposit (`CREATED`, `SETTLED`, `REQUIRES_REVIEW`, etc.). |
| `idempotent` | `boolean` | `true` if this call matched a previously created deposit rather than creating a new one. |
| `requiresReview` | `boolean` | `true` if compliance rules flagged the deposit for manual review. |
| `simulatedReference` | `string` | Synthetic provider reference, always prefixed `sandbox-sim-`. Never a real provider reference. |
| `message` | `string` | Reminder that webhooks fire asynchronously — poll the payment or listen for webhooks instead of assuming `SETTLED` immediately. |

{% hint style="warning" %}
The response never exposes the underlying settlement rail or provider identity. Do not build integration logic against `simulatedReference` beyond checking the `sandbox-sim-` prefix.
{% endhint %}

---

## End-to-end example

```sh
# 1. Authenticate
curl --location 'https://api.conomyhq.com/sandbox/auth' \
--header 'Content-Type: application/json' \
--header 'x-api-key: <YOUR_API_KEY>' \
--header 'User-Agent: <YOUR_APPLICATION_NAME>' \
--data '{
  "clientId": "<CLIENT_ID>",
  "clientSecret": "<CLIENT_SECRET>"
}'
# -> { "accessToken": "..." }

# 2. Simulate the deposit
curl --location 'https://api.conomyhq.com/sandbox/simulate/cvu-deposit' \
--header 'Content-Type: application/json' \
--header 'x-api-key: <YOUR_API_KEY>' \
--header 'User-Agent: <YOUR_APPLICATION_NAME>' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--data '{
  "amount": "15000.00",
  "currency": "ARS",
  "payer": {
    "firstName": "Maria",
    "lastName": "Gomez",
    "documentNumber": "27123456789",
    "bankAccount": "0110599520000001234567"
  }
}'
# -> 201 { "ok": true, "paymentId": "...", "status": "CREATED", ... }

# 3. Poll the resulting payment
curl --location 'https://api.conomyhq.com/sandbox/payments/<PAYMENT_ID>' \
--header 'x-api-key: <YOUR_API_KEY>' \
--header 'User-Agent: <YOUR_APPLICATION_NAME>' \
--header 'Authorization: Bearer <ACCESS_TOKEN>'
```

---

## Errors

Errors follow the standard [error format](../errors.md). The most common cases for this endpoint:

| `code` | `type` | HTTP | When it fires |
| --- | --- | :---: | --- |
| `12` | `missingParam` | 400 | `amount`, `payer.firstName`, or `payer.documentNumber` was omitted or blank. |
| `11` | `invalidParam` | 400 | `amount` is not a valid plain decimal string, is `<= 0`, exceeds `10,000,000`, or `currency` is not `"ARS"`. |
| `21` | `failedPrecondition` | 422 | The target customer is not `ACTIVE` for operations, or a concurrent simulation collided. |
| `43` | `forbiddenOperation` | 403 | Called outside the sandbox environment. |
| — | — | 400 | Malformed JSON body. |

{% hint style="danger" %}
This endpoint does not exist in production. Any attempt to call it against the production base URL returns `403`/`404` — it is not a "feature flag" you can request to have enabled.
{% endhint %}

---

## Related

* [CVU](../../payments/origins-and-destinations/cvu.md)
* [Payments](payments.md)
* [Webhooks](webhooks.md)
* [Errors](../errors.md)
