# PlatformAgentVersionsListResponse

One page of saved versions of an agent.


## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `results`                                                                      | List\<[PlatformAgentVersion](../../models/components/PlatformAgentVersion.md)> | :heavy_check_mark:                                                             | Versions of the agent, newest first.                                           |
| `hasMore`                                                                      | *boolean*                                                                      | :heavy_check_mark:                                                             | Whether more versions are available after this page.                           |
| `nextCursor`                                                                   | *JsonNullable\<String>*                                                        | :heavy_minus_sign:                                                             | Opaque cursor for the next page; null or absent when has_more is false.        |
| `requestId`                                                                    | *String*                                                                       | :heavy_check_mark:                                                             | Platform-generated request ID for support correlation.                         |