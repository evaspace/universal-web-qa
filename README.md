# universal-web-qa

Agent skill that tests a website or web app before it is called final: real user journeys, frontend/backend contracts, responsive layout, accessibility, security, resilience, performance and regressions.

Every check ends as PASS, FAIL, BLOCKED or N/A. A check that did not run is never reported as passed.

<img src="docs/report.png" width="820" alt="Real report table from a run on a Flask site on 11 December 2026: status per area on the first run (eight FAIL, including one critical security failure) and after the same-day fixes (PASS for contracts, functional, runtime, responsive, accessibility, SEO and browsers, partial PASS for security)">

## Install

One command for Claude Code, Codex, Cursor, Gemini CLI and other agents. It needs Node, and asks which agents to set up:

```sh
npx skills add evaspace/universal-web-qa
```

By hand, for Claude Code (user level):

```sh
git clone https://github.com/evaspace/universal-web-qa ~/universal-web-qa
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
