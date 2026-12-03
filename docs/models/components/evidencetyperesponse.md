# EvidenceTypeResponse

The type of evidence attached to a dispute defense.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EvidenceTypeResponseShippingProof

// Open enum: custom values can be created with a direct type cast
custom := components.EvidenceTypeResponse("custom_value")
```


## Values

| Name                                        | Value                                       |
| ------------------------------------------- | ------------------------------------------- |
| `EvidenceTypeResponseShippingProof`         | shipping-proof                              |
| `EvidenceTypeResponseCustomerCommunication` | customer-communication                      |
| `EvidenceTypeResponseRefundProof`           | refund-proof                                |
| `EvidenceTypeResponseCancellationPolicy`    | cancellation-policy                         |
| `EvidenceTypeResponseTermsOfService`        | terms-of-service                            |
| `EvidenceTypeResponseReceipt`               | receipt                                     |
| `EvidenceTypeResponseOther`                 | other                                       |