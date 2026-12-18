# PlatformUsagePoolNotifyAction

Workspace-wide pooled budget notification threshold.


## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `type`                                                                                     | [models.PlatformUsagePoolNotifyActionType](../models/platformusagepoolnotifyactiontype.md) | :heavy_check_mark:                                                                         | Notification action kind for workspace-wide pooled budget alerts.                          |
| `at_percent`                                                                               | *float*                                                                                    | :heavy_check_mark:                                                                         | Integer usage percentage in (0, 100] that triggers admin alerts.                           |