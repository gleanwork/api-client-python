# PlatformCreateAnonymousAuthTokenResponse

The anonymous auth token that was created.


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `anonymous_auth_token`                                                       | [models.PlatformAnonymousAuthToken](../models/platformanonymousauthtoken.md) | :heavy_check_mark:                                                           | A short-lived auth token for anonymous external search.                      |
| `request_id`                                                                 | *str*                                                                        | :heavy_check_mark:                                                           | Platform-generated request ID for support correlation.                       |