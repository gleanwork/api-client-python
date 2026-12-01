# PlatformAnonymousAuthToken

A short-lived auth token for anonymous external search.


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `token`                                                                    | *str*                                                                      | :heavy_check_mark:                                                         | The auth token. Treat it as a secret until it expires, and do not log it.<br/> |
| `expires_at`                                                               | [date](https://docs.python.org/3/library/datetime.html#date-objects)       | :heavy_check_mark:                                                         | When the auth token expires.                                               |