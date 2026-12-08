# PlatformAgentExecutionStatus

Status of the agent run. `requires_input` means the run paused for user input; continue it by creating a run with `USER` messages and this run's `metadata.chat_session_id`. Tool approval pauses require DURABLE execution.


## Example Usage

```python
from glean.api_client.models import PlatformAgentExecutionStatus

value = PlatformAgentExecutionStatus.ERROR

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `ERROR`          | error            |
| `SUCCESS`        | success          |
| `REQUIRES_INPUT` | requires_input   |