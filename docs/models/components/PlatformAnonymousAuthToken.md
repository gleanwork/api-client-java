# PlatformAnonymousAuthToken

A short-lived auth token for anonymous external search.


## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `token`                                                                                   | *String*                                                                                  | :heavy_check_mark:                                                                        | The auth token. Treat it as a secret until it expires, and do not log it.<br/>            |
| `expiresAt`                                                                               | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html) | :heavy_check_mark:                                                                        | When the auth token expires.                                                              |