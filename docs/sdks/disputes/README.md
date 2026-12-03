# Disputes

## Overview

### Available Operations

* [ListForPayment](#listforpayment) - List payment disputes
* [List](#list) - List disputes
* [Get](#get) - Get dispute
* [ListDefenses](#listdefenses) - List defenses
* [CreateDefense](#createdefense) - Create defense
* [CreateResolution](#createresolution) - Create dispute resolution
* [GetDefense](#getdefense) - Get defense

## ListForPayment

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes linked to a payment.

### Example Usage

<!-- UsageSnippet language="go" operationID="list-payment-disputes" method="get" path="/v2/payments/{paymentId}/disputes" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(true),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.ListForPayment(ctx, operations.ListPaymentDisputesRequest{
        PaymentID: "tr_5B8cwPMGnU",
        From: client.Pointer("dsp_7MgL4wea46qkRcoTZjWEH"),
        Limit: client.Pointer[int64](10),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        for {
            // handle items

            res, err = res.Next()

            if err != nil {
                // handle error
            }

            if res == nil {
                break
            }
        }
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [operations.ListPaymentDisputesRequest](../../models/operations/listpaymentdisputesrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][operations.Option](../../models/operations/option.md)                                       | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.ListPaymentDisputesResponse](../../models/operations/listpaymentdisputesresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 404, 429           | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## List

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes for the authenticated merchant. Filter by status or payment ID, or sort by response deadline.
For update-time synchronization, sort by `updatedAt` in ascending order and follow each next link unchanged.
Pages can repeat disputes. This is an at-least-once scan, not an exactly-once change feed.

### Example Usage

<!-- UsageSnippet language="go" operationID="list-disputes" method="get" path="/v2/disputes" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/types"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.List(ctx, operations.ListDisputesRequest{
        From: client.Pointer("dsp_7MgL4wea46qkRcoTZjWEH"),
        Limit: client.Pointer[int64](10),
        Status: components.DisputeStatusResponseRequired.ToPointer(),
        PaymentID: client.Pointer("tr_5B8cwPMGnU"),
        SortResponseDueBefore: components.DisputeSortResponseDueBeforeDesc.ToPointer(),
        SortUpdatedAt: components.DisputeSortUpdatedAtAsc.ToPointer(),
        UpdatedSince: types.MustNewTimeFromString("2026-01-15T10:30:00Z"),
        Cursor: client.Pointer("opaque-cursor-value"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        for {
            // handle items

            res, err = res.Next()

            if err != nil {
                // handle error
            }

            if res == nil {
                break
            }
        }
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [operations.ListDisputesRequest](../../models/operations/listdisputesrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../models/operations/option.md)                         | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.ListDisputesResponse](../../models/operations/listdisputesresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 429                | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## Get

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns details about a dispute, including its status, reason, amount, related payment, and requested embeds.

### Example Usage: get-dispute-200-1

<!-- UsageSnippet language="go" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-1" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.Get(ctx, operations.GetDisputeRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        Embed: components.DisputeEmbedEvidence.ToPointer(),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EntityDisputeEmbedded != nil {
        // handle response
    }
}
```
### Example Usage: get-dispute-200-2

<!-- UsageSnippet language="go" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-2" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(true),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.Get(ctx, operations.GetDisputeRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        Embed: components.DisputeEmbedEvidence.ToPointer(),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EntityDisputeEmbedded != nil {
        // handle response
    }
}
```
### Example Usage: get-dispute-200-3

<!-- UsageSnippet language="go" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-3" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.Get(ctx, operations.GetDisputeRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        Embed: components.DisputeEmbedEvidence.ToPointer(),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EntityDisputeEmbedded != nil {
        // handle response
    }
}
```
### Example Usage: get-dispute-200-4

<!-- UsageSnippet language="go" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-4" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(true),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.Get(ctx, operations.GetDisputeRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        Embed: components.DisputeEmbedEvidence.ToPointer(),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EntityDisputeEmbedded != nil {
        // handle response
    }
}
```
### Example Usage: get-dispute-200-5

<!-- UsageSnippet language="go" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-5" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(true),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.Get(ctx, operations.GetDisputeRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        Embed: components.DisputeEmbedEvidence.ToPointer(),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EntityDisputeEmbedded != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [operations.GetDisputeRequest](../../models/operations/getdisputerequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][operations.Option](../../models/operations/option.md)                     | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*operations.GetDisputeResponse](../../models/operations/getdisputeresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 404, 429                | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## ListDefenses

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns defenses submitted for a dispute. Each defense contains the merchant's explanation and evidence.

### Example Usage

<!-- UsageSnippet language="go" operationID="list-defenses" method="get" path="/v2/disputes/{disputeId}/defenses" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.ListDefenses(ctx, operations.ListDefensesRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        From: client.Pointer("dspd_5B8cwPMGnU6qLbRvo7qEZo"),
        Limit: client.Pointer[int64](10),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        for {
            // handle items

            res, err = res.Next()

            if err != nil {
                // handle error
            }

            if res == nil {
                break
            }
        }
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [operations.ListDefensesRequest](../../models/operations/listdefensesrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../models/operations/option.md)                         | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.ListDefensesResponse](../../models/operations/listdefensesresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 404, 429           | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## CreateDefense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Submits a defense for a dispute. The API stores the defense before it submits the defense to the payment provider
asynchronously. Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="go" operationID="create-defense" method="post" path="/v2/disputes/{disputeId}/defenses" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.CreateDefense(ctx, operations.CreateDefenseRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426614174000"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        CreateDefenseRequest: components.CreateDefenseRequest{
            Description: client.Pointer("Customer received the product and used it before disputing."),
            Evidence: []components.CreateDefenseRequestEvidence{
                components.CreateDefenseRequestEvidence{
                    FileID: "file_1A2B3C4D5E",
                    Description: client.Pointer("Shipping confirmation"),
                    Type: components.EvidenceTypeShippingProof,
                },
            },
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EntityDisputeDefense != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.CreateDefenseRequest](../../models/operations/createdefenserequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../models/operations/option.md)                           | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.CreateDefenseResponse](../../models/operations/createdefenseresponse.md), error**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| apierrors.ErrorResponse      | 400, 401, 403, 404, 422, 429 | application/hal+json         |
| apierrors.ErrorResponse      | 503                          | application/hal+json         |
| apierrors.APIError           | 4XX, 5XX                     | \*/\*                        |

## CreateResolution

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Accepting the loss is an available action for a dispute.

Accepting the loss means that you have no evidence to submit and acknowledge the dispute as lost.

The dispute status changes to `lost`. The payment provider may create a chargeback or confirm an existing
chargeback.

The API processes this request synchronously. The action is irreversible.
Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="go" operationID="create-dispute-resolution" method="post" path="/v2/disputes/{disputeId}/resolutions" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.CreateResolution(ctx, operations.CreateDisputeResolutionRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426614174000"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RequestBody: operations.CreateDisputeResolutionRequestBody{
            Type: components.ResolutionTypeLossAccepted,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.CreateDisputeResolutionRequest](../../models/operations/createdisputeresolutionrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../models/operations/option.md)                                               | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.CreateDisputeResolutionResponse](../../models/operations/createdisputeresolutionresponse.md), error**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| apierrors.ErrorResponse      | 400, 401, 403, 404, 422, 429 | application/hal+json         |
| apierrors.ErrorResponse      | 503                          | application/hal+json         |
| apierrors.APIError           | 4XX, 5XX                     | \*/\*                        |

## GetDefense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Retrieves the details of a specific defense, including all evidence and the merchant's explanation. Useful for
reviewing previously submitted responses to a dispute.

### Example Usage

<!-- UsageSnippet language="go" operationID="get-defense" method="get" path="/v2/disputes/{disputeId}/defenses/{defenseId}" -->
```go
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := client.New(
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Disputes.GetDefense(ctx, operations.GetDefenseRequest{
        DisputeID: "dsp_5B8cwPMGnU",
        DefenseID: "dspd_5B8cwPMGnU6qLbRvo7qEZo",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.EntityDisputeDefense != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [operations.GetDefenseRequest](../../models/operations/getdefenserequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][operations.Option](../../models/operations/option.md)                     | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*operations.GetDefenseResponse](../../models/operations/getdefenseresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 404, 429                | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |