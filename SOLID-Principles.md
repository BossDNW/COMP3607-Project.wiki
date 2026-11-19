
# SOLID Principles

The application applies object-oriented design principles to separate responsibilities and reduce coupling between components.

## 1. Single Responsibility Principle (SRP)

A class should have one primary responsibility.

The application separates major responsibilities across different classes.

| Class | Primary Responsibility |
|---|---|
| `TelemetryEvent` | Represent one event |
| `Session` | Manage session data |
| `SessionStats` | Calculate statistics |
| `EditMonitor` | Detect saved-file changes |
| `JsonReport` | Generate JSON |
| `PdfReport` | Generate PDF |

For example, `SessionStats` does not create PDF files, while `PdfReport` does not listen directly to BlueJ compilation events.

### Benefit

Changes to statistical calculations can often be made without changing JSON or PDF rendering code.

### Limitation

`BlueJTelemetryExtension` still handles multiple integration tasks, including event callbacks, menu options, scheduling, and export requests.

It is therefore a practical integration class rather than a perfect example of SRP.

## 2. Open/Closed Principle (OCP)

Software components should be open for extension but closed for modification.

The `ReportExporter` interface supports additional report implementations.

```java
public interface ReportExporter {
    void export(Session session, Path output)
            throws IOException;
}
```

For example, a future CSV exporter could implement the existing interface.

```java
public class CsvReport implements ReportExporter {
    @Override
    public void export(Session session, Path output)
            throws IOException {
        // CSV export implementation
    }
}
```

This is an illustrative extension, not a class included in V2.

### Benefit

Existing JSON and PDF exporters would not need to be rewritten to support an additional export format.

### Limitation

The extension currently names its concrete report factories directly. Adding a new format would still require some changes to exporter selection.

## 3. Liskov Substitution Principle (LSP)

Implementations of an interface should be usable wherever that interface is expected.

Both reporting implementations satisfy the `ReportExporter` contract.

```java
ReportExporter exporter = new JsonReport();
exporter.export(session, output);
```

```java
ReportExporter exporter = new PdfReport();
exporter.export(session, output);
```

Both examples use the same `export()` operation.

### Benefit

Client code can work with the interface rather than a particular report format.

Each implementation must still honour the export contract and handle errors appropriately.

## 4. Interface Segregation Principle (ISP)

Clients should not depend on methods they do not use.

The `ReportExporter` interface contains one operation:

```java
void export(Session session, Path output)
        throws IOException;
```

JSON and PDF exporters are not required to implement unrelated functionality.

### Benefit

The interface remains small and focused on report exporting.

## 5. Dependency Inversion Principle (DIP)

High-level modules should depend on abstractions rather than concrete implementation details.

The reporting subsystem provides the `ReportExporter` abstraction.

Factories return the interface type:

```java
public abstract ReportExporter createReport();
```

This allows the created exporter to be used through a shared abstraction.

### Limitation

`BlueJTelemetryExtension` still directly constructs concrete factory subclasses.

The design therefore uses abstraction within reporting but does not completely decouple the extension from all concrete classes.

## Summary

| Principle | Application |
|---|---|
| SRP | Separate event, statistics, monitoring, and reporting classes |
| OCP | Extend reporting through `ReportExporter` |
| LSP | JSON and PDF exporters share the same interface contract |
| ISP | Small, focused exporter interface |
| DIP | Factory methods return the `ReportExporter` abstraction |

## Related Pages

- [[System-Architecture]]
- [[Report-Design-Patterns]]
- [[Reporting-Overview]]
