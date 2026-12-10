# GitBook update — what's live in prod vs what the public docs say

**Para:** Felipe
**De:** Tomás (via Claude session 2026-04-24)
**Objetivo:** dejarte todo lo necesario para sincronizar el GitBook con el
código que está corriendo en `conomy-saas-main` (saas-prod) + el API
Gateway de producción, sin tener que bucear tu en los repos.

> **TL;DR** — Lo que el cliente ve hoy en producción está más avanzado
> que `main` del gitbook. Hay **2 PRs abiertas listas para merge** que
> cierran gran parte del gap, y quedan tareas adicionales sobre el
> OpenAPI (`Payment API.yaml`) y algunos textos para que nunca aparezca
> el nombre de un PSP al cliente.

---

## 1. Branches del gitbook-docs — estado al 2026-04-24

| Branch | Status | Qué cubre |
|---|---|---|
| `main` | live | baseline actual — tiene gaps (ver sección 3) |
| **`docs/deposit-flow-generic-english`** | ✅ **ready to merge** | Generaliza el push-deposit flow, renombra `/refunds` → `/refund` (matches prod), saca menciones de provider ("vitawallet"/"koywe"/"perc"), esconde endpoints internos (authorized/captured/received), actualiza `/balances/unassigned` + `/deposits/pending` + `payments/push-deposits.md`. |
| **`docs/webhook-originator`** | ✅ **ready to merge** | Agrega el sub-objeto `originator` al payload de webhook (datos del remitente del depósito CVU) + lo suma al OpenAPI. |
| `docs/cvu-deposit-refactor` | ✅ ya mergeado a main | baseline CVU |
| `docs/observability-conversion-endpoints` | ✅ ya mergeado a main | observability + conversion |

### Orden recomendado de merge

1. **`docs/deposit-flow-generic-english`** primero — reemplaza los textos con
   las versiones sin provider-leak y deja los endpoints con los nombres
   actuales (`/payments/{id}/refund`, `/accounts/unassigned`, etc.).
2. **`docs/webhook-originator`** después — aplica sobre el estado post-merge
   del punto 1.
3. Después de esos dos, aplicar los TODOs de la sección 4 (OpenAPI +
   endpoints faltantes que ningún PR cubre).

---

## 2. Policy crítica — **no mostrar nombre de provider al cliente**

Esto es un **hard rule** de producto: `koywe`, `vitawallet` y `perc` son
detalles de implementación (routing interno). El cliente **nunca** puede
ver esos nombres. Ya está enforzado en 3 capas del backend (presenters,
middleware `ProviderScrub`, error messages), pero la **documentación
pública también tiene que cumplirlo**.

Doc de referencia en el repo checkout-saas: `docs/payments/provider-visibility.md`.

Reglas al escribir/revisar docs:

- ❌ **Prohibido** en el GitBook público: cualquier string `koywe`,
  `vitawallet`, `Vita`, `VitaWallet`, `perc`, `Koywe Payments`, etc.
- ✅ Usar términos genéricos: "CVU rail", "bank deposit", "push payment",
  "the platform", "our routing network".
- ✅ Los `externalId` / `transactionExternalId` se muestran **sin
  prefix**: el backend almacena `koywe:bm_abc` pero el API response
  devuelve solo `bm_abc`. Los ejemplos en los docs deben reflejar eso.
- ✅ Los campos internos del CVU NO se exponen: `cvu.provider`,
  `cvu.mode`, `cvu.trackingId`, `cvu.providerSpecificData`. Solo
  `cvu.code` + opcionalmente `cvu.customer`.

El branch `docs/deposit-flow-generic-english` ya aplicó este criterio a
los textos; falta revisarlo al aplicar el merge y extenderlo al
OpenAPI (ver sección 4).

---

## 3. Truth table — qué está en prod vs qué dice el GitBook `main`

Fuente de verdad para esta tabla:
- **Router real (prod):** `checkout-saas/api/handler/httpCalls/router.go`
  en `conomy-saas-main` (branch que deploya a `saas-prod`).
- **API Gateway prod:** `rest-api-id=e3b7brji1h`, stage `prod`
  (`https://e3b7brji1h.execute-api.us-east-1.amazonaws.com/prod/...`).
