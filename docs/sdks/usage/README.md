# Admin.Usage

## Overview

### Available Operations

* [get_pools](#get_pools) - Get pooled budget settings and capacity
* [update_pools](#update_pools) - Update pooled budget modes, dedicated rankings, and default alerts

## get_pools

Retrieve pooled-budget configuration, 100-pool cap usage, configured IdP group modes and dedicated priority rankings, pooled departments, and workspace-wide POOLED_BUDGET_DEFAULT alert thresholds. Requires admin.usage.limits:read and permission to read workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-admin-usage-pools-get" method="get" path="/api/admin/usage/pools" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.admin.usage.get_pools()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.PlatformUsagePoolsResponse](../../models/platformusagepoolsresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## update_pools

Update pooled IdP group modes (VISIBILITY_ONLY, STANDARD, or DEDICATED), dedicated pool priority ordering, and workspace-wide POOLED_BUDGET_DEFAULT notification thresholds. When both idp_group_updates and dedicated_rankings are supplied, mode updates are applied before priority ranking updates. Adding STANDARD or DEDICATED IdP groups beyond the 100-pool cap returns 409 Conflict. Requires admin.usage.limits:write and permission to edit workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-admin-usage-pools-update" method="patch" path="/api/admin/usage/pools" -->
```python
from glean.api_client import Glean, models
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.admin.usage.update_pools(request={
        "idp_group_updates": [
            {
                "idp_group_id": "g1.T0tUQTplbmdpbmVlcmluZw",
                "mode": models.PlatformUsagePoolMode.DEDICATED,
            },
        ],
        "dedicated_rankings": [
            "g1.T0tUQTplbmdpbmVlcmluZw",
        ],
        "pooled_budget_default_actions": [
            {
                "type": models.PlatformUsagePoolNotifyActionType.NOTIFY,
                "at_percent": 80.0,
            },
        ],
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [models.PlatformUpdateUsagePoolsRequestUnion](../../models/platformupdateusagepoolsrequestunion.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |
| `retries`                                                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                    | :heavy_minus_sign:                                                                                  | Configuration to override the default retry behavior of the client.                                 |

### Response

**[models.PlatformUsagePoolsResponse](../../models/platformusagepoolsresponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.PlatformProblemDetailError      | 400, 401, 403, 404, 408, 409, 413, 429 | application/problem+json               |
| errors.PlatformProblemDetailError      | 500, 503                               | application/problem+json               |
| errors.GleanError                      | 4XX, 5XX                               | \*/\*                                  |