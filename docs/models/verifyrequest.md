# VerifyRequest


## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `document_id`                                                                    | *str*                                                                            | :heavy_check_mark:                                                               | The document which is verified.                                                  |
| `action`                                                                         | [Optional[models.VerifyRequestAction]](../models/verifyrequestaction.md)         | :heavy_minus_sign:                                                               | The verification action is case-insensitive and defaults to VERIFY when omitted. |