- **GitBook main:** `origin/main` de este repo.

| Método + Path | En prod | En gitbook `main` | En PR pendiente | Notas |
|---|---|---|---|---|
| `POST /payment-attempts` | ✅ | ✅ | — | OK |
| `GET /payment-attempts` | ✅ | ✅ | — | OK |
| `GET /payment-attempts/:id` | ✅ | ✅ | — | OK |
| `POST /payments` | ✅ | ✅ | — | OK |
| `GET /payments` | ✅ | ✅ | — | OK |
| `GET /payments/:id` | ✅ | ✅ | — | OK |
| `POST /payments/:id/refund` | ✅ | ⚠ (lo documenta pero el OpenAPI no lo tiene) | `docs/deposit-flow-generic-english` lo alinea | alias legacy `/refunds` removido en prod |
| `GET /payments/:id/refund` | ✅ | ⚠ | `docs/deposit-flow-generic-english` | reemplaza al viejo `/refunds` |
| `POST /payments/:id/assign` | ✅ | ✅ (básico) | `docs/deposit-flow-generic-english` expande | F4 — asignar CVU deposit a cuenta |
| `POST /payments/:id/documents` | ✅ | ✅ | — | review flow — upload KYC/SoF |
| `POST /payments/:id/documents/presign` | ✅ | ✅ | — | presigned S3 URL |
| `POST /payments/:id/request-review` | ✅ | ✅ (solo mencionado en `review-flow.md`) | — | **Falta ejemplo de request/response** — ver §4 |
| `POST /payments/:id/resolve-review` | ✅ | ✅ (solo mencionado) | — | **Falta ejemplo** — ver §4 |
| `POST /payments/:id/mark-unsettled` | ✅ | ❌ | — | **Faltan docs** — ver §4 |
| `GET /payments/:id/customer` | ✅ | ✅ | — | OK |
| `GET /payments/unassigned` | ✅ | ✅ (en balances.md) | `docs/deposit-flow-generic-english` completa | paginated pending-deposits inbox |
| `GET /deposits/pending` | ✅ (alias legacy) | ⚠ (como canonical) | `docs/deposit-flow-generic-english` lo baja a alias | se deprecará, mantener por merchants legacy (BetterBro, Palo Pay) |
| `GET /accounts/unassigned` | ✅ | ✅ (en balances.md) | `docs/deposit-flow-generic-english` | widget balance pendiente |
| `GET /balances/unassigned` | ✅ (alias legacy) | ⚠ (como canonical) | `docs/deposit-flow-generic-english` lo baja a alias | idem arriba |
| `GET /refund` | ✅ | ✅ (`refunds.md`) | — | OK |
| `POST /customers` | ✅ | ✅ | — | OK |
| `GET /customers` | ✅ | ✅ | — | OK |
| `GET /customers/:id` | ✅ | ✅ | — | OK |
| `PATCH /customers/:id` | ✅ | ✅ | — | OK |
| `POST /customers/:id/documents` | ✅ | ✅ | — | OK |
| `POST /customers/:id/documents/presign` | ✅ | ✅ | — | OK |
| `POST /customers/:id/documents/:index/approve` | ✅ | ❌ | — | **Faltan docs** — operator action |
| `POST /customers/:id/documents/:index/reject` | ✅ | ❌ | — | **Faltan docs** — operator action |
| `POST /payments/webhook/vitawallet` | ✅ (inbound desde PSP, interno) | ⚠ mencionado | — | no exponer — es webhook que recibe la plataforma desde el PSP |
| `POST /payments/webhook/koywepayments` | ✅ (inbound, interno) | ❌ | — | idem — no cliente-facing |
| `POST /payments/webhook/kushki` | ✅ (inbound, interno) | ❌ | — | idem |
| `POST /payments/webhook/etpay` | ✅ (inbound, interno) | ❌ | — | idem |
| `POST /payments/webhook/wompi` | ✅ (inbound, interno) | ❌ | — | idem |
| `POST /payments/webhook/perc` | ✅ (inbound, interno) | ❌ | — | idem |
| `POST /payments/stellar` | ✅ | ❌ | — | integración stellar, baja prioridad |
| `POST /payments/bulk/create` | ✅ | ❌ | — | bulk — probablemente fuera del scope público, confirmar con producto |
| `POST /payments/bulk/:paymentId/confirm` | ✅ | ❌ | — | idem |
| Stage `prod` tiene `GET /payments/webhook/vitawallet` | ✅ (sólo GET, health) | — | — | health/test route, no cliente-facing |

