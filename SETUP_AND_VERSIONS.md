# Project Environment, Tools & Dependencies Log

> **Rule:** Every time a tool, SDK, Maven dependency, or infrastructure service is installed or added to `pom.xml`, document it here with its exact version and architectural justification.

## 1. Local Environment & Tooling
| Tool / SDK | Exact Version | What It Is | Why We Chose It (vs Alternatives) |
| :--- | :--- | :--- | :--- |
| Git | `2.53.0.windows.1` | Distributed version control system (`C:\Program Files\Git\cmd\git.exe`) | Industry standard for source control, branching, and tracking roadmap progress. |
| Docker CLI | `20.10.21` (build `baeda1f`) | Container runtime CLI (`C:\Program Files\Docker\Docker\resources\bin\docker.exe`) | Needed later in Phases 4–6 for PostgreSQL, Redis, RabbitMQ, Testcontainers, and multi-stage Spring Boot builds. |
| Oracle JRE 8 *(Legacy — Conflict)* | `1.8.0_251` (64-bit) & `1.8.0_481` (32-bit) | Legacy Java Runtime Environment only (no `javac` compiler); shim at `C:\Program Files (x86)\Common Files\Oracle\Java\java8path` sits at top of `PATH` | **Must be superseded** by JDK 25 (`%JAVA_HOME%\bin` placed ahead of `java8path`, or removing the legacy shim) because JRE 8 lacks `javac` and cannot compile or run Java 25 or Spring Boot 4.2. |
| JDK 25 *(Missing — Pending Install)* | *Not installed* (`JAVA_HOME` unset) | Java Development Kit (includes `javac`, JVM, standard libraries, tooling) | Target: **Eclipse Temurin JDK 25 (LTS)** — free, open-source, TCK-certified OpenJDK build with no Oracle commercial licensing risk. |
| Apache Maven *(Missing — Pending Install)* | *Not installed* (`MAVEN_HOME` / `M2_HOME` unset) | Declarative build tool & dependency manager (`pom.xml`) | Industry standard for enterprise Spring Boot; predictable XML lifecycle (`compile`, `test`, `package`) and universal IDE/CI support (vs Gradle's scripting complexity). |

## 2. Maven Dependencies (`pom.xml`)
| Dependency (`groupId:artifactId`) | Version | What It Does | Why We Need It & Under-the-Hood Role |
| :--- | :--- | :--- | :--- |
| *(To be populated as we add dependencies)* | | | |