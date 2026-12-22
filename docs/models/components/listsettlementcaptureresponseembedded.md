# ListSettlementCaptureResponseEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
in the response of Get capture when the `embed` parameter was used; never present on other capture
operations.


## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `Payment`                                                                         | [*components.PaymentResponseCore](../../models/components/paymentresponsecore.md) | :heavy_minus_sign:                                                                | N/A                                                                               |