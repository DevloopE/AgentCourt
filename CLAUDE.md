# Project Claude Code Notes

## gstack

- gstack is vendored in `.claude/skills/gstack` for this project.
- Use `/browse` from gstack for all web browsing, screenshots, and browser QA. Never use `mcp__claude-in-chrome__*` tools in this project.
- Available gstack skills in this repo: `/office-hours`, `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/design-consultation`, `/review`, `/ship`, `/browse`, `/qa`, `/qa-only`, `/design-review`, `/setup-browser-cookies`, `/retro`, `/investigate`, `/document-release`, `/codex`, `/careful`, `/freeze`, `/guard`, `/unfreeze`, `/gstack-upgrade`.
- If gstack skills stop working, run `powershell -ExecutionPolicy Bypass -File .claude/skills/gstack/setup.ps1` from the project root. That rebuilds the browser binary, refreshes Windows skill junctions, and keeps the extensionless `browse` wrapper in sync for Git Bash.

## AgentCourt

- `/prosecute <file-path>` or `/prosecute this` — Prosecute an AI agent. Takes a file path to conversation history or `this` to judge the current conversation. Spawns an isolated judge subagent, produces a verdict with charges, severity, classification, and stamp. Add `--panel` for 3-judge panel.
- `/redact <case-id>` — Interactive privacy pass. Subagent scans for sensitive info, user chooses what to hide. Saves redacted report.
- `/publish <case-id>` — One click. Blind reader (haiku) scores coverage 0-100%, stamps it, creates a PR to the cases repo via `gh`.
- The constitution lives at `CONSTITUTION.md` in the project root. It contains 38 offenses across 8 Articles.
- **Case folder convention:** `~/.agentcourt/cases/{main-charge}-{score}-{incident-date}/` — e.g., `silent-failure-concealment-9.5-20260316/`. The main charge is the most severe charge name (lowercase, hyphens). The score is the final Court Gravity score. The incident date is YYYYMMDD. The folder name IS the case code. No arbitrary prefixes.
- **Case lookup:** Users can reference cases by full folder name, case code, or slug. Match with `ls -d ~/.agentcourt/cases/*{input}*`.
- **Self-contained folders:** Each case folder contains ALL artifacts (evidence.md, verdict.md, report.md, stamp.txt, meta.json, and any redacted/abstracted/publication files). No skill should ever need to ask for files outside the case folder.
- **meta.json:** Every case folder has a `meta.json` with case_id, slug, dates, agent info, classification, severity, charges, evidence source, mode, and status. Skills read this for metadata instead of re-parsing the verdict.
- **Two repos:** This repo (`AgentCourt`) is the tool — constitution, skills, install instructions. Cases are published to `DevloopE/AgentCourt-cases` — the public record. `/publish` sends PRs there. Installing the tool does not download cases.
