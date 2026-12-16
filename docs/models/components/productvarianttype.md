# ProductVariantType

Determines how this product variant's `dimensions` are structured.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.ProductVariantTypePaymentMethod

// Open enum: custom values can be created with a direct type cast
custom := components.ProductVariantType("custom_value")
```


## Values

| Name                              | Value                             |
| --------------------------------- | --------------------------------- |
| `ProductVariantTypePaymentMethod` | payment-method                    |