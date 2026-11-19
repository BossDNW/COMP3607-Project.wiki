# Testing and Evaluation

## Testing Approach

The BlueJ Telemetry Extension is evaluated through automated unit tests and manual testing inside BlueJ.

The project uses:

- JUnit 5 for automated tests
- Mockito for simulating BlueJ events
- Maven Surefire for executing tests
- JaCoCo for code coverage
- Manual BlueJ scenarios for integration testing

## Test Organization

Tests are divided according to the project's three subsystems.

### Integration Tests

| Test File | Purpose |
|---|---|
| `SessionTest.java` | Session events and observer notifications |
| `SessionAdditionalTest.java` | Session boundaries and snapshots |
| `BlueJEventsTest.java` | Simulated BlueJ callbacks |

### Monitoring Tests

| Test File | Purpose |
|---|---|
| `SessionStatsTest.java` | Statistics and compilation intervals |
| `EditMonitorTest.java` | Saved-file change detection |

### Reporting Tests

| Test File | Purpose |
|---|---|
| `ReportTest.java` | JSON, PDF, and factory creation |
| `ReportAdditionalTest.java` | JSON error statistics and event data |

## Automated Test Execution

Run:

```bash
mvn clean verify
```

Maven generates test results inside:

```text
target/surefire-reports/
```

JaCoCo generates the HTML coverage report inside:

```text
target/site/jacoco/index.html
```

## Code Coverage

The project rubric specifies a target of at least 75% code coverage for the highest testing category.

**Actual JaCoCo instruction coverage:** 81% (1,672 of 2,060 instructions).

**Branch coverage:** 57% (97 of 168 branches).

The reported instruction coverage exceeds the 75% target.

See the detailed coverage breakdown in Testing Evidence.

## Manual Testing in BlueJ

### Scenario 1 — Correct Program

**Objective:** Verify successful compilation and execution tracking.

Steps:

1. Open a BlueJ project.
2. Create a Calculator class.
3. Compile successfully.
4. Execute a working method.
5. Export the reports.

Expected telemetry:

- `PROJECT_OPENED`
- `COMPILATION_STARTED`
- `COMPILATION_SUCCESS`
- `PROGRAM_EXECUTED`

### Scenario 2 — Partially Correct Program

**Objective:** Verify compilation error tracking and subsequent correction.

Steps:

1. Introduce a Java syntax error.
2. Attempt compilation.
3. Observe the compiler diagnostic.
4. Correct the error.
5. Compile successfully.
6. Export reports.

Expected telemetry:

- `COMPILATION_STARTED`
- `COMPILATION_ERROR`
- `COMPILATION_FAILURE`
- `COMPILATION_SUCCESS`

The output should show at least one failed compilation followed by a successful compilation.

### Scenario 3 — Incorrect Program or Runtime Error

**Objective:** Verify error detection.

Steps:

1. Compile a class containing a method that can throw an exception.
2. Invoke that method using invalid input.
3. Observe the runtime exception.
4. Export reports.

Expected telemetry:

- `PROGRAM_EXECUTED`
- `RUNTIME_ERROR`

The precise callback behaviour must be confirmed using the installed extension.

## Saved-Edit Test

1. Open a project.
2. Modify an existing Java class.
3. Save the source file.
4. Allow the monitoring interval to complete.
5. Export the report.
6. Check for `EDIT_ACTIVITY`.

## Activity Estimation Test

1. Begin a session.
2. Perform a recorded action.
3. Leave a gap longer than 180 seconds.
4. Perform another recorded action.
5. Export the report.

Expected result:

The JSON report should contain an estimated idle duration based on the observed gap.

This is not a measurement of actual keyboard inactivity.

## Testing Evidence

### JaCoCo 0.8.13 - instruction and branch coverage

| Package | Instructions | Branches |
|---|---:|---:|
| Total | 81% | 57% |
| com.telemetry.integration | 68% | 50% |
| com.telemetry.reporting | 89% | 52% |
| com.telemetry | 0% | N/A |
| com.telemetry.monitoring | 98% | 87% |

### Report and session evidence

JSON export: the supplied report contains session metadata and event history.

PDF export: the supplied report contains two pages and both required charts.

Session close: the JSON lists `Project_Opened` and `Project_Closed` events.

Activity: the 408-second session reports 180 active and 228 idle seconds.

No compilation, execution or saved-edit events appear in this sample.

## Testing Limitations

Mocked event tests validate callback-handling logic but do not prove integration with BlueJ. Actual integration testing is therefore required.

The number of JUnit tests alone does not establish code coverage.

The supplied screenshots demonstrate exports and session activity estimates, not the outcomes of compilation, execution or saved-edit test scenarios.

## Final Evaluation

Reported instruction coverage is 81%, exceeding the 75% target.

The sample reports demonstrate local JSON and two-page PDF generation.
