# PlatformAgentRunTrigger

What started an agent run. MANUAL is a user or API request, SCHEDULE is a recurring schedule, CONTENT_CHANGE is a change to indexed content, and CONTENT_SCHEDULE is a time relative to a content event such as a meeting.


## Example Usage

```python
from glean.api_client.models import PlatformAgentRunTrigger

value = PlatformAgentRunTrigger.MANUAL

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `MANUAL`           | MANUAL             |
| `SCHEDULE`         | SCHEDULE           |
| `CONTENT_CHANGE`   | CONTENT_CHANGE     |
| `CONTENT_SCHEDULE` | CONTENT_SCHEDULE   |