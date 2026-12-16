# CaptureResponseEmbeddedStatus

The capture's status.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.CaptureResponseEmbeddedStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.CaptureResponseEmbeddedStatus("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `CaptureResponseEmbeddedStatusPending`   | pending                                  |
| `CaptureResponseEmbeddedStatusSucceeded` | succeeded                                |
| `CaptureResponseEmbeddedStatusFailed`    | failed                                   |