# ListEntityDisputeDefenseSubmitter

Indicates who submitted the dispute defense.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.ListEntityDisputeDefenseSubmitterCustomer

// Open enum: custom values can be created with a direct type cast
custom := components.ListEntityDisputeDefenseSubmitter("custom_value")
```


## Values

| Name                                             | Value                                            |
| ------------------------------------------------ | ------------------------------------------------ |
| `ListEntityDisputeDefenseSubmitterCustomer`      | customer                                         |
| `ListEntityDisputeDefenseSubmitterPaymentMethod` | payment-method                                   |
| `ListEntityDisputeDefenseSubmitterMe`            | me                                               |