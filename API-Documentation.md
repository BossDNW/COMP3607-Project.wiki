
# API Documentation and JavaDocs

## Overview

JavaDoc documentation explains the purpose, parameters, return values, and behaviour of the classes and methods used in the BlueJ Telemetry Extension.

The documentation is organized by package.

## Integration Package

### BlueJTelemetryExtension

**Purpose:** Connects the application to BlueJ, registers event listeners, manages sessions, and requests report exports.

Important methods:

| Method | Description |
|---|---|
| `startup()` | Registers listeners and initializes scheduled tasks |
| `packageOpened()` | Handles package opening |
| `packageClosing()` | Handles package closing |
| `classStateChanged()` | Records supported class state changes |
| `classNameChanged()` | Records class renaming |
| `classRemoved()` | Records class deletion |
| `compileStarted()` | Records compilation attempts |
| `compileSucceeded()` | Records successful compilations |
| `compileFailed()` | Records failed compilations |
| `compileError()` | Records compiler diagnostics |
| `invocationFinished()` | Records execution results |
| `terminate()` | Handles extension termination |

### Session

**Purpose:** Maintains a coding session and notifies registered observers.

Important methods:

| Method | Description |
|---|---|
| `start()` | Begins a session |
| `record()` | Adds a telemetry event |
| `finish()` | Ends the session |
| `snapshot()` | Creates a copy for reporting |
| `addObserver()` | Registers an event observer |
| `durationSeconds()` | Calculates session duration |

### TelemetryEvent

**Purpose:** Stores the type, timestamp, name, and details of one event.

## Monitoring Package

### SessionStats

**Purpose:** Processes events and calculates telemetry statistics.

Important methods:

| Method | Description |
|---|---|
| `accept()` | Processes an event |
| `getSuccessRate()` | Calculates compilation success rate |
| `getCompileIntervals()` | Returns intervals between compilations |
| `getErrors()` | Returns error frequencies |
| `idleSeconds()` | Estimates idle duration |
| `activeSeconds()` | Estimates active duration |

### EditMonitor

**Purpose:** Detects saved-source modifications.

Important methods:

| Method | Description |
|---|---|
| `watch()` | Registers a directory |
| `check()` | Detects changes to source files |
| `unwatch()` | Removes a directory |
| `clear()` | Clears monitored directories |

## Reporting Package

### ReportExporter

**Purpose:** Defines the export operation shared by report implementations.

### ReportFactory

**Purpose:** Defines the factory method used to create exporters.

### JsonReport

**Purpose:** Converts session information to structured JSON.

### PdfReport

**Purpose:** Creates a two-page PDF containing session statistics and charts.

## JavaDoc Example

The following illustrates the expected JavaDoc style.

```java
/**
 * Records a telemetry event for the active session.
 *
 * @param type the type of telemetry event
 * @param name the class or entity associated with the event
 * @param details additional information about the event
 */
public synchronized void record(
        String type, String name, String details) {
    // Implementation
}
```

## Generating JavaDocs

Run the following command after the code builds successfully:

```bash
mvn javadoc:javadoc
```

The output is normally generated in:

```text
target/site/apidocs/
```

The final project must include meaningful documentation comments in the actual source files, not only method descriptions in this Wiki.

## Final API Documentation

**Generated JavaDoc link:** [Insert link if published]

**JavaDoc generation result:** [Enter verified result]

Add the source links for all nine production files.

## Additional Documentation

- [[System-Architecture]]
- [[Integration-Overview]]
- [[Monitoring-Overview]]
- [[Reporting-Overview]]
