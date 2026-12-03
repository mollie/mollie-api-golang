# EntityDisputeDefenseStatus

The processing state of the defense submission.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EntityDisputeDefenseStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.EntityDisputeDefenseStatus("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `EntityDisputeDefenseStatusPending`   | pending                               |
| `EntityDisputeDefenseStatusSubmitted` | submitted                             |
| `EntityDisputeDefenseStatusCompleted` | completed                             |