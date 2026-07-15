# Monri iOS SDK – Payment API Integration

Our iOS libraries let you easily accept mobile payments inside any iOS app.

Monri provides a Swift library for iOS that lets you submit payments from an iOS app without sending raw card data to your own servers. Card data is sent directly to Monri, where we either:

- confirm the payment, or
- convert the card data to a token for server-side use.

This guide covers the **simplified two-step flow** that we recommend for new integrations:

1. **On the merchant backend** — create a new payment and obtain a `client_secret`.
2. **In the iOS app** — confirm the created payment with the SDK using that `client_secret`.

Once the two endpoints are in place, the same SDK call confirms the payment regardless of payment method (new card, saved card, Apple Pay, or direct payment).

---

## Requirements

- iOS app integrating the [Monri iOS SDK](https://github.com/MonriPayments/monri-ios)
- A backend able to make outbound HTTPS calls
- From the Monri merchant dashboard:
  - `merchant_key`
  - `authenticity_token`
- (Optional) A publicly reachable HTTPS callback (WebHook) URL configured on the dashboard if you want server-side notifications when payments complete

---

## Step 1 — Create the payment on the merchant backend

This step is normally executed once you have enough information to create the customer's order (cart total, currency, etc.).

### Endpoint

```
POST <base_url>/v2/payment/new
```

| Environment | base_url |
|---|---|
| TEST | `https://ipgtest.monri.com` |
| PROD | `https://ipg.monri.com` |

> **Tip:** parametrise `merchant_key`, `authenticity_token` and `base_url` so they can be swapped when moving from test to production.

### Required fields

| Field | Length | Type | Description |
|---|---|---|---|
| `amount` | 1–11 | Integer | Amount in **minor units**, e.g. 10.24 USD → `1024` |
| `order_number` | 2–40 | String | Unique order identifier |
| `currency` | 3 | String | One of supported currencies (BAM, HRK, EUR, USD, CHF, …) |
| `transaction_type` | enum | String | `authorize` or `purchase` |
| `order_info` | 3–100 | String | Short description of the order |

### Optional fields

| Field | Length | Type | Description |
|---|---|---|---|
| `scenario` | enum | String | `charge` or `add_payment_method` |

- `charge` — charges the customer. Depending on `transaction_type` the amount is either reserved (`authorize`) or captured (`purchase`).
- `add_payment_method` — implements "Save card for future payments" without an immediate charge.

### Authentication

All requests are authenticated using a custom `Authorization` header:

```
Authorization: WP3-v2 <authenticity_token> <timestamp> <digest>
```

Where:

- `timestamp` is the current Unix timestamp (e.g. PHP's `time()`).
- `digest = sha512(merchant_key + timestamp + authenticity_token + body_as_string)`.

Example header:

```
Authorization: WP3-v2 abc...def 1585229134 314d32d1...0b49
```

### Response

| Field | Type | Description |
|---|---|---|
| `status` | String | `approved` or `declined` |
| `id` | String | Unique payment identifier on Monri's side. **Persist this** for tracking and debugging. |
| `client_secret` | String | The value to send back to the iOS app. The SDK uses it to confirm the payment. |

### Example (Swift, from the SDK example app)

The SDK example app contains a working reference implementation in [`Example/Monri/OrdersRepository.swift`](https://github.com/MonriPayments/monri-ios/blob/master/Example/Monri/OrdersRepository.swift). It uses [Alamofire](https://github.com/Alamofire/Alamofire) for the HTTP request and `CryptoKit` for the SHA-512 digest, and decodes the response into a small `NewPaymentResponse` model.

> **Important:** in production, this call **must run on your backend**, not in the app. `merchant_key` is a secret and must never be shipped in an iOS binary. The Swift example below is provided so you can run the example app end-to-end against the TEST environment without standing up a backend first; treat it as a reference for what the equivalent server-side request looks like.

`OrdersRepository.swift`:

```swift
import Foundation
import Alamofire
import CryptoKit
import Monri

public class OrdersRepository {

    public let authenticityToken: String
    private let key: String          // merchant_key – server-side secret
    private let merchantID: String

    public init(authenticityToken: String, key: String, merchantID: String) {
        self.authenticityToken = authenticityToken
        self.key = key
        self.merchantID = merchantID
    }

    var apiOptions: MonriApiOptions {
        MonriApiOptions(
            authenticityToken: authenticityToken,
            developmentMode: true,
            merchantID: merchantID
        )
    }

    public func createPayment(_ callback: @escaping (NewPaymentResponse?) -> Void) {
        let timestamp   = Int(Date().timeIntervalSince1970)
        let orderNumber = "random\(timestamp)"

        let parameters: [String: Any] = [
            "amount": 100,
            "order_number": orderNumber,
            "currency": "EUR",
            "transaction_type": "purchase",
            "order_info": "Create payment session order info",
            "scenario": "charge"
        ]

        guard let bodyData   = try? JSONSerialization.data(withJSONObject: parameters, options: []),
              let bodyString = String(data: bodyData, encoding: .utf8) else {
            callback(nil)
            return
        }

        // digest = sha512(merchant_key + timestamp + authenticity_token + body_as_string)
        let rawDigest = "\(key)\(timestamp)\(authenticityToken)\(bodyString)"
        let digest    = SHA512.hash(data: Data(rawDigest.utf8))
        let digestHex = digest.map { String(format: "%02x", $0) }.joined()

        let authorizationHeader = "WP3-v2 \(authenticityToken) \(timestamp) \(digestHex)"

        let headers: HTTPHeaders = [
            "Content-Type":  "application/json",
            "Authorization": authorizationHeader
        ]

        let url = "https://ipgtest.monri.com/v2/payment/new"

        AF.request(url,
                   method: .post,
                   parameters: parameters,
                   encoding: JSONEncoding.default,
                   headers: headers)
            .responseJSON { dataResponse in
                guard let data = dataResponse.data,
                      let json = (try? JSONSerialization.jsonObject(with: data, options: [])) as? [String: Any],
                      let response = NewPaymentResponse.fromJson(json) else {
                    callback(nil)
                    return
                }
                callback(response)
            }
    }
}
```

`NewPaymentResponse.swift` — the model used above:

```swift
import Foundation

public class NewPaymentResponse {
    public let clientSecret: String
    public let status: String

    public init(clientSecret: String, status: String) {
        self.clientSecret = clientSecret
        self.status = status
    }

    public static func fromJson(_ json: [String: Any]) -> NewPaymentResponse? {
        guard let clientSecret = json["client_secret"] as? String,
              let status       = json["status"] as? String else { return nil }
        return NewPaymentResponse(clientSecret: clientSecret, status: status)
    }
}
```

Usage from a view controller:

```swift
let repository = OrdersRepository(
    authenticityToken: "YOUR_AUTHENTICITY_TOKEN",
    key: "YOUR_MERCHANT_KEY",
    merchantID: "YOUR_APPLE_PAY_MERCHANT_ID"
)

repository.createPayment { response in
    guard let response = response else { return }
    let clientSecret = response.clientSecret
    // Hand `clientSecret` to Step 2 (confirmPayment)
}
```

Once you have the `client_secret`, hand it to Step 2 (`confirmPayment`) — that part of the flow is identical regardless of where `payment/new` was called from.

---

## Step 2 — Confirm the payment in the iOS app

This is the easiest path: a single SDK call (`monri.confirmPayment`) handles 3-D Secure, redirect flows, and everything in between, and reports the final state back via a callback.

### One-time setup

Create a single `MonriApi` instance per screen (or hold one in your coordinator). The `UIViewController` you pass in is used by the SDK to present any required UI (3DS challenges, redirect web view, Apple Pay sheet, etc.).

```swift
import Monri

lazy var monri: MonriApi = {
    [unowned self] in
    return MonriApi(
        self.navigationController!,
        options: MonriApiOptions(
            authenticityToken: "YOUR_AUTHENTICITY_TOKEN",
            developmentMode: true // false for production
        )
    )
}()
```

> `developmentMode` only switches which Monri host is used (`https://ipgtest.monri.com` vs `https://ipg.monri.com`). Use `true` when your backend is calling the TEST `payment/new` endpoint.

### The simplest possible flow (new card)

This is the same flow used by the example app's `confirmPayment` IBAction (`Example/Monri/ViewController.swift`):

```swift
@IBAction func payNow(_ sender: Any) {
    let card = Card(
        number: "4341 7920 0000 0044",
        cvc: "123",
        expMonth: 12,
        expYear: 2027
    )

    guard card.validateCard() else {
        alert("Card validation failed")
        return
    }

    repository.createPayment { [weak self] response in
        guard let self = self, let response = response else { return }

        let customerParams = CustomerParams(
            customerUuid: nil,
            email:    "buyer@example.com",
            fullName: "Jane Doe",
            address:  "Address",
            city:     "Sarajevo",
            zip:      "71000",
            phone:    "+38761000111",
            country:  "BA"
        )

        let params = ConfirmPaymentParams(
            paymentId: response.clientSecret,
            paymentMethod: card.toPaymentMethodParams(),
            transaction: TransactionParams.create()
                .set(customerParams: customerParams)
                .set("order_info", "iOS SDK payment session")
        )

        self.monri.confirmPayment(params) { result in
            switch result {
            case .result(let r):    self.alert("Transaction \(r.status)")
            case .declined(let d):  self.alert("Transaction declined \(d.status)")
            case .pending:          self.alert("Transaction pending")
            case .error(let e):     self.alert("Transaction error \(e)")
            }
        }
    }
}
```

That's it. Everything you need to confirm a payment is in those four objects:

| Object | What it carries |
|---|---|
| `Card` | The raw card data the user entered. Call `validateCard()` before submitting. |
| `CustomerParams` | Buyer details. |
| `TransactionParams` | Per-transaction overrides (e.g. `order_info`, customer fields). |
| `ConfirmPaymentParams` | Glues the above together with the `client_secret` from your backend. |

### Suggested checklist

1. Make sure you have a valid `client_secret` from your backend's `payment/new` call.
2. Create the `MonriApi` instance once (see "One-time setup").
3. Build the payment method (`Card`, `SavedCard`, `DirectPayment`, or `ApplePayPayment`) and call `.toPaymentMethodParams()` on it.
4. Build `CustomerParams` from collected buyer details.
5. Build `TransactionParams` from `customerParams` and override anything you want on top of what was sent in `payment/new`.
6. Build `ConfirmPaymentParams(paymentId: clientSecret, paymentMethod: …, transaction: …)`.
7. Call `monri.confirmPayment(params) { result in … }` and switch on the four cases.

> **Note:** values set in `TransactionParams` and `CustomerParams` will **override** the corresponding values sent in `payment/new`.

### CustomerParams reference

| Attribute | Length | Type | Description |
|---|---|---|---|
| `fullName` | 3–30 | String | Buyer's full name |
| `address`  | 3–100 | String | Buyer's address |
| `city`     | 3–30  | String | Buyer's city |
| `zip`      | 3–9   | String | Buyer's ZIP / postal code |
| `country`  | 2     | String | Buyer's country – [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1) |
| `phone`    | 3–30  | String | Buyer's phone |
| `email`    | 3–100 | String | Buyer's email |
| `customerUuid` | – | String? | Optional Monri customer UUID, when paying for a saved customer |

---

## BrowserInfo

Since version **2.3.4**, `ConfirmPaymentParams` accepts an optional fourth parameter — `browserInfo` — carrying device/browser data used for 3DS2 authentication. It is sent to the Payment API as `browser_info` inside the `transaction` object.

If you don't provide it, the SDK collects it automatically via `BrowserInfo.create()`, so **no code changes are required when upgrading**.

| Property | Type | Auto-collected default (`BrowserInfo.create()`) |
|---|---|---|
| `screenWidth` | `Int` | Screen native bounds width (px) |
| `screenHeight` | `Int` | Screen native bounds height (px) |
| `colorDepth` | `Int` | `24` |
| `userAgent` | `String` | `WKWebView` user agent |
| `timeZoneOffset` | `Int` | Device time zone offset from UTC, in minutes |
| `language` | `String` | Device locale language code |
| `javaEnabled` | `Bool` | `false` |
| `httpAccept` | `String` | `*/*` |
| `httpUserAgent` | `String` | `WKWebView` user agent |
| `httpAcceptLanguage` | `String` | Device locale language code |

### Usage

Default (recommended) — the SDK resolves everything for you:

```swift
let params = ConfirmPaymentParams(
    paymentId: response.clientSecret,
    paymentMethod: card.toPaymentMethodParams(),
    transaction: transactionParams
)
```

Providing your own values:

```swift
let browserInfo = BrowserInfo(
    screenWidth: 1170,
    screenHeight: 2532,
    colorDepth: 24,
    userAgent: "MyApp/1.0",
    timeZoneOffset: -60,
    language: "en",
    javaEnabled: false,
    httpAccept: "*/*",
    httpUserAgent: "MyApp/1.0",
    httpAcceptLanguage: "en"
)

let params = ConfirmPaymentParams(
    paymentId: response.clientSecret,
    paymentMethod: card.toPaymentMethodParams(),
    transaction: transactionParams,
    browserInfo: browserInfo
)
```
---

## Other payment methods

The integration is identical except for the `paymentMethod` you build. Construct the right payment method object and call `.toPaymentMethodParams()`.

### Saved card (PAN token)

Used to charge a card the user previously saved.

```swift
let savedCard = SavedCard(panToken: "c32b...bd02", cvc: "123")

let params = ConfirmPaymentParams(
    paymentId: response.clientSecret,
    paymentMethod: savedCard.toPaymentMethodParams(),
    transaction: TransactionParams.create().set(customerParams: customerParams)
)
monri.confirmPayment(params) { result in /* … */ }
```

### Direct payment (e.g. PayCek)

```swift
let direct = DirectPayment(paymentProvider: .PAY_CEK_HR)

let params = ConfirmPaymentParams(
    paymentId: response.clientSecret,
    paymentMethod: direct.toPaymentMethodParams(),
    transaction: TransactionParams.create().set(customerParams: customerParams)
)
monri.confirmPayment(params) { result in /* … */ }
```

### Apple Pay

See [Apple Pay Integration](./ApplePayIntegration.md) for the full setup. The confirm call is the same — only the payment method changes:

```swift
let applePay = ApplePayPayment(paymentProvider: .APPLE_PAY)

let params = ConfirmPaymentParams(
    paymentId: response.clientSecret,
    paymentMethod: applePay.toPaymentMethodParams(),
    transaction: TransactionParams.create().set(customerParams: customerParams)
)
monri.confirmPayment(params) { result in /* … */ }
```

---

## Handling the result

The callback delivers a single `ConfirmPaymentResult`:

| Case | When | What you typically do |
|---|---|---|
| `.result(PaymentResult)` | Payment finished. Inspect `r.status` (`approved`, `declined`, …) and `r.responseCode` / `r.responseMessage` for details. | Show success/failure UI; backend WebHook is the source of truth for fulfilment. |
| `.declined(ConfirmPaymentDeclined)` | Payment was declined; `clientSecret` is returned so you can retry. | Prompt the user to try a different card. |
| `.pending` | Asynchronous flow not yet finished. | Wait for the WebHook on your backend to deliver the final status. |
| `.error(PaymentResultError)` | Something went wrong (network / parsing / `merchantIdMissing`). | Log and surface a generic error. |

```swift
monri.confirmPayment(params) { result in
    switch result {
    case .result(let r):
        // r.status, r.amount, r.currency, r.orderNumber, r.responseCode, r.responseMessage
        print("Payment finished: \(r.status)")
    case .declined(let d):
        print("Declined: \(d.status), retry with clientSecret=\(d.clientSecret)")
    case .pending:
        print("Pending – waiting for backend callback")
    case .error(let e):
        print("Error: \(e)")
    }
}
```

> A full integration example is included in the SDK example project — see [`Example/Monri/ViewController.swift`](https://github.com/MonriPayments/monri-ios/blob/master/Example/Monri/ViewController.swift) (`confirmPayment` IBAction).

---

## Step 3 (recommended) — Receive the result on your backend (WebHook)

Although you can read the result inside the app via the callback, **the backend WebHook is the source of truth** for order fulfilment. The app may be killed before the result is delivered, network may drop, etc.

### Requirements for the callback URL

- Reachable over the public Internet
- HTTPS
- Configured on the merchant settings in the Monri dashboard (contact `support@monri.com` if you can't set it yourself)

### How it works

1. After Monri processes the transaction, we send a `POST` to your callback URL.
2. You **validate** the request (see below).
3. You update / fulfil the order.

### Example payload

```json
{
  "id": 214,
  "acquirer": "integration_acq",
  "order_number": "3159daf002e3809",
  "amount": 100,
  "currency": "HRK",
  "ch_full_name": "John Doe",
  "outgoing_amount": 100,
  "outgoing_currency": "HRK",
  "approval_code": "687042",
  "response_code": "0000",
  "response_message": "approved",
  "reference_number": "000003036888",
  "systan": "000214",
  "eci": "06",
  "xid": null,
  "acsv": null,
  "cc_type": "visa",
  "status": "approved",
  "created_at": "2020-03-26T11:09:17.959+01:00",
  "transaction_type": "purchase",
  "enrollment": "N",
  "authentication": null,
  "pan_token": null,
  "masked_pan": "411111-xxx-xxx-1111",
  "issuer": "xml-sim",
  "number_of_installments": null,
  "custom_params": "{a:b, c:d}"
}
```

### Headers

| Header | Value |
|---|---|
| `accept-encoding` | `gzip;q=1.0,deflate;q=0.6,identity;q=0.3` |
| `authorization` | `WP3-callback <digest>` |
| `http_authorization` | `WP3-callback <digest>` |
| `content-type` | `application/json` |
| `user-agent` | `Faraday v0.15.4` |
| `content-length` | `621` |
| `connection` | `keep-alive` |

### Validating the request

```
digest                     = sha512(merchant_key + raw_request_body)
authorization_header_value = "WP3-callback " + digest
```

To verify:

1. Confirm the schema is `WP3-callback`.
2. Extract the digest as the second part of the header.
3. Recompute `sha512(merchant_key + body)` and compare in constant time.
4. Reject the request if anything doesn't match.

---

## End-to-end summary

```
┌──────────────┐   payment/new    ┌──────────────┐
│   iOS app    │ ───────────────► │   Backend    │
│              │ ◄─────────────── │              │
└──────┬───────┘  client_secret   └──────┬───────┘
       │                                 │
       │ confirmPayment(params)          │
       ▼                                 │
┌──────────────┐                         │
│  Monri SDK   │ ──── 3DS / etc. ──┐     │
└──────┬───────┘                   │     │
       │ result/declined/          │     │
       │ pending/error             │     │
       ▼                           ▼     ▼
   Update UI                 ┌──────────────┐
                             │ Monri server │
                             └──────┬───────┘
                                    │ WebHook (POST)
                                    ▼
                             ┌──────────────┐
                             │   Backend    │
                             │ fulfils order │
                             └──────────────┘
```

If you only do the bare minimum, that's:

1. Implement `payment/new` on your backend.
2. Implement the WebHook receiver on your backend (validate the digest, mark the order paid).
3. In the app: build a `Card` (or `SavedCard` / `DirectPayment` / `ApplePayPayment`), wrap it in `ConfirmPaymentParams`, and call `monri.confirmPayment(params) { … }`.

That is enough to take a payment end-to-end, including 3-D Secure.
