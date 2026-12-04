# TaxSchemeVatTreatmentResponse

The VAT situation applied to this group of billable variants. Defaults to `standard` when omitted.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.TaxSchemeVatTreatmentResponseStandard

// Open enum: custom values can be created with a direct type cast
custom := components.TaxSchemeVatTreatmentResponse("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `TaxSchemeVatTreatmentResponseStandard` | standard                                |
| `TaxSchemeVatTreatmentResponseExempt`   | exempt                                  |