# GuardrailsViolationsExportStatus

Current lifecycle state of the export job.

## Example Usage

```python
from glean.api_client.models import GuardrailsViolationsExportStatus

value = GuardrailsViolationsExportStatus.PENDING

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `PENDING`     | PENDING       |
| `IN_PROGRESS` | IN_PROGRESS   |
| `COMPLETED`   | COMPLETED     |
| `FAILED`      | FAILED        |