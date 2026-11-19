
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

**Actual JaCoCo instruction coverage:** [Enter verified percentage]

**Tests passed:** [Enter verified count]

**Tests failed:** [Enter verified count]

**Build result:** [BUILD SUCCESS or BUILD FAILURE]

Do not replace these fields until the final Maven build has been executed.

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

## Results Table

Complete the table after manual testing.

| Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|
| Successful compilation | Success event recorded | [Enter] | [Pass/Fail] |
| Failed compilation | Failure and diagnostic recorded | [Enter] | [Pass/Fail] |
| Method execution | Execution event recorded | [Enter] | [Pass/Fail] |
| Runtime exception | Runtime error event recorded | [Enter] | [Pass/Fail] |
| Saved edit | Edit activity detected | [Enter] | [Pass/Fail] |
| JSON export | Valid JSON generated | [Enter] | [Pass/Fail] |
| PDF export | Two-page PDF generated | [Enter] | [Pass/Fail] |
| Session close | Final export requested | [Enter] | [Pass/Fail] |

## Testing Evidence

Add screenshots of:

1. Maven test execution.
2. Surefire test summary.
3. JaCoCo total coverage.
4. BlueJ compilation success.
5. BlueJ compiler error.
6. BlueJ runtime error.
7. Generated JSON.
8. PDF page 1.
9. PDF page 2.

## Demo Video

**YouTube demonstration:** [Insert video URL]

The demonstration should include three distinct scenarios representing correct, partially correct, and incorrect programming interactions.

It should also demonstrate the generated reports and explain the collected telemetry.

## Testing Limitations

Mocked event tests validate callback-handling logic but do not prove the extension is correctly integrated into BlueJ.

Actual integration testing is therefore required.

The number of JUnit tests alone does not establish code coverage.

## Final Evaluation

Complete this section with the group's actual results, outstanding defects, and conclusions after testing.