### Observaciones clave

1. Los endpoints **authorized / captured** que siguen en el OpenAPI
   (`/payments/{id}/authorized`, `/payments/{id}/captured`) **NO están
   en el router de prod** (checkout-saas) — son transiciones internas
   manejadas por el orchestrator (switch-saas). Deben **removerse del
   OpenAPI público** (PR `docs/deposit-flow-generic-english` ya lo hizo
   en texto, falta en `.gitbook/assets/Payment API.yaml`).

2. `POST /payments/received` sigue en el OpenAPI — es endpoint
   **interno** (invocado por checkout-saas hacia switch-saas, no público).
   **Remover del OpenAPI.**

3. Los 4 endpoints legacy (`/deposits/pending`, `/balances/unassigned`,
   `/payments/{id}/refunds` plural) siguen expuestos en el API Gateway
   como backward-compat pero debemos documentar solo los canonical
   (`/payments/unassigned`, `/accounts/unassigned`,
   `/payments/{id}/refund`). El PR `deposit-flow-generic-english` ya lo
   hace.

---

## 4. Faltantes sobre los PRs (TODOs adicionales)

Después de mergear los 2 PRs pendientes, quedan estos gaps que ningún
branch cubre todavía:

### 4.1 OpenAPI (`.gitbook/assets/Payment API.yaml`) — major rewrite

El YAML está muy desactualizado (último commit masivo es anterior al
refactor CVU). Gaps concretos:

**Endpoints que faltan (agregar):**

```
POST /payments/{id}/refund              # body: { amount?, reason? }
GET  /payments/{id}/refund              # child refunds + summary
POST /payments/{id}/assign              # body: { accountNumber, expectedAmount? }
POST /payments/{id}/documents           # body: { type, url?, contentType? }
POST /payments/{id}/documents/presign   # body: { type, contentType }
POST /payments/{id}/request-review      # body: { reason?, force? }
POST /payments/{id}/resolve-review      # body: { decision, rejectionReason? }
POST /payments/{id}/mark-unsettled      # body: { reason }
GET  /payments/{id}/customer            # returns { paymentId, attached, customer? }
GET  /payments/unassigned               # query: clientId, expiresWithin, amountMin, amountMax, search, limit, offset
GET  /accounts/unassigned               # query: clientId
GET  /refund                            # cross-tenant listing
POST /customers/{id}/documents
POST /customers/{id}/documents/presign
POST /customers/{id}/documents/{index}/approve
POST /customers/{id}/documents/{index}/reject
PATCH /customers/{id}
```

**Endpoints que sobran (remover):**

```
POST /payments/{id}/authorized   # INTERNO
POST /payments/{id}/captured     # INTERNO
POST /payments/received          # INTERNO (checkout → switch)
```

**Schemas a actualizar:**

- `Transaction` / `Payment` — agregar:
  - `documentationStatus` (`PENDING_UPLOAD` | `UPLOADED` | `APPROVED` | `REJECTED`)
  - `reviewDecision` (`APPROVED` | `REJECTED`)
  - `reviewedAt`, `rejectionReason`, `reviewNotes`
  - `parentPaymentId` (refunds), `relatedPaymentId`
  - `expiresAt`, `expiredAt`, `settledAt`, `unsettledAt`, `unsettledReason`
  - `settlementBatchId`
  - `customerId`
  - `originator` (sub-objeto — lo agrega el PR `docs/webhook-originator`)
  - En `origins[].cvu` / `destinations[].cvu` — **solo exponer `code` y
    `customer`**. Quitar `provider`, `mode`, `trackingId`,
    `providerSpecificData` del schema público (el backend ya los
    strippea con ProviderScrub pero el OpenAPI tiene que coincidir).
