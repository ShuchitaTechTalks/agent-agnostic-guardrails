# AGENTS.md — Spring Boot Coding Standards

Source of truth for AI coding agents. Checkstyle, SpotBugs, ArchUnit and JaCoCo enforce only part of it; follow the rest yourself.
Layer-specific rules live in nested `AGENTS.md` files under `src/main/java/javaone/demo/`. Read the matching one before writing that layer's code or tests.

## Working With These Rules

- Read this file and the matching layer file before writing code.
- If you cannot or do not apply a rule, say so in your summary with the reason.
- If two rules, or a rule and a build check, conflict, report it.
- Do not refactor existing code to match these rules unless asked; list the gaps instead.

## Project Overview

- Spring Boot 4.2.x, Java 27, Maven 3.10.3
- Layered architecture: Controller → Service → Repository
- JPA / H2 (dev), PostgreSQL (prod)

## Build Commands

```bash
mvn verify                    # Full build with all quality checks
mvn test                      # Checkstyle + unit and architecture tests
mvn checkstyle:check          # Checkstyle only
mvn compile spotbugs:check    # SpotBugs only
```

## Definition of Done

Run `mvn verify` — it must exit with `BUILD SUCCESS`. Fix every Checkstyle, SpotBugs, or ArchUnit violation; do not skip or suppress without documented justification.

## Logging

- Use SLF4J only — never `System.out`, `System.err`, or `java.util.logging`.
- Prefer Lombok `@Slf4j`. Fallback: `private static final Logger log = LoggerFactory.getLogger(ClassName.class);`
- Levels: `ERROR` (unrecoverable), `WARN` (recoverable/fallback), `INFO` (business events), `DEBUG` (dev flow).
- Parameterized only: `log.info("id={}", id)` — never concatenate.
- Never log sensitive data (passwords, tokens, PII).
- Never log-and-rethrow the same exception; log once at the handling layer.
- Never swallow exceptions with empty catch blocks.
- Pass exception as last arg: `log.error("msg", ex)`.
- Use `key=value` pairs for structured, grep-friendly messages.

## Coding Rules

- Constructor injection only — never `@Autowired` on fields. Use `private final` + `@RequiredArgsConstructor`.
- All domain exceptions extend `CustomException` (`RuntimeException`). Centralized handling in one `@RestControllerAdvice` class named `GlobalExceptionHandler` (rename or extend an existing handler; do not add a second). Exception classes in `exception` package.
- JavaDoc on all public classes, interfaces, methods. Include `@param`, `@return`, `@throws`.
- Return `Optional<T>` instead of `null`. Use `.orElseThrow()`/`.orElse()` — never bare `.get()`. Annotate nullness with JSpecify (`org.jspecify.annotations`) where needed.
- Refer to `checkstyle.xml` and `checkstyle-suppressions.xml` for style details.

## Architecture (ArchUnit)

- Controllers depend only on Services — never Repositories or other Controllers.
- Services depend on Repositories and other Services — never Controllers.
- Repositories depend only on Entity/Model classes — never Services or Controllers.
- No circular dependencies.
- All `@Service` exceptions must extend `CustomException`.
- All controller methods must return `ResponseEntity`.

## Security

- Require authentication on mutating endpoints. If the project has no Spring Security, ask before adding it and flag the endpoints as unprotected.
- No credentials in source — use env vars or Vault.
- Deny by default for CORS origins, methods, headers.
- Restrict Actuator to required endpoints; never expose sensitive endpoints publicly.

## Performance

- All list/search APIs must support pagination (`Pageable`) with safe defaults and max page size cap.
- Set explicit timeouts for outbound HTTP/DB calls; no infinite waits.

## Spring Boot 4

- Jackson 3: use `tools.jackson` packages for databind and core (annotations stay in `com.fasterxml.jackson.annotation`).
- Use `spring-boot-starter-webmvc`, not `spring-boot-starter-web`.
- Test slices need `spring-boot-starter-webmvc-test` and `spring-boot-starter-data-jpa-test`.

## Java 27

- Prefer `record` for immutable DTOs/value carriers.
- Use pattern matching and switch expressions where they improve readability.
- Use virtual threads for I/O-bound concurrency only (not CPU-bound).
- Prefer immutable collections for outward-facing responses/config.

## Testing

- Test class mirrors source: `BookServiceImplTest`, `BookControllerTest`.
- Method name: `methodName_stateUnderTest_expectedBehavior` (tests only; Checkstyle does not scan test sources).
- Mark `// Arrange`, `// Act`, `// Assert` sections (`// Act & Assert` when one statement does both).
- Every new public method in `service`/`controller` must have at least one test.
- Assert on behaviour/output, not internal implementation.
- Never use `Thread.sleep` — use Awaitility for async.
- No shared mutable state between tests.
- Coverage minimums (JaCoCo): 80% line, 80% branch. Excluded: main app class only (plus Lombok-generated code).
- Layer-specific testing rules live in each layer's `AGENTS.md`.
