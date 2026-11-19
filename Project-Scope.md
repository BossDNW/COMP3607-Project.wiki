
# Project Scope

## Team Information

**Course:** COMP3607 Object Oriented Programming II

**Project:** BlueJ Telemetry Extension

**Institution:** The University of the West Indies, St. Augustine

## Project Overview

The BlueJ Telemetry Extension is designed to monitor selected student programming activities within the BlueJ IDE and generate reports that summarize coding sessions, compilation behaviour, errors and estimated coding activity.

The application is divided into three main components: Integration, Monitoring and Reporting.

## Team Members

| Member | Student ID | Responsibility | GitHub Username |
|---|---|---|---|
| D'mari Williams | 816043902 | Integration and Session Management | [BossDNW](https://github.com/BossDNW) |
| Ayesha Sealey | 816043899 | Monitoring and Statistics | [Ayesha-S04](https://github.com/Ayesha-S04) |
| Gabriella Forrester | 816044301 | Reporting and Exporting | [g-abriella](https://github.com/g-abriella) |

## Work Distribution

### D'mari Williams — Integration

**Production files:**
- `BlueJTelemetryExtension.java`
- `Session.java`
- `TelemetryEvent.java`
- `TelemetryObserver.java`

**Test files:**
- `SessionTest.java`
- `SessionAdditionalTest.java`
- `BlueJEventsTest.java`

Responsibilities include BlueJ listener registration, event collection, session lifecycle management, observer notification, manual report requests and session testing.

### Ayesha Sealey — Monitoring

**Production files:**
- `SessionStats.java`
- `EditMonitor.java`

**Test files:**
- `SessionStatsTest.java`
- `EditMonitorTest.java`

Responsibilities include compilation statistics, error frequencies, compilation intervals, saved-file monitoring, active and idle time estimation, and monitoring tests.

### Gabriella Forrester — Reporting

**Production files:**
- `ReportExporter.java`
- `ReportFactory.java`
- `JsonReport.java`
- `PdfReport.java`

**Test files:**
- `ReportTest.java`
- `ReportAdditionalTest.java`

Responsibilities include JSON and PDF generation, implementation of the Strategy and Factory Method design patterns, report charts and report testing.

## Project Scope

### 1. Telemetry Collection

The extension collects telemetry from individual student coding sessions, including project opening and closing, class creation, modification and deletion, compilation attempts, compilation successes and failures, compiler errors with messages and line numbers, program executions and detectable runtime exceptions.

Editing activity is approximated by monitoring saved changes to Java and Stride files rather than recording individual keystrokes. Active and idle time are estimated using a 180-second inactivity threshold, while compilation intervals are calculated from recorded timestamps.

### 2. Reporting Deliverables

The extension generates timestamped JSON and PDF reports summarizing coding sessions.

**JSON reports include:**

- Student identification and project details
- Session start and end times and duration
- Compilation statistics and intervals
- Estimated active and idle time
- Error frequencies and coding activity counts
- Timestamped event history

**PDF reports contain a maximum of two pages and two charts:**

| Page 1 — Session Summary | Page 2 — Errors and Timeline |
|---|---|
| Session summary | Compilation error frequencies |
| Compilation statistics | Compilation intervals |
| Successful versus failed compilations chart | Development activity timeline |
| Estimated active versus idle time chart | |
| Coding activity counts | |

Reports are stored locally, with JSON files saved in the project's telemetry folder and PDF files saved in the BlueJ telemetry-reports folder.

### 3. Integration and Performance

The extension integrates with BlueJ using the Extensions API and its available event listeners. Collected events are maintained in memory during a coding session.

A single scheduled background worker checks for saved-source changes approximately every five seconds and creates JSON backups approximately every 60 seconds. This approach reduces unnecessary resource usage and separates report processing from BlueJ event handling.

Sessions begin when a project opens and are intended to end when the project closes or BlueJ exits. Users can manually export reports through the BlueJ Tools menu, and a final export is requested when the session ends.

The design separates integration, monitoring and reporting to support maintainability and independent testing.

## Scope Boundaries and Limitations

The following boundaries define what the application will and will not support within the current implementation.

- **Editing Activity:** Editing activity reflects saved-source changes rather than individual keystrokes or unsaved edits.

- **Active and Idle Time:** Active and idle time are estimates based on recorded events, not direct measurements of student activity.

- **BlueJ API Limitations:** Event collection depends on the capabilities of the BlueJ Extensions API. Complete console-output capture and detailed method-level progression are outside the simplified implementation.

- **Session Management:** The extension is designed for one active coding session at a time.

- **Privacy:** Unrelated system activities and interactions outside BlueJ are not tracked.

- **Data Storage:** Reports are stored locally. Cloud storage, external databases and online account management are outside the project scope.
