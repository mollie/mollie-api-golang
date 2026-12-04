# InvoiceTemplateDeliveryMethodResponse

An atomic delivery method used to send invoices generated with this template.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.InvoiceTemplateDeliveryMethodResponseEmail

// Open enum: custom values can be created with a direct type cast
custom := components.InvoiceTemplateDeliveryMethodResponse("custom_value")
```


## Values

| Name                                            | Value                                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `InvoiceTemplateDeliveryMethodResponseEmail`    | email                                           |
| `InvoiceTemplateDeliveryMethodResponseEInvoice` | e-invoice                                       |