# PlatformUsagePoolsResponse

Response envelope for pooled budget settings operations.


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `usage_pools`                                                                | [models.PlatformUsagePoolsResource](../models/platformusagepoolsresource.md) | :heavy_check_mark:                                                           | Pooled budget settings, capacity, and default alert thresholds.              |
| `request_id`                                                                 | *str*                                                                        | :heavy_check_mark:                                                           | Server-assigned request identifier.                                          |