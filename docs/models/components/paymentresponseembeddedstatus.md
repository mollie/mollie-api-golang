# PaymentResponseEmbeddedStatus

The payment's status. Refer to the [documentation regarding statuses](https://docs.mollie.com/docs/handling-payment-status) for more info about which
statuses occur at what point.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.PaymentResponseEmbeddedStatusOpen

// Open enum: custom values can be created with a direct type cast
custom := components.PaymentResponseEmbeddedStatus("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `PaymentResponseEmbeddedStatusOpen`       | open                                      |
| `PaymentResponseEmbeddedStatusPending`    | pending                                   |
| `PaymentResponseEmbeddedStatusAuthorized` | authorized                                |
| `PaymentResponseEmbeddedStatusPaid`       | paid                                      |
| `PaymentResponseEmbeddedStatusCanceled`   | canceled                                  |
| `PaymentResponseEmbeddedStatusExpired`    | expired                                   |
| `PaymentResponseEmbeddedStatusFailed`     | failed                                    |