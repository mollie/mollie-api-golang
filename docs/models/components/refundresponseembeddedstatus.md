# RefundResponseEmbeddedStatus

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.RefundResponseEmbeddedStatusQueued

// Open enum: custom values can be created with a direct type cast
custom := components.RefundResponseEmbeddedStatus("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `RefundResponseEmbeddedStatusQueued`     | queued                                   |
| `RefundResponseEmbeddedStatusPending`    | pending                                  |
| `RefundResponseEmbeddedStatusProcessing` | processing                               |
| `RefundResponseEmbeddedStatusRefunded`   | refunded                                 |
| `RefundResponseEmbeddedStatusFailed`     | failed                                   |
| `RefundResponseEmbeddedStatusCanceled`   | canceled                                 |