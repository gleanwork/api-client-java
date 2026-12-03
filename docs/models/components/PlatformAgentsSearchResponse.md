# PlatformAgentsSearchResponse


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `agents`                                                                | List\<[PlatformAgent](../../models/components/PlatformAgent.md)>        | :heavy_check_mark:                                                      | Agents on this page that match the search request.                      |
| `hasMore`                                                               | *boolean*                                                               | :heavy_check_mark:                                                      | Whether more matching agents are available after this page.             |
| `nextCursor`                                                            | *JsonNullable\<String>*                                                 | :heavy_minus_sign:                                                      | Opaque cursor for the next page; null or absent when has_more is false. |
| `requestId`                                                             | *String*                                                                | :heavy_check_mark:                                                      | Platform-generated request ID for support correlation.                  |