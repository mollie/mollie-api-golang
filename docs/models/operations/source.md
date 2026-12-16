# Source

Indicates the pricing rate source. This endpoint never returns `segment`, since it
isn't scoped to a pricing segment.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/operations"
)

value := operations.SourceBase
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `SourceBase`    | base            |
| `SourceDefault` | default         |