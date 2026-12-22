# ListSettlementPaymentResponseEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
in the response of Get payment when the `embed` parameter was used; never present on the responses of
Create, Update, or Cancel payment.


## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `Captures`                                                                                    | [][components.EntityCaptureResponse](../../models/components/entitycaptureresponse.md)        | :heavy_minus_sign:                                                                            | The captures created for this payment. Only present when `embed=captures` is requested.       |
| `Refunds`                                                                                     | [][components.EntityRefundResponse](../../models/components/entityrefundresponse.md)          | :heavy_minus_sign:                                                                            | The refunds created for this payment. Only present when `embed=refunds` is requested.         |
| `Chargebacks`                                                                                 | [][components.EntityChargebackCore](../../models/components/entitychargebackcore.md)          | :heavy_minus_sign:                                                                            | The chargebacks created for this payment. Only present when `embed=chargebacks` is requested. |