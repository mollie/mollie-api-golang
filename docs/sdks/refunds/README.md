# Refunds

## Overview

### Available Operations

* [Create](#create) - Create payment refund
* [List](#list) - List payment refunds
* [Get](#get) - Get payment refund
* [Cancel](#cancel) - Cancel payment refund
* [All](#all) - List all refunds

## Create

Creates a refund for a specific payment. The refunded amount is credited to your customer usually either via a bank
transfer or by refunding the amount to your customer's credit card.

### Example Usage: create-refund-201-1

<!-- UsageSnippet language="go" operationID="create-refund" method="post" path="/v2/payments/{paymentId}/refunds" example="create-refund-201-1" -->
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

    res, err := s.Refunds.Create(ctx, operations.CreateRefundRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RefundRequest: &components.RefundRequest{
            Description: client.Pointer("Refunding a Chess Board"),
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            ReverseRouting: client.Pointer(false),
            RoutingReversals: []components.RefundRequestRoutingReversal{
                components.RefundRequestRoutingReversal{
                    Amount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Source: &components.RefundRequestSource{
                        Type: components.RefundRequestTypeOrganization.ToPointer(),
                        OrganizationID: client.Pointer("org_1234567"),
                    },
                },
            },
            Testmode: client.Pointer(false),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RefundResponse != nil {
        switch res.RefundResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.RefundResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.RefundResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.RefundResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.RefundResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-refund-201-2

<!-- UsageSnippet language="go" operationID="create-refund" method="post" path="/v2/payments/{paymentId}/refunds" example="create-refund-201-2" -->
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

    res, err := s.Refunds.Create(ctx, operations.CreateRefundRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RefundRequest: &components.RefundRequest{
            Description: client.Pointer("Refunding a Chess Board"),
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            ReverseRouting: client.Pointer(false),
            RoutingReversals: []components.RefundRequestRoutingReversal{
                components.RefundRequestRoutingReversal{
                    Amount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Source: &components.RefundRequestSource{
                        Type: components.RefundRequestTypeOrganization.ToPointer(),
                        OrganizationID: client.Pointer("org_1234567"),
                    },
                },
            },
            Testmode: client.Pointer(false),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RefundResponse != nil {
        switch res.RefundResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.RefundResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.RefundResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.RefundResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.RefundResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [operations.CreateRefundRequest](../../models/operations/createrefundrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../models/operations/option.md)                         | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.CreateRefundResponse](../../models/operations/createrefundresponse.md), error**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| apierrors.ErrorResponse      | 400, 401, 404, 409, 422, 429 | application/hal+json         |
| apierrors.APIError           | 4XX, 5XX                     | \*/\*                        |

## List

Retrieve a list of all refunds created for a specific payment.

The results are paginated.

### Example Usage

<!-- UsageSnippet language="go" operationID="list-refunds" method="get" path="/v2/payments/{paymentId}/refunds" example="list-refunds-200-1" -->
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

    res, err := s.Refunds.List(ctx, operations.ListRefundsRequest{
        PaymentID: "tr_5B8cwPMGnU",
        From: client.Pointer("re_5B8cwPMGnU"),
        Limit: client.Pointer[int64](50),
        Embed: operations.ListRefundsEmbedPayment.ToPointer(),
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

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `ctx`                                                                          | [context.Context](https://pkg.go.dev/context#Context)                          | :heavy_check_mark:                                                             | The context to use for the request.                                            |
| `request`                                                                      | [operations.ListRefundsRequest](../../models/operations/listrefundsrequest.md) | :heavy_check_mark:                                                             | The request object to use for the request.                                     |
| `opts`                                                                         | [][operations.Option](../../models/operations/option.md)                       | :heavy_minus_sign:                                                             | The options for this request.                                                  |

### Response

**[*operations.ListRefundsResponse](../../models/operations/listrefundsresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 429      | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## Get

Retrieve a single payment refund by its ID and the ID of its parent payment.

### Example Usage

<!-- UsageSnippet language="go" operationID="get-refund" method="get" path="/v2/payments/{paymentId}/refunds/{refundId}" example="get-refund-200-1" -->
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

    res, err := s.Refunds.Get(ctx, operations.GetRefundRequest{
        PaymentID: "tr_5B8cwPMGnU",
        RefundID: "re_5B8cwPMGnU",
        Embed: operations.GetRefundEmbedPayment.ToPointer(),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RefundResponse != nil {
        switch res.RefundResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.RefundResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.RefundResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.RefundResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.RefundResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                  | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `ctx`                                                                      | [context.Context](https://pkg.go.dev/context#Context)                      | :heavy_check_mark:                                                         | The context to use for the request.                                        |
| `request`                                                                  | [operations.GetRefundRequest](../../models/operations/getrefundrequest.md) | :heavy_check_mark:                                                         | The request object to use for the request.                                 |
| `opts`                                                                     | [][operations.Option](../../models/operations/option.md)                   | :heavy_minus_sign:                                                         | The options for this request.                                              |

### Response

**[*operations.GetRefundResponse](../../models/operations/getrefundresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 429      | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## Cancel

Refunds will be executed with a delay of two hours. Until that time, refunds may be canceled manually via the
Mollie Dashboard, or by using this endpoint.

A refund can only be canceled while its `status` field is either `queued` or `pending`. See the
[Get refund endpoint](get-refund) for more information.

### Example Usage

<!-- UsageSnippet language="go" operationID="cancel-refund" method="delete" path="/v2/payments/{paymentId}/refunds/{refundId}" -->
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

    res, err := s.Refunds.Cancel(ctx, operations.CancelRefundRequest{
        PaymentID: "tr_5B8cwPMGnU",
        RefundID: "re_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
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

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [operations.CancelRefundRequest](../../models/operations/cancelrefundrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../models/operations/option.md)                         | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.CancelRefundResponse](../../models/operations/cancelrefundresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 422, 429 | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## All

Retrieve a list of all of your refunds.

The results are paginated.

### Example Usage

<!-- UsageSnippet language="go" operationID="list-all-refunds" method="get" path="/v2/refunds" example="list-refunds-200-1" -->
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
        client.WithProfileID("pfl_5B8cwPMGnU"),
        client.WithTestmode(false),
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Refunds.All(ctx, operations.ListAllRefundsRequest{
        From: client.Pointer("re_5B8cwPMGnU"),
        Limit: client.Pointer[int64](50),
        Sort: components.SortingDesc.ToPointer(),
        Embed: operations.ListAllRefundsEmbedPayment.ToPointer(),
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

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [operations.ListAllRefundsRequest](../../models/operations/listallrefundsrequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][operations.Option](../../models/operations/option.md)                             | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*operations.ListAllRefundsResponse](../../models/operations/listallrefundsresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 422, 429      | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |