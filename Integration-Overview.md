# Integration Overview

**Subsystem:** Integration

**Responsible member:** D'mari Williams

**Package:** `com.telemetry.integration`

## Purpose

The Integration subsystem connects the application to BlueJ and records programming activities as telemetry events.

It also manages coding sessions, user identification, automatic backups, and manual report requests.

## Production Classes

| Class | Responsibility |
|---|---|
| `BlueJTelemetryExtension` | Registers BlueJ listeners and handles events |
| `Session` | Stores session information and recorded events |
| `TelemetryEvent` | Represents a timestamped event |

## BlueJTelemetryExtension

This is the main entry point for the extension.

It extends BlueJ's `Extension` class and implements several listener interfaces.

```java
public class BlueJTelemetryExtension extends Extension
        implements PackageListener,
                   ClassListener,
                   CompileListener,
                   InvocationFinishedListener {
}
```

The class receives callbacks when supported activities occur inside BlueJ.

### Main Responsibilities

- Register event listeners.
- Detect package opening and closing.
- Track class events.
- Receive compilation results.
- Detect completed method invocations.
- Provide options in the BlueJ Tools menu.
- Request automatic and manual exports.

## Session

The `Session` class maintains information about one coding session.

It stores:

- Project name
- Student ID
- Project directory
- Session start and end times
- Recorded events
- Registered observers
- Calculated session statistics

The session starts when a project is opened and ends when the monitored session is closed.

## TelemetryEvent

Each telemetry event contains four fields:

```java
private final String type;
private final LocalDateTime time;
private final String name;
private final String details;
```

These fields describe what happened, when it happened, and any additional relevant information.

## Event Collection Flow

```mermaid
flowchart TD
    A[BlueJ IDE] --> B[BlueJ Event Listener]
    B --> C[BlueJTelemetryExtension]
    C --> D[TelemetryEvent]
    D --> E[Session]
    E --> F[SessionStats Observer]
    E --> G[Report Export]
```

## Design Pattern

This subsystem uses the **Observer pattern** together with the Monitoring subsystem.

When a new event is added to the session, registered observers receive the event and update their statistics.

See [[Session-Management]] and [[Activity-and-Statistics]].

## Testing

The integration subsystem is tested by:

- `SessionTest`
- `SessionAdditionalTest`
- `BlueJEventsTest`

These tests check session handling, event storage, observer notifications, and simulated BlueJ callbacks.

Actual IDE behaviour must also be verified manually.

See [[Testing-and-Evaluation]].
