# DisputeStatus

The current status of the dispute.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.DisputeStatusOpen

// Open enum: custom values can be created with a direct type cast
custom := components.DisputeStatus("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `DisputeStatusOpen`             | open                            |
| `DisputeStatusResponseRequired` | response-required               |
| `DisputeStatusUnderReview`      | under-review                    |
| `DisputeStatusLost`             | lost                            |
| `DisputeStatusWon`              | won                             |