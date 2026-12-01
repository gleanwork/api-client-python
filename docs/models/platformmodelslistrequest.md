# PlatformModelsListRequest


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `page_size`                                                                | *Optional[int]*                                                            | :heavy_minus_sign:                                                         | Maximum number of models to return. Defaults to 20. Maximum is 100.        |
| `cursor`                                                                   | *Optional[str]*                                                            | :heavy_minus_sign:                                                         | Opaque pagination cursor from a previous response. Cursors do not expire.<br/> |