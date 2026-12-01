# PlatformReasoningEffort

How much reasoning a model applies to a turn, from least effort to most.


## Example Usage

```python
from glean.api_client.models import PlatformReasoningEffort

value = PlatformReasoningEffort.NONE

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name      | Value     |
| --------- | --------- |
| `NONE`    | NONE      |
| `MINIMAL` | MINIMAL   |
| `LOW`     | LOW       |
| `MEDIUM`  | MEDIUM    |
| `HIGH`    | HIGH      |
| `XHIGH`   | XHIGH     |
| `MAX`     | MAX       |