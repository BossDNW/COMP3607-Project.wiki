# JSON and PDF Reports

**Responsible member:** Gabriella Forrester

**Main classes:** `JsonReport.java`, `PdfReport.java`

## JSON Report

JSON is used to store structured session information that can be read by software or inspected manually.

The exporter uses Google's Gson library.

```java
Gson gson = new GsonBuilder()
        .setPrettyPrinting()
        .create();
```

The report data is stored in a map before serialization.

```java
Map<String, Object> report =
        new LinkedHashMap<>();
```

## JSON Schema Overview

| Field | Meaning |
|---|---|
| `student_id` | Student identification |
| `project` | Project name |
| `session_start` | Session start timestamp |
| `session_end` | Session end timestamp |
| `session_duration_seconds` | Total duration |
| `active_time_seconds` | Estimated active time |
| `idle_time_seconds` | Estimated idle time |
| `total_compilations` | Compilation attempts |
| `successful_compilations` | Successful compilations |
| `failed_compilations` | Failed compilations |
| `success_rate_percent` | Compilation success rate |
| `saved_edit_events` | Detected saved-file changes |
| `program_executions` | Completed invocations |
| `runtime_exceptions` | Runtime exception events |
| `error_frequencies` | Compiler diagnostic counts |
| `compilation_intervals_seconds` | Time between compilations |
| `events` | Timestamped event history |

## Example JSON

The following is an illustrative example, not an actual recorded student session.

```json
{
  "student_id": "DEMO123",
  "project": "CalculatorDemo",
  "session_start": "2026-11-15T10:00:00",
  "session_end": "2026-11-15T10:10:00",
  "session_duration_seconds": 600,
  "active_time_seconds": 480,
  "idle_time_seconds": 120,
  "total_compilations": 3,
  "successful_compilations": 2,
  "failed_compilations": 1,
  "success_rate_percent": 66.66666666666667,
  "saved_edit_events": 4,
  "program_executions": 2,
  "runtime_exceptions": 0,
  "error_frequencies": {
    "Line 5: ';' expected": 1
  },
  "compilation_intervals_seconds": [60, 120],
  "events": [
    {
      "type": "COMPILATION_STARTED",
      "timestamp": "2026-11-15T10:02:00",
      "name": "",
      "details": ""
    }
  ]
}
```

The actual exporter also includes an `activity_measurement` description.

## Event History

Each event contains:

- `type`
- `timestamp`
- `name`
- `details`

Timestamps are converted to strings before JSON serialization.

This avoids relying on reflective serialization of Java's `LocalDateTime` fields.

## PDF Report

Apache PDFBox is used to create the PDF document.

```java
try (PDDocument pdf = new PDDocument()) {
    // Create pages and write report content.
    pdf.save(output.toFile());
}
```

## Page 1 — Summary and Charts

The first page contains:

- Student ID
- Project name
- Session duration
- Total compilation attempts
- Successful and failed compilations
- Compilation success rate
- Estimated active and idle time
- Saved-edit count
- Program execution count
- Runtime exception count

### Chart 1 — Compilation Results

A horizontal bar represents successful versus failed compilations.

### Chart 2 — Active versus Idle Time

A horizontal bar represents estimated active versus idle time.

The activity chart is based on event timestamps and should not be interpreted as exact keyboard activity.

## Page 2 — Errors and Timeline

The second page contains:

- Compilation diagnostic frequencies
- Intervals between compilations
- Selected development events in chronological order

The timeline includes class activity, saved edits, program executions, and runtime errors.

The current PDF displays a limited number of timeline entries to fit the page.

The full recorded event history is retained in JSON.

## Naming and Storage

Manually exported filenames use the project name and a timestamp.

Example:

`CalculatorDemo-session-20261115-101500-123.pdf`

The exact generated timestamp depends on export time.

JSON files are stored inside the BlueJ project directory.

PDF files are stored in the BlueJ telemetry-reports directory.

## Report Screenshots

The screenshots below show the exported JSON and both PDF pages for the DemoWalkthrough session.

The session recorded project opening and closing, with no compilation or execution events. The reports show the corresponding zero counts.

## Limitations

- PDF content is limited to two pages.
- Long diagnostic messages may be shortened.
- The timeline does not capture detailed method-definition progression.
- Charts use estimated or recorded event counts rather than a complete activity trace.

## Related Pages

- [[Reporting-Overview]]
- [[Report-Design-Patterns]]
- [[Testing-and-Evaluation]]

### Generated JSON report - DemoWalkthrough

![Generated JSON report](images/generated-json.png)

Session report showing project lifecycle and estimated active/idle time.

### Generated PDF report - page 1

![Generated PDF report page 1](images/generated-pdf-page-1.png)

### Generated PDF report - page 2

![Generated PDF report page 2](images/generated-pdf-page-2.png)
