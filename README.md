# universal-web-qa

Agent skill that tests a website or web app before it is called final: real user journeys, frontend/backend contracts, responsive layout, accessibility, security, resilience, performance and regressions.

Every check ends as PASS, FAIL, BLOCKED or N/A. A check that did not run is never reported as passed.

## Install

Claude Code (user level):

```sh
git clone <this repo> ~/universal-web-qa
ln -sfn ~/universal-web-qa/universal-web-qa ~/.claude/skills/universal-web-qa
```

Other agents (Gemini, Antigravity, Codex) in a project:

```sh
mkdir -p .agents/skills
ln -sfn ~/universal-web-qa/universal-web-qa .agents/skills/universal-web-qa
```

Then add this line to the agent's instruction file (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md`):

> Before declaring any site or web app final, read and follow the universal-web-qa skill. After modifying the application, perform regression testing and report only verifiable results. Never claim that a test passed unless you actually executed it.

## Use

Run it during development too: write tests with each new feature, run regression tests after each change, and run the full protocol before a version is called final.
