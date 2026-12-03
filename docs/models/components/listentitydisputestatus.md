# ListEntityDisputeStatus

The current status of the dispute.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.ListEntityDisputeStatusOpen

// Open enum: custom values can be created with a direct type cast
custom := components.ListEntityDisputeStatus("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `ListEntityDisputeStatusOpen`             | open                                      |
| `ListEntityDisputeStatusResponseRequired` | response-required                         |
| `ListEntityDisputeStatusUnderReview`      | under-review                              |
| `ListEntityDisputeStatusLost`             | lost                                      |
| `ListEntityDisputeStatusWon`              | won                                       |