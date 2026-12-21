# EntityWebhookEventWebhookEventTypes

The list of events to enable for this webhook. You may specify `'*'` to add all events, except those
that require explicit selection.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.EntityWebhookEventWebhookEventTypesPaymentPaid

// Open enum: custom values can be created with a direct type cast
custom := components.EntityWebhookEventWebhookEventTypes("custom_value")
```


## Values

| Name                                                                        | Value                                                                       |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `EntityWebhookEventWebhookEventTypesPaymentPaid`                            | payment.paid                                                                |
| `EntityWebhookEventWebhookEventTypesPaymentAuthorized`                      | payment.authorized                                                          |
| `EntityWebhookEventWebhookEventTypesPaymentFailed`                          | payment.failed                                                              |
| `EntityWebhookEventWebhookEventTypesPaymentCanceled`                        | payment.canceled                                                            |
| `EntityWebhookEventWebhookEventTypesPaymentExpired`                         | payment.expired                                                             |
| `EntityWebhookEventWebhookEventTypesPaymentPending`                         | payment.pending                                                             |
| `EntityWebhookEventWebhookEventTypesRefundQueued`                           | refund.queued                                                               |
| `EntityWebhookEventWebhookEventTypesRefundPending`                          | refund.pending                                                              |
| `EntityWebhookEventWebhookEventTypesRefundProcessing`                       | refund.processing                                                           |
| `EntityWebhookEventWebhookEventTypesRefundRefunded`                         | refund.refunded                                                             |
| `EntityWebhookEventWebhookEventTypesRefundFailed`                           | refund.failed                                                               |
| `EntityWebhookEventWebhookEventTypesRefundCanceled`                         | refund.canceled                                                             |
| `EntityWebhookEventWebhookEventTypesChargebackReceived`                     | chargeback.received                                                         |
| `EntityWebhookEventWebhookEventTypesChargebackReversed`                     | chargeback.reversed                                                         |
| `EntityWebhookEventWebhookEventTypesCaptureSucceeded`                       | capture.succeeded                                                           |
| `EntityWebhookEventWebhookEventTypesCaptureFailed`                          | capture.failed                                                              |
| `EntityWebhookEventWebhookEventTypesPaymentLinkPaid`                        | payment-link.paid                                                           |
| `EntityWebhookEventWebhookEventTypesBalanceTransactionCreated`              | balance-transaction.created                                                 |
| `EntityWebhookEventWebhookEventTypesPayoutInitiated`                        | payout.initiated                                                            |
| `EntityWebhookEventWebhookEventTypesPayoutProcessingAtBank`                 | payout.processing-at-bank                                                   |
| `EntityWebhookEventWebhookEventTypesPayoutCompleted`                        | payout.completed                                                            |
| `EntityWebhookEventWebhookEventTypesPayoutCanceled`                         | payout.canceled                                                             |
| `EntityWebhookEventWebhookEventTypesPayoutFailed`                           | payout.failed                                                               |
| `EntityWebhookEventWebhookEventTypesSalesInvoiceCreated`                    | sales-invoice.created                                                       |
| `EntityWebhookEventWebhookEventTypesSalesInvoiceIssued`                     | sales-invoice.issued                                                        |
| `EntityWebhookEventWebhookEventTypesSalesInvoiceCanceled`                   | sales-invoice.canceled                                                      |
| `EntityWebhookEventWebhookEventTypesSalesInvoicePaid`                       | sales-invoice.paid                                                          |
| `EntityWebhookEventWebhookEventTypesSalesInvoiceEInvoiceFailed`             | sales-invoice.e-invoice-failed                                              |
| `EntityWebhookEventWebhookEventTypesSalesInvoiceEInvoiceIssued`             | sales-invoice.e-invoice-issued                                              |
| `EntityWebhookEventWebhookEventTypesBusinessAccountTransferRequested`       | business-account-transfer.requested                                         |
| `EntityWebhookEventWebhookEventTypesBusinessAccountTransferInitiated`       | business-account-transfer.initiated                                         |
| `EntityWebhookEventWebhookEventTypesBusinessAccountTransferPendingReview`   | business-account-transfer.pending-review                                    |
| `EntityWebhookEventWebhookEventTypesBusinessAccountTransferProcessed`       | business-account-transfer.processed                                         |
| `EntityWebhookEventWebhookEventTypesBusinessAccountTransferFailed`          | business-account-transfer.failed                                            |
| `EntityWebhookEventWebhookEventTypesBusinessAccountTransferBlocked`         | business-account-transfer.blocked                                           |
| `EntityWebhookEventWebhookEventTypesBusinessAccountTransferReturned`        | business-account-transfer.returned                                          |
| `EntityWebhookEventWebhookEventTypesBusinessAccountDraftTransferCreated`    | business-account-draft-transfer.created                                     |
| `EntityWebhookEventWebhookEventTypesBusinessAccountDraftTransferApproved`   | business-account-draft-transfer.approved                                    |
| `EntityWebhookEventWebhookEventTypesBusinessAccountDraftTransferDeclined`   | business-account-draft-transfer.declined                                    |
| `EntityWebhookEventWebhookEventTypesBusinessAccountDraftTransferRequested`  | business-account-draft-transfer.requested                                   |
| `EntityWebhookEventWebhookEventTypesBusinessAccountDraftTransferExecuted`   | business-account-draft-transfer.executed                                    |
| `EntityWebhookEventWebhookEventTypesBusinessAccountDraftTransferFailed`     | business-account-draft-transfer.failed                                      |
| `EntityWebhookEventWebhookEventTypesBusinessAccountCreated`                 | business-account.created                                                    |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferReceived`        | unmatched-credit-transfer.received                                          |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferMatched`         | unmatched-credit-transfer.matched                                           |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferReturned`        | unmatched-credit-transfer.returned                                          |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferExpired`         | unmatched-credit-transfer.expired                                           |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferMatchCompleted`  | unmatched-credit-transfer.match.completed                                   |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferMatchFailed`     | unmatched-credit-transfer.match.failed                                      |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferReturnCompleted` | unmatched-credit-transfer.return.completed                                  |
| `EntityWebhookEventWebhookEventTypesUnmatchedCreditTransferReturnFailed`    | unmatched-credit-transfer.return.failed                                     |
| `EntityWebhookEventWebhookEventTypesReportCompleted`                        | report.completed                                                            |
| `EntityWebhookEventWebhookEventTypesReportFailed`                           | report.failed                                                               |
| `EntityWebhookEventWebhookEventTypesDisputeCreated`                         | dispute.created                                                             |
| `EntityWebhookEventWebhookEventTypesDisputeUpdated`                         | dispute.updated                                                             |
| `EntityWebhookEventWebhookEventTypesDisputeResolved`                        | dispute.resolved                                                            |
| `EntityWebhookEventWebhookEventTypesFileAccepted`                           | file.accepted                                                               |
| `EntityWebhookEventWebhookEventTypesFileRejected`                           | file.rejected                                                               |
| `EntityWebhookEventWebhookEventTypesFileFailed`                             | file.failed                                                                 |
| `EntityWebhookEventWebhookEventTypesWildcard`                               | *                                                                           |