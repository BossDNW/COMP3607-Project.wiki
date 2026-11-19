
# System Architecture

## Architectural Overview

The BlueJ Telemetry Extension is organized into three Java packages:

1. `integration`
2. `monitoring`
3. `reporting`

Each package has a specific responsibility.

## Package Structure

```text
src/main/java/com/telemetry/
|
|-- integration/
|   |-- BlueJTelemetryExtension.java
|   |-- Session.java
|   |-- TelemetryEvent.java
|
|-- monitoring/
|   |-- SessionStats.java
|   |-- EditMonitor.java
|
|-- reporting/
    |-- ReportExporter.java
    |-- ReportFactory.java
    |-- JsonReport.java
    |-- PdfReport.java
```

## System Data Flow

```mermaid
flowchart TD
    A[BlueJ IDE] --> B[Integration]
    B --> C[Session]
    C --> D[Telemetry Events]
    D --> E[Monitoring]
    E --> F[Statistics]
    C --> G[Reporting]
    F --> G
    G --> H[JSON Report]
    G --> I[PDF Report]
```

## UML Class Diagram

The following diagram shows the main application classes and their relationships.

```mermaid
classDiagram
    class BlueJTelemetryExtension {
        -Session session
        -EditMonitor editMonitor
        +startup(BlueJ) void
        +packageOpened(PackageEvent) void
        +packageClosing(PackageEvent) void
        +compileStarted(CompileEvent) void
        +compileSucceeded(CompileEvent) void
        +compileFailed(CompileEvent) void
        +invocationFinished(InvocationFinishedEvent) void
        +terminate() void
    }

    class Session {
        -String project
        -String studentId
        -List events
        -SessionStats stats
        +start(String) void
        +record(String,String,String) void
        +finish() void
        +snapshot() Session
        +getStats() SessionStats
    }

    class TelemetryEvent {
        -String type
        -LocalDateTime time
        -String name
        -String details
        +getType() String
        +getTime() LocalDateTime
    }

    class SessionStats {
        -int attempts
        -int successes
        -int failures
        -Map errors
        +accept(TelemetryEvent) void
        +getSuccessRate() double
        +getCompileIntervals() List
    }

    class EditMonitor {
        -Map watched
        +watch(Path) void
        +check(Session) void
        +unwatch(Path) void
    }

    class ReportExporter {
        <<interface>>
        +export(Session,Path) void
    }

    class ReportFactory {
        <<abstract>>
        +createReport() ReportExporter
    }

    class JsonFactory {
        +createReport() ReportExporter
    }

    class PdfFactory {
        +createReport() ReportExporter
    }

    class JsonReport {
        +export(Session,Path) void
    }

    class PdfReport {
        +export(Session,Path) void
    }

    BlueJTelemetryExtension --> Session : manages
    BlueJTelemetryExtension --> EditMonitor : uses
    BlueJTelemetryExtension ..> ReportFactory : creates through

    Session "1" *-- "0..*" TelemetryEvent : contains
    Session --> SessionStats : observes through
    SessionStats ..> TelemetryEvent : processes
    EditMonitor ..> Session : records edits

    ReportFactory <|-- JsonFactory
    ReportFactory <|-- PdfFactory

    ReportExporter <|.. JsonReport
    ReportExporter <|.. PdfReport

    JsonFactory ..> JsonReport : creates
    PdfFactory ..> PdfReport : creates

    JsonReport ..> Session : reads
    PdfReport ..> Session : reads
```

The factory implementations are nested static classes within `ReportFactory.java`, rather than separate source files.

External BlueJ library classes and listener interfaces are not expanded in this diagram.

The full diagram should be checked against the final compiled code.

## Important Relationships

### Association

`BlueJTelemetryExtension` maintains a reference to the current `Session` and uses `EditMonitor`.

### Composition

A `Session` contains its telemetry events.

### Dependency

`JsonReport` and `PdfReport` depend on session information to generate their output.

### Interface Realization

Both exporters implement the `ReportExporter` interface.

### Inheritance

`JsonFactory` and `PdfFactory` extend `ReportFactory`.

## Design Patterns

The class relationships support three design patterns:

- Observer
- Strategy
- Factory Method

Detailed diagrams are available in [[Report-Design-Patterns]].

## Design Decisions

### Separation of Responsibilities

The application separates BlueJ integration, statistics processing, and report generation.

This reduces the need for every class to understand all parts of the application.

### In-Memory Event Storage

Session events are stored in an `ArrayList` and processed without a database.

### Background Processing

A scheduled executor checks saved-source activity and handles report requests.

### Report Snapshots

Report generation uses a session snapshot to avoid relying on an actively changing event list.

## Limitations

The architecture is designed for a simplified coding-session tracker.

The current implementation is not a complete multi-project telemetry platform, and its event-based activity measurements are estimates.

## Related Documentation

- [[Integration-Overview]]
- [[Monitoring-Overview]]
- [[Reporting-Overview]]
- [[SOLID-Principles]]
