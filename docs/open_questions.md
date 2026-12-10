# Open Questions

Questions about the specification that the specification does not answer yet. A question is `Resolved` only when
the answer is in the specification itself; **Resolved in** names where. Resolved and withdrawn questions stay as
history.

## OQ-001: In which unit does the registry keep a retention, a maximum age and a stale period?

**Element:** Entity: REGISTRY_ENTRY.retention_seconds  
**Raised by:** /entity-model, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** Each duration is an Integer in seconds (retention_seconds, max_age_seconds, stale_period_seconds).  

FR-002, FR-031, FR-114 and C-019 give durations but no unit. The entity model has no duration type.
Readings: (a) whole seconds; (b) whole minutes or days; (c) an ISO 8601 duration as text, for example P30D.

## OQ-002: Is the state ENABLED or DISABLED a property of the event type or of one registry entry?

**Element:** Entity: EVENT_TYPE.state  
**Raised by:** /entity-model, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The event type has the state, with the values ENABLED and DISABLED; a retirement does not write a new version.  

FR-119 lists a state for each event type, and FR-124 names the change types DISABLE and ENABLE.
Readings: (a) the event type has the state; (b) each registry entry has the state, and a retirement writes a new version.

## OQ-003: How does the event type log identify a file that it already applied?

**Element:** Entity: EVENT_TYPE_LOG.fingerprint  
**Raised by:** /entity-model, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The fingerprint is the SHA-256 hash of the file content in hex (64 characters), and it is unique.  

FR-118 says that a file is applied once, but it does not give the fingerprint method.
Readings: (a) SHA-256 of the content, unique; (b) file name and fingerprint unique together, so the same content under a new name applies again.

## OQ-004: Which version does a published event carry: the schema version or the version of the registry entry?

**Element:** UC-001 step 5  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The event carries the schema version of the current registry entry of its event type.  

FR-012 says that each event carries "an event type and version". The registry entry has two versions: `version` (the number of the registration) and `schema_version` (the structure of the payload).
Readings: (a) the schema version of the current registry entry; (b) the version number of the registry entry; (c) both.

## OQ-005: Must the event payload be a JSON document?

**Element:** UC-001 BR-004  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The system rejects an event whose payload is not a JSON document, and it checks no schema (C-014).  

The glossary defines the event with "a JSON payload". No requirement says what the system does with a payload that is not JSON.
Readings: (a) the system rejects a payload that is not JSON; (b) the system accepts any payload as given.

## OQ-006: Which clock difference does the check of a future occurred time allow?

**Element:** UC-001 BR-005  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** A global configuration property gives the permitted clock difference.  

The product owner decided that the system rejects an occurred time in the future. C-012 assumes "a known and small clock difference" but gives no value and no source.
Readings: (a) a global configuration property; (b) a fixed value, for example 5 seconds; (c) no tolerance.

## OQ-007: How does the system know that an event producer owns an event type?

**Element:** UC-001 BR-001  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The authenticated identity of the event producer is the owner identity that the current registry entry names.  

FR-091 says that a producer publishes only events of an event type that it owns. The glossary calls the event producer a program and the event owner a person. REGISTRY_ENTRY.owner holds the identity of the event owner, and the entity model has no link between a producer identity and an owner.
Readings: (a) the producer authenticates with the owner identity; (b) the registry entry lists the producer identities that may publish; (c) a separate mapping from producer to owner.

## OQ-008: How does an event producer avoid a second event after it lost the event identity?

**Element:** UC-001 A8  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The topic keeps the event; when the event producer sends it again, the system creates a second event with a new event identity.  

BR-007 forbids an event identity from the producer, so the system cannot detect a resend. A subscriber drops a duplicate by event identity (FR-069), which does not help here.
Readings: (a) a resend gives a second event, and the subscriber deduplicates by a business value; (b) the producer gives an idempotency value that the system checks for a period; (c) the producer can ask for its last events by correlation identity.

## OQ-009: Does the system reject an event that carries an event identity or a topic, or does it ignore the value?

**Element:** UC-001 A4  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The system rejects such an event (BR-007, BR-008).  

FR-013 says that the service gives the event identity, and FR-018 says that the event carries no topic. Neither says what happens when the producer sends one.
Readings: (a) the system rejects the event; (b) the system ignores the value and uses its own.

## OQ-010: Which parts of an event are mandatory?

**Element:** UC-001 BR-013  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The event type and the event payload are mandatory; the properties, the correlation identity and the occurred time are optional.  

FR-012 lists the fields of an event, and FR-017 and the glossary make the occurred time and the correlation identity optional for the producer. No requirement says if an event can have no properties or no payload.
Readings: (a) event type and payload mandatory; (b) only the event type mandatory; (c) at least one property mandatory as well.

## OQ-011: Is the publish time the time when the service receives the event, or when the topic confirms the write?

**Element:** UC-001 step 5  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The publish time is the time when the service received the event; the service sets it before the write (FR-017).  

The glossary defines the publish time as the time "when the log received the event" and says that the service determines it. FR-017 says that the service sets it. With a hold (A6), the two times can differ by up to the hold time, which moves the window of a query (FR-051).
Readings: (a) the time when the service received the event; (b) the time when the topic confirmed the write.

## OQ-012: What happens to a pending write when the hold time ends?

**Element:** UC-001 A7  
**Raised by:** /use-case-spec, 2026-12-10  
**Blocking:** No  
**Status:** Open  
**Assumed:** The system withdraws the pending write before it tells the event producer that the event is not written, so the topic never writes the event later.  

FR-006 says that the system gives an error after the hold time, so that it never discards an event. A write that is still pending can reach the topic after the error, and a resend by the producer then gives a duplicate (see OQ-008).
Readings: (a) the system withdraws the write before the error; (b) the error says that the result is unknown, and the event can still appear.
