# Entity Model

## Entity Relationship Diagram

```mermaid
erDiagram
    EVENT_TYPE ||--|{ REGISTRY_ENTRY : "is versioned by"
    EVENT_TYPE_LOG |o--o{ REGISTRY_ENTRY : "populates"
```

### EVENT_TYPE

A group of events that share one structure and one meaning, registered in the event registry.

| Attribute | Description                                                                    | Data Type | Length/Precision | Validation Rules           |
|-----------|--------------------------------------------------------------------------------|-----------|------------------|----------------------------|
| id        | Unique identifier                                                              | Long      | 19               | Primary Key, Sequence      |
| name      | Name of the event type, words that dots separate, for example order.placed     | String    | 255              | Not Null, Unique           |
| regulated | Indicator 'regulated-payload': the topic lies in the 'regulated' namespace     | Boolean   | 1                | Not Null                   |
| state     | State of the event type: retired event types are DISABLED                      | String    | 20               | Not Null, Values: ENABLED, DISABLED |

#### Constraints

- The name is one word, or a series of words that dots separate; the prefix is the portion before the last dot (FR-121).
- Event types whose prefixes overlap belong to one owner: two prefixes overlap when they are equal, or when one is the other followed by a dot and more words (FR-122).
- The regulated indicator does not change after the first registration (FR-106).

### REGISTRY_ENTRY

One version of the registration of one event type, with the period when it is valid.

| Attribute            | Description                                                                         | Data Type | Length/Precision | Validation Rules                          |
|----------------------|-------------------------------------------------------------------------------------|-----------|------------------|-------------------------------------------|
| id                   | Unique identifier                                                                   | Long      | 19               | Primary Key, Sequence                     |
| event_type_id        | Event type that this entry registers                                                | Long      | 19               | Not Null, Foreign Key (EVENT_TYPE.id)     |
| version              | Version number of the registration within its event type                            | Integer   | 10               | Not Null                                  |
| topic                | Topic of the events of this event type; the event type name is the default         | String    | 255              | Not Null                                  |
| retention_seconds    | Retention of the events of this event type, in seconds                              | Integer   | 10               | Not Null                                  |
| max_age_seconds      | Maximum age of a query for this event type, in seconds; empty means the global maximum | Integer | 10             | Optional                                  |
| stale_period_seconds | Idle time after which a subscription is stale, in seconds; empty means the global period | Integer | 10           | Optional                                  |
| batching_policy      | Rule for delivery: NONE for one event per batch, UP_TO for a batch                  | String    | 10               | Not Null, Values: NONE, UP_TO             |
| max_batch_size       | Maximum number of events in one batch for the policy UP_TO                          | Integer   | 10               | Optional                                  |
| schema_version       | Version of the structure of the event payload                                       | String    | 50               | Not Null                                  |
| owner                | Identity of the event owner who registered this version                            | String    | 100              | Not Null                                  |
| valid_from           | Start of the period when this entry is valid                                        | DateTime  | -                | Not Null                                  |
| valid_to             | End of the period when this entry is valid; empty for the current entry             | DateTime  | -                | Optional                                  |
| event_type_log_id    | Registry file that created this entry; empty when the entry came through the API   | Long      | 19               | Optional, Foreign Key (EVENT_TYPE_LOG.id) |

#### Constraints

- An event type has each version at most once (event_type_id, version are unique together).
- The version of a new entry is the highest version of its event type plus one; an entry is never changed or deleted (FR-025, FR-030, FR-034).
- valid_to is after valid_from.
- The valid periods of the entries of one event type do not overlap, so one event type belongs to one topic at one time (C-013).
- max_batch_size is present and at least 1 when batching_policy is UP_TO, and empty when batching_policy is NONE (FR-078).
- retention_seconds and max_age_seconds do not exceed the global maximum retention and the global maximum age (FR-031, C-019).
- For a regulated event type, retention_seconds does not exceed the global retention of the 'regulated' namespace (FR-116).

### EVENT_TYPE_LOG

The permanent record of one file that populated or updated the event registry.

| Attribute   | Description                                        | Data Type | Length/Precision | Validation Rules |
|-------------|----------------------------------------------------|-----------|------------------|------------------|
| id          | Unique identifier                                  | Long      | 19               | Primary Key, Sequence |
| file_name   | Name of the registry file                          | String    | 255              | Not Null         |
| fingerprint | SHA-256 fingerprint of the file content, in hex    | String    | 64               | Not Null, Unique |
| used_at     | Time when the system applied the file              | DateTime  | -                | Not Null         |
