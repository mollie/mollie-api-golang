# Payments

## Overview

### Available Operations

* [Create](#create) - Create payment
* [List](#list) - List payments
* [Get](#get) - Get payment
* [Update](#update) - Update payment
* [Cancel](#cancel) - Cancel payment
* [ReleaseAuthorization](#releaseauthorization) - Release payment authorization

## Create

Payment creation is elemental to the Mollie API: this is where most payment
implementations start off.

Once you have created a payment, you should redirect your customer to the
URL in the `_links.checkout` property from the response.

To wrap your head around the payment process, an explanation and flow charts
can be found in the 'Accepting payments' guide.

If you specify the `method` parameter when creating a payment, optional
additional parameters may be available for the payment method that are not listed below. Please refer to the
guide on [method-specific parameters](extra-payment-parameters).

### Example Usage: create-payment-201-1

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-1" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-10

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-10" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-11

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-11" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-12

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-12" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-13

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-13" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-2

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-2" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-3

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-3" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-4

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-4" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-5

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-5" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-6

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-6" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-7

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-7" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-8

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-8" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: create-payment-201-9

<!-- UsageSnippet language="go" operationID="create-payment" method="post" path="/v2/payments" example="create-payment-201-9" -->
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
        client.WithSecurity(components.Security{
            APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
        }),
    )

    res, err := s.Payments.Create(ctx, operations.CreatePaymentRequest{
        Include: client.Pointer("details.qrCode"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        PaymentRequest: &components.PaymentRequest{
            Description: "Chess Board",
            Amount: components.Amount{
                Currency: "EUR",
                Value: "10.00",
            },
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Lines: []components.PaymentRequestLine{
                components.PaymentRequestLine{
                    Type: components.PaymentLineTypePhysical.ToPointer(),
                    Description: "LEGO 4440 Forest Police Station",
                    Quantity: 1,
                    QuantityUnit: client.Pointer("pcs"),
                    UnitPrice: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    DiscountAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    TotalAmount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    VatRate: client.Pointer("21.00"),
                    VatAmount: &components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Sku: client.Pointer("9780241661628"),
                    Categories: []components.LineCategories{
                        components.LineCategoriesMeal,
                        components.LineCategoriesEco,
                    },
                    ImageURL: client.Pointer("https://..."),
                    ProductURL: client.Pointer("https://..."),
                    Recurring: &components.RecurringLineItem{
                        Description: client.Pointer("Gym subscription"),
                        Interval: "12 months",
                        Amount: &components.Amount{
                            Currency: "EUR",
                            Value: "10.00",
                        },
                        Times: client.Pointer[int64](1),
                        StartDate: client.Pointer("2024-12-12"),
                    },
                },
            },
            BillingAddress: &components.PaymentRequestBillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            Locale: components.Locale2EnUs.ToPointer(),
            Method: client.Pointer(components.CreateMethodMethodEnum(
                components.MethodEnumIdeal,
            )),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            CaptureMode: components.CaptureModeManual.ToPointer(),
            CaptureDelay: client.Pointer("8 hours"),
            ApplicationFee: &components.PaymentRequestApplicationFee{
                Amount: components.Amount{
                    Currency: "EUR",
                    Value: "10.00",
                },
                Description: "10",
            },
            Routing: []components.EntityPaymentRoute{
                components.EntityPaymentRoute{
                    Amount: components.Amount{
                        Currency: "EUR",
                        Value: "10.00",
                    },
                    Destination: components.EntityPaymentRouteDestination{
                        Type: components.RouteDestinationTypeOrganization,
                        OrganizationID: "org_1234567",
                    },
                    ReleaseDate: client.Pointer("2024-12-12"),
                },
            },
            SequenceType: components.SequenceTypeOneoff.ToPointer(),
            MandateID: client.Pointer("mdt_5B8cwPMGnU"),
            CustomerID: client.Pointer("cst_5B8cwPMGnU"),
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            DueDate: client.Pointer("2025-01-01"),
            StoreCredentials: client.Pointer(true),
            Testmode: client.Pointer(false),
            ApplePayPaymentToken: client.Pointer("{\"paymentData\": {\"version\": \"EC_v1\", \"data\": \"vK3BbrCbI/....\"}}"),
            Company: &components.Company{
                RegistrationNumber: client.Pointer("12345678"),
                VatNumber: client.Pointer("NL123456789B01"),
                EntityType: nil,
            },
            CardToken: client.Pointer("tkn_12345"),
            GooglePayPaymentToken: client.Pointer("{\"signature\": \"MEYCIQCv...\", \"protocolVersion\": \"ECv2\", \"signedMessage\": \"{\\\"encryptedMessage\\\":\\\"...\\\",\\\"ephemeralPublicKey\\\":\\\"...\\\",\\\"tag\\\":\\\"...\\\"}\"}"),
            VoucherNumber: client.Pointer("1234567890"),
            VoucherPin: client.Pointer("1234"),
            ConsumerDateOfBirth: types.MustNewDateFromString("2000-01-01"),
            SessionID: nil,
            DigitalGoods: client.Pointer(true),
            CustomerReference: client.Pointer("1234567890"),
            TerminalID: client.Pointer("term_1234567890"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.CreatePaymentRequest](../../models/operations/createpaymentrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../models/operations/option.md)                           | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.CreatePaymentResponse](../../models/operations/createpaymentresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 422, 429      | application/hal+json    |
| apierrors.ErrorResponse | 503                     | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## List

Retrieve all payments created with the current website profile.

The results are paginated.

### Example Usage: list-payments-200-1

<!-- UsageSnippet language="go" operationID="list-payments" method="get" path="/v2/payments" example="list-payments-200-1" -->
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

    res, err := s.Payments.List(ctx, operations.ListPaymentsRequest{
        From: client.Pointer("tr_5B8cwPMGnU"),
        Limit: client.Pointer[int64](50),
        Sort: components.SortingDesc.ToPointer(),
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
### Example Usage: list-payments-200-2

<!-- UsageSnippet language="go" operationID="list-payments" method="get" path="/v2/payments" example="list-payments-200-2" -->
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

    res, err := s.Payments.List(ctx, operations.ListPaymentsRequest{
        From: client.Pointer("tr_5B8cwPMGnU"),
        Limit: client.Pointer[int64](50),
        Sort: components.SortingDesc.ToPointer(),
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
### Example Usage: list-payments-200-3

<!-- UsageSnippet language="go" operationID="list-payments" method="get" path="/v2/payments" example="list-payments-200-3" -->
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

    res, err := s.Payments.List(ctx, operations.ListPaymentsRequest{
        From: client.Pointer("tr_5B8cwPMGnU"),
        Limit: client.Pointer[int64](50),
        Sort: components.SortingDesc.ToPointer(),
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
| `request`                                                                        | [operations.ListPaymentsRequest](../../models/operations/listpaymentsrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][operations.Option](../../models/operations/option.md)                         | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*operations.ListPaymentsResponse](../../models/operations/listpaymentsresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 422, 429      | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## Get

Retrieve a single payment object by its payment ID.

### Example Usage: get-payment-200-1

<!-- UsageSnippet language="go" operationID="get-payment" method="get" path="/v2/payments/{paymentId}" example="get-payment-200-1" -->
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

    res, err := s.Payments.Get(ctx, operations.GetPaymentRequest{
        PaymentID: "tr_5B8cwPMGnU",
        Include: client.Pointer("details.qrCode"),
        Embed: client.Pointer("captures"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponseEmbedded != nil {
        switch res.PaymentResponseEmbedded.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponseEmbedded.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponseEmbedded.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponseEmbedded.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponseEmbedded.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: get-payment-200-2

<!-- UsageSnippet language="go" operationID="get-payment" method="get" path="/v2/payments/{paymentId}" example="get-payment-200-2" -->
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

    res, err := s.Payments.Get(ctx, operations.GetPaymentRequest{
        PaymentID: "tr_5B8cwPMGnU",
        Include: client.Pointer("details.qrCode"),
        Embed: client.Pointer("captures"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponseEmbedded != nil {
        switch res.PaymentResponseEmbedded.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponseEmbedded.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponseEmbedded.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponseEmbedded.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponseEmbedded.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: get-payment-200-3

<!-- UsageSnippet language="go" operationID="get-payment" method="get" path="/v2/payments/{paymentId}" example="get-payment-200-3" -->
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

    res, err := s.Payments.Get(ctx, operations.GetPaymentRequest{
        PaymentID: "tr_5B8cwPMGnU",
        Include: client.Pointer("details.qrCode"),
        Embed: client.Pointer("captures"),
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponseEmbedded != nil {
        switch res.PaymentResponseEmbedded.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponseEmbedded.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponseEmbedded.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponseEmbedded.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponseEmbedded.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [operations.GetPaymentRequest](../../models/operations/getpaymentrequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][operations.Option](../../models/operations/option.md)                     | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*operations.GetPaymentResponse](../../models/operations/getpaymentresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 429      | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## Update

Certain details of an existing payment can be updated.

Updating the payment details will not result in a webhook call.

### Example Usage: update-payment-200-1

<!-- UsageSnippet language="go" operationID="update-payment" method="patch" path="/v2/payments/{paymentId}" example="update-payment-200-1" -->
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

    res, err := s.Payments.Update(ctx, operations.UpdatePaymentRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RequestBody: &operations.UpdatePaymentRequestBody{
            Description: client.Pointer("Chess Board"),
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Method: client.Pointer(components.CreateMethodRequestMethodEnum(
                components.MethodEnumIdeal,
            )),
            Locale: components.Locale2EnUs.ToPointer(),
            DueDate: client.Pointer("2025-01-01"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            Testmode: client.Pointer(false),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            BillingAddress: &components.BillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            BillingEmail: client.Pointer("test@example.com"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: update-payment-200-2

<!-- UsageSnippet language="go" operationID="update-payment" method="patch" path="/v2/payments/{paymentId}" example="update-payment-200-2" -->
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

    res, err := s.Payments.Update(ctx, operations.UpdatePaymentRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RequestBody: &operations.UpdatePaymentRequestBody{
            Description: client.Pointer("Chess Board"),
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Method: client.Pointer(components.CreateMethodRequestMethodEnum(
                components.MethodEnumIdeal,
            )),
            Locale: components.Locale2EnUs.ToPointer(),
            DueDate: client.Pointer("2025-01-01"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            Testmode: client.Pointer(false),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            BillingAddress: &components.BillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            BillingEmail: client.Pointer("test@example.com"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```
### Example Usage: update-payment-200-3

<!-- UsageSnippet language="go" operationID="update-payment" method="patch" path="/v2/payments/{paymentId}" example="update-payment-200-3" -->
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

    res, err := s.Payments.Update(ctx, operations.UpdatePaymentRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RequestBody: &operations.UpdatePaymentRequestBody{
            Description: client.Pointer("Chess Board"),
            RedirectURL: client.Pointer("https://example.org/redirect"),
            CancelURL: client.Pointer("https://example.org/cancel"),
            WebhookURL: client.Pointer("https://example.org/webhooks"),
            Method: client.Pointer(components.CreateMethodRequestMethodEnum(
                components.MethodEnumIdeal,
            )),
            Locale: components.Locale2EnUs.ToPointer(),
            DueDate: client.Pointer("2025-01-01"),
            RestrictPaymentMethodsToCountry: client.Pointer("NL"),
            Testmode: client.Pointer(false),
            Issuer: client.Pointer("ideal_INGBNL2A"),
            BillingAddress: &components.BillingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            ShippingAddress: &components.ShippingAddress{
                Title: client.Pointer("Mr."),
                GivenName: client.Pointer("Piet"),
                FamilyName: client.Pointer("Mondriaan"),
                OrganizationName: client.Pointer("Mollie B.V."),
                StreetAndNumber: client.Pointer("Keizersgracht 126"),
                StreetAdditional: client.Pointer("Apt. 1"),
                PostalCode: client.Pointer("1234AB"),
                Email: client.Pointer("piet@example.org"),
                Phone: client.Pointer("31208202070"),
                City: client.Pointer("Amsterdam"),
                Region: client.Pointer("Noord-Holland"),
                Country: client.Pointer("NL"),
            },
            BillingEmail: client.Pointer("test@example.com"),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.UpdatePaymentRequest](../../models/operations/updatepaymentrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../models/operations/option.md)                           | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.UpdatePaymentResponse](../../models/operations/updatepaymentresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 422, 429 | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## Cancel

Depending on the payment method, you may be able to cancel a payment for a certain amount of time — usually until
the next business day or as long as the payment status is open.

Payments may also be canceled manually from the Mollie Dashboard.

The `isCancelable` property on the [Payment object](get-payment) will indicate if the payment can be canceled.

### Example Usage

<!-- UsageSnippet language="go" operationID="cancel-payment" method="delete" path="/v2/payments/{paymentId}" example="cancel-payment-200-1" -->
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

    res, err := s.Payments.Cancel(ctx, operations.CancelPaymentRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RequestBody: &operations.CancelPaymentRequestBody{
            Testmode: client.Pointer(false),
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.PaymentResponse != nil {
        switch res.PaymentResponse.Metadata.Type {
            case components.MetadataTypeStr:
                // res.PaymentResponse.Metadata.Str is populated
            case components.MetadataTypeNumber:
                // res.PaymentResponse.Metadata.Number is populated
            case components.MetadataTypeMapOfAny:
                // res.PaymentResponse.Metadata.MapOfAny is populated
            case components.MetadataTypeArrayOfStr:
                // res.PaymentResponse.Metadata.ArrayOfStr is populated
        }

    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [operations.CancelPaymentRequest](../../models/operations/cancelpaymentrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][operations.Option](../../models/operations/option.md)                           | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*operations.CancelPaymentResponse](../../models/operations/cancelpaymentresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 422, 429 | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |

## ReleaseAuthorization

Releases the full remaining authorized amount. Call this endpoint when you will not be making any additional
captures. Payment authorizations may also be released manually from the Mollie Dashboard.

Mollie will do its best to process release requests, but it is not guaranteed that it will succeed. It is up to
the issuing bank if and when the hold will be released.

If the request does succeed, the payment status will change to `canceled` for payments without captures.
If there is a successful capture, the payment will transition to `paid`.

### Example Usage

<!-- UsageSnippet language="go" operationID="release-authorization" method="post" path="/v2/payments/{paymentId}/release-authorization" -->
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

    res, err := s.Payments.ReleaseAuthorization(ctx, operations.ReleaseAuthorizationRequest{
        PaymentID: "tr_5B8cwPMGnU",
        IdempotencyKey: client.Pointer("123e4567-e89b-12d3-a456-426"),
        XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
        XClientSignedAt: client.Pointer("2025-01-01T12:00:00Z"),
        RequestBody: &operations.ReleaseAuthorizationRequestBody{
            ProfileID: client.Pointer("pfl_5B8cwPMGnU"),
            Testmode: client.Pointer(false),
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

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.ReleaseAuthorizationRequest](../../models/operations/releaseauthorizationrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../models/operations/option.md)                                         | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ReleaseAuthorizationResponse](../../models/operations/releaseauthorizationresponse.md), error**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| apierrors.ErrorResponse | 400, 401, 404, 422, 429 | application/hal+json    |
| apierrors.APIError      | 4XX, 5XX                | \*/\*                   |