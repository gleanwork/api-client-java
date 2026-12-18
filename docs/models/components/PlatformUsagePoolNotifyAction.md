# PlatformUsagePoolNotifyAction

Workspace-wide pooled budget notification threshold.


## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `type`                                                                                            | [PlatformUsagePoolNotifyActionType](../../models/components/PlatformUsagePoolNotifyActionType.md) | :heavy_check_mark:                                                                                | Notification action kind for workspace-wide pooled budget alerts.                                 |
| `atPercent`                                                                                       | *float*                                                                                           | :heavy_check_mark:                                                                                | Integer usage percentage in (0, 100] that triggers admin alerts.                                  |