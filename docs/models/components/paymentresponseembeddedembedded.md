# PaymentResponseEmbeddedEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
when the `embed` parameter was used.


## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `Captures`                                                                                    | [][components.CaptureResponse](../../models/components/captureresponse.md)                    | :heavy_minus_sign:                                                                            | The captures created for this payment. Only present when `embed=captures` is requested.       |
| `Refunds`                                                                                     | [][components.RefundResponse](../../models/components/refundresponse.md)                      | :heavy_minus_sign:                                                                            | The refunds created for this payment. Only present when `embed=refunds` is requested.         |
| `Chargebacks`                                                                                 | [][components.EntityChargeback](../../models/components/entitychargeback.md)                  | :heavy_minus_sign:                                                                            | The chargebacks created for this payment. Only present when `embed=chargebacks` is requested. |