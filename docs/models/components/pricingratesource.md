# PricingRateSource

Indicates where this pricing rate comes from.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.PricingRateSourceBase

// Open enum: custom values can be created with a direct type cast
custom := components.PricingRateSource("custom_value")
```


## Values

| Name                       | Value                      |
| -------------------------- | -------------------------- |
| `PricingRateSourceBase`    | base                       |
| `PricingRateSourceSegment` | segment                    |
| `PricingRateSourceDefault` | default                    |