# Captures

## Overview

### Available Operations

* [Create](#create) - Create capture
* [List](#list) - List captures
* [Get](#get) - Get capture

## Create

Capture an *authorized* payment.

Some payment methods allow you to first collect a customer's authorization,
and capture the amount at a later point.

By default, Mollie captures payments automatically. If however you
configured your payment with `captureMode: manual`, you can capture the payment using this endpoint after
having collected the customer's authorization.

### Example Usage: get-capture-200-1

<!-- UsageSnippet language="go" operationID="create-capture" method="post" path="/v2/payments/{paymentId}/captures" example="get-capture-200-1" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Captures.Create(ctx, operations.CreateCaptureRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        EntityCapture: &components.EntityCapture{
            Description: client.Pointer("Capture for cart #12345"),
            Amount: &components.AmountNullable{
                Currency: "EUR",
                Value: "10.00",
            },
            Testmode: client.Pointer(false),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CaptureResponse != nil {
        switch res.CaptureResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.CaptureResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.CaptureResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.CaptureResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.CaptureResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: get-capture-200-2

<!-- UsageSnippet language="go" operationID="create-capture" method="post" path="/v2/payments/{paymentId}/captures" example="get-capture-200-2" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Captures.Create(ctx, operations.CreateCaptureRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        EntityCapture: &components.EntityCapture{
            Description: client.Pointer("Capture for cart #12345"),
            Amount: &components.AmountNullable{
                Currency: "EUR",
                Value: "10.00",
            },
            Testmode: client.Pointer(false),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CaptureResponse != nil {
        switch res.CaptureResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.CaptureResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.CaptureResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.CaptureResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.CaptureResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.CreateCaptureRequest](../../models/operations/createcapturerequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../models/operations/option.md)                           | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.CreateCaptureResponse](../../models/operations/createcaptureresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 422, 429 | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## List

Retrieve a list of all captures created for a specific payment.

The results are paginated.

### Example Usage: list-captures-200-1

<!-- UsageSnippet language="go" operationID="list-captures" method="get" path="/v2/payments/{paymentId}/captures" example="list-captures-200-1" -->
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

    res, err := s.Captures.List(ctx, operations.ListCapturesRequest{
        PaymentID: "tr_5B8cwPMGnU",
        From: client.Pointer("cpt_vytxeTZskVKR7C7WgdSP3d"),
        Limit: client.Pointer[int64](50),
        Embed: client.Pointer("payment"),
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
### Example Usage: list-captures-200-2

<!-- UsageSnippet language="go" operationID="list-captures" method="get" path="/v2/payments/{paymentId}/captures" example="list-captures-200-2" -->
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

    res, err := s.Captures.List(ctx, operations.ListCapturesRequest{
        PaymentID: "tr_5B8cwPMGnU",
        From: client.Pointer("cpt_vytxeTZskVKR7C7WgdSP3d"),
        Limit: client.Pointer[int64](50),
        Embed: client.Pointer("payment"),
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
| `request`                                                                        | [operations.ListCapturesRequest](../../models/operations/listcapturesrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../models/operations/option.md)                         | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.ListCapturesResponse](../../models/operations/listcapturesresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 429      | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## Get

Retrieve a single payment capture by its ID and the ID of its parent
payment.

### Example Usage: get-capture-200-1

<!-- UsageSnippet language="go" operationID="get-capture" method="get" path="/v2/payments/{paymentId}/captures/{captureId}" example="get-capture-200-1" -->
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

    res, err := s.Captures.Get(ctx, operations.GetCaptureRequest{
        PaymentID: "tr_5B8cwPMGnU",
        CaptureID: "cpt_vytxeTZskVKR7C7WgdSP3d",
        Embed: client.Pointer("payment"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CaptureResponseEmbedded != nil {
        switch res.CaptureResponseEmbedded.Metadata.Type {
            case components.MetadataTypeStr:
                // res.CaptureResponseEmbedded.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.CaptureResponseEmbedded.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.CaptureResponseEmbedded.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.CaptureResponseEmbedded.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: get-capture-200-2

<!-- UsageSnippet language="go" operationID="get-capture" method="get" path="/v2/payments/{paymentId}/captures/{captureId}" example="get-capture-200-2" -->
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

    res, err := s.Captures.Get(ctx, operations.GetCaptureRequest{
        PaymentID: "tr_5B8cwPMGnU",
        CaptureID: "cpt_vytxeTZskVKR7C7WgdSP3d",
        Embed: client.Pointer("payment"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CaptureResponseEmbedded != nil {
        switch res.CaptureResponseEmbedded.Metadata.Type {
            case components.MetadataTypeStr:
                // res.CaptureResponseEmbedded.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.CaptureResponseEmbedded.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.CaptureResponseEmbedded.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.CaptureResponseEmbedded.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [operations.GetCaptureRequest](../../models/operations/getcapturerequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][operations.Option](../../models/operations/option.md)                     | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*operations.GetCaptureResponse](../../models/operations/getcaptureresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 429      | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |