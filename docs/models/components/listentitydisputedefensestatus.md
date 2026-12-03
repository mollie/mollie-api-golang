# ListEntityDisputeDefenseStatus

The processing state of the defense submission.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.ListEntityDisputeDefenseStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.ListEntityDisputeDefenseStatus("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `ListEntityDisputeDefenseStatusPending`   | pending                                   |
| `ListEntityDisputeDefenseStatusSubmitted` | submitted                                 |
| `ListEntityDisputeDefenseStatusCompleted` | completed                                 |