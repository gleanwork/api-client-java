# PlatformAgentVersion

A named, immutable snapshot of an agent.


## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `versionId`                                                                                           | *String*                                                                                              | :heavy_check_mark:                                                                                    | Opaque ID of the version, unique within the agent. It is not an ordinal; do not sort or compare IDs.<br/> |
| `displayName`                                                                                         | *String*                                                                                              | :heavy_check_mark:                                                                                    | Name given to the version when it was created.                                                        |
| `createdAt`                                                                                           | [OffsetDateTime](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html)             | :heavy_check_mark:                                                                                    | Time the version was created.                                                                         |