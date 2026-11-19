
# References and Limitations

## References

The following resources are relevant to the project's implementation and documentation.

### BlueJ

- [BlueJ Official Website](https://www.bluej.org/)
- [Writing Extensions for BlueJ](https://www.bluej.org/extensions/writingextensions2.html)

Used for understanding the BlueJ extension architecture and supported IDE callbacks.

### Java

- [Oracle Java Documentation](https://docs.oracle.com/en/java/)
- [Java Consumer Interface](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/function/Consumer.html)

Used for Java programming features, collections, functional interfaces, and date/time handling.

### Maven

- [Apache Maven Documentation](https://maven.apache.org/guides/)

Used for dependency management, project structure, and build configuration.

### JUnit 5

- [JUnit User Guide](https://junit.org/junit5/docs/current/user-guide/)

Used for automated testing.

### Mockito

- [Mockito Documentation](https://site.mockito.org/)

Used for simulating BlueJ callback objects in automated tests.

### JaCoCo

- [JaCoCo Documentation](https://www.jacoco.org/jacoco/trunk/doc/)

Used for measuring test coverage.

### Gson

- [Gson Project](https://github.com/google/gson)

Used for JSON serialization.

### Apache PDFBox

- [PDFBox Documentation](https://pdfbox.apache.org/)

Used for PDF document generation.

### Design Patterns

- [Refactoring.Guru — Design Patterns](https://refactoring.guru/design-patterns)

Used as a supporting reference for Observer, Strategy, and Factory Method concepts.

## Implementation Limitations

### 1. Saved-File Monitoring

The extension monitors saved changes to source files rather than individual keystrokes.

### 2. Active/Idle Estimates

Activity is estimated using recorded event timestamps and a 180-second threshold.

The estimates do not directly measure keyboard or mouse activity.

### 3. Console Output

The current implementation does not capture complete program console output.

### 4. Method Progression

The extension tracks supported class events but does not provide a detailed record of individual method-definition changes.

### 5. BlueJ Event Availability

Telemetry depends on the information exposed by the BlueJ Extensions API.

Some IDE activities may not generate a suitable callback.

### 6. Session Scope

The simplified lifecycle is intended for one active project session at a time.

Multiple simultaneously opened projects have not been fully supported or validated.

### 7. PDF Length

PDF output is limited to two pages and may shorten lengthy diagnostic messages or event timelines.

## AI-Assisted Development

[Describe any AI-assisted development or documentation work according to the course's disclosure requirements, where applicable.]

## Final Notes

The project aims to demonstrate practical object-oriented programming, BlueJ integration, Java design patterns, and automated testing.

Any statements about successful testing, coverage, or integration must be supported by the final build and test evidence.
