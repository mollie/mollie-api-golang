# Status

The current status of the dispute.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.StatusOpen

// Open enum: custom values can be created with a direct type cast
custom := components.Status("custom_value")
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `StatusOpen`             | open                     |
| `StatusResponseRequired` | response-required        |
| `StatusUnderReview`      | under-review             |
| `StatusLost`             | lost                     |
| `StatusWon`              | won                      |