# PlatformUsagePoolMode

Pooled-budget mode of a configured IdP billing group. VISIBILITY_ONLY lists the group without enforcing a pooled limit or consuming a 100-pool cap slot. STANDARD and DEDICATED count toward the workspace 100-pool cap.


## Example Usage

```python
from glean.api_client.models import PlatformUsagePoolMode

value = PlatformUsagePoolMode.VISIBILITY_ONLY

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `VISIBILITY_ONLY` | VISIBILITY_ONLY   |
| `STANDARD`        | STANDARD          |
| `DEDICATED`       | DEDICATED         |