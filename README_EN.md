# ProyectoDeAnthropic

## Overview

An Android project written in Kotlin that acts as a sandbox for experimenting with Claude Code **Skills**. The repository pairs a standard Android application (configured with the Gradle Kotlin DSL) with a collection of reusable Skills that automate development tasks, such as drafting Pull Request descriptions.

## Goals

- Keep a working Android application as a testing ground.
- Centralize Claude Code Skills inside the `skills/` directory.
- Standardize and automate recurring development workflows.
- Serve as a reference for creating and organizing new Skills.

## Repository Structure

```
ProyectoDeAnthropic/
├── app/                      # Main Android application module
│   └── src/
│       ├── main/             # Source code and resources
│       ├── test/             # Unit tests
│       └── androidTest/      # Instrumented tests
├── skills/                   # Claude Code Skills
│   └── pr-descriptions/      # Skill for drafting PR descriptions
│       └── SKILL.md
├── gradle/                   # Gradle wrapper configuration
├── build.gradle.kts          # Root build configuration
├── settings.gradle.kts       # Project module configuration
└── gradle.properties         # Gradle properties
```

## Available Skills

| Skill | Description | Status |
|-------|-------------|--------|
| pr-descriptions | Drafts Pull Request descriptions using a standardized format (What / Why / Changes) based on the branch diff. | Stable |

## Installation

```bash
# Clone the repository
git clone <repository-url>
cd ProyectoDeAnthropic

# Build the project
./gradlew build
```

## Requirements

- JDK 17 or higher.
- A configured Android SDK (`local.properties` with `sdk.dir`).
- Gradle (bundled via the `./gradlew` wrapper).

## Supported Technologies

- **Kotlin**
- **Android** (Gradle Kotlin DSL)
- **Gradle Wrapper**
- **Claude Code Skills**

## Roadmap

- [ ] Add new Skills to the `skills/` directory.
- [ ] Include sample unit and instrumented tests.
- [ ] Document each Skill's usage with practical examples.
- [ ] Add a `CHANGELOG.md` file.
- [ ] Add a project license.

## Contributing

Contributions are welcome. To collaborate:

1. Create a branch from `master`.
2. Make your changes following the project's style.
3. Open a Pull Request describing the what and the why of your changes.

## License

To be defined.

---

## Repository Metrics

- **Total Skills:** 1
- **Stable Skills:** 1
- **Beta Skills:** 0
- **Experimental Skills:** 0
- **Documentation Files:** 2 (README.md, README_EN.md)
- **Example Files:** 0
