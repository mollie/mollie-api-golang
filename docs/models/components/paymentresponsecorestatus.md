# PaymentResponseCoreStatus

The payment's status. Refer to the [documentation regarding statuses](https://docs.mollie.com/docs/handling-payment-status) for more info about which
statuses occur at what point.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.PaymentResponseCoreStatusOpen

// Open enum: custom values can be created with a direct type cast
custom := components.PaymentResponseCoreStatus("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `PaymentResponseCoreStatusOpen`       | open                                  |
| `PaymentResponseCoreStatusPending`    | pending                               |
| `PaymentResponseCoreStatusAuthorized` | authorized                            |
| `PaymentResponseCoreStatusPaid`       | paid                                  |
| `PaymentResponseCoreStatusCanceled`   | canceled                              |
| `PaymentResponseCoreStatusExpired`    | expired                               |
| `PaymentResponseCoreStatusFailed`     | failed                                |