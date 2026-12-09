# PlatformAgentVersion

A named, immutable snapshot of an agent.


## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `version_id`                                                                                          | *str*                                                                                                 | :heavy_check_mark:                                                                                    | Opaque ID of the version, unique within the agent. It is not an ordinal; do not sort or compare IDs.<br/> |
| `display_name`                                                                                        | *str*                                                                                                 | :heavy_check_mark:                                                                                    | Name given to the version when it was created.                                                        |
| `created_at`                                                                                          | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                  | :heavy_check_mark:                                                                                    | Time the version was created.                                                                         |