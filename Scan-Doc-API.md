# ScanDoc API – Monri SDK

Validate and extract credit card data via the **ScanDoc APIs** in the **Monri SDK**.

**Minimum iOS version:** iOS 12

---

## Overview

The SDK has integrated API calls for validation and extraction of card images in real time.

---

## Configuration

Initialize with your provided credentials:

```swift
let scanDocApi = ScanDocApi(options: ScanDocApiOptions(
    scanDocApiBaseUrl: "REPLACE",
    userKey: "REPLACE",
    subClient: "REPLACE",
    acceptTermsAndConditions: true
))
```

| Parameter | Description |
|---|---|
| `scanDocApiBaseUrl` | Backend base URL |
| `userKey` | API key |
| `subClient` | User-defined identifier |
| `acceptTermsAndConditions` | Must be `true` to enable image analysis |

Once initialized, you can call `validateScannedCard` or `extractScannedCard`.

---

## Validation

Capture at least **3 photos** and send them for validation.

```swift
public func validateScannedCard(
    scannedCardImages: [UIImage],
    validationSettings: ScanDocValidationConfiguration? = nil,
    _ callback: @escaping (Result<ScanDocValidationResponse, Error>) -> Void
)
```

Returns `ScanDocValidationResponse` on success, or `Error` on failure.

```swift
public struct ScanDocValidationResponse: Codable {
    public let transactionID, uploadedAt, productName: String?
    public let errors, warnings: [String]?
    public let status: Int?
    public let method, infoCode: String?
    public let analysisTime: Double?
    public let keypoints: [[Double]]?
    public let validated: Bool?
    public let index: Int?
    public let info: String?
}
```

| Field | Description |
|---|---|
| `transactionID` | Unique ID for this call |
| `validated` | Whether the image passed validation |
| `keypoints` | Document corner coordinates |
| `index` | Index of the best image (when multiple sent) |
| `infoCode` | Validation result code |
| `analysisTime` | Duration in milliseconds |
| `errors` / `warnings` | Issue descriptions |

---

## Extraction

Pass a single `UIImage` captured from the camera. No pre-processing needed — the SDK handles resizing and compression internally.

```swift
public func extractScannedCard(
    scannedCardImage: UIImage,
    extractionConfiguration: ScanDocExtractionConfiguration? = nil,
    _ callback: @escaping (Result<ScanDocExtractionResponse, Error>) -> Void
)
```

**Configuration options** (all optional):

| Parameter | Description |
|---|---|
| `imageCropped` | Set `true` if image is already cropped |
| `shouldReturnDocumentImage` | Return cropped card image in response |
| `skipImageSizeCheck` | Downgrade resolution errors to warnings |
| `canStoreImages` | Allow backend to store images |
| `dontUseValidation` | Set `false` to run a validation check before extraction |

Returns `ScanDocExtractionResponse` on success, or `Error` on failure.

```swift
public struct ScanDocExtractionResponse: Codable {
    public let transactionID, uploadedAt, productName: String?
    public let errors, warnings: [String]?
    public let status: Int?
    public let method, infoCode: String?
    public let analysisTime: Double?
    public let os, browser, device: String?
    public let data: DataClass?
    public let imageData: ImageData?
}
```

Response fields follow the same structure as `ScanDocValidationResponse`, with the addition of `data` (extracted card data) and `imageData` (cropped card image, if requested).

---

## Implementation Guide & Best Practices

The recommended approach is a continuous validation loop — keep validating until the camera is focused and the card is well-positioned, then trigger extraction automatically.

### Flow Overview

1. **Start the camera** and launch a timer that fires every **10ms**. On each tick:
   - Capture a **validation frame** at 384×384
   - Capture a **full frame** at native video resolution
   - Send the validation frame to `/validation/` along with the current `BlurValues` list (blur values collected from previous responses)

2. **Handle the validation response** based on `infoCode`:

| `infoCode` | Meaning | Action |
|---|---|---|
| `1009` | Waiting for camera to focus | Continue validating. If `detectedBlurValue` is present, append it to your local `BlurValues` list (keep the last 7–10 values). If absent, reset `BlurValues` to empty. |
| `1000` | Validated | Immediately call `/extraction/` with the full-resolution frame captured at the same moment. |
| Other | Positioning issue | Optionally show the `info` message to guide the user, then continue validating. See the [full list of info codes](https://scandoc.readme.io/reference/validation-info-codes-copy). |

### Key Notes

- Always capture the full-resolution frame **at the same tick** as the validation frame so they are temporally in sync when you pass the full frame to extraction.
- The minimum recommended resolution for extraction is **1280×720**.
- Keep `BlurValues` as a rolling window of the last **7–10** values — this gives the backend enough context to detect focus improvement over time.

---

## Resources

- [Anti-blur procedure](https://scandoc.readme.io/reference/anti-blur-procedure-copy)
- [Official ScanDoc docs](https://scandoc.readme.io/reference/)
- Example implementation on Monri SDK GitHub
