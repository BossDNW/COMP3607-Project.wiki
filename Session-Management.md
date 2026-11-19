
# Session Management

**Responsible member:** [Member 1]

**Main class:** `Session.java`

## Purpose

The `Session` class manages the lifecycle of a student's programming session and stores the telemetry events collected during that session.

## Session Lifecycle

A session follows three main stages:

1. Started
2. Active
3. Finished

```mermaid
stateDiagram-v2
    [*] --> Started: Project opened
    Started --> Active: Session initialized
    Active --> Active: Record events
    Active --> Finished: Project closed
    Finished --> [*]
```

## Starting a Session

```java
public synchronized void start(String projectName) {
    this.project = projectName;
    this.start = LocalDateTime.now();
    this.end = null;
    events.clear();

    record("PROJECT_OPENED", projectName, "");
}
```

The method assigns the project name, records the start time, and creates a project-opened event.

The extension normally creates a new `Session` object for each session.

## Recording Events

```java
public synchronized void record(
        String type, String name, String details) {

    if (start == null || end != null) {
        return;
    }

    addEvent(new TelemetryEvent(
            type, LocalDateTime.now(), name, details));
}
```

The method prevents events from being recorded before a session starts or after it finishes.

## Observer Notification

```java
private void addEvent(TelemetryEvent event) {
    events.add(event);

    for (Consumer<TelemetryEvent> observer : observers) {
        observer.accept(event);
    }
}
```

Whenever an event is added, registered observers are notified.

The `SessionStats` class receives these events and updates its calculations.

This demonstrates the Observer pattern.

## Finishing a Session

```java
public synchronized void finish() {
    if (isActive()) {
        record("PROJECT_CLOSED", project, "");
        end = LocalDateTime.now();
    }
}
```

A project-closed event is recorded and the session end time is saved.

## Session Snapshot

The `snapshot()` method produces a separate session object containing the recorded events and metadata.

Snapshots are used when generating reports so that report processing does not need to operate directly on a changing live event list.

## Duration

Session duration is calculated using Java's `Duration` class.

```java
Duration.between(start, end).getSeconds();
```

For an active session, the current time is used when estimating its duration.

## Synchronization

Several session methods use the `synchronized` keyword.

This protects session state from simultaneous changes while BlueJ callbacks and background tasks are operating.

## Known Limitation

The simplified session lifecycle is designed for one active project session at a time.

A session object should not be restarted repeatedly without resetting its statistics.

Multiple simultaneously open projects require additional lifecycle handling and are not a supported objective of this simplified design.

## Related Documentation

- [[Integration-Overview]]
- [[BlueJ-Events]]
- [[Activity-and-Statistics]]
