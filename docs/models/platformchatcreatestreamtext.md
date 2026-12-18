# PlatformChatCreateStreamText

Optional configuration for the assistant's text response. When `format.type` is `JSON_SCHEMA`, the response is constrained to the supplied JSON schema and returned in `output[*].content[*].structured_output`. A `JSON_SCHEMA` request requires `model`, and the model must report `endpoints.chat.structured_output` in GET /api/models; otherwise the request is rejected at `/text/format`. Structured output is not supported when `stream` is true.



## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `format_`                                                                                                                 | [Optional[models.PlatformChatCreateStreamFormat]](../models/platformchatcreatestreamformat.md)                            | :heavy_minus_sign:                                                                                                        | Output format for the assistant text. TEXT is unconstrained. JSON_SCHEMA constrains the response to the supplied schema.<br/> |