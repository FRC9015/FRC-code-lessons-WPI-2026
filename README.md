# FRC Java Coding Lessons (WPILib 2026)

This repository is used for **FRC Java programming lessons** built on **WPILib 2026**.

## Repository Structure

- **`main` branch** — The base robot project template. It provides the starting foundation
(a WPILib 2026 Java swerve drivetrain project configured with AdvantageKit, CTRE Phoenix 6,
PathPlannerLib, and Studica).
- **Lesson branches** — Each lesson has its own branch containing the starter template and
setup specific to that lesson.

## Prerequisites

- [WPILib 2026](https://github.com/wpilibsuite/allwpilib/releases/tag/v2026.2.1)
  (includes VS Code, the required JDK, AdvantageScope, Elastic, etc).
- [Git bash](https://git-scm.com/)

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd FRC-code-lessons-WPI-2026
   ```

2. **List available lesson branches:**
   ```bash
   git fetch --all
   git branch -a
   ```

3. **Switch to the branch for your lesson:**
   ```bash
   git checkout <lesson-branch-name>
   ```

4. **Open in WPILib VS Code:**
   Open the cloned folder in **2026 WPILib VS Code** to build, simulate, or deploy code.

## Useful Commands

You can run Gradle tasks from the terminal or via the WPILib Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`):

- **Build the project:**
  ```bash
  ./gradlew build
  ```
- **Run robot simulation:**
  ```bash
  ./gradlew simulateJava
  ```
- **Deploy to roboRIO:**
  ```bash
  ./gradlew deploy
  ```

## Project Layout

```text
├── src/main/java/frc/robot/
│   ├── Robot.java              # Main robot lifecycle
│   ├── RobotContainer.java     # Subsystems, commands, and controller bindings
│   ├── Constants.java          # Robot-wide constants
│   ├── commands/               # Robot commands
│   ├── subsystems/             # Robot subsystems (e.g., drive)
│   ├── generated/              # Generated configuration (e.g., TunerConstants)
│   └── util/                   # Utility classes
├── src/main/deploy/            # Files deployed to the roboRIO (e.g., PathPlanner)
├── vendordeps/                 # Vendor library definitions
└── build.gradle                # GradleRIO build configuration
```

## Licenses

This template includes components under the [WPILib License](WPILib-License.md) and [AdvantageKit License](AdvantageKit-License.md).
