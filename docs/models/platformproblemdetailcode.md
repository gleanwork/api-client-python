# PlatformProblemDetailCode

Stable machine-readable error code.

## Example Usage

```python
from glean.api_client.models import PlatformProblemDetailCode

value = PlatformProblemDetailCode.INVALID_REQUEST

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                        | Value                       |
| --------------------------- | --------------------------- |
| `INVALID_REQUEST`           | invalid_request             |
| `MISSING_REQUIRED_FIELD`    | missing_required_field      |
| `INVALID_PARAMETER`         | invalid_parameter           |
| `UNSUPPORTED_ACTION_TARGET` | unsupported_action_target   |
| `INVALID_CURSOR`            | invalid_cursor              |
| `EXPIRED_CURSOR`            | expired_cursor              |
| `INVALID_FILTER`            | invalid_filter              |
| `INVALID_DATASOURCE`        | invalid_datasource          |
| `AUTHENTICATION_REQUIRED`   | authentication_required     |
| `TOKEN_EXPIRED`             | token_expired               |
| `INSUFFICIENT_PERMISSIONS`  | insufficient_permissions    |
| `SPEND_LIMIT_EXCEEDED`      | spend_limit_exceeded        |
| `RESOURCE_NOT_FOUND`        | resource_not_found          |
| `METHOD_NOT_ALLOWED`        | method_not_allowed          |
| `REQUEST_TIMEOUT`           | request_timeout             |
| `REQUEST_TOO_LARGE`         | request_too_large           |
| `TOKEN_LIMIT_EXCEEDED`      | token_limit_exceeded        |
| `CONFLICT`                  | conflict                    |
| `GONE`                      | gone                        |
| `PRECONDITION_FAILED`       | precondition_failed         |
| `UNPROCESSABLE_QUERY`       | unprocessable_query         |
| `TOOLS_UNAUTHORIZED`        | tools_unauthorized          |
| `PRECONDITION_REQUIRED`     | precondition_required       |
| `RATE_LIMIT_EXCEEDED`       | rate_limit_exceeded         |
| `INTERNAL_ERROR`            | internal_error              |
| `SERVICE_UNAVAILABLE`       | service_unavailable         |