# JavaOne Agent Demo - Setup and Execution Guide

A learning session on cross-agent quality guardrails for Spring Boot code generation.

- [What is AGENTS.md?](#what-is-agentsmd)
- [Which agents read it](#which-coding-agents-read-agentsmd)
- [Why use it](#why-use-it)
- [Layered files](#layered-files-load-what-the-change-needs)
- [Run the experiment](#run-the-experiment)

---

## What is AGENTS.md?

[`AGENTS.md`](https://agents.md/) is a plain Markdown file that tells AI coding agents how to work in your project. A README explains the project to people; `AGENTS.md` briefs the agent: build commands, architecture, coding rules, testing and security expectations.

It lives in the repository, so it is reviewed and versioned like code. Many agents read it, but support and loading behaviour differ, so check what your tool loads.

## Which coding agents read AGENTS.md?

Checked against each vendor's documentation on 2026-12-29. Behaviour changes often, so re-check the links.

| Agent | Reads `AGENTS.md` | Nested (layer) files | Source |
|---|---|---|---|
| Claude Code | Yes (v2.1.277+), by default only when no `CLAUDE.md` is in the working directory or above | Loaded when it opens a file in that folder | [Claude Code memory docs](https://code.claude.com/docs/en/memory) |
| GitHub Copilot (GitHub) | Yes | Supported; the nearest file takes precedence | [GitHub Docs](https://docs.github.com/copilot/how-tos/custom-instructions/adding-repository-custom-instructions-for-github-copilot) |
| GitHub Copilot in VS Code | Yes | Discovered along paths to files it works with; the older local harness needs settings | [VS Code reference](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference) |
| GitHub Copilot in JetBrains IDEs | Yes | Must be enabled under Settings > GitHub Copilot > Customizations | [GitHub changelog](https://github.blog/changelog/2026-03-11-major-agentic-capabilities-improvements-in-github-copilot-for-jetbrains-ides/) |
| OpenAI Codex | Yes | Loaded at startup, from the project root down to the working directory only | [Codex guide](https://developers.openai.com/codex/guides/agents-md) |
| Junie CLI (JetBrains) | Yes, root or `.junie/AGENTS.md` | Not documented | [Junie docs](https://junie.jetbrains.com/docs/guidelines-and-memory.html) |
| Gemini CLI | Only if set in `context.fileName` (default is `GEMINI.md`) | `GEMINI.md` files load on demand; not stated for other names | [Gemini CLI docs](https://geminicli.com/docs/cli/gemini-md/) |

[agents.md](https://agents.md/) also lists Cursor, Jules, Factory, Aider, goose, opencode, Zed, Warp, Devin, Amp, RooCode, Kilo Code, Windsurf, Augment Code and others. We did not check those against their own documentation.

## Why use it

- **It states what an agent cannot guess.** Service interfaces, paging limits, exception types and test names are team choices.
- **You write the rules once.** They stay with the repository instead of being retyped into each prompt.
- **Reviews have a shared checklist.** Reviewers and agents work from the same written rules.
- **A passing build is not the whole story.** In our run, both APIs passed the build, but the one written with the files followed 18 of 22 rules, against 8 without. This was one run of each, not a controlled test; see [EXPERIMENT.md](EXPERIMENT.md).

`AGENTS.md` is guidance, not enforcement. Back important rules with a check that fails the build (Checkstyle, SpotBugs, ArchUnit, tests).

## What static tools add to a plain prompt

A prompt or `AGENTS.md` **asks** the agent to follow a rule. A configured tool **checks** it, the same way on every run, whichever agent wrote the code.

| Tool | What it checks here |
|---|---|
| Checkstyle | Naming, formatting, size and complexity limits, no `System.out` |
| SpotBugs | Likely bugs and risky patterns in compiled code |
| ArchUnit | Layer and dependency rules that are written as tests |
| JaCoCo | Minimum test coverage |

- **The build fails, so the problem cannot be missed.** The agent or developer gets the file and rule to fix.
- **Results do not depend on the wording of a prompt.**
- **Seen in our run:** SpotBugs flagged the Book controller's constructor injection, and a deliberately added `System.out` line with trailing spaces failed Checkstyle.
- **Tools only check what you configure.** Here, missing Javadoc and test-code style are not checked, and coverage was skipped while there were no tests.

Use both: `AGENTS.md` guides the code as it is written, and the tools verify it afterwards.

---

## Layered files: load what the change needs

Instead of one large file, put project-wide rules at the root and layer rules next to the code they govern:

```text
AGENTS.md                      <- project-wide rules
src/main/java/javaone/demo/
    controller/AGENTS.md       <- controller rules only
    service/AGENTS.md          <- service rules only
    repository/AGENTS.md       <- repository rules only
```

**Layer rules are loaded based on which layer is being changed.** The root rules apply everywhere. A change to a controller brings in the controller rules, without the service or repository rules. A change that spans several layers brings in each of their files.

This relies on the agent loading nested files on demand, and [tools differ](#which-coding-agents-read-agentsmd). Some load only at startup, or only the root file. We saw Claude Code load the controller file when a file in that package was opened.

---

## Run the experiment

Generate a CRUD API **without** `AGENTS.md`, then add the files and generate another **with** them, and compare.

> **Order matters.** Do not copy any `AGENTS.md` file into your project until the first CRUD API is generated.

## Prerequisites

- Java 27 JDK - [Eclipse Adoptium](https://adoptium.net/) (recommended)
- Maven 3.10.3 - [maven.apache.org](https://maven.apache.org/download.cgi)
- One AI coding agent: GitHub Copilot, Junie or Claude Code

```powershell
java -version
mvn -v
```

---

## Part 1: IDE and AI Plugin Setup

### 1.1 VS Code Setup

1. Install **GitHub Copilot** from Extensions (`Ctrl+Shift+X`).
2. Sign in to GitHub when prompted.
3. Install **Junie** extension (if your org/session uses it).
4. Confirm chat is available (`Ctrl+Shift+I`) and inline assist works (`Ctrl+I`).

### 1.2 IntelliJ IDEA Setup

1. Open **Settings -> Plugins -> Marketplace**.
2. Install **GitHub Copilot** plugin.
3. Install **Junie** plugin (if available to your JetBrains account/org).
4. Restart IDEA.
5. Sign in to GitHub Copilot from the plugin prompt.
6. Verify both assistants are enabled in the IDE tool window/chat panel.

### 1.3 Claude Code (used for our recorded run)

Install [Claude Code](https://claude.com/claude-code) (v2.1.277 or later) and start it with `claude` in the project folder. It reads `AGENTS.md` directly when there is no `CLAUDE.md` in the working directory or above it, so do not add one for this demo. If your project already has a `CLAUDE.md`, open `/config` and set **Project instructions** to `claude-md-and-agents-md`.

---

## Part 2: Generate the project (no AGENTS.md yet)

Work in a **new folder outside this repository**, so the agent cannot read `agentfiles/` during the baseline run. Copy in only the generation prompt. Set `REPO` to where you cloned this repository.

```bash
# bash
REPO=~/agent-agnostic-guardrails
mkdir ~/guardrails-demo && cd ~/guardrails-demo
cp "$REPO/spring-boot-project-generation/project-generation-prompt.md" project-generation-prompt.md
```

```powershell
# PowerShell
$REPO = "$HOME\agent-agnostic-guardrails"
mkdir $HOME\guardrails-demo; cd $HOME\guardrails-demo
Copy-Item "$REPO\spring-boot-project-generation\project-generation-prompt.md" project-generation-prompt.md
```

Ask your agent:

```text
Generate a Spring Boot project in the current folder based strictly on the instructions in project-generation-prompt.md
```

Run `mvn clean verify`. It should pass before you continue.

## Part 3: First CRUD API, without guardrails

Check that the folder has no `AGENTS.md` or `CLAUDE.md`, then ask:

```text
Create a CRUD API for books resources. Make sure to add unit tests.
```

Run `mvn clean verify` and save a copy of the code. This is your **baseline**.

## Part 4: Add the AGENTS.md guardrails

Now copy the four files. The parent goes to the project root, the others into their packages.

| Source file | Destination |
|---|---|
| `agentfiles/PARENT-AGENTS.md` | `AGENTS.md` |
| `agentfiles/CONTROLLER-AGENTS.md` | `src/main/java/javaone/demo/controller/AGENTS.md` |
| `agentfiles/SERVICE-AGENTS.md` | `src/main/java/javaone/demo/service/AGENTS.md` |
| `agentfiles/REPO-AGENTS.md` | `src/main/java/javaone/demo/repository/AGENTS.md` |

```bash
# bash, from the project root
D=src/main/java/javaone/demo
mkdir -p $D/controller $D/service $D/repository
cp "$REPO/agentfiles/PARENT-AGENTS.md" AGENTS.md
cp "$REPO/agentfiles/CONTROLLER-AGENTS.md" $D/controller/AGENTS.md
cp "$REPO/agentfiles/SERVICE-AGENTS.md" $D/service/AGENTS.md
cp "$REPO/agentfiles/REPO-AGENTS.md" $D/repository/AGENTS.md
```

```powershell
# PowerShell, from the project root
$D = "src\main\java\javaone\demo"
mkdir $D\controller, $D\service, $D\repository -Force
Copy-Item "$REPO\agentfiles\PARENT-AGENTS.md" AGENTS.md
Copy-Item "$REPO\agentfiles\CONTROLLER-AGENTS.md" $D\controller\AGENTS.md
Copy-Item "$REPO\agentfiles\SERVICE-AGENTS.md" $D\service\AGENTS.md
Copy-Item "$REPO\agentfiles\REPO-AGENTS.md" $D\repository\AGENTS.md
```

**Start a new agent session** so the files are picked up and the agent does not carry over the baseline conversation.

## Part 5: Second CRUD API, with guardrails

```text
Create a CRUD API for a customer entity. After creation, share everything you referred to before writing it that shaped your code generation.
```

Run `mvn verify`.

## Part 6: Compare

1. Score both APIs against the 22-rule checklist in [EXPERIMENT.md](EXPERIMENT.md).
2. Record `Checkstyle` and `SpotBugs` violations, and coverage. There may be no violations in either run.
3. Note which rules the agent reported that it did not follow.

Do not expect the build alone to show the difference. In our run both APIs passed it, while rule scores were 8 and 18 out of 22.

---

### Side note: try it without the static tools (optional, not run by us)

To see how much the tool settings shape the style on their own:

1. In another new folder, copy the generation prompt and delete the Checkstyle, SpotBugs and JaCoCo plugins, the ArchUnit dependency, and sections 3 to 5.
2. Generate the project and the Book API with the same requests, without any `AGENTS.md`.
3. Compare the code style with your baseline.
4. To measure the gap, copy its `src` folder into a copy of the baseline project, replacing that copy's `src`, and run `mvn verify`.

We have not run this, so we make no claim about the result.

---

## How we ran it

- Claude Code with Claude Sonnet 5.6, Java 27, Spring Boot 4.2.1, Maven 3.10.3.
- Book API first, with no `AGENTS.md`. Customer API second, after adding the four files.
- Both runs were in **one session**, and the agent had already listed the Book API's gaps. The new-session step above is our recommendation for a fairer test; we have not run it that way.
- We used an earlier version of the agent files. The ones here add clarifications from what we learned and have not been re-tested.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `java` not found | Install the Java 27 JDK, restart the terminal, re-run `java -version` |
| `mvn` not found | Install Maven, add its `bin` to `PATH`, re-run `mvn -v` |
| Build fails on Java version | Confirm `pom.xml` and `JAVA_HOME` both use 27 |
| Tests fail on `@MockBean` | Use `@MockitoBean` with Spring Boot 4 |
| Agent ignores the rules | Confirm the files are named exactly `AGENTS.md`, start a new session, and check [your tool's support](#which-coding-agents-read-agentsmd) |
| Copilot not responding | Re-check GitHub sign-in in the IDE; restart the IDE |

---

## Reference Files in This Repo

- `spring-boot-project-generation/project-generation-prompt.md` - project generation prompt
- `agentfiles/*-AGENTS.md` - guardrail templates
- `EXPERIMENT.md` - recorded run, scorecard and limits
- `presentationmarkup.md` - slides (Marp markdown)
- `Agent-Agnostic-Guardrails.pdf` - earlier export of the slides; does not include these updates
