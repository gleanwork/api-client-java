# PlatformModelsListResponse

A paginated list of models configured for the caller.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `results`                                                             | List\<[PlatformModel](../../models/components/PlatformModel.md)>      | :heavy_check_mark:                                                    | Models configured for the caller, ordered by `id`.                    |
| `hasMore`                                                             | *boolean*                                                             | :heavy_check_mark:                                                    | Whether additional results are available.                             |
| `nextCursor`                                                          | *Optional\<String>*                                                   | :heavy_check_mark:                                                    | Cursor for the next page, or null when no more results are available. |
| `requestId`                                                           | *String*                                                              | :heavy_check_mark:                                                    | Platform-generated request ID for support correlation.                |