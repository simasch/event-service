# Use Case: Publish Event

## Overview

**Use Case ID:** UC-001  
**Use Case Name:** Publish Event  
**Primary Actor:** Event Producer  
**Goal:** The event producer records a business fact as an event in the event log of its event type and receives the event identity, so that a subscriber can read the event later.  
**Trigger:** An event producer submits a new event to the event service.  
**Status:** Draft  

**Requirements:** [FR-001, FR-006, FR-012, FR-013, FR-014, FR-017, FR-018, FR-019, FR-020, FR-028, FR-091, FR-126, FR-128, C-008, C-012, C-014](../requirements.md)  
**Layers:** API

## Preconditions

- The event producer has an authenticated connection to the event service.
- The event registry is loaded.

## Main Success Scenario

1. The event producer sends an event with its event type, its properties and its event payload, and optionally a correlation identity and an occurred time.
2. The system confirms that the event producer owns the event type.
3. The system finds the current registry entry of the event type and the topic that the entry gives.
4. The system validates the event.
5. The system completes the event: it gives a new event identity, sets the event producer, the version of the event type and the publish time, sets the occurred time when the event producer gave none, and sets the correlation identity to the event identity when the event producer gave none.
6. The system stores the event in the event log of the topic, keyed by its correlation identity.
7. The system adds the event to the last events of the topic that the index status checks.
8. The system returns the event identity to the event producer.
9. The system publishes an observability record of the publish with the outcome SUCCESS.

## Alternative Flows

### A1: Unknown Event Type

**Trigger:** The event registry holds no event type with the given name (step 2)  
**Flow:**

1. The system rejects the event and names the unknown event type.
2. Use case ends.

### A2: Event Type of Another Owner

**Trigger:** The event producer does not own the event type (step 2)  
**Flow:**

1. The system rejects the event and states that the event producer has no permission to publish events of this event type.
2. Use case ends.

### A3: Event Type Disabled

**Trigger:** The event type has the state DISABLED (step 3)  
**Flow:**

1. The system rejects the event and names the disabled event type.
2. Use case ends.

### A4: Invalid Event

**Trigger:** The event breaks one or more of the rules BR-003, BR-004 and BR-005 (step 4)  
**Flow:**

1. The system rejects the event and names each rule that the event breaks.
2. Use case ends.

### A5: Event Too Large

**Trigger:** The event is larger than the message size limit of the event log (step 4)  
**Flow:**

1. The system rejects the event and names the size of the event and the permitted size.
2. Use case ends.

### A6: Event Log Full for a Short Time

**Trigger:** The event log of the topic is full, and it accepts the event before the hold time ends (step 6)  
**Flow:**

1. The system holds the event producer and tries again to store the event.
2. The event log accepts the event.
3. Use case continues at step 7.

### A7: Event Log Full for the Hold Time

**Trigger:** The event log of the topic is full, and it is still full when the hold time ends (step 6)  
**Flow:**

1. The system holds the event producer and tries again to store the event until the hold time ends.
2. The system gives the event producer an error that states that the event log is full and that the event is not stored.
3. Use case ends.

## Postconditions

### Success Postconditions

- The event log of the topic holds the event with its event identity, event type, version, event producer, correlation identity, occurred time, publish time, properties and event payload.
- The event producer holds the event identity of the event.
- The last events of the topic for the index status include the event.

### Failure Postconditions

- The event log holds no part of the rejected event.
- The system never returns an event identity for an event that the event log does not hold.

## Business Rules

### BR-001: Own Event Types Only

An event producer publishes only events of an event type that it owns. The owner of an event type is the owner of its current registry entry.

### BR-002: Enabled Event Types Only

The system accepts an event only when its event type has the state ENABLED.

### BR-003: String Properties

Each property has a name and a value, and each value is a string.

### BR-004: JSON Payload

The event payload is a JSON document. The system does not check the payload against a schema.

### BR-005: No Occurred Time in the Future

The occurred time that the event producer gives is not later than the publish time plus the clock difference that a global configuration property gives.

### BR-006: Message Size Limit

The system accepts an event only when it fits in one message of the event log. The default limit is 5 MB.

### BR-007: Event Identity

The event identity is unique, never changes and sorts by time. The event producer cannot give the event identity.

### BR-008: Topic from the Registry

The topic of the event comes from the current registry entry of its event type. The event carries no topic.

### BR-009: Correlation Identity as Key

The system uses the correlation identity of the event as the key in the event log, so that the events of one correlation identity keep their order. When the event producer gives no correlation identity, the correlation identity is the event identity.

### BR-010: Hold Time

When the event log is full, the system holds the event producer for the hold time that a global configuration property gives. The system never discards an event that it accepted.

### BR-011: Last Events for the Index Status

The system keeps the last 2 events of each topic for the index status. It adds an event only after the event log confirms the write.

### BR-012: Observability Record

Each execution of this use case publishes an observability record with the timestamp, the duration and the outcome: SUCCESS when the event is stored, FAILED for every other end.
