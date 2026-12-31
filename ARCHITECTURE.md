# Architecture: UpTrack (Website Uptime & Latency Monitor)

## 1. Overview
**UpTrack** is a lightweight, modular website uptime and latency monitoring system built in Java. It periodically checks configured URLs, records response metrics in a SQL database, and triggers alerts only when a target's status changes.

## 2. Tech Stack & Strict Constraints
- **Language:** Java 21
- **Build Tool:** Maven (`pom.xml`)
- **HTTP Client:** Standard library `java.net.http.HttpClient` (DO NOT add OkHttp, Apache HttpClient, or external HTTP libraries).
- **Database:** SQLite via raw JDBC (`org.xerial:sqlite-jdbc`). (DO NOT use Hibernate, JPA, or any ORM).
- **Framework:** Plain Java ONLY. (DO NOT use Spring, Spring Boot, Guice, or DI frameworks). Use manual constructor injection in `Main`.
- **Testing:** JUnit 5 (`junit-jupiter`). Avoid heavy mocking frameworks unless strictly needed; prefer simple in-memory fakes for unit tests.
- **Anti-Overengineering Rule:** Keep classes small, clean, and direct. Do not create unnecessary DTOs, mappers, or abstract factories.

## 3. Package Structure (Hexagonal / Ports & Adapters)
```text
src/main/java/com/uptrack/
├── Main.java                       # Application entry point & manual wiring
├── domain/                         # Pure data models & enums (no external dependencies)
│   ├── TargetStatus.java           # Enum: UNKNOWN, UP, DOWN
│   ├── MonitorTarget.java          # Immutable record/class for a monitored website
│   └── CheckResult.java            # Immutable record/class for a single check outcome
├── ports/                          # Interfaces defining system boundaries
│   ├── SiteChecker.java            # CheckResult check(MonitorTarget target)
│   ├── MonitorRepository.java      # Persistence operations for targets and logs
│   └── AlertNotifier.java          # void notify(MonitorTarget target, TargetStatus previousStatus, CheckResult result)
├── service/                        # Core business logic (depends ONLY on domain & ports)
│   ├── MonitoringService.java      # Runs check, saves log, detects status change, triggers alert
│   └── MonitorScheduler.java       # Schedules periodic checks using ScheduledExecutorService
└── adapters/                       # Concrete technical implementations of ports
    ├── http/
    │   └── HttpSiteChecker.java    # Implements SiteChecker using java.net.http.HttpClient
    ├── db/
    │   ├── DatabaseInitializer.java # Creates SQLite tables & indexes on startup
    │   └── SqliteMonitorRepository.java # Implements MonitorRepository via JDBC
    └── notify/
        └── ConsoleNotifier.java    # Implements AlertNotifier by printing formatted alerts to stdout
```

## 4. Core Business Rules
1. **Up vs. Down Criteria:**
   - HTTP status codes `200` to `399` are considered `UP`.
   - HTTP status codes `400` to `599`, timeouts, DNS failures, or connection exceptions are considered `DOWN`.
2. **Latency Measurement:**
   - Measure elapsed time in milliseconds using `System.nanoTime()` around the HTTP request.
3. **State Change Detection (No Alert Spam):**
   - When a target is checked for the first time (`UNKNOWN`), update its status in the database. Trigger an alert ONLY if the initial check is `DOWN`.
   - On subsequent checks, trigger `AlertNotifier` ONLY when the status transitions (`UP -> DOWN` or `DOWN -> UP`).
   - Do NOT send repeated alerts if the status remains `DOWN -> DOWN` or `UP -> UP`.

## 5. Database Schema (SQLite)
```sql
CREATE TABLE IF NOT EXISTS targets (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    url TEXT NOT NULL UNIQUE,
    interval_seconds INTEGER NOT NULL DEFAULT 60,
    timeout_ms INTEGER NOT NULL DEFAULT 5000,
    last_status TEXT NOT NULL DEFAULT 'UNKNOWN',
    is_active INTEGER NOT NULL DEFAULT 1
);

CREATE TABLE IF NOT EXISTS check_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    target_id INTEGER NOT NULL,
    status_code INTEGER,
    response_time_ms INTEGER NOT NULL,
    is_up INTEGER NOT NULL,
    error_message TEXT,
    checked_at TEXT NOT NULL,
    FOREIGN KEY (target_id) REFERENCES targets(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_check_logs_target_time
ON check_logs(target_id, checked_at DESC);
```