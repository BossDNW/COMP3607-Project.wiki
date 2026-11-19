
# Installation and Usage

## Requirements

The application uses:

- Java 17-compatible source code
- Maven
- BlueJ with Extensions API support
- Gson
- Apache PDFBox
- JavaFX controls

The project Maven configuration currently references a local BlueJ installation.

## Project Setup

Clone the repository:

```bash
git clone https://github.com/BossDNW/COMP3607-Project.git
```

Enter the directory containing `pom.xml`.

The code must be arranged using the three Java packages:

```text
com.telemetry.integration
com.telemetry.monitoring
com.telemetry.reporting
```

All package declarations and cross-package imports must match this structure.

## BlueJ Library

The Maven configuration references the local BlueJ library:

```xml
<systemPath>C:/Program Files/BlueJ/lib/bluej.jar</systemPath>
```

Change this path if BlueJ is installed elsewhere.

The Maven build also needs the correct main extension class:

```text
com.telemetry.integration.BlueJTelemetryExtension
```

This path must be reflected in the JAR manifest configuration and the Java package declarations.

## Build

Run:

```bash
mvn clean verify
```

This command compiles the project, runs the automated tests, and generates the coverage report.

Expected JAR location:

```text
target/bluej-telemetry-2.0-SNAPSHOT.jar
```

The JAR name should be verified after a successful build.

## Install in BlueJ

On Windows, place the built extension JAR into:

```text
C:\Users\<WindowsUser>\bluej\extensions2
```

Remove any older version of this same extension from the folder to avoid loading duplicate versions.

Restart BlueJ.

## Using the Extension

1. Launch BlueJ.
2. Open a Java project.
3. Locate the BlueJ Telemetry menu under Tools.
4. Set the student ID.
5. Create, edit, compile, and execute Java classes.
6. Select Export Reports to generate output.
7. Close the project when finished.

## Generated Files

### JSON Reports

Stored inside the monitored BlueJ project's `telemetry` folder.

### PDF Reports

Stored inside the `bluej/telemetry-reports` directory under the user's home folder.

## Sample Demonstration

Create a simple Java class in BlueJ.

```java
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public int divide(int a, int b) {
        return a / b;
    }
}
```

### Successful Example

Compile the class successfully and call:

```java
add(3, 4)
```

The expected result is `7`.

### Compilation Error Example

Temporarily remove a required semicolon, attempt compilation, and then correct the error.

### Runtime Error Example

Call:

```java
divide(10, 0)
```

This causes an `ArithmeticException`.

The extension should record the supported compilation and execution events.

## Verification

Before submission, confirm:

- Maven build succeeds.
- All JUnit tests pass.
- The extension loads in BlueJ.
- The Tools menu is visible.
- Session events are recorded.
- JSON export succeeds.
- PDF export succeeds.
- Both PDF pages are readable.
- The reported values match the demonstration session.

## Troubleshooting

### Extension Does Not Load

Check the JAR installation directory, extension manifest, Java compatibility, and BlueJ version.

### Maven Cannot Find BlueJ

Check the local `bluej.jar` path in `pom.xml`.

### No Reports Generated

Check the output folders, access permissions, and BlueJ error output.

### Tests Fail

Review the Maven Surefire reports in `target/surefire-reports`.

## Note

The installation steps describe the intended V2 deployment.

Update this page with the successful build output and screenshots after testing the final version.
