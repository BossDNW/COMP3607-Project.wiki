
# Report Design Patterns

**Responsible member:** [Member 3]

The Reporting subsystem uses two design patterns:

1. Strategy
2. Factory Method

The third project-wide pattern, Observer, is explained in [[Session-Management]].

## 1. Strategy Pattern

### Purpose

Strategy allows different reporting algorithms to be selected through one shared interface.

The application supports JSON and PDF report generation without requiring the BlueJ extension to know the internal details of each exporter.

### Pattern Participants

| Role | Implementation |
|---|---|
| Strategy | `ReportExporter` |
| Concrete Strategy | `JsonReport` |
| Concrete Strategy | `PdfReport` |
| Client | `BlueJTelemetryExtension` |

### UML

```mermaid
classDiagram
    class ReportExporter {
        <<interface>>
        +export(Session, Path) void
    }

    class JsonReport {
        +export(Session, Path) void
    }

    class PdfReport {
        +export(Session, Path) void
    }

    ReportExporter <|.. JsonReport
    ReportExporter <|.. PdfReport
```

### Code

```java
public interface ReportExporter {
    void export(Session session, Path output)
            throws IOException;
}
```

Both implementations override the same operation.

```java
public class JsonReport implements ReportExporter {
    @Override
    public void export(Session session, Path output)
            throws IOException {
        // JSON generation
    }
}
```

```java
public class PdfReport implements ReportExporter {
    @Override
    public void export(Session session, Path output)
            throws IOException {
        // PDF generation
    }
}
```

### Benefits

- Separates JSON and PDF implementation details.
- Supports polymorphism.
- Reduces format-specific logic in the main extension.
- Allows new report formats to be introduced through the interface.

## 2. Factory Method Pattern

### Purpose

Factory Method delegates object creation to subclasses.

The application uses a reporting factory hierarchy to produce the appropriate exporter.

### Pattern Participants

| Role | Implementation |
|---|---|
| Creator | `ReportFactory` |
| Concrete Creator | `JsonFactory` |
| Concrete Creator | `PdfFactory` |
| Product | `ReportExporter` |
| Concrete Product | `JsonReport` |
| Concrete Product | `PdfReport` |

### UML

```mermaid
classDiagram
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

    class ReportExporter {
        <<interface>>
        +export(Session, Path) void
    }

    class JsonReport
    class PdfReport

    ReportFactory <|-- JsonFactory
    ReportFactory <|-- PdfFactory

    ReportExporter <|.. JsonReport
    ReportExporter <|.. PdfReport

    JsonFactory ..> JsonReport : creates
    PdfFactory ..> PdfReport : creates
```

### Code

```java
public abstract class ReportFactory {
    public abstract ReportExporter createReport();
}
```

```java
public static class JsonFactory extends ReportFactory {
    @Override
    public ReportExporter createReport() {
        return new JsonReport();
    }
}
```

```java
public static class PdfFactory extends ReportFactory {
    @Override
    public ReportExporter createReport() {
        return new PdfReport();
    }
}
```

The concrete factory classes are nested inside `ReportFactory`.

### Benefits

- Moves report object creation into dedicated factories.
- Separates the client from concrete exporter construction.
- Supports adding new exporter implementations.
- Demonstrates inheritance and method overriding.

## Relationship Between Both Patterns

Factory Method creates the exporter object.

Strategy provides the common interface used to export the report.

The two patterns therefore have separate but complementary responsibilities.

## 3. Observer Pattern — Project-Wide

The Observer pattern connects `Session` and `SessionStats`.

`Session` stores observers and notifies them when a telemetry event is recorded.

`SessionStats` implements `Consumer<TelemetryEvent>` and updates its statistics when notified.

```mermaid
classDiagram
    class Session {
        -observers
        +addObserver(observer) void
        +record(type, name, details) void
    }

    class Consumer~TelemetryEvent~ {
        <<interface>>
        +accept(TelemetryEvent) void
    }

    class SessionStats {
        +accept(TelemetryEvent) void
    }

    class TelemetryEvent {
        -type
        -time
        -name
        -details
    }

    Consumer~TelemetryEvent~ <|.. SessionStats
    Session --> Consumer~TelemetryEvent~ : notifies
    Session --> TelemetryEvent : stores
    SessionStats ..> TelemetryEvent : processes
```

### Benefits

- Separates event collection from calculations.
- Automatically updates statistics as events are recorded.
- Makes event processing easier to test independently.

## Pattern Summary

| Pattern | Purpose | Main Classes |
|---|---|---|
| Observer | Notify listeners of recorded events | `Session`, `SessionStats` |
| Strategy | Interchangeable report generation | `ReportExporter`, `JsonReport`, `PdfReport` |
| Factory Method | Delegate exporter creation | `ReportFactory`, nested factory subclasses |

No Singleton pattern is used as one of the three required patterns.

## Source Code References

Add links to the final GitHub source files for each implementation after the package restructuring is committed.
