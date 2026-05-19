# Monri iOS SDK – Customers API

The Customers API lets you securely store customer profiles and the **payment methods (cards)** associated with them, so the same customer can pay with one tap on future visits without re-entering card details.

The main reason most apps integrate this API is **saved cards** ("Pay with the card ending in •••• 1111"). This guide is structured around that lifecycle: how to save a card the first time, how to list a customer's saved cards, and how to charge a saved card later. The rest of the customer CRUD endpoints (update, delete, retrieve, list) are documented at the end as a reference.

---

## Saved-card lifecycle at a glance

```
┌───────────────┐    ┌──────────────────┐    ┌─────────────────────┐
│ Create        │    │ First payment    │    │ Future payments     │
│ customer once │ →  │ with             │ →  │ with                │
│ (or reuse)    │    │ Card(            │    │ SavedCard(          │
│               │    │   tokenizePan:   │    │   panToken: ...     │
│ uuid          │    │   true) +        │    │ )                   │
│               │    │ customerUuid     │    │                     │
└───────────────┘    └──────────────────┘    └─────────────────────┘
        ▲                     │                       ▲
        │                     ▼                       │
        │            ┌─────────────────────┐          │
        │            │ Customer payment    │          │
        └───────────┤  methods endpoint    ├──────────┘
                     │ returns the panToken │
                     └─────────────────────┘
```

---

## Requirements

