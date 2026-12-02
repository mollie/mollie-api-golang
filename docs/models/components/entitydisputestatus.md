# EntityDisputeStatus

The current status of the dispute.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EntityDisputeStatusOpen

// Open enum: custom values can be created with a direct type cast
custom := components.EntityDisputeStatus("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `EntityDisputeStatusOpen`             | open                                  |
| `EntityDisputeStatusResponseRequired` | response-required                     |
| `EntityDisputeStatusUnderReview`      | under-review                          |
| `EntityDisputeStatusLost`             | lost                                  |
| `EntityDisputeStatusWon`              | won                                   |