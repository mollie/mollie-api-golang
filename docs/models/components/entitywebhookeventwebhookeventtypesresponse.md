# EntityWebhookEventWebhookEventTypesResponse

The list of events to enable for this webhook. You may specify `'*'` to add all events, except those
that require explicit selection.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EntityWebhookEventWebhookEventTypesResponsePaymentPaid

// Open enum: custom values can be created with a direct type cast
custom := components.EntityWebhookEventWebhookEventTypesResponse("custom_value")
```


## Values

| Name                                                                                | Value                                                                               |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `EntityWebhookEventWebhookEventTypesResponsePaymentPaid`                            | payment.paid                                                                        |
| `EntityWebhookEventWebhookEventTypesResponsePaymentAuthorized`                      | payment.authorized                                                                  |
| `EntityWebhookEventWebhookEventTypesResponsePaymentFailed`                          | payment.failed                                                                      |
| `EntityWebhookEventWebhookEventTypesResponsePaymentCanceled`                        | payment.canceled                                                                    |
| `EntityWebhookEventWebhookEventTypesResponsePaymentExpired`                         | payment.expired                                                                     |
| `EntityWebhookEventWebhookEventTypesResponsePaymentPending`                         | payment.pending                                                                     |
| `EntityWebhookEventWebhookEventTypesResponseRefundQueued`                           | refund.queued                                                                       |
| `EntityWebhookEventWebhookEventTypesResponseRefundPending`                          | refund.pending                                                                      |
| `EntityWebhookEventWebhookEventTypesResponseRefundProcessing`                       | refund.processing                                                                   |
| `EntityWebhookEventWebhookEventTypesResponseRefundRefunded`                         | refund.refunded                                                                     |
| `EntityWebhookEventWebhookEventTypesResponseRefundFailed`                           | refund.failed                                                                       |
| `EntityWebhookEventWebhookEventTypesResponseRefundCanceled`                         | refund.canceled                                                                     |
| `EntityWebhookEventWebhookEventTypesResponseChargebackReceived`                     | chargeback.received                                                                 |
| `EntityWebhookEventWebhookEventTypesResponseChargebackReversed`                     | chargeback.reversed                                                                 |
| `EntityWebhookEventWebhookEventTypesResponseCaptureSucceeded`                       | capture.succeeded                                                                   |
| `EntityWebhookEventWebhookEventTypesResponseCaptureFailed`                          | capture.failed                                                                      |
| `EntityWebhookEventWebhookEventTypesResponsePaymentLinkPaid`                        | payment-link.paid                                                                   |
| `EntityWebhookEventWebhookEventTypesResponseBalanceTransactionCreated`              | balance-transaction.created                                                         |
| `EntityWebhookEventWebhookEventTypesResponsePayoutInitiated`                        | payout.initiated                                                                    |
| `EntityWebhookEventWebhookEventTypesResponsePayoutProcessingAtBank`                 | payout.processing-at-bank                                                           |
| `EntityWebhookEventWebhookEventTypesResponsePayoutCompleted`                        | payout.completed                                                                    |
| `EntityWebhookEventWebhookEventTypesResponsePayoutCanceled`                         | payout.canceled                                                                     |
| `EntityWebhookEventWebhookEventTypesResponsePayoutFailed`                           | payout.failed                                                                       |
| `EntityWebhookEventWebhookEventTypesResponseSalesInvoiceCreated`                    | sales-invoice.created                                                               |
| `EntityWebhookEventWebhookEventTypesResponseSalesInvoiceIssued`                     | sales-invoice.issued                                                                |
| `EntityWebhookEventWebhookEventTypesResponseSalesInvoiceCanceled`                   | sales-invoice.canceled                                                              |
| `EntityWebhookEventWebhookEventTypesResponseSalesInvoicePaid`                       | sales-invoice.paid                                                                  |
| `EntityWebhookEventWebhookEventTypesResponseSalesInvoiceEInvoiceFailed`             | sales-invoice.e-invoice-failed                                                      |
| `EntityWebhookEventWebhookEventTypesResponseSalesInvoiceEInvoiceIssued`             | sales-invoice.e-invoice-issued                                                      |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountTransferRequested`       | business-account-transfer.requested                                                 |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountTransferInitiated`       | business-account-transfer.initiated                                                 |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountTransferPendingReview`   | business-account-transfer.pending-review                                            |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountTransferProcessed`       | business-account-transfer.processed                                                 |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountTransferFailed`          | business-account-transfer.failed                                                    |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountTransferBlocked`         | business-account-transfer.blocked                                                   |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountTransferReturned`        | business-account-transfer.returned                                                  |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountDraftTransferCreated`    | business-account-draft-transfer.created                                             |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountDraftTransferApproved`   | business-account-draft-transfer.approved                                            |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountDraftTransferDeclined`   | business-account-draft-transfer.declined                                            |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountDraftTransferRequested`  | business-account-draft-transfer.requested                                           |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountDraftTransferExecuted`   | business-account-draft-transfer.executed                                            |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountDraftTransferFailed`     | business-account-draft-transfer.failed                                              |
| `EntityWebhookEventWebhookEventTypesResponseBusinessAccountCreated`                 | business-account.created                                                            |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferReceived`        | unmatched-credit-transfer.received                                                  |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferMatched`         | unmatched-credit-transfer.matched                                                   |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferReturned`        | unmatched-credit-transfer.returned                                                  |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferExpired`         | unmatched-credit-transfer.expired                                                   |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferMatchCompleted`  | unmatched-credit-transfer.match.completed                                           |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferMatchFailed`     | unmatched-credit-transfer.match.failed                                              |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferReturnCompleted` | unmatched-credit-transfer.return.completed                                          |
| `EntityWebhookEventWebhookEventTypesResponseUnmatchedCreditTransferReturnFailed`    | unmatched-credit-transfer.return.failed                                             |
| `EntityWebhookEventWebhookEventTypesResponseReportCompleted`                        | report.completed                                                                    |
| `EntityWebhookEventWebhookEventTypesResponseReportFailed`                           | report.failed                                                                       |
| `EntityWebhookEventWebhookEventTypesResponseDisputeCreated`                         | dispute.created                                                                     |
| `EntityWebhookEventWebhookEventTypesResponseDisputeUpdated`                         | dispute.updated                                                                     |
| `EntityWebhookEventWebhookEventTypesResponseDisputeResolved`                        | dispute.resolved                                                                    |
| `EntityWebhookEventWebhookEventTypesResponseFileAccepted`                           | file.accepted                                                                       |
| `EntityWebhookEventWebhookEventTypesResponseFileRejected`                           | file.rejected                                                                       |
| `EntityWebhookEventWebhookEventTypesResponseFileFailed`                             | file.failed                                                                         |
| `EntityWebhookEventWebhookEventTypesResponseWildcard`                               | *                                                                                   |