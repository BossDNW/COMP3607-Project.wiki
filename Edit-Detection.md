# Saved-File Edit Detection

**Responsible member:** Ayesha Sealey 816043899

**Main class:** `EditMonitor.java`

## Purpose

The `EditMonitor` class detects saved changes to BlueJ source files.

The BlueJ Extensions API does not directly provide every keystroke as a telemetry event, so the simplified implementation uses file modification timestamps.

This provides an approximate measure of editing activity.

## Supported Files

The monitor observes files ending in:

- `.java`
- `.stride`

Other files are ignored.

## Monitoring Process

When a package is opened, the extension registers its directory.

```java
public synchronized void watch(Path folder) {
    watched.put(folder, scan(folder));
}
```

The `scan()` method records the last-modified timestamp of each supported source file.

## Change Detection

The `check()` method compares the previous scan against the current scan.

```java
if (previous != null && file.getValue() > previous) {
    session.record("EDIT_ACTIVITY", file.getKey().getFileName().toString(),"Saved source file");
}
```

A saved-edit event is recorded when a previously observed file has a newer modification timestamp.

## Monitoring Flow

```mermaid
flowchart TD
    A[Package Opened] --> B[Register Directory]
    B --> C[Scan Source Files]
    C --> D[Store Modification Times]
    D --> E[Wait for Next Check]
    E --> F[Scan Source Files Again]
    F --> G{Timestamp Changed?}
    G -->|Yes| H[Record EDIT_ACTIVITY]
    G -->|No| I[No Edit Event]
    H --> J[Update Stored Times]
    I --> J
    J --> E
```

## New Files

When a new file appears in a monitored directory, its timestamp is stored as an initial reference.

Subsequent saves can then generate `EDIT_ACTIVITY` events.

Class creation is tracked separately through BlueJ class events.

## Monitoring Interval

The scheduled worker calls the monitor approximately every five seconds.

This interval reduces the need for continuous file-system scanning.

## Package Closing

When a package closes, its directory is removed from the monitor.

```java
public synchronized void unwatch(Path folder) {
    watched.remove(folder);
}
```

## Limitations

1. The monitor detects saved changes, not typing in real time.
2. Several saves between two scans may count as one change.
3. Unsaved editor changes are not detected.
4. File modification timestamps depend on file-system behaviour.
5. A newly discovered file first establishes a timestamp baseline.

These limitations should be considered when interpreting the reported saved-edit count.

## Testing

`EditMonitorTest.java` tests:

- Detection of saved modifications.
- Monitoring of newly created files.
- Ignoring unrelated files.
- Stopping monitoring after a directory is removed.

See [[Testing-and-Evaluation]].
