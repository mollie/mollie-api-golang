# EntityDisputeDefenseSubmitter

Indicates who submitted the dispute defense.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EntityDisputeDefenseSubmitterCustomer

// Open enum: custom values can be created with a direct type cast
custom := components.EntityDisputeDefenseSubmitter("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `EntityDisputeDefenseSubmitterCustomer`      | customer                                     |
| `EntityDisputeDefenseSubmitterPaymentMethod` | payment-method                               |
| `EntityDisputeDefenseSubmitterMe`            | me                                           |