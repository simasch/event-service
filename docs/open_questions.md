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
