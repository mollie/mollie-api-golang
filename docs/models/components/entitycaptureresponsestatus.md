# EntityCaptureResponseStatus

The capture's status.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EntityCaptureResponseStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.EntityCaptureResponseStatus("custom_value")
```


## Values

| Name                                   | Value                                  |
| -------------------------------------- | -------------------------------------- |
| `EntityCaptureResponseStatusPending`   | pending                                |
| `EntityCaptureResponseStatusSucceeded` | succeeded                              |
| `EntityCaptureResponseStatusFailed`    | failed                                 |