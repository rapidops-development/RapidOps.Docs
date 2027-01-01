## Description

A Process Event records something that happened to an [[MES/Item|Item]] at a [[Bill Of Process Entry]]. Its [[Process Event Result]] says what happened. It also holds the location and any event data. An event can be rewound, so that the work at the entry can be done again.

## Properties

| **Property Name**          | **Property Type**      | **Nullable** | **Description**                                                                                                     |
| -------------------------- | ---------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------- |
| **id**                     | `Guid`                 | `false`      | The unique identifier of the Process Event.                                                                         |
| **itemId**                 | `Guid`                 | `false`      | The unique identifier of the [[MES/Item|Item]] that this event belongs to.                                          |
| **billOfProcessEntryId**   | `Guid`                 | `false`      | The unique identifier of the [[Bill Of Process Entry]] that the event belongs to.                                   |
| **processEventResultId**   | `Guid`                 | `false`      | The unique identifier of the [[Process Event Result]] that says what happened.                                      |
| **processEventResult**     | `ProcessEventResult`   | `false`      | The [[Process Event Result]] that says what happened.                                                               |
| **locationId**             | `Guid`                 | `false`      | The unique identifier of the Location where the event happened.                                                     |
| **isRewound**              | `bool`                 | `false`      | Whether this event has been rewound, so that the work can be done again.                                            |
| **eventData**              | `JsonDocument`         | `true`       | An optional JSON payload with more detail about the event.                                                          |
| **createdAt**              | `DateTime`             | `false`      | The date and time the Process Event was created.                                                                    |
| **updatedAt**              | `DateTime`             | `false`      | The date and time the Process Event was last updated.                                                               |
| **createdById**            | `Guid`                 | `false`      | The unique identifier of the user who created the Process Event.                                                    |
| **updatedById**            | `Guid`                 | `false`      | The unique identifier of the user who last updated the Process Event.                                               |
