# CreateDefenseRequestEvidence


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        | Example                                                            |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `FileID`                                                           | `string`                                                           | :heavy_check_mark:                                                 | The ID of an uploaded evidence file.                               | file_1A2B3C4D5E                                                    |
| `Description`                                                      | `*string`                                                          | :heavy_minus_sign:                                                 | A short description of the evidence.                               | Shipping confirmation                                              |
| `Type`                                                             | [components.EvidenceType](../../models/components/evidencetype.md) | :heavy_check_mark:                                                 | The type of evidence attached to a dispute defense.                | shipping-proof                                                     |