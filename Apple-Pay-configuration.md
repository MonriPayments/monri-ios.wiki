## Requirements
- Minimum **iOS 12** version

---

## Overview
There are two ways to use **Apple Pay** with Monri:

1. **Customised button** – you integrate the button in your view, while the SDK handles data processing.  
2. **Predefined view** – both the UI and data handling are managed entirely by the SDK.

---

## Project Setup
To enable Apple Pay support:

1. Add **ApplePay capability** in the **Signing & Capabilities** tab in your XCode project.  
2. This capability requires a **merchantID**:
   - Created on the [Apple Developer site](https://developer.apple.com/account/resources/identifiers/list/merchantId).  
   - The **merchantID** and **ApplePay capability** must be added to the **AppID** on the Apple Developer site.  
3. The **merchantID** must also be configured on the backend – contact your administrator for details.

---

## Implementation

### 1. Integrate the Button Yourself
This approach lets developers place the button on screen independently and allows customisation.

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
            merchantID: "merchant.monri.skunca.karolina"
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
The button automatically triggers the Apple Pay dialog and processes data. Once the payment finishes, `ApplePayDelegate` is called:

```swift
func onApplePaymentFinished(
    pkPaymentAuthorizationResult: PKPaymentAuthorizationResult,
    confirmPaymentResultResponse: Monri.ConfirmPaymentResponse?
) {
    self.alert("Apple pay result: \(pkPaymentAuthorizationResult.status) \n ConfirmPaymentResult: \(String(describing: confirmPaymentResultResponse?.status))")
}
```

- The **first result** is the Apple Pay system result (setup correctness).  
- The **second result** is Monri’s `confirmPayment` response (backend confirmation).  

---

### 2. Predefined Confirm Payment View
This approach is simpler: the SDK handles **all views and logic**.

#### Key Differences:
- `MonriApiOptions` **must have `merchantID` defined**:
  ```swift
  MonriApiOptions(
      authenticityToken: authenticityToken,
      developmentMode: true,
      merchantID: "merchant.monri.skunca.karolina"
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

With this, you can choose between full control (custom button) or simplicity (predefined confirm payment view).  
