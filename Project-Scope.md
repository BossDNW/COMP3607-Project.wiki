

# Project Scope

## Team Information

**Course:** COMP3607 Software Engineering II

**Project:** BlueJ Telemetry Extension

**Institution:** The University of the West Indies, St. Augustine

## Team Members

| Member | Student ID | Responsibility | Github Username
|---|---|---|---|
| D'mari Williams | 816043902 | Integration and Session Management | BossDNW
| Ayesha Sealey | 816043899 | Monitoring and Statistics | Ayesha-S04
| Gabriella Forrester | 816044301 | Reporting and Exporting | g-abriella


## Work Distribution

### D'mari Williams — Integration

**Production files:**
- `BlueJTelemetryExtension.java`
- `Session.java`
- `TelemetryEvent.java`

**Test files:**
- `SessionTest.java`
- `SessionAdditionalTest.java`
- `BlueJEventsTest.java`

Responsibilities include BlueJ listener registration, event collection, session lifecycle, manual report requests, and session testing.

### Ayesha Sealey — Monitoring

**Production files:**
- `SessionStats.java`
- `EditMonitor.java`

**Test files:**
- `SessionStatsTest.java`
- `EditMonitorTest.java`

Responsibilities include compilation statistics, error frequencies, compilation intervals, saved-file monitoring, and active/idle estimates.

### Gabriella Forrester — Reporting

**Production files:**
- `ReportExporter.java`
- `ReportFactory.java`
- `JsonReport.java`
- `PdfReport.java`

**Test files:**
- `ReportTest.java`
- `ReportAdditionalTest.java`

Responsibilities include JSON/PDF generation, the Strategy and Factory Method patterns, charts, and report testing.

## Project Scope


Our BlueJ extension will collect telemetry from individual student coding sessions, including project opening and closing, class creation, modification and deletion, compilation attempts, compilation successes and failures, compiler errors with messages and line numbers, program executions and detectable runtime exceptions. The extension will approximate editing activity by monitoring saved changes to Java and Stride files rather than recording individual keystrokes. Active and idle time will be estimated using a 180-second inactivity threshold, while compilation intervals will be calculated from recorded timestamps. Additional information, such as console output or method-level changes, will only be collected where supported by the BlueJ Extensions API. Unrelated system activities and interactions outside BlueJ will not be tracked.

The extension will generate timestamped JSON and PDF reports summarizing each coding session. JSON reports will include student identification, session start and end times, duration, compilation statistics, active and idle time estimates, error frequencies and a history of recorded events. The PDF report will contain a maximum of two pages and two charts: one comparing successful and failed compilations and another showing estimated active and idle time. It will also include compilation error frequencies and a timeline of detected class and programming activities. Reports will be stored locally, with JSON files saved in the project folder and PDF files saved in the BlueJ folder.

The extension will integrate with BlueJ using the Extensions API and its available event listeners. Collected events will be maintained in memory during a coding session, while a background worker will monitor saved-source changes and periodically save JSON backups approximately every 60 seconds. The system will use a single scheduled worker to reduce unnecessary resource usage and keep report generation separate from BlueJ event handling. Sessions will begin when a project opens and end when the project closes or BlueJ exits. Users will also be able to manually export reports through the BlueJ Tools menu.

### Reporting Deliverables

The application generates structured JSON reports and two-page PDF reports.

JSON contains student identification, project details, session timestamps, duration, compilation statistics, activity estimates, error frequencies, and timestamped event history.

The PDF contains:

**Page 1**
- Session summary
- Compilation statistics
- Compilation result chart
- Estimated active/idle time chart
- Coding activity counts

**Page 2**
- Compilation error frequencies
- Compilation intervals
- Development activity timeline

The implementation uses a maximum of two charts in its PDF report.

### Integration and Performance

The extension uses BlueJ event callbacks to collect telemetry and maintains events in memory during a coding session.

A scheduled background worker checks saved-source changes approximately every five seconds and creates JSON backups approximately every 60 seconds.

Manual report export is available through the BlueJ Tools menu.

The system also requests a final export when the session ends.

The design separates integration, monitoring, and reporting to support maintenance and testing.

