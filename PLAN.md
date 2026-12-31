# Implementation Plan — UpTrack Phase 1 (Core Engine)

## Agent Execution Rules
- **One step at a time:** ONLY implement the exact step requested by the user. Do NOT work ahead on future steps.
- **Follow ARCHITECTURE.md:** Strictly adhere to the package structure, tech stack, and constraints in `ARCHITECTURE.md`.
- **Verify before finishing:** Run `mvn test` (or `mvn compile`) at the end of every step and ensure a clean build.
- **Explain changes:** After completing a step, briefly summarize which files were created/modified and why.

---

## Phase 1 Steps

### Step 1: Project Scaffold & Maven Setup
- Create `pom.xml` configured for Java 21 (`groupId`: `com.uptrack`, `artifactId`: `uptrack`).
- Add dependencies: `org.xerial:sqlite-jdbc` and `org.junit.jupiter:junit-jupiter`.
- Configure `maven-surefire-plugin` for JUnit 5 and `exec-maven-plugin` (or main class config) to run `com.uptrack.Main`.
- Create a minimal `Main.java` that prints a startup message.
- **Done when:** `mvn compile` and `mvn test` pass with zero errors.

### Step 2: Domain Models & Port Interfaces
- Create `TargetStatus`, `MonitorTarget`, and `CheckResult` in `com.uptrack.domain` (use Java `record` where appropriate).
- Create `SiteChecker`, `MonitorRepository`, and `AlertNotifier` interfaces in `com.uptrack.ports`.
- **Done when:** Code compiles cleanly with zero external library imports inside `domain` and `ports`.

### Step 3: SQLite Database Layer & Tests
- Implement `DatabaseInitializer` to create `targets`, `check_logs`, and the index defined in `ARCHITECTURE.md`.
- Implement `SqliteMonitorRepository` using JDBC `PreparedStatement` (prevent SQL injection).
- Methods needed: `addTarget`, `findActiveTargets`, `updateTargetStatus`, `saveCheckResult`, `findRecentLogs`.
- Write JUnit 5 integration tests using SQLite in-memory database (`jdbc:sqlite::memory:`) covering CRUD and log retrieval.
- **Done when:** All repository tests pass via `mvn test`.

### Step 4: HTTP Site Checker
- Implement `HttpSiteChecker` using `java.net.http.HttpClient`.
- Configure connect timeout and per-request timeout based on `MonitorTarget.timeoutMs`.
- Measure response time in milliseconds using `System.nanoTime()`.
- Gracefully catch `HttpTimeoutException`, `IOException`, and `InterruptedException`, returning a `CheckResult` with `isUp = false` and a concise `errorMessage`.
- **Done when:** Unit/integration tests verify handling of 200 OK, 404/500 responses, and unreachable/timeout URLs (use `com.sun.net.httpserver.HttpServer` in tests to avoid depending on external internet).

### Step 5: Core Monitoring Service & Console Notifier
- Implement `ConsoleNotifier` with clear, timestamped output showing target name, status transition, latency, and error (if any).
- Implement `MonitoringService.checkTarget(MonitorTarget target)` enforcing the **State Change Detection** rules from `ARCHITECTURE.md`.
- Write JUnit 5 unit tests for `MonitoringService` using simple in-memory fakes for `SiteChecker`, `MonitorRepository`, and `AlertNotifier`.
- Must test transitions: `UNKNOWN -> UP` (no alert), `UNKNOWN -> DOWN` (alert), `UP -> DOWN` (alert), `DOWN -> DOWN` (no alert), `DOWN -> UP` (alert).
- **Done when:** All unit tests pass via `mvn test`.

### Step 6: Scheduler & Application Wiring
- Implement `MonitorScheduler` using `ScheduledExecutorService` to run checks periodically for active targets, with a clean `shutdown()` hook.
- Wire all components together in `Main.java` using manual constructor injection.
- Seed 2-3 sample targets if the database is empty (e.g., a working URL and an invalid/failing URL to demonstrate alerts).
- **Done when:** Running the app executes periodic checks, writes to `uptrack.db`, prints status-change alerts to console, and shuts down gracefully on Ctrl+C.

---

## Out of Scope for Phase 1 (Do NOT implement yet)
- Telegram / Discord / Email notifiers (Phase 2)
- Virtual Threads concurrency optimization (Phase 2)
- REST API & Web Dashboard (Phase 3)