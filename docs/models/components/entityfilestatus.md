# EntityFileStatus

The current status of the file.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EntityFileStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.EntityFileStatus("custom_value")
```


## Values

| Name                       | Value                      |
| -------------------------- | -------------------------- |
| `EntityFileStatusPending`  | pending                    |
| `EntityFileStatusAccepted` | accepted                   |
| `EntityFileStatusRejected` | rejected                   |
| `EntityFileStatusFailed`   | failed                     |