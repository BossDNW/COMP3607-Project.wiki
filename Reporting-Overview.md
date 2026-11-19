# Reporting Overview

**Subsystem:** Reporting

**Responsible member:** Gabriella Forrester

**Package:** `com.telemetry.reporting`

## Purpose

The Reporting subsystem converts coding-session information into structured JSON and PDF files.

The implementation separates report generation from BlueJ event collection and telemetry calculations.

## Production Files

| File | Responsibility |
|---|---|
| `ReportExporter.java` | Common report-export interface |
| `ReportFactory.java` | Creates exporter implementations |
| `JsonReport.java` | Generates JSON reports |
| `PdfReport.java` | Generates two-page PDF reports |

## Reporting Process

```mermaid
flowchart TD
    A[Session Snapshot] --> B[Report Factory]
    B --> C[ReportExporter Interface]
    C --> D[JsonReport]
    C --> E[PdfReport]
    D --> F[JSON File]
    E --> G[Two-Page PDF]
```

## ReportExporter

The reporting interface defines the common export operation.

```java
public interface ReportExporter {
    void export(Session session, Path output)
            throws IOException;
}
```

Both JSON and PDF exporters implement this interface.

## ReportFactory

The factory hierarchy creates the correct report exporter.

A JSON factory creates a `JsonReport` object.

A PDF factory creates a `PdfReport` object.

This follows the Factory Method pattern.

## JSON Reporting

JSON reports contain:

- Student identification
- Project and session information
- Compilation statistics
- Error frequencies
- Active/idle estimates
- Saved-edit counts
- Program executions
- Runtime exception counts
- Compilation intervals
- Timestamped event history

## PDF Reporting

The PDF report contains two pages.

### Page 1 — Session Summary
Includes session information, compilation results, estimated active/idle time, and coding activity counts.

### Page 2 — Errors and Timeline
Includes compilation error frequencies, compilation intervals, and a timeline of selected class, edit, execution, and runtime-error events.

## Report Storage

JSON reports are saved inside the monitored BlueJ project's `telemetry` directory.

PDF reports are saved in the BlueJ telemetry-reports directory under the user's home directory.

## Design Patterns

This subsystem demonstrates:

1. Strategy
2. Factory Method

See [[Report-Design-Patterns]] for implementation details and UML diagrams.

## Testing

Reporting is tested by:

- `ReportTest.java`
- `ReportAdditionalTest.java`

These tests examine exported JSON fields, error statistics, factory-produced objects, and PDF page count.

See [[Testing-and-Evaluation]].
