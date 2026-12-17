# client

Developer-friendly & type-safe Go SDK specifically catered to leverage *client* API.

<div align="left">
	<a href="https://www.speakeasy.com/?utm_source=client&utm_campaign=go"><img src="https://www.speakeasy.com/assets/badges/built-by-speakeasy.svg" /></a>
	<a href="https://opensource.org/licenses/MIT">
		<img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
	</a>
</div>

<!-- Start Summary [summary] -->
## Summary


<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [client](#client)
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Idempotency Key](#idempotency-key)
  * [Add Custom User-Agent Header](#add-custom-user-agent-header)
  * [Add Profile ID and Testmode to Client](#add-profile-id-and-testmode-to-client)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Global Parameters](#global-parameters)
  * [Pagination](#pagination)
  * [Retries](#retries)
  * [Webhook Signature Validation](#webhook-signature-validation)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Special Types](#special-types)
* [Development](#development)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

To add the SDK as a dependency to your project:
```bash
go get github.com/mollie/mollie-api-golang
```
<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
	ctx := context.Background()

	s := client.New()

	res, err := s.Oauth.Generate(ctx, operations.OauthGenerateTokensSecurity{
		Username: "",
		Password: "",
	}, client.Pointer("123e4567-e89b-12d3-a456-426"), &operations.OauthGenerateTokensRequestBody{
		GrantType:    components.OauthGrantTypeAuthorizationCode,
		Code:         client.Pointer("auth_..."),
		RefreshToken: client.Pointer("refresh_..."),
		RedirectURI:  client.Pointer("https://example.com/redirect"),
	})
	if err != nil {
		log.Fatal(err)
	}
	if res.Object != nil {
		// handle response
	}
}

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security schemes globally:

| Name                  | Type   | Scheme       | Environment Variable           |
| --------------------- | ------ | ------------ | ------------------------------ |
| `APIKey`              | http   | HTTP Bearer  | `CLIENT_API_KEY`               |
| `AdvancedAccessToken` | http   | HTTP Bearer  | `CLIENT_ADVANCED_ACCESS_TOKEN` |
| `OAuth`               | oauth2 | OAuth2 token | `CLIENT_O_AUTH`                |

You can set the security parameters through the `WithSecurity` option when initializing the SDK client instance. The selected scheme will be used by default to authenticate with the API for all operations that support it. For example:
```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := client.New(
		client.WithSecurity(components.Security{
			APIKey: client.Pointer(os.Getenv("CLIENT_API_KEY")),
		}),
		client.WithTestmode(false),
	)

	res, err := s.Balances.List(ctx, operations.ListBalancesRequest{
		Currency:         client.Pointer("EUR"),
		From:             client.Pointer("bal_gVMhHKqSSRYJyPsuoPNFH"),
		Limit:            client.Pointer[int64](50),
		IdempotencyKey:   client.Pointer("123e4567-e89b-12d3-a456-426"),
		XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
		XClientSignedAt:  client.Pointer("2025-01-01T12:00:00Z"),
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

### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
	ctx := context.Background()

	s := client.New()

	res, err := s.Oauth.Generate(ctx, operations.OauthGenerateTokensSecurity{
		Username: "",
		Password: "",
	}, client.Pointer("123e4567-e89b-12d3-a456-426"), &operations.OauthGenerateTokensRequestBody{
		GrantType:    components.OauthGrantTypeAuthorizationCode,
		Code:         client.Pointer("auth_..."),
		RefreshToken: client.Pointer("refresh_..."),
		RedirectURI:  client.Pointer("https://example.com/redirect"),
	})
	if err != nil {
		log.Fatal(err)
	}
	if res.Object != nil {
		// handle response
	}
}

```
<!-- End Authentication [security] -->

<!-- Start Idempotency Key -->
## Idempotency Key

This SDK supports the usage of Idempotency Keys. See our [documentation](https://docs.mollie.com/reference/api-idempotency) on how to use it.

```golang
package main

import(
	"context"
	"os"
	"github.com/mollie/mollie-api-golang/models/components"
	client "github.com/mollie/mollie-api-golang"
	"log"
)

func main() {
	ctx := context.Background()

	s := client.New(
		client.WithSecurity(components.Security{
			APIKey: client.Pointer(os.Getenv("MOLLIE_API_KEY")),
		}),
	)

	request := &components.PaymentRequest{
		Description: client.Pointer("Description"),
		Amount: &components.Amount{
			Currency: "EUR",
			Value: "5.00",
		},
		RedirectURL: client.Pointer("https://example.org/redirect"),
	}

	idempotencyKey := client.Pointer("<some-idempotency-key>")

	payment1, _ := s.Payments.Create(
		ctx,
		nil, idempotencyKey,
		request,
	)

	payment2, _ := s.Payments.Create(
		ctx,
		nil, idempotencyKey,
		request,
	)

	log.Println("Payment with ID:", *payment1.PaymentResponse.ID)
	log.Println("Payment with ID:", *payment2.PaymentResponse.ID)

	if *payment1.PaymentResponse.ID == *payment2.PaymentResponse.ID {
		log.Println("Payments are the same")
	} else {
		log.Println("Payments are different")
	}
}
```
<!-- End Idempotency Key -->

<!-- Start Add Custom User-Agent Header -->

## Add Custom User-Agent Header
The SDK allows you to append a custom suffix to the `User-Agent` header for all requests. This can be used to identify
your application or integration when interacting with the API, making it easier to track usage or debug requests. The suffix is automatically added to the default User-Agent string generated by the SDK. You can add it when creating the
client:

```go
s := client.New(
	client.WithSecurity(components.Security{
		APIKey: client.Pointer(os.Getenv("MOLLIE_API_KEY")),
	}),
	client.WithCustomUserAgent("insert something here"),
)
```

<!-- End Add Custom User-Agent Header -->

<!-- Start Add Profile ID and Testmode to Client -->

## Add Profile ID and Testmode to Client
The SDK allows you to define the `profileId` and `testmode` in the client. This way, you don't need to add this
information to the payload every time when using OAuth. This will not override the details provided in the individual
requests.

```go
s := client.New(
	client.WithSecurity(components.Security{
		OAuth: client.Pointer(os.Getenv("MOLLIE_OAUTH_KEY")),
	}),
	client.WithTestmode(true),
	client.WithProfileID("pfl_RjC8giiTQU"),
)
```

<!-- End Add Profile ID and Testmode to Client -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Accounts](docs/sdks/accounts/README.md)

* [CreateAccount](docs/sdks/accounts/README.md#createaccount) - Create business account
* [ListAccounts](docs/sdks/accounts/README.md#listaccounts) - List business accounts
* [GetAccount](docs/sdks/accounts/README.md#getaccount) - Get business account
* [List](docs/sdks/accounts/README.md#list) - List transactions
* [Get](docs/sdks/accounts/README.md#get) - Get transaction

### [BalanceTransfers](docs/sdks/balancetransfers/README.md)

* [Create](docs/sdks/balancetransfers/README.md#create) - Create a Connect balance transfer
* [List](docs/sdks/balancetransfers/README.md#list) - List all Connect balance transfers
* [Get](docs/sdks/balancetransfers/README.md#get) - Get a Connect balance transfer

### [Balances](docs/sdks/balances/README.md)

* [List](docs/sdks/balances/README.md#list) - List balances
* [Get](docs/sdks/balances/README.md#get) - Get balance
* [GetPrimary](docs/sdks/balances/README.md#getprimary) - Get primary balance
* [GetReport](docs/sdks/balances/README.md#getreport) - Get balance report
* [ListTransactions](docs/sdks/balances/README.md#listtransactions) - List balance transactions

### [Capabilities](docs/sdks/capabilities/README.md)

* [List](docs/sdks/capabilities/README.md#list) - List capabilities

### [Captures](docs/sdks/captures/README.md)

* [Create](docs/sdks/captures/README.md#create) - Create capture
* [List](docs/sdks/captures/README.md#list) - List captures
* [Get](docs/sdks/captures/README.md#get) - Get capture

### [Chargebacks](docs/sdks/chargebacks/README.md)

* [List](docs/sdks/chargebacks/README.md#list) - List payment chargebacks
* [Get](docs/sdks/chargebacks/README.md#get) - Get payment chargeback
* [All](docs/sdks/chargebacks/README.md#all) - List all chargebacks

### [CheckoutSessions](docs/sdks/checkoutsessions/README.md)

* [Create](docs/sdks/checkoutsessions/README.md#create) - Create Checkout Session
* [Get](docs/sdks/checkoutsessions/README.md#get) - Get Checkout Session

### [ClientLinks](docs/sdks/clientlinks/README.md)

* [Create](docs/sdks/clientlinks/README.md#create) - Create client link

### [Clients](docs/sdks/clients/README.md)

* [List](docs/sdks/clients/README.md#list) - List clients
* [Get](docs/sdks/clients/README.md#get) - Get client
* [GetBillingConfiguration](docs/sdks/clients/README.md#getbillingconfiguration) - Get billing configuration
* [UpdateBillingConfiguration](docs/sdks/clients/README.md#updatebillingconfiguration) - Update billing configuration

### [Customers](docs/sdks/customers/README.md)

* [Create](docs/sdks/customers/README.md#create) - Create customer
* [List](docs/sdks/customers/README.md#list) - List customers
* [Get](docs/sdks/customers/README.md#get) - Get customer
* [Update](docs/sdks/customers/README.md#update) - Update customer
* [Delete](docs/sdks/customers/README.md#delete) - Delete customer
* [CreatePayment](docs/sdks/customers/README.md#createpayment) - Create customer payment
* [ListPayments](docs/sdks/customers/README.md#listpayments) - List customer payments

### [DelayedRouting](docs/sdks/delayedrouting/README.md)

* [Create](docs/sdks/delayedrouting/README.md#create) - Create a delayed route
* [List](docs/sdks/delayedrouting/README.md#list) - List payment routes
* [Get](docs/sdks/delayedrouting/README.md#get) - Get a delayed route

### [Disputes](docs/sdks/disputes/README.md)

* [ListForPayment](docs/sdks/disputes/README.md#listforpayment) - List payment disputes
* [List](docs/sdks/disputes/README.md#list) - List disputes
* [Get](docs/sdks/disputes/README.md#get) - Get dispute
* [ListDefenses](docs/sdks/disputes/README.md#listdefenses) - List defenses
* [CreateDefense](docs/sdks/disputes/README.md#createdefense) - Create defense
* [CreateResolution](docs/sdks/disputes/README.md#createresolution) - Create dispute resolution
* [GetDefense](docs/sdks/disputes/README.md#getdefense) - Get defense

### [DraftTransfers](docs/sdks/drafttransfers/README.md)

* [Create](docs/sdks/drafttransfers/README.md#create) - Create draft transfer
* [List](docs/sdks/drafttransfers/README.md#list) - List draft transfers
* [Get](docs/sdks/drafttransfers/README.md#get) - Get draft transfer
* [Cancel](docs/sdks/drafttransfers/README.md#cancel) - Cancel draft transfer

### [Files](docs/sdks/files/README.md)

* [List](docs/sdks/files/README.md#list) - List files
* [Upload](docs/sdks/files/README.md#upload) - Upload file
* [Get](docs/sdks/files/README.md#get) - Get file

### [InvoiceTemplates](docs/sdks/invoicetemplates/README.md)

* [Create](docs/sdks/invoicetemplates/README.md#create) - Create invoice template
* [List](docs/sdks/invoicetemplates/README.md#list) - List invoice templates
* [Get](docs/sdks/invoicetemplates/README.md#get) - Get invoice template
* [Update](docs/sdks/invoicetemplates/README.md#update) - Update invoice template
* [Delete](docs/sdks/invoicetemplates/README.md#delete) - Delete invoice template

### [Invoices](docs/sdks/invoices/README.md)

* [List](docs/sdks/invoices/README.md#list) - List invoices
* [Get](docs/sdks/invoices/README.md#get) - Get invoice

### [Mandates](docs/sdks/mandates/README.md)

* [Create](docs/sdks/mandates/README.md#create) - Create mandate
* [List](docs/sdks/mandates/README.md#list) - List mandates
* [Get](docs/sdks/mandates/README.md#get) - Get mandate
* [Revoke](docs/sdks/mandates/README.md#revoke) - Revoke mandate

### [Methods](docs/sdks/methods/README.md)

* [List](docs/sdks/methods/README.md#list) - List payment methods
* [All](docs/sdks/methods/README.md#all) - List all payment methods
* [Get](docs/sdks/methods/README.md#get) - Get payment method
* [Enable](docs/sdks/methods/README.md#enable) - Enable payment method
* [Disable](docs/sdks/methods/README.md#disable) - Disable payment method
* [EnableIssuer](docs/sdks/methods/README.md#enableissuer) - Enable payment method issuer
* [DisableIssuer](docs/sdks/methods/README.md#disableissuer) - Disable payment method issuer

### [Oauth](docs/sdks/oauth/README.md)

* [Generate](docs/sdks/oauth/README.md#generate) - Generate tokens
* [Revoke](docs/sdks/oauth/README.md#revoke) - Revoke tokens

### [Onboarding](docs/sdks/onboarding/README.md)

* [Get](docs/sdks/onboarding/README.md#get) - Get onboarding status
* [Submit](docs/sdks/onboarding/README.md#submit) - Submit onboarding data

### [Organizations](docs/sdks/organizations/README.md)

* [Get](docs/sdks/organizations/README.md#get) - Get organization
* [GetCurrent](docs/sdks/organizations/README.md#getcurrent) - Get current organization
* [GetPartner](docs/sdks/organizations/README.md#getpartner) - Get partner status

### [PaymentLinks](docs/sdks/paymentlinks/README.md)

* [Create](docs/sdks/paymentlinks/README.md#create) - Create payment link
* [List](docs/sdks/paymentlinks/README.md#list) - List payment links
* [Get](docs/sdks/paymentlinks/README.md#get) - Get payment link
* [Update](docs/sdks/paymentlinks/README.md#update) - Update payment link
* [Delete](docs/sdks/paymentlinks/README.md#delete) - Delete payment link
* [ListPayments](docs/sdks/paymentlinks/README.md#listpayments) - Get payment link payments

### [Payments](docs/sdks/payments/README.md)

* [Create](docs/sdks/payments/README.md#create) - Create payment
* [List](docs/sdks/payments/README.md#list) - List payments
* [Get](docs/sdks/payments/README.md#get) - Get payment
* [Update](docs/sdks/payments/README.md#update) - Update payment
* [Cancel](docs/sdks/payments/README.md#cancel) - Cancel payment
* [ReleaseAuthorization](docs/sdks/payments/README.md#releaseauthorization) - Release payment authorization

### [Payouts](docs/sdks/payouts/README.md)

* [Create](docs/sdks/payouts/README.md#create) - Create payout
* [List](docs/sdks/payouts/README.md#list) - List payouts
* [Get](docs/sdks/payouts/README.md#get) - Get payout
* [Cancel](docs/sdks/payouts/README.md#cancel) - Cancel payout

### [Permissions](docs/sdks/permissions/README.md)

* [List](docs/sdks/permissions/README.md#list) - List permissions
* [Get](docs/sdks/permissions/README.md#get) - Get permission

### [Profiles](docs/sdks/profiles/README.md)

* [Create](docs/sdks/profiles/README.md#create) - Create profile
* [List](docs/sdks/profiles/README.md#list) - List profiles
* [Get](docs/sdks/profiles/README.md#get) - Get profile
* [Update](docs/sdks/profiles/README.md#update) - Update profile
* [Delete](docs/sdks/profiles/README.md#delete) - Delete profile
* [GetCurrent](docs/sdks/profiles/README.md#getcurrent) - Get current profile

### [Refunds](docs/sdks/refunds/README.md)

* [Create](docs/sdks/refunds/README.md#create) - Create payment refund
* [List](docs/sdks/refunds/README.md#list) - List payment refunds
* [Get](docs/sdks/refunds/README.md#get) - Get payment refund
* [Cancel](docs/sdks/refunds/README.md#cancel) - Cancel payment refund
* [All](docs/sdks/refunds/README.md#all) - List all refunds

### [Reports](docs/sdks/reports/README.md)

* [Create](docs/sdks/reports/README.md#create) - Create report
* [Get](docs/sdks/reports/README.md#get) - Get report

### [ResellPricing](docs/sdks/resellpricing/README.md)

* [List](docs/sdks/resellpricing/README.md#list) - List pricing segments
* [Create](docs/sdks/resellpricing/README.md#create) - Create pricing segment
* [Get](docs/sdks/resellpricing/README.md#get) - Get pricing segment
* [Update](docs/sdks/resellpricing/README.md#update) - Update pricing segment
* [Delete](docs/sdks/resellpricing/README.md#delete) - Delete pricing segment
* [ListSegmentRates](docs/sdks/resellpricing/README.md#listsegmentrates) - List segment pricing rates
* [UpdateSegmentRate](docs/sdks/resellpricing/README.md#updatesegmentrate) - Update segment pricing rate
* [DeleteSegmentRate](docs/sdks/resellpricing/README.md#deletesegmentrate) - Reset segment pricing rate
* [ListSegmentClients](docs/sdks/resellpricing/README.md#listsegmentclients) - List segment clients
* [ListRates](docs/sdks/resellpricing/README.md#listrates) - List pricing rates
* [UpdateRate](docs/sdks/resellpricing/README.md#updaterate) - Update base pricing rate
* [DeleteRate](docs/sdks/resellpricing/README.md#deleterate) - Reset base pricing rate
* [ListClients](docs/sdks/resellpricing/README.md#listclients) - List partner clients
* [ListClientRates](docs/sdks/resellpricing/README.md#listclientrates) - List client pricing rates
* [GetClient](docs/sdks/resellpricing/README.md#getclient) - Get partner client
* [UpdateClientSegment](docs/sdks/resellpricing/README.md#updateclientsegment) - Update client segment association

### [SalesInvoices](docs/sdks/salesinvoices/README.md)

* [Create](docs/sdks/salesinvoices/README.md#create) - Create sales invoice
* [List](docs/sdks/salesinvoices/README.md#list) - List sales invoices
* [Get](docs/sdks/salesinvoices/README.md#get) - Get sales invoice
* [Update](docs/sdks/salesinvoices/README.md#update) - Update sales invoice
* [Delete](docs/sdks/salesinvoices/README.md#delete) - Delete sales invoice

### [Settlements](docs/sdks/settlements/README.md)

* [List](docs/sdks/settlements/README.md#list) - List settlements
* [Get](docs/sdks/settlements/README.md#get) - Get settlement
* [GetOpen](docs/sdks/settlements/README.md#getopen) - Get open settlement
* [GetNext](docs/sdks/settlements/README.md#getnext) - Get next settlement
* [ListPayments](docs/sdks/settlements/README.md#listpayments) - List settlement payments
* [ListCaptures](docs/sdks/settlements/README.md#listcaptures) - List settlement captures
* [ListRefunds](docs/sdks/settlements/README.md#listrefunds) - List settlement refunds
* [ListChargebacks](docs/sdks/settlements/README.md#listchargebacks) - List settlement chargebacks

### [Subscriptions](docs/sdks/subscriptions/README.md)

* [Create](docs/sdks/subscriptions/README.md#create) - Create subscription
* [List](docs/sdks/subscriptions/README.md#list) - List customer subscriptions
* [Get](docs/sdks/subscriptions/README.md#get) - Get subscription
* [Update](docs/sdks/subscriptions/README.md#update) - Update subscription
* [Cancel](docs/sdks/subscriptions/README.md#cancel) - Cancel subscription
* [All](docs/sdks/subscriptions/README.md#all) - List all subscriptions
* [ListPayments](docs/sdks/subscriptions/README.md#listpayments) - List subscription payments

### [TaxSchemes](docs/sdks/taxschemes/README.md)

* [Create](docs/sdks/taxschemes/README.md#create) - Create tax scheme
* [List](docs/sdks/taxschemes/README.md#list) - List tax schemes
* [Get](docs/sdks/taxschemes/README.md#get) - Get tax scheme
* [Update](docs/sdks/taxschemes/README.md#update) - Update tax scheme
* [Delete](docs/sdks/taxschemes/README.md#delete) - Delete tax scheme

### [Terminals](docs/sdks/terminals/README.md)

* [List](docs/sdks/terminals/README.md#list) - List terminals
* [Get](docs/sdks/terminals/README.md#get) - Get terminal
* [TerminalsRequestPairingCode](docs/sdks/terminals/README.md#terminalsrequestpairingcode) - Request terminal pairing code
* [TerminalsListPairingCodes](docs/sdks/terminals/README.md#terminalslistpairingcodes) - List terminal pairing codes
* [TerminalsGetPairingCode](docs/sdks/terminals/README.md#terminalsgetpairingcode) - Get terminal pairing code
* [TerminalsRevokePairingCode](docs/sdks/terminals/README.md#terminalsrevokepairingcode) - Revoke terminal pairing code

### [Transfers](docs/sdks/transfers/README.md)

* [Create](docs/sdks/transfers/README.md#create) - Create transfer
* [Get](docs/sdks/transfers/README.md#get) - Get transfer

### [UnmatchedCreditTransfers](docs/sdks/unmatchedcredittransfers/README.md)

* [List](docs/sdks/unmatchedcredittransfers/README.md#list) - List unmatched credit transfers
* [Get](docs/sdks/unmatchedcredittransfers/README.md#get) - Get unmatched credit transfer
* [Match](docs/sdks/unmatchedcredittransfers/README.md#match) - Match unmatched credit transfer
* [Return](docs/sdks/unmatchedcredittransfers/README.md#return) - Return unmatched credit transfer

### [VerifyPayee](docs/sdks/verifypayee/README.md)

* [Create](docs/sdks/verifypayee/README.md#create) - Verify Payee

### [Wallets](docs/sdks/wallets/README.md)

* [RequestApplePaySession](docs/sdks/wallets/README.md#requestapplepaysession) - Request Apple Pay payment session

### [WebhookEvents](docs/sdks/webhookevents/README.md)

* [Get](docs/sdks/webhookevents/README.md#get) - Get a Webhook Event

### [Webhooks](docs/sdks/webhooks/README.md)

* [Create](docs/sdks/webhooks/README.md#create) - Create a webhook
* [List](docs/sdks/webhooks/README.md#list) - List all webhooks
* [Update](docs/sdks/webhooks/README.md#update) - Update a webhook
* [Get](docs/sdks/webhooks/README.md#get) - Get a webhook
* [Delete](docs/sdks/webhooks/README.md#delete) - Delete a webhook
* [Test](docs/sdks/webhooks/README.md#test) - Test a webhook

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Global Parameters [global-parameters] -->
## Global Parameters

Certain parameters are configured globally. These parameters may be set on the SDK client instance itself during initialization. When configured as an option during SDK initialization, These global values will be used as defaults on the operations that use them. When such operations are called, there is a place in each to override the global value, if needed.

For example, you can set `profileId` to `"<id>"` at SDK initialization and then you do not have to pass the same value on calls to operations like `List`. But if you want to do so you may, which will locally override the global setting. See the example code below for a demonstration.


### Available Globals

The following global parameters are available.
Global parameters can also be set via environment variable.

| Name            | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                              | Environment              |
| --------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| ProfileID       | string | The identifier referring to the [profile](get-profile) you wish to<br/>retrieve the resources for.<br/><br/>Most API credentials are linked to a single profile. In these cases the `profileId` must not be sent. For<br/>organization-level credentials such as OAuth access tokens however, the `profileId` parameter is required.                                                                     | CLIENT_PROFILE_ID        |
| Testmode        | bool   | Most API credentials are specifically created for either live mode or test mode. In those cases the `testmode` query<br/>parameter must not be sent. For organization-level credentials such as OAuth access tokens, you can enable test mode by<br/>setting the `testmode` query parameter to `true`.<br/><br/>Test entities cannot be retrieved when the endpoint is set to live mode, and vice versa. | CLIENT_TESTMODE          |
| CustomUserAgent | string | Custom user agent string to be appended to the default Mollie SDK user agent.                                                                                                                                                                                                                                                                                                                            | CLIENT_CUSTOM_USER_AGENT |

### Example

```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := client.New(
		client.WithTestmode(false),
		client.WithProfileID("<id>"),
		client.WithCustomUserAgent("<value>"),
		client.WithSecurity(components.Security{
			AdvancedAccessToken: client.Pointer(os.Getenv("CLIENT_ADVANCED_ACCESS_TOKEN")),
		}),
	)

	res, err := s.Balances.List(ctx, operations.ListBalancesRequest{
		Currency:         client.Pointer("EUR"),
		From:             client.Pointer("bal_gVMhHKqSSRYJyPsuoPNFH"),
		Limit:            client.Pointer[int64](50),
		IdempotencyKey:   client.Pointer("123e4567-e89b-12d3-a456-426"),
		XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
		XClientSignedAt:  client.Pointer("2025-01-01T12:00:00Z"),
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
<!-- End Global Parameters [global-parameters] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you make your SDK calls as usual, but the
returned response object will have a `Next` method that can be called to pull down the next group of results. If the
return value of `Next` is `nil`, then there are no more pages to be fetched.

Here's an example of one such pagination call:
```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := client.New(
		client.WithTestmode(false),
		client.WithSecurity(components.Security{
			AdvancedAccessToken: client.Pointer(os.Getenv("CLIENT_ADVANCED_ACCESS_TOKEN")),
		}),
	)

	res, err := s.Balances.List(ctx, operations.ListBalancesRequest{
		Currency:         client.Pointer("EUR"),
		From:             client.Pointer("bal_gVMhHKqSSRYJyPsuoPNFH"),
		Limit:            client.Pointer[int64](50),
		IdempotencyKey:   client.Pointer("123e4567-e89b-12d3-a456-426"),
		XClientSignature: client.Pointer("MEUCIQDx8sJvK3z..."),
		XClientSignedAt:  client.Pointer("2025-01-01T12:00:00Z"),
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
<!-- End Pagination [pagination] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `retry.Config` object to the call by using the `WithRetries` option:
```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"github.com/mollie/mollie-api-golang/retry"
	"log"
	"models/operations"
)

func main() {
	ctx := context.Background()

	s := client.New()

	res, err := s.Oauth.Generate(ctx, operations.OauthGenerateTokensSecurity{
		Username: "",
		Password: "",
	}, client.Pointer("123e4567-e89b-12d3-a456-426"), &operations.OauthGenerateTokensRequestBody{
		GrantType:    components.OauthGrantTypeAuthorizationCode,
		Code:         client.Pointer("auth_..."),
		RefreshToken: client.Pointer("refresh_..."),
		RedirectURI:  client.Pointer("https://example.com/redirect"),
	}, operations.WithRetries(
		retry.Config{
			Strategy: "backoff",
			Backoff: &retry.BackoffStrategy{
				InitialInterval: 1,
				MaxInterval:     50,
				Exponent:        1.1,
				MaxElapsedTime:  100,
			},
			RetryConnectionErrors: false,
		}))
	if err != nil {
		log.Fatal(err)
	}
	if res.Object != nil {
		// handle response
	}
}

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `WithRetryConfig` option at SDK initialization:
```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"github.com/mollie/mollie-api-golang/retry"
	"log"
)

func main() {
	ctx := context.Background()

	s := client.New(
		client.WithRetryConfig(
			retry.Config{
				Strategy: "backoff",
				Backoff: &retry.BackoffStrategy{
					InitialInterval: 1,
					MaxInterval:     50,
					Exponent:        1.1,
					MaxElapsedTime:  100,
				},
				RetryConnectionErrors: false,
			}),
	)

	res, err := s.Oauth.Generate(ctx, operations.OauthGenerateTokensSecurity{
		Username: "",
		Password: "",
	}, client.Pointer("123e4567-e89b-12d3-a456-426"), &operations.OauthGenerateTokensRequestBody{
		GrantType:    components.OauthGrantTypeAuthorizationCode,
		Code:         client.Pointer("auth_..."),
		RefreshToken: client.Pointer("refresh_..."),
		RedirectURI:  client.Pointer("https://example.com/redirect"),
	})
	if err != nil {
		log.Fatal(err)
	}
	if res.Object != nil {
		// handle response
	}
}

```
<!-- End Retries [retries] -->

<!-- Start Webhook Signature Validation [webhook-signature-validation] -->
## Webhook Signature Validation

The SDK includes a helper to validate Mollie webhook signatures using HMAC-SHA256.
Use it with the raw request body exactly as received by your web framework and the value of the
`X-Mollie-Signature` header.

```go
package main

import (
	"log"
	"os"

	webhooks "github.com/mollie/mollie-api-golang/utils/webhooks"
)

func main() {
	validator := webhooks.NewSignatureValidator(os.Getenv("MOLLIE_WEBHOOK_SECRET"))

	isVerified, err := validator.ValidatePayload(
		`{"id":"evt_123"}`,
		"sha256=<signature>",
	)
	if err != nil {
		if _, ok := err.(*webhooks.InvalidSignatureError); ok {
			log.Println("Webhook signature is invalid")
			return
		}

		log.Fatal(err)
	}

	if !isVerified {
		log.Println("No signature header was provided; treating it as a legacy webhook")
		return
	}

	log.Println("Webhook signature is valid")
}
```

You can also use the package helper when you do not want to instantiate the validator yourself:

```go
package main

import (
	"log"

	webhooks "github.com/mollie/mollie-api-golang/utils/webhooks"
)

func main() {
	isVerified, err := webhooks.Validate(
		`{"id":"evt_123"}`,
		[]string{"current_secret", "previous_secret"},
		"sha256=<signature>",
	)
	if err != nil {
		log.Fatal(err)
	}

	log.Println("verified:", isVerified)
}
```

Notes:

- `ValidatePayload()` returns `true` when at least one signature matches.
- It returns `false` when no signature is present, which lets you support legacy webhooks.
- It returns an `InvalidSignatureError` when a signature is present but does not match.
- Header values with the `sha256=` prefix are supported automatically.
<!-- End Webhook Signature Validation [webhook-signature-validation] -->

<!-- Start Error Handling [errors] -->
## Error Handling

Handling errors in this SDK should largely match your expectations. All operations return a response object or an error, they will never return both.

By Default, an API error will return `apierrors.APIError`. When custom error responses are specified for an operation, the SDK may also return their associated error. You can refer to respective *Errors* tables in SDK docs for more details on possible error types for each operation.

For example, the `Generate` function may return the following errors:

| Error Type              | Status Code   | Content Type         |
| ----------------------- | ------------- | -------------------- |
| apierrors.ErrorResponse | 400, 401, 429 | application/hal+json |
| apierrors.APIError      | 4XX, 5XX      | \*/\*                |

### Example

```go
package main

import (
	"context"
	"errors"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/apierrors"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
	ctx := context.Background()

	s := client.New()

	res, err := s.Oauth.Generate(ctx, operations.OauthGenerateTokensSecurity{
		Username: "",
		Password: "",
	}, client.Pointer("123e4567-e89b-12d3-a456-426"), &operations.OauthGenerateTokensRequestBody{
		GrantType:    components.OauthGrantTypeAuthorizationCode,
		Code:         client.Pointer("auth_..."),
		RefreshToken: client.Pointer("refresh_..."),
		RedirectURI:  client.Pointer("https://example.com/redirect"),
	})
	if err != nil {

		var e *apierrors.ErrorResponse
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}

		var e *apierrors.APIError
		if errors.As(err, &e) {
			// handle error
			log.Fatal(e.Error())
		}
	}
}

```
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally using the `WithServerURL(serverURL string)` option when initializing the SDK client instance. For example:
```go
package main

import (
	"context"
	client "github.com/mollie/mollie-api-golang"
	"github.com/mollie/mollie-api-golang/models/components"
	"github.com/mollie/mollie-api-golang/models/operations"
	"log"
)

func main() {
	ctx := context.Background()

	s := client.New(
		client.WithServerURL("https://api.mollie.com"),
	)

	res, err := s.Oauth.Generate(ctx, operations.OauthGenerateTokensSecurity{
		Username: "",
		Password: "",
	}, client.Pointer("123e4567-e89b-12d3-a456-426"), &operations.OauthGenerateTokensRequestBody{
		GrantType:    components.OauthGrantTypeAuthorizationCode,
		Code:         client.Pointer("auth_..."),
		RefreshToken: client.Pointer("refresh_..."),
		RedirectURI:  client.Pointer("https://example.com/redirect"),
	})
	if err != nil {
		log.Fatal(err)
	}
	if res.Object != nil {
		// handle response
	}
}

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Go SDK makes API calls that wrap an internal HTTP client. The requirements for the HTTP client are very simple. It must match this interface:

```go
type HTTPClient interface {
	Do(req *http.Request) (*http.Response, error)
}
```

The built-in `net/http` client satisfies this interface and a default client based on the built-in is provided by default. To replace this default with a client of your own, you can implement this interface yourself or provide your own client configured as desired. Here's a simple example, which adds a client with a 30 second timeout.

```go
import (
	"net/http"
	"time"

	"github.com/mollie/mollie-api-golang"
)

var (
	httpClient = &http.Client{Timeout: 30 * time.Second}
	sdkClient  = client.New(client.WithClient(httpClient))
)
```

This can be a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration.
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Special Types [types] -->
## Special Types

This SDK defines the following custom types to assist with marshalling and unmarshalling data.

### Date

`types.Date` is a wrapper around time.Time that allows for JSON marshaling a date string formatted as "2006-01-02".

#### Usage

```go
d1 := types.NewDate(time.Now()) // returns *types.Date

d2 := types.DateFromTime(time.Now()) // returns types.Date

d3, err := types.NewDateFromString("2019-01-01") // returns *types.Date, error

d4, err := types.DateFromString("2019-01-01") // returns types.Date, error

d5 := types.MustNewDateFromString("2019-01-01") // returns *types.Date and panics on error

d6 := types.MustDateFromString("2019-01-01") // returns types.Date and panics on error
```
<!-- End Special Types [types] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=client&utm_campaign=go)
