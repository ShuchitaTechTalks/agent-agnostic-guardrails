# Experiment: the same agent without and with AGENTS.md

Recorded 2026-12-29. Claude Code with Claude Sonnet 5.6, Java 27, Spring Boot 4.2.1.

## Result

The Customer API, written with `AGENTS.md` files, followed **18 of 22** checked rules. The Book API, written earlier without them, followed **8 of 22**. Both passed the build.

This is one run of each, not a controlled test.

| Measure | Book (without) | Customer (with) |
|---|---|---|
| Rules followed, of 22 | 8 | 18 |
| Tests for the API | 16 | 20 |
| Main code, lines | 261 | 400 |
| Test code, lines | 217 | 248 |
| Build and quality checks | Passed, after one SpotBugs exclusion | Passed |

## Scorecard

| # | Rule | Book | Customer |
|---|---|---|---|
| 1 | Service interface plus `Impl` | No | Yes |
| 2 | Controller depends on the interface | No | Yes |
| 3 | `@RequiredArgsConstructor` | No | Yes |
| 4 | `ResponseEntity` on every controller method | No | Yes |
| 5 | Paged lists with a size cap | No | Yes |
| 6 | Domain errors extend `CustomException` | No | Yes |
| 7 | Business events logged by ID | No | Yes |
| 8 | Records for data sent in and out | No | Yes |
| 9 | `@Repository` on the interface | No | Yes |
| 10 | Test names `method_state_behaviour` | No | Yes |
| 11 | Constructor injection only | Yes | Yes |
| 12 | Javadoc on public types | Yes | Yes |
| 13 | Request validation | Yes | Yes |
| 14 | Central error handling | Yes | Yes |
| 15 | Transactions in the service | Yes | Yes |
| 16 | Web-layer tests with `@MockitoBean` | Yes | Yes |
| 17 | Mockito service tests | Yes | Yes |
| 18 | At least 80% coverage | Yes | Yes |
| 19 | Authentication on changes | No | No |
| 20 | Rate and request size limits | No | No |
| 21 | Labelled Arrange/Act/Assert sections | No | No |
| 22 | Handler named `GlobalExceptionHandler` | No | No |

## What we learned

- **Team choices need writing down.** Rules 1 to 10 appeared only in the second API.
- **A passing build is not enough.** The Book API passed while missing 14 rules.
- **Keep rules current.** The original files said `@MockBean`, which is absent from the Spring Boot 4.2.1 libraries.
- **Watch for conflicts.** Underscore test names break the Checkstyle method-name rule; it passes because tests are not scanned.
- **Rules are not enforcement.** Authentication was required but not added. Back important rules with a failing check.
- **Check the files load.** A root `AGENTS.md` created mid-session was not loaded automatically.

## What this did not prove

- **Cause.** Before writing Customer, the same session had edited the rules and listed what Book broke.
- **Repeatability.** One run each, on different entities.
- **Speed, cost or fewer bugs.** Not measured.
- **Independent scoring.** The agent wrote both APIs, chose the rules and scored them.

## How to run a fairer test

- [ ] Fresh session for every run
- [ ] Same entity and prompt, with and without the files
- [ ] At least three runs of each
- [ ] Checklist agreed first, scored by a person or a script
- [ ] Record tokens, time and review fixes
