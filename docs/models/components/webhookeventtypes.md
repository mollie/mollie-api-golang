# WebhookEventTypes

The list of events to enable for this webhook. You may specify `'*'` to add all events, except those
that require explicit selection.

## Example Usage

```go
import (
	"github.com/mollie/mollie-api-golang/models/components"
)

value := components.WebhookEventTypesPaymentPaid
```


## Values

| Name                                                      | Value                                                     |
| --------------------------------------------------------- | --------------------------------------------------------- |
| `WebhookEventTypesPaymentPaid`                            | payment.paid                                              |
| `WebhookEventTypesPaymentAuthorized`                      | payment.authorized                                        |
| `WebhookEventTypesPaymentFailed`                          | payment.failed                                            |
| `WebhookEventTypesPaymentCanceled`                        | payment.canceled                                          |
| `WebhookEventTypesPaymentExpired`                         | payment.expired                                           |
| `WebhookEventTypesPaymentPending`                         | payment.pending                                           |
| `WebhookEventTypesRefundQueued`                           | refund.queued                                             |
| `WebhookEventTypesRefundPending`                          | refund.pending                                            |
| `WebhookEventTypesRefundProcessing`                       | refund.processing                                         |
| `WebhookEventTypesRefundRefunded`                         | refund.refunded                                           |
| `WebhookEventTypesRefundFailed`                           | refund.failed                                             |
| `WebhookEventTypesRefundCanceled`                         | refund.canceled                                           |
| `WebhookEventTypesChargebackReceived`                     | chargeback.received                                       |
| `WebhookEventTypesChargebackReversed`                     | chargeback.reversed                                       |
| `WebhookEventTypesCaptureSucceeded`                       | capture.succeeded                                         |
| `WebhookEventTypesCaptureFailed`                          | capture.failed                                            |
| `WebhookEventTypesPaymentLinkPaid`                        | payment-link.paid                                         |
| `WebhookEventTypesBalanceTransactionCreated`              | balance-transaction.created                               |
| `WebhookEventTypesPayoutInitiated`                        | payout.initiated                                          |
| `WebhookEventTypesPayoutProcessingAtBank`                 | payout.processing-at-bank                                 |
| `WebhookEventTypesPayoutCompleted`                        | payout.completed                                          |
| `WebhookEventTypesPayoutCanceled`                         | payout.canceled                                           |
| `WebhookEventTypesPayoutFailed`                           | payout.failed                                             |
| `WebhookEventTypesSalesInvoiceCreated`                    | sales-invoice.created                                     |
| `WebhookEventTypesSalesInvoiceIssued`                     | sales-invoice.issued                                      |
| `WebhookEventTypesSalesInvoiceCanceled`                   | sales-invoice.canceled                                    |
| `WebhookEventTypesSalesInvoicePaid`                       | sales-invoice.paid                                        |
| `WebhookEventTypesSalesInvoiceEInvoiceFailed`             | sales-invoice.e-invoice-failed                            |
| `WebhookEventTypesSalesInvoiceEInvoiceIssued`             | sales-invoice.e-invoice-issued                            |
| `WebhookEventTypesBusinessAccountTransferRequested`       | business-account-transfer.requested                       |
| `WebhookEventTypesBusinessAccountTransferInitiated`       | business-account-transfer.initiated                       |
| `WebhookEventTypesBusinessAccountTransferPendingReview`   | business-account-transfer.pending-review                  |
| `WebhookEventTypesBusinessAccountTransferProcessed`       | business-account-transfer.processed                       |
| `WebhookEventTypesBusinessAccountTransferFailed`          | business-account-transfer.failed                          |
| `WebhookEventTypesBusinessAccountTransferBlocked`         | business-account-transfer.blocked                         |
| `WebhookEventTypesBusinessAccountTransferReturned`        | business-account-transfer.returned                        |
| `WebhookEventTypesBusinessAccountDraftTransferCreated`    | business-account-draft-transfer.created                   |
| `WebhookEventTypesBusinessAccountDraftTransferApproved`   | business-account-draft-transfer.approved                  |
| `WebhookEventTypesBusinessAccountDraftTransferDeclined`   | business-account-draft-transfer.declined                  |
| `WebhookEventTypesBusinessAccountDraftTransferRequested`  | business-account-draft-transfer.requested                 |
| `WebhookEventTypesBusinessAccountDraftTransferExecuted`   | business-account-draft-transfer.executed                  |
| `WebhookEventTypesBusinessAccountDraftTransferFailed`     | business-account-draft-transfer.failed                    |
| `WebhookEventTypesBusinessAccountCreated`                 | business-account.created                                  |
| `WebhookEventTypesUnmatchedCreditTransferReceived`        | unmatched-credit-transfer.received                        |
| `WebhookEventTypesUnmatchedCreditTransferMatched`         | unmatched-credit-transfer.matched                         |
| `WebhookEventTypesUnmatchedCreditTransferReturned`        | unmatched-credit-transfer.returned                        |
| `WebhookEventTypesUnmatchedCreditTransferExpired`         | unmatched-credit-transfer.expired                         |
| `WebhookEventTypesUnmatchedCreditTransferMatchCompleted`  | unmatched-credit-transfer.match.completed                 |
| `WebhookEventTypesUnmatchedCreditTransferMatchFailed`     | unmatched-credit-transfer.match.failed                    |
| `WebhookEventTypesUnmatchedCreditTransferReturnCompleted` | unmatched-credit-transfer.return.completed                |
| `WebhookEventTypesUnmatchedCreditTransferReturnFailed`    | unmatched-credit-transfer.return.failed                   |
| `WebhookEventTypesReportCompleted`                        | report.completed                                          |
| `WebhookEventTypesReportFailed`                           | report.failed                                             |
| `WebhookEventTypesDisputeCreated`                         | dispute.created                                           |
| `WebhookEventTypesDisputeUpdated`                         | dispute.updated                                           |
| `WebhookEventTypesDisputeResolved`                        | dispute.resolved                                          |
| `WebhookEventTypesFileAccepted`                           | file.accepted                                             |
| `WebhookEventTypesFileRejected`                           | file.rejected                                             |
| `WebhookEventTypesFileFailed`                             | file.failed                                               |
| `WebhookEventTypesWildcard`                               | *                                                         |