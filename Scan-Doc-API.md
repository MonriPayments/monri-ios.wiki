You can now validate and extract data from credit cards using the **Scan
Doc APIs** exposed by the **Monri SDK**.

**Minimum iOS version:** iOS 12

------------------------------------------------------------------------

## Configuration

First initialize the API Options with data that was provided to you:

``` swift
let scanDocApi = ScanDocApi(options: ScanDocApiOptions(scanDocApiBaseUrl: "REPLACE", userKey: "REPLACE", subClient: "REPLACE", acceptTermsAndConditions: true))
```

### Parameters

-   **scanDocApiBaseUrl** -- backend base url\
-   **userKey** -- api key required by backend\
-   **subClient** -- user defined\
-   **acceptTermsAndConditions** -- set to true to enable using the
    ScanDocApi functionalities such as analysis of the images

With this initialized, you can call either `validateScannedCard` or
`extractScannedCard`.

------------------------------------------------------------------------

## Validate Extracted Card

This should be configured to take photo at least three times and send
for validation.

``` swift
public func validateScannedCard(
    scannedCardImages: [UIImage],
    validationSettings: ScanDocValidationConfiguration? = nil,
    _ callback: @escaping (Result<ScanDocValidationResponse, Error>) -> Void
)
```

The method accepts an array of `UIImage` objects and configuration which
is optional.\
If you do not configure it yourself, default values are used.\
By using the default configuration, you accept terms and conditions by
ScanDoc which includes analysis of the images.\
The images are not stored on the backend by default.

The result is `ScanDocValidationResponse` in case of success or `Error`
in case of failure.

``` swift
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

### Parameters

-   **transactionID** -- id of the validation call\
-   **uploadedAt** -- time of the request\
-   **productName** -- ScanApp version\
-   **errors** -- descriptions of errors that occurred\
-   **warnings** -- descriptions of warnings that occurred\
-   **status** -- response status code\
-   **method** -- specifies which method was called\
-   **infoCode** -- see list of possible validation info codes here\
-   **keypoints** -- list of coordinates indicating document corners\
-   **detectedBlurValue** -- values representing detected bluriness on
    the image\
-   **validated** -- if image was successfully validated\
-   **analysisTime** -- analysis duration in miliseconds\
-   **index** -- returns index of best image, if multiple images were
    sent\
-   **info** -- additional info

------------------------------------------------------------------------

## Extraction

The extract method requires an `UIImage` that was taken with the camera:

``` swift
public func extractScannedCard(
    scannedCardImage: UIImage,
    extractionConfiguration: ScanDocExtractionConfiguration? = nil,
    _ callback: @escaping (Result<ScanDocExtractionResponse, Error>) -> Void
)
```

The method accepts an image and configuration which is optional.\
If you do not configure it yourself, default values are used.\
By using the default configuration, you accept terms and conditions by
ScanDoc which includes analysis of the images.\
The images are not stored on the backend by default.

You do not need to do image manipulation, such as resizing or
compression, this is done internally in the Monri SDK.

### Extraction Configuration Parameters

-   **imageCropped** -- whether the image being sent is already cropped\
-   **shouldReturnDocumentImage** -- whether the cropped image of the
    card should be returned\
-   **skipImageSizeCheck** -- if set to true, any problems tied to low
    image resolution will be added to warnings list and will not raise a
    BAD REQUEST 400 response\
-   **canStoreImages** -- allows the backend to store images\
-   **dontUseValidation** -- if set to false, the service runs one
    validation call prior to extraction and terminates the transaction
    if the image is inadequate

The response is `ScanDocExtractionResponse` in case of success, or an
`Error` in case of failure.

``` swift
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

### Parameters

-   **transactionID** -- id of the validation call\
-   **uploadedAt** -- time of the request\
-   **productName** -- ScanApp version\
-   **errors** -- descriptions of errors that occurred\
-   **warnings** -- descriptions of warnings that occurred\
-   **status** -- response status code\
-   **method** -- specifies which method was called\
-   **infoCode** -- see list of possible validation info codes here\
-   **keypoints** -- list of coordinates indicating document corners\
-   **detectedBlurValue** -- values representing detected bluriness on
    the image\
-   **validated** -- if image was successfully validated\
-   **analysisTime** -- analysis duration in miliseconds\
-   **index** -- returns index of best image, if multiple images were
    sent\
-   **info** -- additional info

------------------------------------------------------------------------

## Important Notes

Image validation is not required, however it is recommended.\
The extraction call can be configured to perform validation prior to
extraction.

------------------------------------------------------------------------

## Sources & Documentation

-   Anti-blur procedure:
    https://scandoc.readme.io/reference/anti-blur-procedure-copy\
-   Official ScanDoc AI docs: https://scandoc.readme.io/reference/\
-   Example implementation available on Monri SDK GitHub
