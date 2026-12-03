# ListEntityFileStatus

The current status of the file.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.ListEntityFileStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.ListEntityFileStatus("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `ListEntityFileStatusPending`  | pending                        |
| `ListEntityFileStatusAccepted` | accepted                       |
| `ListEntityFileStatusRejected` | rejected                       |
| `ListEntityFileStatusFailed`   | failed                         |