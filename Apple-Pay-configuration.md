# Apple Pay Integration

## Requirements
- Minimum **iOS 12** version
- Apple Developer Program membership (paid)
- A **Merchant ID** registered with Apple and configured with Monri
- A device that supports Apple Pay (real device required for full end-to-end testing — the simulator can present the sheet but cannot complete a real transaction)

---

## Overview
There are two ways to use **Apple Pay** with Monri:

1. **Customised button** – you integrate the button in your view, while the SDK handles data processing.
2. **Predefined view** – both the UI and data handling are managed entirely by the SDK.

---

## Project Setup

Setting up Apple Pay involves three sides: **Apple Developer Portal**, **your Xcode project**, and the **Monri backend**.

### 1. Create the Merchant ID on the Apple Developer Portal

1. Sign in to the [Apple Developer site](https://developer.apple.com/account/resources/identifiers/list/merchantId).
2. Go to **Certificates, Identifiers & Profiles → Identifiers**.
3. Click the **+** button, choose **Merchant IDs**, and continue.
4. Provide a **Description** (shown only inside your developer account) and an **Identifier** in reverse-DNS form, prefixed with `merchant.` — for example:

   ```
   merchant.com.yourcompany.yourapp
   ```

   Once created, the Merchant ID **cannot be renamed**.

### 2. Configure Apple Pay on the Merchant ID (Payment Processing Certificate)

Apple uses a **Payment Processing Certificate** to encrypt payment data sent from the device. The certificate is bound to your Merchant ID and to a **Certificate Signing Request (CSR)** issued by your payment provider (Monri).

1. Contact Monri support / your account administrator and request a **CSR** for Apple Pay. Monri will provide a `.certSigningRequest` file. **Monri must hold the matching private key** in order to decrypt payments — never generate this CSR yourself.
2. In the Apple Developer portal, open your **Merchant ID → Apple Pay Payment Processing Certificate → Create Certificate**.
3. Answer **No** when asked whether you will process transactions exclusively in China.
4. Upload the CSR file provided by Monri.
5. Download the generated `.cer` file and send it back to Monri so it can be installed on the backend.
6. Repeat the process for the **sandbox** environment if Monri provides a separate CSR for testing.

For full Apple instructions, see: [Configure Apple Pay (Apple Developer Help)](https://developer.apple.com/help/account/capabilities/configure-apple-pay#create-a-payment-processing-certificate).

### 3. Enable the Apple Pay capability for your App ID

1. In **Identifiers**, open your app's **App ID**.
2. Enable the **Apple Pay Payment Processing** capability.
3. Click **Edit** and tick the **Merchant ID** you created above.
4. Save and regenerate any provisioning profiles that were previously downloaded.

### 4. Enable Apple Pay in Xcode

1. Open your project, select the app target, and go to **Signing & Capabilities**.
2. Click **+ Capability** and add **Apple Pay**.
3. Tick the same Merchant ID. Xcode will refresh the entitlements file and add `com.apple.developer.in-app-payments` containing your Merchant ID.

### 5. Configure the Merchant ID with Monri

The same Merchant ID must be registered on the Monri backend so that incoming Apple Pay payloads can be decrypted with the matching private key. Send your Merchant ID and the `.cer` file from step 2 to your Monri administrator.

---

## Implementation

### 1. Integrate the Button Yourself
This approach lets you place the button on screen independently and customise it.

#### Steps to Set Up the Payment Handler:
1. Create a payment.
2. Create **ConfirmPaymentParams** (with Apple Pay as the payment method).
3. Initialise **ApplePayHandler**.
4. Check if Apple Pay is available on the device.
5. Create the **Apple Pay button** with customisation options:
   - Button type
   - Button style
6. Add the button to your view.

#### Example:
```swift
var applePayHandler: ApplePayHandler?

func createApplePayHandler() {
    repository.createPayment { response in
        guard let response = response else { return }

        let customerParams: CustomerParams = CustomerParams(
            customerUuid: self.createdCustomer?.uuid,
            email: "tester+ios_sdk@monri.com",
            fullName: "Tester Testerovic",
            address: "Address",
            city: "Sarajevo",
            zip: "71000",
            phone: "+38761000111",
            country: "BA"
        )

        let confirmPaymentParams = ConfirmPaymentParams(
            paymentId: response.clientSecret,
            paymentMethod: ApplePayPayment(paymentProvider: ApplePayPayment.Provider.APPLE_PAY).toPaymentMethodParams(),
            transaction: TransactionParams.create()
                .set(customerParams: customerParams)
                .set("order_info", "iOS SDK payment session")
        )

        self.applePayHandler = ApplePayHandler(
            monriApi: self.monri.httpApi,
            applePayDelegate: self,
            merchantID: "merchant.com.yourcompany.yourapp"
        )

        if self.applePayHandler!.applePayStatus().canMakePayments {
            guard let applePayButton = self.applePayHandler!.createButton(
                paymentButtonType: .checkout,
                paymentButtonStyle: .black,
                confirmPaymentParams: confirmPaymentParams
            ) else { return }

            applePayButton.translatesAutoresizingMaskIntoConstraints = false
            self.view.addSubview(applePayButton)

            NSLayoutConstraint.activate([
                applePayButton.leadingAnchor.constraint(equalTo: self.view.leadingAnchor, constant: 15),
                applePayButton.trailingAnchor.constraint(equalTo: self.view.trailingAnchor, constant: -15),
                applePayButton.bottomAnchor.constraint(equalTo: self.view.safeAreaLayoutGuide.bottomAnchor, constant: -20),
                applePayButton.heightAnchor.constraint(equalToConstant: 50)
            ])
        }
    }
}
```

#### Handling the Result
The button automatically triggers the Apple Pay sheet and processes data. Once the payment finishes, `ApplePayDelegate` is called:

```swift
func onApplePaymentFinished(
    pkPaymentAuthorizationResult: PKPaymentAuthorizationResult,
    confirmPaymentResultResponse: Monri.ConfirmPaymentResponse?
) {
    self.alert("Apple Pay result: \(pkPaymentAuthorizationResult.status) \n ConfirmPaymentResult: \(String(describing: confirmPaymentResultResponse?.status))")
}
```

- The **first result** is the Apple Pay system result (sheet authorization status).
- The **second result** is Monri's `confirmPayment` response (backend confirmation).

---

### 2. Predefined Confirm Payment View
This approach is simpler: the SDK handles **all views and logic**.

#### Key Differences:
- `MonriApiOptions` **must have `merchantID` defined**:
  ```swift
  MonriApiOptions(
      authenticityToken: authenticityToken,
      developmentMode: true,
      merchantID: "merchant.com.yourcompany.yourapp"
  )
  ```
- Payment method must be `APPLE_PAY` (same as before).
- To start payment, call:
  ```swift
  monri.confirmPayment(confirmPaymentParams)
  ```

#### Example:
```swift
func createApplePayConfirmPayment() {
    repository.createPayment { response in
        guard let response = response else { return }

        let customerParams: CustomerParams = CustomerParams(
            customerUuid: self.createdCustomer?.uuid,
            email: "tester+ios_sdk@monri.com",
            fullName: "Tester Testerovic",
            address: "Address",
            city: "Sarajevo",
            zip: "71000",
            phone: "+38761000111",
            country: "BA"
        )

        let confirmPaymentParams = ConfirmPaymentParams(
            paymentId: response.clientSecret,
            paymentMethod: ApplePayPayment(paymentProvider: ApplePayPayment.Provider.APPLE_PAY).toPaymentMethodParams(),
            transaction: TransactionParams.create()
                .set(customerParams: customerParams)
                .set("order_info", "iOS SDK payment session")
        )

        self.monri.confirmPayment(confirmPaymentParams) { result in
            switch result {
            case .result(let r):
                self.alert("Transaction \(r.status)")
                print("\(r)")
            case .error(let e):
                self.alert("Transaction error \(e)")
                print("\(e)")
            case .declined(let d):
                self.alert("Transaction declined \(d.status)")
                print("\(d)")
            case .pending:
                self.alert("Transaction pending")
                print("trx pending")
            }
        }
    }
}
```

#### Default Button Customisation:
- `PKPaymentButtonType.checkout`
- `PKPaymentButtonStyle.black`

#### Customising the Button:
Pass customisation parameters into `confirmPayment`:
```swift
self.monri.confirmPayment(
    confirmPaymentParams,
    applePayCustomisation: (PKPaymentButtonType.contribute, PKPaymentButtonStyle.whiteOutline)
) { result in
    ...
}
```

---

## Testing with the Apple Pay Sandbox

Apple provides a **sandbox environment** where you can test the full Apple Pay flow with non-real payment cards. Two independent things have to be set up correctly to test end-to-end:

1. **Apple side** — a sandbox tester Apple ID is signed into the device and a sandbox card is added to Wallet. This is what makes Wallet return a **sandbox `PKPaymentToken`** instead of a live one.
2. **Monri side** — your app talks to Monri's **test backend** by setting `developmentMode: true` on `MonriApiOptions`. The `developmentMode` flag only selects the API host (test vs production); it does **not** switch Apple into sandbox mode. Monri's test backend is the one that holds the sandbox payment processing certificate and can decrypt the sandbox token.

If you mix the two — e.g. a sandbox card with `developmentMode: false`, or a real card with `developmentMode: true` — the payment will fail at decryption on the backend.

Full reference: [Apple Pay Sandbox Testing](https://developer.apple.com/apple-pay/sandbox-testing/).

### 1. Create a Sandbox Tester Account

1. Sign in to [App Store Connect](https://appstoreconnect.apple.com/) with your Apple Developer account.
2. Go to **Users and Access → Sandbox → Testers**.
3. Click **+** and fill in the form. Use an email address that you control but that has **never** been used with a real Apple ID.
4. Pick a region in which Apple Pay is supported.

### 2. Add a Test Card to the Tester's Wallet

1. On a real device, go to **Settings → Sign in to your iPhone** and sign in with the **sandbox tester** Apple ID. (Do **not** sign into iCloud — only sign into the Media & Purchases / App Store section if prompted.)
2. Open the **Wallet** app and add one of Apple's [sandbox test cards](https://developer.apple.com/apple-pay/sandbox-testing/) (Visa, Mastercard, Amex, etc.) defined at the bottom of the page. Use the card number, expiry, and CVV exactly as listed by Apple.
3. The card will appear in Wallet with a **"Sandbox"** label.

### 3. Run Your App

1. Build and run your app on the same device, signed in with the sandbox tester.
2. Make sure your `MonriApiOptions` has `developmentMode: true` so that requests are sent to Monri's test backend (`MonriConfig.TEST_ENV_HOST`).
3. Trigger the Apple Pay flow. The sheet should display the sandbox card. Authorise the payment with Face ID / Touch ID / passcode.
4. The transaction will be processed against Monri's test environment — no real charge is made.

### Tips & Common Pitfalls

- **Simulator vs device** — the iOS Simulator can show the Apple Pay sheet, but it cannot return a real `PKPaymentToken` that Monri can decrypt. Always test the full flow on a physical device.
- **Merchant ID mismatch** — the Merchant ID passed to `ApplePayHandler` (or `MonriApiOptions.merchantID`) must exactly match the one enabled in your app's **Signing & Capabilities** entitlements *and* the one configured on the Monri backend. A mismatch causes the sheet to fail to present, or the resulting token to be rejected during `confirmPayment`.
- **`developmentMode` only changes the Monri API host** — it does **not** flip Apple into sandbox. Whether the device returns a sandbox or live `PKPaymentToken` is decided by which Apple ID is signed into Wallet (sandbox tester vs real Apple ID) and which card is used. Pair sandbox cards with `developmentMode: true`, and real cards with `developmentMode: false`.
- **Sandbox vs production certificates** — Monri keeps separate payment processing certificates for the test and production backends. A production certificate cannot decrypt sandbox tokens and vice versa, so the `developmentMode` flag must match the type of card being used.
- **Region** — both your sandbox tester's region and your device region must be in a country where Apple Pay is supported.
- **Re-signing** — after enabling the Apple Pay capability or changing the Merchant ID, regenerate the provisioning profile and re-sign the build.

---

With this, you can choose between full control (custom button) or simplicity (predefined confirm payment view), and you have everything you need to set up your Merchant ID with Apple and Monri and test the integration end-to-end before going live.
