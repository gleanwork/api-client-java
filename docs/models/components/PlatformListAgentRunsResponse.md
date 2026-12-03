# PlatformListAgentRunsResponse

One page of the authenticated user's runs of an agent.


## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `results`                                                                            | List\<[PlatformAgentRunSummary](../../models/components/PlatformAgentRunSummary.md)> | :heavy_check_mark:                                                                   | The runs on this page, newest first, ordered by created_at and then by run_id.       |
| `hasMore`                                                                            | *boolean*                                                                            | :heavy_check_mark:                                                                   | Whether more runs are available after this page.                                     |
| `nextCursor`                                                                         | *JsonNullable\<String>*                                                              | :heavy_minus_sign:                                                                   | Opaque cursor for the next page; null or absent when has_more is false.              |
| `requestId`                                                                          | *String*                                                                             | :heavy_check_mark:                                                                   | Request identifier for correlating this response.                                    |