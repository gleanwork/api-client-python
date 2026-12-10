# Client.Agents.Guardrails.Violations

## Overview

### Available Operations

* [create](#create) - Creates guardrails violations export
* [list](#list) - Lists guardrails violations exports
* [retrieve](#retrieve) - Gets guardrails violations export
* [download](#download) - Downloads guardrails violations export

## create

Creates a new guardrails violations export job. Returns immediately with status PENDING; poll GET /agents/guardrails/violations/exports/{id} until the job reaches a terminal state, then download the file.


### Example Usage

<!-- UsageSnippet language="python" operationID="createguardrailsviolationsexport" method="post" path="/rest/api/v1/agents/guardrails/violations/exports" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.client.agents.guardrails.violations.create(file_name="example.file")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                | Type                                                                                                                                                                     | Required                                                                                                                                                                 | Description                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `file_name`                                                                                                                                                              | *str*                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                       | Name for the export, without the `.jsonl` extension. Stored as-is; the `.jsonl` extension is appended only to the download file name at download time.<br/>              |
| `filters`                                                                                                                                                                | [Optional[models.AgentGuardrailsViolationFilters]](../../models/agentguardrailsviolationfilters.md)                                                                      | :heavy_minus_sign:                                                                                                                                                       | Filter criteria for guardrails violations. Each category accepts a list of string IDs. Unknown filter fields are rejected with HTTP 400.<br/>                            |
| `include_fields`                                                                                                                                                         | List[*str*]                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                       | Names of fields to write to each NDJSON row. Omit to export every available field; pass an explicit list to narrow the output. An empty list is rejected with HTTP 400.<br/> |
| `retries`                                                                                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                         | :heavy_minus_sign:                                                                                                                                                       | Configuration to override the default retry behavior of the client.                                                                                                      |

### Response

**[models.GuardrailsViolationsExport](../../models/guardrailsviolationsexport.md)**

### Errors

| Error Type        | Status Code       | Content Type      |
| ----------------- | ----------------- | ----------------- |
| errors.GleanError | 4XX, 5XX          | \*/\*             |

## list

Lists all guardrails violations exports ordered by start time descending.

### Example Usage

<!-- UsageSnippet language="python" operationID="listguardrailsviolationsexports" method="get" path="/rest/api/v1/agents/guardrails/violations/exports" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.client.agents.guardrails.violations.list()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ListGuardrailsViolationsExportsResponse](../../models/listguardrailsviolationsexportsresponse.md)**

### Errors

| Error Type        | Status Code       | Content Type      |
| ----------------- | ----------------- | ----------------- |
| errors.GleanError | 4XX, 5XX          | \*/\*             |

## retrieve

Gets export metadata and polls the job status.

### Example Usage

<!-- UsageSnippet language="python" operationID="getguardrailsviolationsexport" method="get" path="/rest/api/v1/agents/guardrails/violations/exports/{id}" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.client.agents.guardrails.violations.retrieve(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The ID of the export to fetch.                                      |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GuardrailsViolationsExport](../../models/guardrailsviolationsexport.md)**

### Errors

| Error Type        | Status Code       | Content Type      |
| ----------------- | ----------------- | ----------------- |
| errors.GleanError | 4XX, 5XX          | \*/\*             |

## download

Downloads the completed export file as an NDJSON stream (one violation per line).

### Example Usage

<!-- UsageSnippet language="python" operationID="downloadguardrailsviolationsexport" method="get" path="/rest/api/v1/agents/guardrails/violations/exports/{id}/download" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.client.agents.guardrails.violations.download(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The ID of the export to download.                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[str](../../models/.md)**

### Errors

| Error Type        | Status Code       | Content Type      |
| ----------------- | ----------------- | ----------------- |
| errors.GleanError | 4XX, 5XX          | \*/\*             |