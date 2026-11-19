# Activity and Statistics

**Responsible member:** Ayesha Sealey 816043899

**Main class:** `SessionStats.java`

## Purpose

This component processes telemetry events to calculate coding-session statistics.

It receives events from the `Session` class using the Observer pattern.

## Observer Implementation

```java
@Override
public void update(TelemetryEvent event) {
    switch (event.getType()) {
        case "COMPILATION_STARTED":
            attempts++;
            compileTimes.add(event.getTime());
            break;

        case "COMPILATION_SUCCESS":
            successes++;
            break;

        case "COMPILATION_FAILURE":
            failures++;
            break;

        default:
            break;
    }
}
```

The complete implementation also handles compiler errors, saved edits, executions, and runtime errors.

Each event type updates the relevant counter or collection.

## Compilation Success Rate

Compilation success rate is calculated as:

Success rate = (Successful compilations / Compilation attempts) × 100

Java implementation:

```java
public double getSuccessRate() {
    return attempts == 0 ? 0 : 100.0 * successes / attempts;
}
```

### Example

If a student makes 10 compilation attempts and 7 are successful:

- Attempts: 10
- Successful: 7
- Failed: 3
- Success rate: 70%

The implementation returns 0% when no compilations have been attempted.

## Compiler Error Frequencies

Compiler errors are stored in a map.

```java
private final Map<String, Integer> errors =
        new LinkedHashMap<>();
```

For each `COMPILATION_ERROR` event, the frequency is incremented.

```java
errors.merge(
    event.getDetails(),
    1,
    Integer::sum
);
```

Example:

| Compiler diagnostic | Frequency |
|---|---|
| Line 5: ';' expected | 3 |
| Line 8: cannot find symbol | 2 |

The existing implementation groups errors by their complete recorded details, including the line number.

This means the same error message on different lines may appear as separate entries.

## Compilation Intervals

The extension records timestamps when compilations begin.

Intervals are calculated using the difference between consecutive compilation timestamps.

Interval = current compilation time − previous compilation time

Java:

```java
Duration.between(
    compileTimes.get(i - 1),
    compileTimes.get(i)
).getSeconds();
```

The result is a list of intervals measured in seconds.

## Active and Idle Time

Active and idle time are estimated from recorded event timestamps.

The inactivity threshold is:

**180 seconds (3 minutes).**

For each gap between observed events:

- The first 180 seconds are treated as estimated active time.
- Any additional time is counted as estimated idle time.

The same rule applies to the final gap between the last event and the end of the session.

### Example

A gap between events is 300 seconds.

Estimated idle time:

300 - 180 = 120 seconds

Estimated active time:

300 - 120 = 180 seconds

## Active Time Formula

Active time = Session duration − Estimated idle time

Java:

```java
public static long activeSeconds(Session session) {
    return session.durationSeconds()
            - idleSeconds(session);
}
```

## Additional Statistics

The subsystem also tracks:

| Statistic | Event |
|---|---|
| Saved edits | `EDIT_ACTIVITY` |
| Executions | `PROGRAM_EXECUTED` |
| Runtime errors | `RUNTIME_ERROR` |

## Limitations

The active/idle calculation is an estimate, not a direct measurement of user presence.

A student may be actively reading or typing without creating a recorded event.

Consequently, event gaps do not always represent actual inactivity.

The event-based approach is retained because precise keyboard activity is outside the simplified scope.

## Testing

`SessionStatsTest.java` tests:

- Compilation attempt counts
- Success and failure counts
- Compilation success rate
- Compilation intervals
- Error frequency aggregation

See [[Testing-and-Evaluation]].
