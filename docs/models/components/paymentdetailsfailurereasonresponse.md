# PaymentDetailsFailureReasonResponse

A failure code to help understand why the payment failed.

Note: `Unknown reason` is a PPRO-specific fallback value and is returned
as-is (title case, with a space), unlike every other value in this enum.
It's distinct from `unknown_reason`, which is the equivalent fallback for
card payments.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.PaymentDetailsFailureReasonResponseAuthenticationAbandoned

// Open enum: custom values can be created with a direct type cast
custom := components.PaymentDetailsFailureReasonResponse("custom_value")
```


## Values

| Name                                                              | Value                                                             |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `PaymentDetailsFailureReasonResponseAuthenticationAbandoned`      | authentication_abandoned                                          |
| `PaymentDetailsFailureReasonResponseAuthenticationFailed`         | authentication_failed                                             |
| `PaymentDetailsFailureReasonResponseAuthenticationRequired`       | authentication_required                                           |
| `PaymentDetailsFailureReasonResponseAuthenticationUnavailableAcs` | authentication_unavailable_acs                                    |
| `PaymentDetailsFailureReasonResponseCardDeclined`                 | card_declined                                                     |
| `PaymentDetailsFailureReasonResponseCardExpired`                  | card_expired                                                      |
| `PaymentDetailsFailureReasonResponseInactiveCard`                 | inactive_card                                                     |
| `PaymentDetailsFailureReasonResponseInsufficientFunds`            | insufficient_funds                                                |
| `PaymentDetailsFailureReasonResponseInvalidAccount`               | invalid_account                                                   |
| `PaymentDetailsFailureReasonResponseInvalidCvv`                   | invalid_cvv                                                       |
| `PaymentDetailsFailureReasonResponseInvalidCardHolderName`        | invalid_card_holder_name                                          |
| `PaymentDetailsFailureReasonResponseInvalidCardNumber`            | invalid_card_number                                               |
| `PaymentDetailsFailureReasonResponseInvalidCardType`              | invalid_card_type                                                 |
| `PaymentDetailsFailureReasonResponsePossibleFraud`                | possible_fraud                                                    |
| `PaymentDetailsFailureReasonResponseRefusedByIssuer`              | refused_by_issuer                                                 |
| `PaymentDetailsFailureReasonResponseShopperBlockedCard`           | shopper_blocked_card                                              |
| `PaymentDetailsFailureReasonResponseUnknownReasonLower`           | unknown_reason                                                    |
| `PaymentDetailsFailureReasonResponseUnknownReasonMixed`           | Unknown reason                                                    |