# PlatformAgentVersionsListResponse

One page of saved versions of an agent.


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `results`                                                               | List[[models.PlatformAgentVersion](../models/platformagentversion.md)]  | :heavy_check_mark:                                                      | Versions of the agent, newest first.                                    |
| `has_more`                                                              | *bool*                                                                  | :heavy_check_mark:                                                      | Whether more versions are available after this page.                    |
| `next_cursor`                                                           | *OptionalNullable[str]*                                                 | :heavy_minus_sign:                                                      | Opaque cursor for the next page; null or absent when has_more is false. |
| `request_id`                                                            | *str*                                                                   | :heavy_check_mark:                                                      | Platform-generated request ID for support correlation.                  |