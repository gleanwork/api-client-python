# PlatformModelsListResponse

A paginated list of models configured for the caller.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `results`                                                             | List[[models.PlatformModel](../models/platformmodel.md)]              | :heavy_check_mark:                                                    | Models configured for the caller, ordered by `id`.                    |
| `has_more`                                                            | *bool*                                                                | :heavy_check_mark:                                                    | Whether additional results are available.                             |
| `next_cursor`                                                         | *Nullable[str]*                                                       | :heavy_check_mark:                                                    | Cursor for the next page, or null when no more results are available. |
| `request_id`                                                          | *str*                                                                 | :heavy_check_mark:                                                    | Platform-generated request ID for support correlation.                |