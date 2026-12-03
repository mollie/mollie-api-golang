# Outcome

The canonical outcome of the resolution.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.OutcomeWon

// Open enum: custom values can be created with a direct type cast
custom := components.Outcome("custom_value")
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `OutcomeWon`  | WON           |
| `OutcomeLost` | LOST          |