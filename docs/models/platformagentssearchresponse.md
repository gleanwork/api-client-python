# PlatformAgentsSearchResponse


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `agents`                                                                | List[[models.PlatformAgent](../models/platformagent.md)]                | :heavy_check_mark:                                                      | Agents on this page that match the search request.                      |
| `has_more`                                                              | *bool*                                                                  | :heavy_check_mark:                                                      | Whether more matching agents are available after this page.             |
| `next_cursor`                                                           | *OptionalNullable[str]*                                                 | :heavy_minus_sign:                                                      | Opaque cursor for the next page; null or absent when has_more is false. |
| `request_id`                                                            | *str*                                                                   | :heavy_check_mark:                                                      | Platform-generated request ID for support correlation.                  |