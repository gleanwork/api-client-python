# Agents

## Overview

### Available Operations

* [create](#create) - Create agent
* [search](#search) - Search agents
* [get](#get) - Get agent
* [update](#update) - Update agent
* [delete](#delete) - Delete agent
* [get_schemas](#get_schemas) - Get agent schemas
* [list_runs](#list_runs) - List agent runs
* [create_run](#create_run) - Create agent run
* [get_run](#get_run) - Get agent run
* [cancel_run](#cancel_run) - Cancel an agent run
* [respond_to_run](#respond_to_run) - Respond to agent run approvals
* [list_versions](#list_versions) - List agent versions
* [create_version](#create_version) - Create agent version
* [get_version](#get_version) - Get agent version
* [delete_version](#delete_version) - Delete agent version
* [create_run_stream](#create_run_stream) - Create a streaming agent run

## create

Create an agent from its complete definition. The agent is published unless `draft` is true.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-create" method="post" path="/api/agents" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.create(name="HR Policy Agent", instructions="Answer employee questions about HR policies and benefits.", subagents=[
        {
            "name": "HR Policy Agent",
        },
    ], draft=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                                                                                                                                                                      | *str*                                                                                                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                                                                                                          | Human-readable name.                                                                                                                                                                                                                                        | HR Policy Agent                                                                                                                                                                                                                                             |
| `description`                                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                          | Description of the agent's purpose and behavior.                                                                                                                                                                                                            |                                                                                                                                                                                                                                                             |
| `instructions`                                                                                                                                                                                                                                              | *Optional[str]*                                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                          | System prompt the agent follows.                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                             |
| `skills`                                                                                                                                                                                                                                                    | List[[models.PlatformAgentSkill](../../models/platformagentskill.md)]                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                                          | Skills defined inline.                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                             |
| `dependencies`                                                                                                                                                                                                                                              | List[[models.PlatformAgentDependency](../../models/platformagentdependency.md)]                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                          | Published artifacts referenced by platform ID. Their content is not inlined in `skills` or `subagents`.<br/>                                                                                                                                                |                                                                                                                                                                                                                                                             |
| `tools`                                                                                                                                                                                                                                                     | List[[models.PlatformAgentToolset](../../models/platformagenttoolset.md)]                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                                          | Tool providers and the subset of their tools available to the agent.                                                                                                                                                                                        |                                                                                                                                                                                                                                                             |
| `glean_search_config`                                                                                                                                                                                                                                       | [Optional[models.PlatformAgentGleanSearchConfig]](../../models/platformagentgleansearchconfig.md)                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                          | Glean Search configuration. When omitted, Glean Search is disabled for the agent. An empty object searches all company knowledge available to the invoking user. Populated lists restrict search to the union of the listed datasource instances and URLs.<br/> |                                                                                                                                                                                                                                                             |
| `model`                                                                                                                                                                                                                                                     | [Optional[models.PlatformAgentLlmModel]](../../models/platformagentllmmodel.md)                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                          | Agentic model the agent runs on and its reasoning effort.                                                                                                                                                                                                   |                                                                                                                                                                                                                                                             |
| `service_credentials`                                                                                                                                                                                                                                       | List[[models.PlatformAgentServiceCredential](../../models/platformagentservicecredential.md)]                                                                                                                                                               | :heavy_minus_sign:                                                                                                                                                                                                                                          | Service credentials the agent uses to call tools.                                                                                                                                                                                                           |                                                                                                                                                                                                                                                             |
| `use_agent_identity`                                                                                                                                                                                                                                        | *Optional[bool]*                                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                                          | Whether the agent acts with its own identity instead of the invoking user's. Cannot be changed after the agent is created.<br/>                                                                                                                             |                                                                                                                                                                                                                                                             |
| `channels`                                                                                                                                                                                                                                                  | [Optional[models.PlatformAgentChannels]](../../models/platformagentchannels.md)                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                          | Messaging channels the agent is deployed to. Requires `use_agent_identity`.                                                                                                                                                                                 |                                                                                                                                                                                                                                                             |
| `subagents`                                                                                                                                                                                                                                                 | List[[models.PlatformSubagent](../../models/platformsubagent.md)]                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                          | Subagents the agent dispatches work to. Subagents cannot contain subagents, and their dependencies may only reference published skills.<br/>                                                                                                                |                                                                                                                                                                                                                                                             |
| `trigger`                                                                                                                                                                                                                                                   | [Optional[models.PlatformAgentTrigger]](../../models/platformagenttrigger.md)                                                                                                                                                                               | :heavy_minus_sign:                                                                                                                                                                                                                                          | How the agent is invoked. Applies to top-level agents only.                                                                                                                                                                                                 |                                                                                                                                                                                                                                                             |
| `draft`                                                                                                                                                                                                                                                     | *Optional[bool]*                                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                                          | Whether to save the agent as an unpublished draft instead of publishing it.<br/>                                                                                                                                                                            |                                                                                                                                                                                                                                                             |
| `retries`                                                                                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                                                                                         |                                                                                                                                                                                                                                                             |

### Response

**[models.PlatformAgentGetResponse](../../models/platformagentgetresponse.md)**

### Errors

| Error Type                                  | Status Code                                 | Content Type                                |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| errors.PlatformProblemDetailError           | 400, 401, 403, 404, 408, 409, 413, 422, 429 | application/problem+json                    |
| errors.PlatformProblemDetailError           | 500, 503                                    | application/problem+json                    |
| errors.GleanError                           | 4XX, 5XX                                    | \*/\*                                       |

## search

Search agents available to the authenticated user by agent name. Results come one page at a time. When has_more is true, send next_cursor as cursor, with the same name, to get the next page.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-search" method="post" path="/api/agents/search" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.search(name="HR Policy Agent", page_size=100, cursor="")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              | Example                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                   | *Optional[str]*                                                                                          | :heavy_minus_sign:                                                                                       | Case-insensitive substring to match against agent names. If omitted or empty, no name filter is applied. | HR Policy Agent                                                                                          |
| `page_size`                                                                                              | *Optional[int]*                                                                                          | :heavy_minus_sign:                                                                                       | Maximum number of agents to return. Defaults to 100. Maximum is 100.                                     |                                                                                                          |
| `cursor`                                                                                                 | *Optional[str]*                                                                                          | :heavy_minus_sign:                                                                                       | Opaque pagination cursor from a previous response. Send the same name that the previous request used.<br/> |                                                                                                          |
| `retries`                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                         | :heavy_minus_sign:                                                                                       | Configuration to override the default retry behavior of the client.                                      |                                                                                                          |

### Response

**[models.PlatformAgentsSearchResponse](../../models/platformagentssearchresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 413, 429 | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## get

Retrieve details for an agent available to the authenticated user.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-get" method="get" path="/api/agents/{agent_id}" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.get(agent_id="{agent_id}")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `agent_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | ID of the agent to retrieve.                                        | {agent_id}                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.PlatformAgentGetResponse](../../models/platformagentgetresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## update

Update an agent. Supplied fields replace their saved values, and omitted fields are kept. Updates to a published agent are published. Updates to a draft agent stay in its draft until `draft` is false.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-update" method="patch" path="/api/agents/{agent_id}" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.update(agent_id="{agent_id}", instructions="Answer questions using the latest HR policies.", subagents=[
        {
            "name": "HR Policy Agent",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                               | Type                                                                                                                                                                                                                                                                    | Required                                                                                                                                                                                                                                                                | Description                                                                                                                                                                                                                                                             | Example                                                                                                                                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agent_id`                                                                                                                                                                                                                                                              | *str*                                                                                                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                                                                      | The ID of the agent to update.                                                                                                                                                                                                                                          | {agent_id}                                                                                                                                                                                                                                                              |
| `name`                                                                                                                                                                                                                                                                  | *Optional[str]*                                                                                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Human-readable name.                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                         |
| `description`                                                                                                                                                                                                                                                           | *Optional[str]*                                                                                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Description of the agent's purpose and behavior.                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                         |
| `instructions`                                                                                                                                                                                                                                                          | *Optional[str]*                                                                                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                      | System prompt the agent follows.                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                         |
| `skills`                                                                                                                                                                                                                                                                | List[[models.PlatformAgentSkill](../../models/platformagentskill.md)]                                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Skills defined inline. The supplied list replaces the entire saved list.<br/>                                                                                                                                                                                           |                                                                                                                                                                                                                                                                         |
| `dependencies`                                                                                                                                                                                                                                                          | List[[models.PlatformAgentDependency](../../models/platformagentdependency.md)]                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Published artifacts referenced by platform ID. Their content is not inlined in `skills` or `subagents`. The supplied list replaces the entire saved list.<br/>                                                                                                          |                                                                                                                                                                                                                                                                         |
| `tools`                                                                                                                                                                                                                                                                 | List[[models.PlatformAgentToolset](../../models/platformagenttoolset.md)]                                                                                                                                                                                               | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Tool providers and the subset of their tools available to the agent. The supplied list replaces the entire saved list.<br/>                                                                                                                                             |                                                                                                                                                                                                                                                                         |
| `glean_search_config`                                                                                                                                                                                                                                                   | [OptionalNullable[models.PlatformAgentGleanSearchConfig]](../../models/platformagentgleansearchconfig.md)                                                                                                                                                               | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Glean Search configuration. The supplied object replaces the entire saved configuration, including `datasource_instances` and `urls`, so omitted fields are not kept. Send `null` to turn off Glean Search.<br/>                                                        |                                                                                                                                                                                                                                                                         |
| `model`                                                                                                                                                                                                                                                                 | [Optional[models.PlatformAgentLlmModel]](../../models/platformagentllmmodel.md)                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Agentic model the agent runs on and its reasoning effort.                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                         |
| `service_credentials`                                                                                                                                                                                                                                                   | List[[models.PlatformAgentServiceCredential](../../models/platformagentservicecredential.md)]                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Service credentials the agent uses to call tools. The supplied list replaces the entire saved list.<br/>                                                                                                                                                                |                                                                                                                                                                                                                                                                         |
| `channels`                                                                                                                                                                                                                                                              | [Optional[models.PlatformAgentChannels]](../../models/platformagentchannels.md)                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Messaging channels the agent is deployed to. Requires `use_agent_identity`.                                                                                                                                                                                             |                                                                                                                                                                                                                                                                         |
| `subagents`                                                                                                                                                                                                                                                             | List[[models.PlatformSubagent](../../models/platformsubagent.md)]                                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Subagents the agent dispatches work to. Subagents cannot contain subagents. The supplied list replaces the entire saved list, so saved subagents left out are removed. Keep a saved subagent's `subagent_id` to preserve it, and omit `subagent_id` to add a subagent.<br/> |                                                                                                                                                                                                                                                                         |
| `trigger`                                                                                                                                                                                                                                                               | [Optional[models.PlatformAgentTrigger]](../../models/platformagenttrigger.md)                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                      | How the agent is invoked. Applies to top-level agents only.                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                         |
| `draft`                                                                                                                                                                                                                                                                 | *Optional[bool]*                                                                                                                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Whether the update is saved as an unpublished draft. Defaults to the agent's current state. `false` publishes a draft agent. `true` isn't allowed for a published agent.<br/>                                                                                           |                                                                                                                                                                                                                                                                         |
| `retries`                                                                                                                                                                                                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                                                                                                      | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                         |

### Response

**[models.PlatformAgentGetResponse](../../models/platformagentgetresponse.md)**

### Errors

| Error Type                                  | Status Code                                 | Content Type                                |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| errors.PlatformProblemDetailError           | 400, 401, 403, 404, 408, 409, 413, 422, 429 | application/problem+json                    |
| errors.PlatformProblemDetailError           | 500, 503                                    | application/problem+json                    |
| errors.GleanError                           | 4XX, 5XX                                    | \*/\*                                       |

## delete

Delete an agent.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-delete" method="delete" path="/api/agents/{agent_id}" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    glean.agents.delete(agent_id="{agent_id}")

    # Use the SDK ...

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `agent_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | The ID of the agent to delete.                                      | {agent_id}                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## get_schemas

Retrieve an agent's input and output JSON schemas.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-get-schemas" method="get" path="/api/agents/{agent_id}/schemas" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.get_schemas(agent_id="{agent_id}", include_tools=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `agent_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | ID of the agent whose schemas should be retrieved.                  | {agent_id}                                                          |
| `include_tools`                                                     | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | Whether to include tool metadata in the response.                   |                                                                     |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.PlatformAgentSchemasResponse](../../models/platformagentschemasresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## list_runs

List the authenticated user's persisted runs of an agent, newest first. Each result holds run metadata only


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-list-runs" method="get" path="/api/agents/{agent_id}/runs" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.list_runs(agent_id="{agent_id}", page_size=50)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                          | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `agent_id`                                                                                                         | *str*                                                                                                              | :heavy_check_mark:                                                                                                 | ID of the agent whose runs should be listed.                                                                       | {agent_id}                                                                                                         |
| `page_size`                                                                                                        | *Optional[int]*                                                                                                    | :heavy_minus_sign:                                                                                                 | Maximum number of runs to return. Defaults to 50. Maximum is 100.                                                  |                                                                                                                    |
| `cursor`                                                                                                           | *Optional[str]*                                                                                                    | :heavy_minus_sign:                                                                                                 | Opaque pagination cursor from a previous response. Send it with the same agent_id that the previous request used.<br/> |                                                                                                                    |
| `retries`                                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                   | :heavy_minus_sign:                                                                                                 | Configuration to override the default retry behavior of the client.                                                |                                                                                                                    |

### Response

**[models.PlatformListAgentRunsResponse](../../models/platformlistagentrunsresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## create_run

Execute an agent run. By default, set `stream` to true to receive server-sent events; otherwise the response contains the final agent messages. Set `execution_mode` to `DURABLE` to persist a new run and return its initial snapshot with HTTP 201 without waiting for execution. Poll the agent-scoped GET run endpoint for progress. Durable execution continues after an HTTP disconnect, but is not automatically resumed after a QE restart or crash. An active turn becomes overdue more than 40 minutes after acceptance (a 30-minute execution timeout plus 10 minutes of grace). The next GET of the run marks the overdue turn FAILED without replay; there is no periodic sweep. Without a GET, the stored run can remain RUNNING. Failure does not prove that external tool work has stopped. Paused runs are not expired; an accepted approval continuation starts a fresh deadline. Each POST creates a new run; retrying a POST can create another execution. Submit pending approval decisions through the run responses endpoint, and cancellation can be requested through the run cancellations endpoint. A run tracks one workflow execution; automatic background-subagent wake turns are separate executions, not continuations tracked by this run ID.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-create-run" method="post" path="/api/agents/{agent_id}/runs" -->
```python
from glean.api_client import Glean, models
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.create_run(agent_id="{agent_id}", messages=[
        {
            "role": models.PlatformMessageRole.USER,
            "content": [
                {
                    "text": "What is our parental leave policy?",
                    "type": models.PlatformContentType.TEXT,
                },
            ],
        },
    ], execution_mode=models.PlatformAgentsCreateRunExecutionMode.REQUEST_BOUND)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Required                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agent_id`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | *str*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | :heavy_check_mark:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | ID of the agent to run.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | {agent_id}                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `input`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Dict[str, *Any*]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Input fields for an input-form triggered agent.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `messages`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | List[[models.PlatformMessageInput](../../models/platformmessageinput.md)]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Messages to pass to the agent, ordered from oldest to newest, so the last message is the most recent. When provided, the array MUST contain at least one message and each message MUST specify a valid `role` and non-empty `content`. Messages other than `USER` messages cannot be combined with `metadata.chat_session_id`. The most recent message should be a `USER` message.<br/>                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `metadata`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Dict[str, *Any*]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Metadata to pass to the agent. Set `chat_session_id` to a value returned in a previous run's `metadata` to continue that conversation; it accepts only `USER` messages and is not supported in DURABLE mode.<br/>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `execution_mode`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | [Optional[models.PlatformAgentsCreateRunExecutionMode]](../../models/platformagentscreaterunexecutionmode.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | REQUEST_BOUND preserves the existing wait/stream behavior. DURABLE starts a fresh, persisted execution with a 30-minute execution timeout and returns immediately. DURABLE requires stream to be false or omitted and does not accept metadata.chat_session_id. It does not bypass tool approval requirements or provide automatic QE-crash resumption. Expiry is read-triggered: the next GET of the run marks an active turn FAILED if more than 40 minutes have passed since the turn was accepted. There is no periodic sweep, so the stored run can remain RUNNING until it is read. Expiry never replays execution or expires approval-paused runs, and failure does not prove that external tool work has stopped.<br/> |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `retries`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

### Response

**[models.PlatformAgentsCreateRunResponse](../../models/platformagentscreaterunresponse.md)**

### Errors

| Error Type                                        | Status Code                                       | Content Type                                      |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| errors.PlatformUnauthorizedAgentToolsProblemError | 422                                               | application/problem+json                          |
| errors.PlatformProblemDetailError                 | 400, 401, 403, 404, 408, 409, 413, 429            | application/problem+json                          |
| errors.PlatformProblemDetailError                 | 500, 503                                          | application/problem+json                          |
| errors.GleanError                                 | 4XX, 5XX                                          | \*/\*                                             |

## get_run

Retrieve a persisted workflow execution owned by the authenticated user. The run must belong to the specified agent, and the user must still have access to that agent. Unknown runs, runs owned by another user, and mismatched agent/run identifiers return 404. Requires the agents.run scope. Executions without a persisted workflow record are not available through this endpoint.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-get-run" method="get" path="/api/agents/{agent_id}/runs/{run_id}" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.get_run(agent_id="{agent_id}", run_id="{run_id}")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `agent_id`                                                          | *str*                                                               | :heavy_check_mark:                                                  | ID of the agent that owns the run.                                  | {agent_id}                                                          |
| `run_id`                                                            | *str*                                                               | :heavy_check_mark:                                                  | ID of the durable run to retrieve.                                  | {run_id}                                                            |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.PlatformAgentRunResponse](../../models/platformagentrunresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## cancel_run

Request cooperative cancellation of the durable agent run identified by `run_id` in the JSON body. Requires ownership, current agent access, and the agents.run scope. Sending a cancellation signal does not itself change an active run from RUNNING; poll GET run for the final state. Paused runs become CANCELLED without resuming execution. Repeated requests and requests for terminal runs return the current snapshot. Completion may win a race with cancellation. Completed tool side effects cannot be undone, and external work may continue if a tool does not support cancellation. Cancellation targets this run, not separate background-subagent executions. An active run without a cancellation registration returns 409. Cancellation signaling requires Redis. An interrupted active run can instead become FAILED through deadline cleanup; this does not verify that external tool work has stopped.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-cancel-run" method="post" path="/api/agents/{agent_id}/cancellations" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.cancel_run(agent_id="{agent_id}", run_id="{run_id}")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               | Example                                                                   |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `agent_id`                                                                | *str*                                                                     | :heavy_check_mark:                                                        | ID of the agent that owns the run.                                        | {agent_id}                                                                |
| `run_id`                                                                  | *str*                                                                     | :heavy_check_mark:                                                        | ID of the run to cancel. Must belong to the agent identified in the path. |                                                                           |
| `retries`                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)          | :heavy_minus_sign:                                                        | Configuration to override the default retry behavior of the client.       |                                                                           |

### Response

**[models.PlatformAgentRunResponse](../../models/platformagentrunresponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.PlatformProblemDetailError      | 400, 401, 403, 404, 408, 409, 413, 429 | application/problem+json               |
| errors.PlatformProblemDetailError      | 500, 503                               | application/problem+json               |
| errors.GleanError                      | 4XX, 5XX                               | \*/\*                                  |

## respond_to_run

Submit decisions for every pending tool approval in the paused run's current batch. The run is identified by `run_id` in the JSON body. Decisions apply only to the stored invocations and arguments; argument edits, authentication responses, and session-wide grants are not supported. The caller must own the run, still have agent access, and have the agents.run scope. Acceptance persists the decisions before resuming the same run and chat session. Identical accepted decisions return the current snapshot without another continuation. Conflicting, stale, incomplete, or non-pending decisions return 409. Cancellation registration failure returns 503 without accepting the decisions; retry the same approval batch. This retry guarantee does not cover an indeterminate database commit outcome. Go workflow approval resumes currently support one tool invocation and one approval response. Unsupported multi-tool or multi-decision Go resumes fail without executing tools. The resumed action must resolve to the tool identified by the stored approval request and paused checkpoint. Missing or inconsistent identity fails without executing tools. Execution continues after HTTP disconnects, but is not automatically resumed after a QE crash. Each accepted continuation starts a fresh 30-minute execution timeout and 40-minute cleanup deadline. Identical retries do not extend that deadline. Waiting for approval does not expire a run. The next GET marks an overdue active turn FAILED without replaying execution.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-create-run-responses" method="post" path="/api/agents/{agent_id}/responses" -->
```python
from glean.api_client import Glean, models
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.respond_to_run(agent_id="{agent_id}", run_id="{run_id}", responses=[
        {
            "interaction_id": "{interaction_id}",
            "decision": models.Decision.APPROVE,
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                | Example                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `agent_id`                                                                                                 | *str*                                                                                                      | :heavy_check_mark:                                                                                         | ID of the agent that owns the run.                                                                         | {agent_id}                                                                                                 |
| `run_id`                                                                                                   | *str*                                                                                                      | :heavy_check_mark:                                                                                         | ID of the run whose pending approvals are being answered. Must belong to the agent identified in the path. |                                                                                                            |
| `responses`                                                                                                | List[[models.PlatformAgentRunApprovalDecision](../../models/platformagentrunapprovaldecision.md)]          | :heavy_check_mark:                                                                                         | One decision per pending interaction. Interaction IDs must be unique.                                      |                                                                                                            |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |                                                                                                            |

### Response

**[models.PlatformAgentRunResponse](../../models/platformagentrunresponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.PlatformProblemDetailError      | 400, 401, 403, 404, 408, 409, 413, 429 | application/problem+json               |
| errors.PlatformProblemDetailError      | 500, 503                               | application/problem+json               |
| errors.GleanError                      | 4XX, 5XX                               | \*/\*                                  |

## list_versions

List saved versions of an agent, newest first. Requires permission to edit the agent.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-list-versions" method="get" path="/api/agents/{agent_id}/versions" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.list_versions(agent_id="{agent_id}", page_size=20)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            | Example                                                                |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `agent_id`                                                             | *str*                                                                  | :heavy_check_mark:                                                     | ID of the agent whose versions to list.                                | {agent_id}                                                             |
| `page_size`                                                            | *Optional[int]*                                                        | :heavy_minus_sign:                                                     | Maximum number of versions to return. Defaults to 20. Maximum is 50.   |                                                                        |
| `cursor`                                                               | *Optional[str]*                                                        | :heavy_minus_sign:                                                     | Opaque pagination cursor returned as next_cursor by the previous page. |                                                                        |
| `retries`                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)       | :heavy_minus_sign:                                                     | Configuration to override the default retry behavior of the client.    |                                                                        |

### Response

**[models.PlatformAgentVersionsListResponse](../../models/platformagentversionslistresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## create_version

Save a complete agent as a named version without publishing it. The agent's published definition is unchanged. When the agent already has 50 saved versions, the oldest one is deleted. Requires permission to edit the agent.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-create-version" method="post" path="/api/agents/{agent_id}/versions" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.create_version(agent_id="{agent_id}", display_name="Stricter HR policy wording", agent={
        "name": "HR Policy Agent",
        "instructions": "Answer only from the 2026 HR policy handbook.",
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                | Example                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `agent_id`                                                                                                 | *str*                                                                                                      | :heavy_check_mark:                                                                                         | ID of the agent to save a version of.                                                                      | {agent_id}                                                                                                 |
| `display_name`                                                                                             | *str*                                                                                                      | :heavy_check_mark:                                                                                         | Name of the version. Leading and trailing whitespace is removed.                                           |                                                                                                            |
| `agent`                                                                                                    | [models.PlatformAgentCreateRequest](../../models/platformagentcreaterequest.md)                            | :heavy_check_mark:                                                                                         | Complete agent definition.                                                                                 | {<br/>"name": "HR Policy Agent",<br/>"instructions": "Answer employee questions about HR policies and benefits."<br/>} |
| `retries`                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                           | :heavy_minus_sign:                                                                                         | Configuration to override the default retry behavior of the client.                                        |                                                                                                            |

### Response

**[models.PlatformAgentVersionGetResponse](../../models/platformagentversiongetresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 413, 429 | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## get_version

Retrieve a saved version of an agent, including the complete agent it saved.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-get-version" method="get" path="/api/agents/{agent_id}/versions/{version_id}" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.get_version(agent_id="{agent_id}", version_id="{version_id}")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     | Example                                                                         |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `agent_id`                                                                      | *str*                                                                           | :heavy_check_mark:                                                              | ID of the agent.                                                                | {agent_id}                                                                      |
| `version_id`                                                                    | *str*                                                                           | :heavy_check_mark:                                                              | Opaque ID of the agent version to retrieve, as returned by List agent versions. | {version_id}                                                                    |
| `retries`                                                                       | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                | :heavy_minus_sign:                                                              | Configuration to override the default retry behavior of the client.             |                                                                                 |

### Response

**[models.PlatformAgentVersionGetResponse](../../models/platformagentversiongetresponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## delete_version

Delete a saved version of an agent. The agent itself is unchanged. Requires permission to edit the agent.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-delete-version" method="delete" path="/api/agents/{agent_id}/versions/{version_id}" -->
```python
from glean.api_client import Glean
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    glean.agents.delete_version(agent_id="{agent_id}", version_id="{version_id}")

    # Use the SDK ...

```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   | Example                                                                       |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `agent_id`                                                                    | *str*                                                                         | :heavy_check_mark:                                                            | ID of the agent.                                                              | {agent_id}                                                                    |
| `version_id`                                                                  | *str*                                                                         | :heavy_check_mark:                                                            | Opaque ID of the agent version to delete, as returned by List agent versions. | {version_id}                                                                  |
| `retries`                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)              | :heavy_minus_sign:                                                            | Configuration to override the default retry behavior of the client.           |                                                                               |

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## create_run_stream

SDK-only logical operation. HTTP clients must call the base path; the URL fragment is not sent. Execute an agent run as server-sent events. HTTP clients request this mode by setting `stream` to true in the JSON body. Streaming is not supported in DURABLE mode.


### Example Usage

<!-- UsageSnippet language="python" operationID="platform-agents-create-run-stream" method="post" path="/api/agents/{agent_id}/runs#stream" -->
```python
from glean.api_client import Glean, models
import os


with Glean(
    api_token=os.getenv("GLEAN_API_TOKEN"),
) as glean:

    res = glean.agents.create_run_stream(agent_id="{agent_id}", messages=[
        {
            "role": models.PlatformMessageRole.USER,
            "content": [
                {
                    "text": "What is our parental leave policy?",
                    "type": models.PlatformContentType.TEXT,
                },
            ],
        },
    ], execution_mode=models.PlatformAgentsCreateRunStreamExecutionMode.REQUEST_BOUND)

    with res as event_stream:
        for event in event_stream:
            # handle event
            print(event, flush=True)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Required                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agent_id`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | *str*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | :heavy_check_mark:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | ID of the agent to run.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | {agent_id}                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `input`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Dict[str, *Any*]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Input fields for an input-form triggered agent.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `messages`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | List[[models.PlatformMessageInput](../../models/platformmessageinput.md)]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Messages to pass to the agent, ordered from oldest to newest, so the last message is the most recent. When provided, the array MUST contain at least one message and each message MUST specify a valid `role` and non-empty `content`. Messages other than `USER` messages cannot be combined with `metadata.chat_session_id`. The most recent message should be a `USER` message.<br/>                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `metadata`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Dict[str, *Any*]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Metadata to pass to the agent. Set `chat_session_id` to a value returned in a previous run's `metadata` to continue that conversation; it accepts only `USER` messages and is not supported in DURABLE mode.<br/>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `execution_mode`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | [Optional[models.PlatformAgentsCreateRunStreamExecutionMode]](../../models/platformagentscreaterunstreamexecutionmode.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | REQUEST_BOUND preserves the existing wait/stream behavior. DURABLE starts a fresh, persisted execution with a 30-minute execution timeout and returns immediately. DURABLE requires stream to be false or omitted and does not accept metadata.chat_session_id. It does not bypass tool approval requirements or provide automatic QE-crash resumption. Expiry is read-triggered: the next GET of the run marks an active turn FAILED if more than 40 minutes have passed since the turn was accepted. There is no periodic sweep, so the stored run can remain RUNNING until it is read. Expiry never replays execution or expires approval-paused runs, and failure does not prove that external tool work has stopped.<br/> |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `retries`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

### Response

**[Union[eventstreaming.EventStream[models.PlatformAgentRunStreamEvent], eventstreaming.EventStreamAsync[models.PlatformAgentRunStreamEvent]]](../../models/.md)**

### Errors

| Error Type                                        | Status Code                                       | Content Type                                      |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| errors.PlatformUnauthorizedAgentToolsProblemError | 422                                               | application/problem+json                          |
| errors.PlatformProblemDetailError                 | 400, 401, 403, 404, 408, 409, 413, 429            | application/problem+json                          |
| errors.PlatformProblemDetailError                 | 500, 503                                          | application/problem+json                          |
| errors.GleanError                                 | 4XX, 5XX                                          | \*/\*                                             |