- `Fees` — confirmar shape pos-refactor ("aggregated single fee
  entry" desde adaptTransactionResponse).
- `Exchange` — array plano (no wrapped en `{exchanges: [...]}`).

**Response shapes de los nuevos endpoints:**

- `GET /payments/unassigned` → `{ total, totalAmount, currency, deposits: [PendingDepositView] }` donde `PendingDepositView = { paymentId, originante, amount, currency, depositedAt, expiresAt, provider, providerReference? }` — **NOTA**: aunque el campo se llama `provider` en el struct interno, la respuesta al cliente lo strippea a genérico "CVU" vía ProviderScrub. Documentar como `provider: string (backend opaque identifier — treat as string, values are subject to change)` o directamente omitirlo del schema público.
- `GET /accounts/unassigned` → `{ clientId, totalAmount, currency, count, urgent: [...] }`.
- `POST /payments/{id}/assign` body `{ accountNumber: string, expectedAmount?: string }` → tx pasa a SETTLED, balance se mueve.
- `POST /payments/{id}/request-review` body `{ reason?: string, force?: bool }` → tx → REQUIRES_REVIEW, `documentationStatus: PENDING_UPLOAD`.
- `POST /payments/{id}/resolve-review` body `{ decision: "APPROVED"|"REJECTED", rejectionReason?: string }` → si APPROVED tx vuelve al lifecycle; si REJECTED parent → FAILED + child REFUND `RECEIVED` automático.

### 4.2 Review flow — completar `payments/review-flow.md`

Lo que hay en `main` es un esqueleto. Falta:

- Diagrama del state machine REQUIRES_REVIEW → UPLOADED → APPROVED/REJECTED.
- Ejemplo curl completo de `request-review`, `documents` (con `type: kyc` y `type: source_of_funds`), `resolve-review`.
- Campos nuevos del schema (`documentationStatus`, `reviewDecision`, `reviewedAt`, `rejectionReason`).
- Aclarar: el refund automático en REJECTED **no** requiere acción del cliente — se crea el child REFUND y se routea al PSP original.

### 4.3 Mark unsettled — crear `payments/mark-unsettled.md` (nuevo)

Endpoint operacional. Cubrir:

- Qué es `UNSETTLED` (estado terminal cuando un `RECEIVED` no pudo
  reconciliarse).
- Diferencia con `FAILED`.
- Body `{ reason: string }` requerido.
- Solo RECEIVED se acepta; escrow se revierte solo en deposits
  no-asignados.
- Webhook `payment.unsettled` que dispara.

### 4.4 Originator block — ya cubierto por `docs/webhook-originator`

Agrega al payload de webhook el sub-objeto `originator` con:
- `firstName`, `lastName`, `documentNumber`, `documentType`, `bankAccount`, `email`.

Poblado cuando el webhook del PSP traía esos datos (auto-created customer
en CVU deposits sin cuenta pre-asignada). Mergear el PR y listo.

### 4.5 Rule seeding convention — agregar a docs internas (NO públicas)

Esto probablemente no va al gitbook público sino al admin-portal docs /
runbook, pero lo flageo porque hoy es una foot-gun operativa:

Cada rule `ALLOWED_VALUES` que sea **config-only** (leída directo por un
handler, no evaluada por `AllowedValuesRule.Execute`) tiene que tener
`filter: [{ name: "purpose", value: "<reserved>" }]`. El lambda
`agent-rules-admin` lo enforza en `validateRuleDoc` desde 2026-04-24
(docs en `rules/RULES.md` del repo `rules` + resumen en
`checkout-saas/docs/payments/provider-visibility.md`).

Reserved purposes:
- `cvu-deposit-owner` → `cvu.code`
- `cvu-deposit-default` → `cvu.defaultFallback`
- `cvu-auto-assign` → `cvu.autoAssignAccount`
- `cvu-static-resolver` → `cvu.staticCode` (futuro)
- `koywe-merchant-resolver` → `koywe.merchantId` (futuro, NO PÚBLICO)
- `perc-account-resolver` → `perc.accountId` (futuro, NO PÚBLICO)

---

## 5. Endpoints específicos — request/response docs para cada uno

Para que puedas completar rápido sin bajar el repo, pego aquí el shape
exacto de los endpoints que faltan. Los archivos `.md` en el gitbook
deberían reutilizar estos ejemplos.

### `POST /payments/{id}/assign`

**Request body:**
```json
{
  "accountNumber": "17733420419010021326597",
  "expectedAmount": "1500.00"
}
```

**Response 200:**
```json
{
  "id": "69eb5cb36d073faa5c22b5d1",
  "status": "SETTLED",
  "accountNumber": "17733420419010021326597",
  "totalAmount": "1500.00",
  "currency": "ARS",
  "settledAt": "2026-04-24T13:09:24Z",
  "customer": { "firstName": "...", "documentNumber": "..." }
}
```

**Errores:**
- `404` si el payment no existe o no pertenece al caller.
- `409` si el payment no está en `CREATED` (estado válido para asignar).

### `POST /payments/{id}/request-review`

**Request body:**
```json
{
  "reason": "High-value deposit flagged by ops",
  "force": true
}
```

**Response 200:** tx completa con `status: REQUIRES_REVIEW` + `documentationStatus: PENDING_UPLOAD`.

### `POST /payments/{id}/documents`

**Request body:**
```json
{
  "type": "kyc",
  "url": "https://s3.amazonaws.com/bucket/path/doc.pdf",
  "contentType": "application/pdf"
}
```

**Tipos aceptados:** `kyc`, `source_of_funds`, `id_front`, `id_back`, `selfie`.

**Response 200:** tx con `documents: [{ type, url, uploadedAt }]` + `documentationStatus: UPLOADED`.

### `POST /payments/{id}/documents/presign`

**Request body:**
```json
{
  "type": "kyc",
  "contentType": "application/pdf"
}
```

**Response 200:**
```json
{
  "uploadUrl": "https://s3.amazonaws.com/...&X-Amz-Signature=...",
  "expiresIn": 900,
  "url": "https://cdn.conomy.../docs/kyc/abc.pdf"
}
```

### `POST /payments/{id}/resolve-review`

**Request body (APPROVED):**
```json
{ "decision": "APPROVED" }
```

**Request body (REJECTED):**
```json
{
  "decision": "REJECTED",
  "rejectionReason": "Document illegible"
}
```

**Response 200 (APPROVED):** tx vuelve a `CAPTURED` (o al estado que correspondía antes del review), `reviewDecision: APPROVED`, `reviewedAt`, `documentationStatus: APPROVED`.

**Response 200 (REJECTED):** parent queda `FAILED` con `reviewDecision: REJECTED`, `rejectionReason`, `documentationStatus: REJECTED`. Se crea automáticamente un **child REFUND** (`type: REFUND`, `parentPaymentId: <id>`, `status: RECEIVED`) que el PSP resolverá vía webhook.

### `POST /payments/{id}/mark-unsettled`

**Request body:**
```json
{ "reason": "Reconciliation mismatch on bank statement" }
```

**Response 200:** tx `UNSETTLED` + webhook `payment.unsettled` disparado.

**Restricciones:**
- Solo acepta tx en `RECEIVED`.
- Si el deposit estaba unassigned, el escrow
  (`pendingAssignmentBalance`) se revierte.

### `GET /payments/unassigned`

**Query params:** `clientId` (requerido), `expiresWithin` (`6h|24h|48h`), `amountMin`, `amountMax`, `search`, `limit` (default 50, max 500), `offset`.

**Response 200:**
```json
{
  "total": 2,
  "totalAmount": "2200.00",
  "currency": "ARS",
  "deposits": [
    {
      "paymentId": "69eb5cb36d073faa5c22b5d1",
      "originante": {
        "firstName": "Juan",
        "lastName": "Perez",
        "documentNumber": "12345678",
        "documentType": "DNI"
      },
      "amount": "1100.00",
      "currency": "ARS",
      "depositedAt": "2026-04-24T12:06:11Z",
      "expiresAt": "2026-04-26T12:06:11Z",
      "providerReference": "bm_abc-123"
    }
  ]
}
```

### `GET /accounts/unassigned`

**Query params:** `clientId` (requerido).

**Response 200:**
```json
{
  "clientId": "69b30cbe6fb95a7a087ad547",
  "totalAmount": "15000.00",
  "currency": "ARS",
  "count": 3,
  "urgent": [
    {
      "paymentId": "69e25246baa9fd9b463d6baf",
      "originanteName": "Juan Perez",
      "amount": "7500.00",
      "currency": "ARS",
      "expiresAt": "2026-04-18T15:31:16Z"
    }
  ]
}
```

### `POST /customers/{id}/documents/{index}/approve` y `/reject`

Operator action — aprueba o rechaza el documento en `customer.documents[index]`. Body vacío en `approve`, `{ rejectionReason: string }` en `reject`.

**Response 200:** customer completo con `documents[index].status` actualizado.

---

## 6. Shape actualizada del webhook payload

Para el schema del webhook callback (el POST que va al `webhookUrl` del
cliente):

```json
{
  "eventType": "payment.settled",
  "timestamp": "2026-04-24T13:09:24Z",
  "transaction": {
    "id": "69eb6b84bfdebb4e8af09577",
    "externalId": "bm_04110c3a-1390-4e9d-865c-91d1e7def194",
    "status": "SETTLED",
    "type": "TOPUP_ACCOUNT",
    "totalAmount": "1100.00",
    "currency": "ARS",
    "accountNumber": "17733420419010021326597",
    "parentPaymentId": null,
    "relatedPaymentId": null,
    "customerId": "69e25243baa9fd9b463d6bac",
    "settledAt": "2026-04-24T13:09:24Z",
    "expiresAt": "2026-04-26T13:09:24Z",
    "description": "CVU deposit",
    "origins": [
      {
        "type": "CVU",
        "cvu": {
          "code": "0000053600000040577340",
          "customer": { "firstName": "...", "documentNumber": "..." }
        }
      }
    ],
    "destinations": [
      { "type": "ACCOUNT", "accountNumber": "17733420419010021326597" }
    ],
    "originator": {
      "firstName": "Juan",
      "lastName": "Perez",
      "documentNumber": "12345678",
      "documentType": "DNI",
      "bankAccount": "0170...1234",
      "email": "juan@example.com"
    }
  }
}
```

**Notas importantes (leer si escribes la doc):**

1. `externalId` **NO lleva prefix de provider**. El backend almacena
   `koywe:bm_abc` pero el response al cliente es solo `bm_abc`. Lo
   mismo para `transactionExternalId`.
2. `description` **no menciona provider** — ya fue sanitized por el
   presenter + middleware.
3. `origins[].cvu` solo tiene `code` y opcionalmente `customer`. Los
   campos `provider`, `mode`, `trackingId`, `providerSpecificData`
   **NO existen** en el response (el `ProviderScrub` middleware los
   strippea en el último byte antes de enviar).
4. `originator` viene poblado en los CVU deposits que se auto-crean
   (cuando el PSP webhook trae datos del emisor). Puede estar ausente
   si el depósito fue generado desde un `payment-attempt` previo con
   datos distintos.
5. El `eventType` actual es `payment.settled`, `payment.expired`,
   `payment.unsettled`, `payment.requiresReview`, `payment.reviewApproved`,
   `payment.reviewRejected`, `payment.reviewResolved`. El legacy
   `transaction.status_changed` se sigue firing por compatibilidad
   pero nuevos integrations deberían usar los específicos.

---

## 7. Enforcement técnico de provider-visibility (para que sepas lo que hay)

Por si te preguntan por qué la doc no puede mostrar "vitawallet":

El backend lo enforza en **3 capas** (defense-in-depth):

1. **Presenters** (primary): `checkout-saas/api/presenter/http/flattenFeesAndExchangesForClient.go` + `switch-saas/api/presenter/adaptTransactionResponse.go`.
2. **`ProviderScrub` middleware** (last-line safety net): en `switch-saas`, `checkout-saas`, `settlement-saas`, `users-composite-saas`. Walk recursivo del JSON de respuesta, borra `cvu.{provider,mode,trackingId,providerSpecificData}`, regex-replace de `\b(koywe|vitawallet|perc)\b` → `CVU`.
3. **Errores** (`crypto/entity/error.go`): Los strings de error user-facing son genéricos ("Unable to process transaction", "Unable to compute transaction quote", etc.). Internal type names mantienen el nombre del PSP para diagnóstico de ops.

Policy doc: `checkout-saas/docs/payments/provider-visibility.md`.

---

## 8. Propuesta de ejecución para vos, Felipe

1. **Mergear los 2 PRs** en orden (`deposit-flow-generic-english` → `webhook-originator`).
2. **Crear 1 PR nuevo** con el rewrite del OpenAPI (sección 4.1). Este es el más grande — unas 20 rutas a agregar + 3 a sacar + ~10 schemas a actualizar. Lo puedo armar yo si querés, solo dame la confirmación del scope.
3. **Completar** `review-flow.md` con los ejemplos de la sección 5 (request-review / documents / resolve-review).
4. **Crear** `mark-unsettled.md` (sección 4.3).
5. **Review pass final** con este doc en mano: grep `koywe\|vitawallet\|perc\|VitaWallet` en el repo del gitbook → deberían salir 0 matches en todo lo público.

Si querés que yo haga cualquiera de estos pasos, abrime el ticket y lo
laburo. Los PRs abiertos (1 y 2) yo no los mergeo porque son tuyos para
revisar, pero todo lo demás lo podemos atacar en una sesión.

---

## Anexo A — Comandos útiles para verificar en vivo

```bash
# Listar todos los endpoints del API Gateway prod
aws apigateway get-resources --rest-api-id e3b7brji1h --region us-east-1 --limit 500 \
  --query 'items[?resourceMethods!=null].[path,resourceMethods]' --output json \
  | jq -r '.[] | .[0] as $p | .[1] | keys[] | "\(.) \($p)"' | sort -u

# Ver las rutas reales del handler de checkout-saas en prod
(cd ../checkout-saas && git checkout conomy-saas-main && \
  grep -n 'Handle(' api/handler/httpCalls/router.go)

# Probar que una respuesta no leakea provider
aws lambda invoke --region us-east-1 \
  --function-name agent-query-readonly-prod \
  --cli-binary-format raw-in-base64-out \
  --payload "$(jq -n --arg t "$TOKEN" '{action:"transactions.enrich",environment:"prod",authToken:$t,params:{id:"69eb6b84bfdebb4e8af09577"}}')" \
  /tmp/r.json && cat /tmp/r.json | jq .
```

## Anexo B — Commits relevantes (2026-04-24)

Para rastrear el contexto de los cambios:

| Repo | Commit | Qué hace |
|---|---|---|
| `checkout-saas` | `a138e30` | ProviderScrub middleware + wire |
| `checkout-saas` | `b3161e3` | strip provider de description / /deposits/pending |
| `checkout-saas` | `231577a` | FlattenFeesAndExchangesForClient presenter sanitize |
| `checkout-saas` | `d6f692b` | `/deposits/pending` + `/balances/unassigned` alias restore + TOPUP_ACCOUNT filter |
| `checkout-saas` | `789cbc6` | feat cvu.autoAssignAccount rule |
| `switch-saas` | `6e25a57` | adaptTransactionResponse presenter sanitize |
| `switch-saas` | `fb13ef7` → `0eb0c3d` | ProviderScrub middleware (v1→v2 bufferingWriter negroni.ResponseWriter fix) |
| `switch-saas` | `c19998e` | genericize cvuProvider/refundProvider error strings |
| `settlement-saas` | `eb04e99` | ProviderScrub middleware |
| `users-composite-saas` | `304a78f` | ProviderScrub middleware |
| `crypto` | `df1c3ffc` | generic error messages |
| `rules` | `5ae6b93` | RULES.md config-only convention |
| `aws/lambda/agent-rules-admin` | `6f997be` | `validateRuleDoc` guard |

---

*Este documento se generó semi-automáticamente en la sesión del 2026-04-24. Si algo no cuadra con lo que hay en el código, el código manda.*