- iOS app integrating the [Monri iOS SDK](https://github.com/MonriPayments/monri-ios)
- A backend able to obtain a Monri **access token** (OAuth `client_credentials`) and forward it to the app
- From the Monri merchant dashboard:
  - `authenticity_token` (used as OAuth `client_id`)
  - `merchant_key` (used as OAuth `client_secret`)

---

## Step 0 — Get an access token (backend)

Every Customers API call needs a short-lived OAuth access token. The token **must be issued on your backend** — `merchant_key` is a server-side secret and must never be shipped in the app binary.

### Endpoint

```
POST <base_url>/v2/oauth
```

| Environment | base_url |
|---|---|
| TEST | `https://ipgtest.monri.com` |
| PROD | `https://ipg.monri.com` |

### Request body

```json
{
  "client_id":     "<authenticity_token>",
  "client_secret": "<merchant_key>",
  "scopes":        ["customers", "payment-methods"],
  "grant_type":    "client_credentials"
}
```

### Response

```json
{
  "access_token": "*********************",
  "token_type":   "Bearer",
  "expires_in":   900,
  "status":       "approved"
}
```

Forward `Bearer <access_token>` to the app over your own authenticated channel. The app uses it verbatim as the `accessToken` argument on every Customers API call.

> The token is short-lived (`expires_in` is in seconds — 900 = 15 minutes). Make sure the app can refresh it from the backend when it expires.

---

## Step 1 — ViewController setup

You only need one `MonriApi` instance. The `UIViewController` you pass in is used by the SDK to present any required UI.

```swift
import Monri

let authenticityToken = "available on merchant's dashboard"

lazy var monri: MonriApi = {
    [unowned self] in
    return MonriApi(
        self.navigationController!,
        options: MonriApiOptions(
            authenticityToken: authenticityToken,
            developmentMode: true // false for production
        )
    )
}()
```

All Customers API calls go through `monri.customers()`, which returns a `CustomerApi` (`Monri/Classes/CustomerApi.swift`).

---

## Step 2 — Create (or reuse) a customer

To create a customer you need:

- a `Bearer` access token from Step 0
- a `CustomerData` describing the buyer

```swift
let accessToken = "Bearer *********************" // from your backend

let customerData = CustomerData(
    merchantCustomerUuid: "OPTIONAL_YOUR_OWN_UUID", // your own ID for this customer (optional)
    description: "VIP customer",
    email:    "buyer@example.com",
    name:     "Jane Doe",
    phone:    "00387000111",
    metadata: ["loyaltyTier": "gold"],
    zipCode:  "71000",
    city:     "Sarajevo",
    address:  "Džemala Bijedića 2",
    country:  "BA"
)

let params = CreateCustomerParams(accessToken: accessToken, customerData: customerData)

monri.customers().create(params) { (result: CustomerResult) in
    switch result {
    case .result(let customer):
        // Persist customer.uuid — you'll need it for every saved-card operation
        let customerUuid = customer.uuid
        print("Customer created: \(customerUuid ?? "nil")")
    case .error(let error):
        print("Failed to create customer: \(error)")
    }
}
```

What you get back is a `Customer` (`Monri/Classes/Customer.swift`). The field that matters for everything else in this guide is **`customer.uuid`** — that's the Monri-side identifier you need for saving and charging cards.

> **Tip:** if you already track customers on your own backend, pass your own ID in `merchantCustomerUuid` and you can later look up the Monri `Customer` via [Retrieve a customer via merchant UUID](#retrieve-a-customer-via-merchant-uuid) instead of persisting `customer.uuid` separately.

---

## Step 3 — Save a card on the first payment

A card is saved against a customer by combining **two flags** in a single `confirmPayment` call:

1. On the `Card`, set `tokenizePan: true`.
2. In `CustomerParams`, set `customerUuid` to the UUID from Step 2.

```swift
let card = Card(
    number:      "4111 1111 1111 1111",
    cvc:         "123",
    expMonth:    10,
    expYear:     2031,
    tokenizePan: true              // ← save this card for future use
).toPaymentMethodParams()

let customerParams = CustomerParams(
    customerUuid: customerUuid,    // ← attach the saved card to this customer
    email:        "buyer@example.com",
    fullName:     "Jane Doe",
    address:      "Address",
    city:         "Sarajevo",
    zip:          "71000",
    phone:        "+38761000111",
    country:      "BA"
)

let confirmPaymentParams = ConfirmPaymentParams(
    paymentId:     clientSecret,   // from your backend's payment/new call
    paymentMethod: card,
    transaction:   TransactionParams.create()
        .set(customerParams: customerParams)
        .set("order_info", "iOS SDK payment session")
)

monri.confirmPayment(confirmPaymentParams) { result in
    switch result {
    case .result(let r):
        // r.panToken contains the saved card's token on success
        print("Charged & saved. panToken = \(r.panToken ?? "nil")")
    case .declined(let d): print("Declined: \(d.status)")
    case .pending:         print("Pending")
    case .error(let e):    print("Error: \(e)")
    }
}
```

Once this call succeeds:

- The transaction is captured (just like any normal payment).
- A new payment method is **persisted server-side** under `customerUuid`.
- The `panToken` is returned both on `PaymentResult.panToken` and via the customer's payment-methods endpoint (Step 4).

> **Note:** without `customerUuid` in `CustomerParams`, `tokenizePan: true` will still tokenise the card, but the token will not be attached to any customer profile and cannot be retrieved later via this API.

> **`add_payment_method` scenario** — if you want to save a card **without charging the customer**, your backend's `payment/new` call should pass `scenario: "add_payment_method"`. The iOS flow is otherwise identical to the snippet above. See [Payment API Integration](./PaymentApiIntegration.md).

---

## Step 4 — List the customer's saved cards

To show a "Pay with •••• 1111" picker, list the customer's saved payment methods.

```swift
let request = CustomerPaymentMethodParams(
    customerUuid: customerUuid,
    limit: 20,
    offset: 0,
    accessToken: accessToken
)

monri.customers().paymentMethods(request) { result in
    switch result {
    case .result(let response):
        for pm in response.customerPaymentMethod {
            print("\(pm.maskedPan ?? "") exp \(pm.expirationDate ?? "") expired=\(pm.expired ?? false)")
            // pm.token is the panToken you'll use to charge this card
        }
    case .error(let error):
        print("Failed to load saved cards: \(error)")
    }
}
```

Each item is a `CustomerPaymentMethod` (`Monri/Classes/CustomerPaymentMethod.swift`):

| Property | Type | Description |
|---|---|---|
| `token` | `String?` | The **`panToken`** to pass to `SavedCard` when charging this card again |
| `maskedPan` | `String?` | e.g. `411111-xxx-xxx-1111` — safe to display |
| `expirationDate` | `String?` | Card expiry as returned by the server |
| `expired` | `Bool?` | `true` if the card is past its expiry — filter these out of your UI |
| `id` | `String?` | Server-side payment-method identifier |
| `keepUntil` | `String?` | When Monri will purge this saved card |
| `status`, `createdAt`, `updatedAt`, `customerUuid` | `String?` | Diagnostics / bookkeeping |

> **Pagination:** `limit` and `offset` are `UInt32`. For most apps `limit: 20, offset: 0` is enough; bump them only if you allow customers to save many cards.

---

## Step 5 — Charge a saved card

For repeat payments use `SavedCard`. You need:

1. A fresh `clientSecret` from your backend's `payment/new` call (every charge starts a new payment).
2. The `panToken` from Step 4 (`CustomerPaymentMethod.token`).
3. Optionally the CVC (depending on your acquirer's rules — most require it for cardholder-present transactions).

```swift
let savedCard = SavedCard(
    panToken: customerPaymentMethod.token!,
    cvc:      "123"   // optional but usually required for CIT
).toPaymentMethodParams()

let customerParams = CustomerParams(
    customerUuid: customerUuid,
    email:        "buyer@example.com",
    fullName:     "Jane Doe",
    address:      "Address",
    city:         "Sarajevo",
    zip:          "71000",
    phone:        "+38761000111",
    country:      "BA"
)

let confirmPaymentParams = ConfirmPaymentParams(
    paymentId:     clientSecret,
    paymentMethod: savedCard,
    transaction:   TransactionParams.create()
        .set(customerParams: customerParams)
        .set("order_info", "iOS SDK payment session")
)

monri.confirmPayment(confirmPaymentParams) { result in
    switch result {
    case .result(let r):    print("Charged saved card: \(r.status)")
    case .declined(let d):  print("Declined: \(d.status)")
    case .pending:          print("Pending")
    case .error(let e):     print("Error: \(e)")
    }
}
```

The 3-D Secure flow (if required by the issuer) is handled by the SDK automatically — same as for a brand-new card.

---

## Other customer operations

These are the rest of the `monri.customers()` surface. They use the same access-token / callback pattern as Step 2.

### Update a customer

Only the fields you provide on `CustomerData` are sent — pass `nil` (the default for each parameter) for anything you don't want to change.

```swift
let updates = CustomerData(
    description: "new description",
    email:       "buyer.updated@example.com",
    name:        "Jane Doe Updated",
    phone:       "00387000111"
)

let request = UpdateCustomerParams(
    customerData: updates,
    customerUuid: customerUuid,
    accessToken:  accessToken
)

monri.customers().update(request) { (result: CustomerResult) in
    switch result {
    case .result(let customer): print("Updated: \(customer.email ?? "nil")")
    case .error(let error):     print("Update failed: \(error)")
    }
}
```

### Delete a customer

```swift
let request = DeleteCustomerParams(
    customerUuid: customerUuid,
    accessToken:  accessToken
)

monri.customers().delete(request) { result in
    switch result {
    case .result(let response): print("Deleted = \(response.deleted)")
    case .error(let error):     print("Delete failed: \(error)")
    }
}
```

`DeleteCustomerResponse` exposes `status`, `uuid`, and `deleted: Bool`.

### Retrieve a customer

```swift
let request = RetrieveCustomerParams(
    accessToken:  accessToken,
    customerUuid: customerUuid
)

monri.customers().get(request) { (result: CustomerResult) in
    switch result {
    case .result(let customer): print("Got: \(customer.email ?? "nil")")
    case .error(let error):     print("Retrieve failed: \(error)")
    }
}
```

### Retrieve a customer via merchant UUID

Useful when your backend stores its own ID for the user and you want to look up the Monri `Customer` without persisting `customer.uuid` separately.

```swift
let request = RetrieveCustomerViaMerchantCustomerUuidParams(
    accessToken:          accessToken,
    merchantCustomerUuid: "YOUR_OWN_UUID"
)

monri.customers().getViaMerchantCustomerUuid(request) { (result: CustomerResult) in
    switch result {
    case .result(let customer): print("Got: \(customer.uuid ?? "nil")")
    case .error(let error):     print("Retrieve failed: \(error)")
    }
}
```

### Retrieve all customers

```swift
monri.customers().all(accessToken) { result in
    switch result {
    case .result(let merchantCustomers):
        print("Status: \(merchantCustomers.status)")
        for customer in merchantCustomers.customerResponseArray {
            print("- \(customer.email ?? "nil") (\(customer.uuid ?? "nil"))")
        }
    case .error(let error):
        print("List failed: \(error)")
    }
}
```

---

## Reference – `CustomerData` fields

| Swift property | JSON field | Type | Notes |
|---|---|---|---|
| `merchantCustomerUuid` | `merchant_customer_id` | `String?` | Your own ID for the customer — set once at create time |
| `description` | `description` | `String?` | Free-form |
| `email` | `email` | `String?` | |
| `name` | `name` | `String?` | |
| `phone` | `phone` | `String?` | |
| `metadata` | `metadata` | `[String: String]?` | Arbitrary key/value bag (strings only) |
| `zipCode` | `zip_code` | `String?` | |
| `city` | `city` | `String?` | |
| `address` | `address` | `String?` | |
| `country` | `country` | `String?` | [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1) |

---

## Error handling

Every Customers API result is a Swift enum with a `.result(...)` and a `.error(CustomerApiError)` case (`Monri/Classes/CustomerApiError.swift`):

```swift
public enum CustomerApiError: Error {
    case requestFailed(String)
    case customerFailed
    case jsonParsingError(String)
    case unknownError(Error)
}
```

Common causes:

| Error | Likely cause | Action |
|---|---|---|
| `requestFailed` | HTTP / network error; expired or invalid access token | Refresh the access token from your backend and retry |
| `jsonParsingError` | Unexpected response shape | Surface to logging; usually a backend / SDK version mismatch |
| `customerFailed` | Server rejected the operation | Inspect message; verify required fields |
| `unknownError` | Underlying Swift `Error` | Inspect the wrapped error |

---

## End-to-end summary

The "saved cards" feature comes down to four SDK calls in this order:

1. `monri.customers().create(...)` — once per customer, persist `customer.uuid`.
2. `monri.confirmPayment(...)` with `Card(... tokenizePan: true)` + `CustomerParams.customerUuid` — first payment, card gets saved.
3. `monri.customers().paymentMethods(...)` — list saved cards to build a picker.
4. `monri.confirmPayment(...)` with `SavedCard(panToken: token, cvc: ...)` — charge the chosen saved card.

Everything else in this document is supporting CRUD around that core flow.
