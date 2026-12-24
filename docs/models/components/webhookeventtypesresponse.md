# WebhookEventTypesResponse

The list of events to enable for this webhook. You may specify `'*'` to add all events, except those
that require explicit selection.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.WebhookEventTypesResponsePaymentPaid

// Open enum: custom values can be created with a direct type cast
custom := components.WebhookEventTypesResponse("custom_value")
```


## Values

| Name                                                              | Value                                                             |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `WebhookEventTypesResponsePaymentPaid`                            | payment.paid                                                      |
| `WebhookEventTypesResponsePaymentAuthorized`                      | payment.authorized                                                |
| `WebhookEventTypesResponsePaymentFailed`                          | payment.failed                                                    |
| `WebhookEventTypesResponsePaymentCanceled`                        | payment.canceled                                                  |
| `WebhookEventTypesResponsePaymentExpired`                         | payment.expired                                                   |
| `WebhookEventTypesResponsePaymentPending`                         | payment.pending                                                   |
| `WebhookEventTypesResponseRefundQueued`                           | refund.queued                                                     |
| `WebhookEventTypesResponseRefundPending`                          | refund.pending                                                    |
| `WebhookEventTypesResponseRefundProcessing`                       | refund.processing                                                 |
| `WebhookEventTypesResponseRefundRefunded`                         | refund.refunded                                                   |
| `WebhookEventTypesResponseRefundFailed`                           | refund.failed                                                     |
| `WebhookEventTypesResponseRefundCanceled`                         | refund.canceled                                                   |
| `WebhookEventTypesResponseChargebackReceived`                     | chargeback.received                                               |
| `WebhookEventTypesResponseChargebackReversed`                     | chargeback.reversed                                               |
| `WebhookEventTypesResponseCaptureSucceeded`                       | capture.succeeded                                                 |
| `WebhookEventTypesResponseCaptureFailed`                          | capture.failed                                                    |
| `WebhookEventTypesResponsePaymentLinkPaid`                        | payment-link.paid                                                 |
| `WebhookEventTypesResponseBalanceTransactionCreated`              | balance-transaction.created                                       |
| `WebhookEventTypesResponsePayoutInitiated`                        | payout.initiated                                                  |
| `WebhookEventTypesResponsePayoutProcessingAtBank`                 | payout.processing-at-bank                                         |
| `WebhookEventTypesResponsePayoutCompleted`                        | payout.completed                                                  |
| `WebhookEventTypesResponsePayoutCanceled`                         | payout.canceled                                                   |
| `WebhookEventTypesResponsePayoutFailed`                           | payout.failed                                                     |
| `WebhookEventTypesResponseSalesInvoiceCreated`                    | sales-invoice.created                                             |
| `WebhookEventTypesResponseSalesInvoiceIssued`                     | sales-invoice.issued                                              |
| `WebhookEventTypesResponseSalesInvoiceCanceled`                   | sales-invoice.canceled                                            |
| `WebhookEventTypesResponseSalesInvoicePaid`                       | sales-invoice.paid                                                |
| `WebhookEventTypesResponseSalesInvoiceEInvoiceFailed`             | sales-invoice.e-invoice-failed                                    |
| `WebhookEventTypesResponseSalesInvoiceEInvoiceIssued`             | sales-invoice.e-invoice-issued                                    |
| `WebhookEventTypesResponseBusinessAccountTransferRequested`       | business-account-transfer.requested                               |
| `WebhookEventTypesResponseBusinessAccountTransferInitiated`       | business-account-transfer.initiated                               |
| `WebhookEventTypesResponseBusinessAccountTransferPendingReview`   | business-account-transfer.pending-review                          |
| `WebhookEventTypesResponseBusinessAccountTransferProcessed`       | business-account-transfer.processed                               |
| `WebhookEventTypesResponseBusinessAccountTransferFailed`          | business-account-transfer.failed                                  |
| `WebhookEventTypesResponseBusinessAccountTransferBlocked`         | business-account-transfer.blocked                                 |
| `WebhookEventTypesResponseBusinessAccountTransferReturned`        | business-account-transfer.returned                                |
| `WebhookEventTypesResponseBusinessAccountDraftTransferCreated`    | business-account-draft-transfer.created                           |
| `WebhookEventTypesResponseBusinessAccountDraftTransferApproved`   | business-account-draft-transfer.approved                          |
| `WebhookEventTypesResponseBusinessAccountDraftTransferDeclined`   | business-account-draft-transfer.declined                          |
| `WebhookEventTypesResponseBusinessAccountDraftTransferRequested`  | business-account-draft-transfer.requested                         |
| `WebhookEventTypesResponseBusinessAccountDraftTransferExecuted`   | business-account-draft-transfer.executed                          |
| `WebhookEventTypesResponseBusinessAccountDraftTransferFailed`     | business-account-draft-transfer.failed                            |
| `WebhookEventTypesResponseBusinessAccountCreated`                 | business-account.created                                          |
| `WebhookEventTypesResponseUnmatchedCreditTransferReceived`        | unmatched-credit-transfer.received                                |
| `WebhookEventTypesResponseUnmatchedCreditTransferMatched`         | unmatched-credit-transfer.matched                                 |
| `WebhookEventTypesResponseUnmatchedCreditTransferReturned`        | unmatched-credit-transfer.returned                                |
| `WebhookEventTypesResponseUnmatchedCreditTransferExpired`         | unmatched-credit-transfer.expired                                 |
| `WebhookEventTypesResponseUnmatchedCreditTransferMatchCompleted`  | unmatched-credit-transfer.match.completed                         |
| `WebhookEventTypesResponseUnmatchedCreditTransferMatchFailed`     | unmatched-credit-transfer.match.failed                            |
| `WebhookEventTypesResponseUnmatchedCreditTransferReturnCompleted` | unmatched-credit-transfer.return.completed                        |
| `WebhookEventTypesResponseUnmatchedCreditTransferReturnFailed`    | unmatched-credit-transfer.return.failed                           |
| `WebhookEventTypesResponseReportCompleted`                        | report.completed                                                  |
| `WebhookEventTypesResponseReportFailed`                           | report.failed                                                     |
| `WebhookEventTypesResponseDisputeCreated`                         | dispute.created                                                   |
| `WebhookEventTypesResponseDisputeUpdated`                         | dispute.updated                                                   |
| `WebhookEventTypesResponseDisputeResolved`                        | dispute.resolved                                                  |
| `WebhookEventTypesResponseFileAccepted`                           | file.accepted                                                     |
| `WebhookEventTypesResponseFileRejected`                           | file.rejected                                                     |
| `WebhookEventTypesResponseFileFailed`                             | file.failed                                                       |
| `WebhookEventTypesResponseWildcard`                               | *                                                                 |