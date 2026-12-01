# Models

## Overview

### Available Operations

* [list](#list) - List models

## list

Lists the models that the deployment configures for the caller. `endpoints` reports which Platform endpoints accept each model. For a caller that passes the access check, a model without `endpoints.chat` is rejected at `/model`. Other request checks still apply.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-models-list" method="get" path="/api/models" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.models.list(page_size=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                  | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `page_size`                                                                | *Optional[int]*                                                            | :heavy_minus_sign:                                                         | Maximum number of models to return. Defaults to 20. Maximum is 100.        |
| `cursor`                                                                   | *Optional[str]*                                                            | :heavy_minus_sign:                                                         | Opaque pagination cursor from a previous response. Cursors do not expire.<br/> |
| `retries`                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)           | :heavy_minus_sign:                                                         | Configuration to override the default retry behavior of the client.        |

### Response

**[models.PlatformModelsListResponse](../../models/platformmodelslistresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |