# BlueJ Event Collection

**Responsible member:** D'mari Williams

**Main class:** `BlueJTelemetryExtension.java`

## Purpose

This component listens for activities inside the BlueJ IDE and converts supported actions into timestamped telemetry events.

## Registered Listeners

```java
bluej.addPackageListener(this);
bluej.addClassListener(this);
bluej.addCompileListener(this);
bluej.addInvocationFinishedListener(this);
```

These listeners are registered when the extension starts.

## Event Types

| Event | Description |
|---|---|
| `PROJECT_OPENED` | Coding session begins |
| `PROJECT_CLOSED` | Coding session finishes |
| `CLASS_CREATED` | New class detected |
| `CLASS_MODIFIED` | Existing class state changes |
| `CLASS_RENAMED` | Class renamed |
| `CLASS_DELETED` | Class removed |
| `COMPILATION_STARTED` | User compilation begins |
| `COMPILATION_SUCCESS` | Compilation succeeds |
| `COMPILATION_FAILURE` | Compilation fails |
| `COMPILATION_ERROR` | Compiler diagnostic recorded |
| `COMPILATION_WARNING` | Compiler warning recorded |
| `PROGRAM_EXECUTED` | Method or constructor invocation finishes |
| `RUNTIME_ERROR` | Invocation finishes with an exception |

## Package Events

The `packageOpened()` method identifies the package directory and project name.

When no active session exists, it creates a new session.

The `packageClosing()` method removes the monitored package and requests session completion when no monitored packages remain.

## Class Events

The extension uses class state, rename, and removal callbacks.

The class-name collection helps distinguish newly detected classes from changes to existing classes.

Class-change events should be validated in BlueJ because a class-state callback does not necessarily represent each individual editor change.

## Compilation Events

```java
@Override
public void compileStarted(CompileEvent event) {
    if (event.isUserGeneratedCompilation()) {
        record("COMPILATION_STARTED", "", "");
    }
}
```

The extension filters for user-generated compilations.

Other callbacks record successful compilations, failed compilations, errors, and warnings.

## Compiler Diagnostics

```java
record(
    "COMPILATION_ERROR",
    "",
    "Line " + event.getErrorLineNumber()
        + ": " + event.getErrorMessage()
);
```

The extension stores the reported line number and message.

The implementation does not capture a separate standardized compiler diagnostic code.

## Execution Events

The `invocationFinished()` callback records completed method or constructor invocations.

When the invocation event indicates an exception, an additional `RUNTIME_ERROR` event is recorded.

## BlueJ Tools Menu

The extension provides:

- **Set Student ID**
- **Export Reports**

The student ID is stored using Java Preferences.

Manual export creates timestamped JSON and PDF reports.

## Background Worker

A scheduled executor performs two recurring tasks:

| Task | Approximate Interval |
|---|---|
| Check saved-source changes | 5 seconds |
| Create JSON backup | 60 seconds |

The worker also processes report requests.

## Limitations

- Some BlueJ editing actions do not produce direct event callbacks.
- Saved-file monitoring is used to approximate editing activity.
- Complete console output is not recorded.
- Detailed method-definition changes are not tracked.
- Multi-project session behaviour requires further validation.

See [[Edit-Detection]] for the file monitoring approach.
