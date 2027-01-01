## Description

A Process Event Result is a reference record that says what happened in a [[Process Event]], for example `Completed` or `MeasurementFailed`. Each result belongs to one category, which says what an event with that result does. The results are the same in every RapidMES, with the same ids. The results and their categories are listed below.

## Properties

| **Property Name**   | **Property Type** | **Nullable** | **Description**                                                                                                          |
| ------------------- | ----------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------ |
| **id**              | `Guid`            | `false`      | The unique identifier of the Process Event Result.                                                                       |
| **resultType**      | `string`          | `false`      | The name of the result (e.g. `Completed`, `Failed`, `Stopped`, `Skipped`).                                              |
| **description**     | `string`          | `true`       | An optional description of what this result means.                                                                       |
| **category**        | `string`          | `false`      | The group the result belongs to. See the categories below.                                                               |
| **isSuccessful**    | `bool`            | `false`      | Whether the result completes the entry: `true` exactly when the category is `Completion`.                                |
| **createdAt**       | `DateTime`        | `false`      | The date and time the Process Event Result was created.                                                                  |
| **updatedAt**       | `DateTime`        | `false`      | The date and time the Process Event Result was last updated.                                                             |
| **createdById**     | `Guid`            | `false`      | The unique identifier of the user who created the Process Event Result.                                                  |
| **updatedById**     | `Guid`            | `false`      | The unique identifier of the user who last updated the Process Event Result.                                             |

## Categories

| **Category**  | **What it means**                                               |
| ------------- | --------------------------------------------------------------- |
| `Completion`  | The entry is completed and the item moves on.                   |
| `Progress`    | Work is paused, resumed or stopped.                             |
| `Failure`     | Work or a check failed. This counts against the item's quality. |
| `Deviation`   | A problem was raised. This counts against the item's quality.   |
| `Conformance` | A check was passed, or a manager accepted it.                   |
| `Record`      | Something done or found is kept on the item.                    |

## Results

The id of a result is `10000000-0000-0000-0000-0000000000NN`, where `NN` is its number here.

| **Number** | **Result**               | **Category**  | **What happened**                                                              |
| ---------- | ------------------------ | ------------- | ------------------------------------------------------------------------------ |
| 01         | `Completed`              | `Completion`  | The entry was completed.                                                       |
| 02         | `Failed`                 | `Failure`     | The work failed.                                                               |
| 03         | `Stopped`                | `Progress`    | The work was stopped before it was completed.                                  |
| 04         | `Skipped`                | `Completion`  | The entry was skipped.                                                         |
| 05         | `Paused`                 | `Progress`    | The operator paused the work.                                                  |
| 06         | `Resumed`                | `Progress`    | The operator resumed the work.                                                 |
| 07         | `Note`                   | `Record`      | A note was made.                                                               |
| 08         | `DeviationRaised`        | `Deviation`   | A problem was flagged.                                                         |
| 09         | `DeviationResolved`      | `Record`      | A problem was resolved.                                                        |
| 10         | `MeasurementRecorded`    | `Record`      | A measurement was recorded, without a pass or a fail.                          |
| 11         | `MeasurementPassed`      | `Conformance` | A measurement was within its limits.                                           |
| 12         | `MeasurementFailed`      | `Failure`     | A measurement was outside its limits.                                          |
| 13         | `MeasurementAccepted`    | `Conformance` | A manager accepted a failed measurement.                                       |
| 14         | `TestPassed`             | `Conformance` | A test passed.                                                                 |
| 15         | `TestFailed`             | `Failure`     | A test failed.                                                                 |
| 16         | `RequirementAdded`       | `Record`      | A requirement was added to the item.                                           |
| 17         | `RequirementMet`         | `Conformance` | A requirement was met.                                                         |
| 18         | `RequirementNotMet`      | `Failure`     | A requirement was not met.                                                     |
| 19         | `RequirementRemoved`     | `Record`      | A requirement was removed from the item.                                       |
| 20         | `MaterialPicked`         | `Record`      | Material was picked for the item.                                              |
| 21         | `SubassemblyFitted`      | `Record`      | A sub-assembly was fitted to the item.                                         |
| 22         | `SubassemblyRemoved`     | `Record`      | A sub-assembly was removed from the item.                                      |
| 23         | `SubassemblyLinkRefused` | `Deviation`   | The fit of a sub-assembly was refused.                                         |
| 24         | `TaskEventOutOfProcess`  | `Deviation`   | RapidInstruct reported work that does not fit the item's place in its process. |
