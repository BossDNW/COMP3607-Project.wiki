# Monitoring Overview

**Subsystem:** Monitoring

**Responsible member:** Ayesha Sealey 816043899

**Package:** `com.telemetry.monitoring`

## Purpose

The Monitoring subsystem processes collected programming events and produces information about compilation performance, errors, coding activity, and saved-source modifications.

It contains two production classes.

## Production Classes

| Class | Responsibility |
|---|---|
| `SessionStats` | Processes events and calculates statistics |
| `EditMonitor` | Detects saved-source modifications |

## SessionStats

`SessionStats` implements Java's `Consumer<TelemetryEvent>` interface.

```java
public class SessionStats implements Consumer<TelemetryEvent> {}
```

This class receives events from the `Session` object and updates the associated statistics.

It maintains:

- Compilation attempts
- Successful compilations
- Failed compilations
- Compiler error frequencies
- Saved-edit counts
- Program execution counts
- Runtime error counts
- Compilation timestamps

## EditMonitor

`EditMonitor` examines the modification timestamps of saved `.java` and `.stride` files.

It compares the current file timestamps with those recorded during a previous scan.

When a previously observed file has a newer modification time, an `EDIT_ACTIVITY` event is recorded.

## Data Flow

```mermaid
flowchart TD
    A[Telemetry Events] --> B[SessionStats]
    B --> C[Compilation Statistics]
    B --> D[Error Frequencies]
    B --> E[Execution Counts]

    F[Saved Source Files] --> G[EditMonitor]
    G --> H[Edit Activity Events]
    H --> A

    C --> I[JSON and PDF Reporting]
    D --> I
    E --> I
```

## Design Pattern

The Monitoring subsystem participates in the Observer pattern.

`SessionStats` is registered as an observer of `Session`.

When an event is recorded, the session calls the observer's `accept()` method.

This keeps statistics calculations separate from BlueJ event handling.

## Testing

The subsystem is tested using:

- `SessionStatsTest.java`
- `EditMonitorTest.java`

Tests cover compilation statistics, error frequencies, compilation intervals, and saved-file modification detection.

## Related Pages

- [[Activity-and-Statistics]]
- [[Edit-Detection]]
- [[Session-Management]]
