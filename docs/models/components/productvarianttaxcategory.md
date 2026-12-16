# ProductVariantTaxCategory

The tax category that identifies the correct fee type for this product variant.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.ProductVariantTaxCategoryTransactionFees

// Open enum: custom values can be created with a direct type cast
custom := components.ProductVariantTaxCategory("custom_value")
```


## Values

| Name                                       | Value                                      |
| ------------------------------------------ | ------------------------------------------ |
| `ProductVariantTaxCategoryTransactionFees` | transaction-fees                           |