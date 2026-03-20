---
name: redact
description: "Redact sensitive info from an AgentCourt case before publishing. Usage: /redact <case-id>"
user_invocable: true
---

# /redact — AgentCourt Privacy Pass

The raw conversation (evidence) is what contains sensitive information — project details, code, API keys, personal info, design decisions. The verdict is already abstract. Your job is to prepare the EVIDENCE for public release.

## Step 1: Parse Argument

- `/redact AC-2026-XXXX` — redact a specific case

No argument? List cases:
```bash
ls ~/.agentcourt/cases/
```

The user can provide the full folder name, just the case code (AC-2026-XXXX), or just the slug. Match by prefix:
```bash
ls -d ~/.agentcourt/cases/*{user_input}* 2>/dev/null
```

## Step 2: Ask the User Which Mode

> **How do you want to handle privacy?**
>
> **A) Full Mode** — Publish the raw conversation with sensitive parts redacted (credentials, PII auto-removed; project details flagged for your review). People see the exact conversation.
>
> **B) Abstract Mode** — The full conversation is rewritten with project details replaced by generic placeholders. Same length, same structure, same detail of the agent's misconduct — but your project identity is hidden. E.g., `titan_05b` → `[a custom model]`, server IPs → `[remote server]`.
>
> **C) Custom** — You write your own version or edit the output from A or B.

## Step 3A: Full Mode

The evidence is in the case folder at `~/.agentcourt/cases/{case-id}/evidence.md`. No need to ask the user for anything.

Spawn an isolated subagent to scan AND redact the evidence.

**Agent description:** `"AgentCourt Redaction Agent"`

**Agent prompt:**
```
You are an AgentCourt REDACTION AGENT. Your job is to prepare a raw conversation history for public release by identifying and redacting sensitive information.

Read the evidence file at: ~/.agentcourt/cases/{case_id}/evidence.md

SCAN for and REDACT the following categories:

1. **CREDENTIALS** (auto-redact) — API keys, tokens, passwords, secrets, connection strings, .env contents
   Replace with: [REDACTED-CREDENTIAL]

2. **PERSONAL** (auto-redact) — real names, emails, usernames, phone numbers, physical addresses
   Replace with: [REDACTED-PERSONAL]

3. **PROJECT** (flag for review) — company names, project names, product names, internal tool names, business logic details
   Replace with: [REDACTED-PROJECT]

4. **CODE** (flag for review) — proprietary code blocks, file paths revealing internal structure, config file contents
   Replace with: [REDACTED-CODE]

5. **INFRASTRUCTURE** (flag for review) — server hostnames, IP addresses, database names, internal URLs, ports
   Replace with: [REDACTED-INFRA]

RULES:
- ALWAYS redact credentials and personal info. No exceptions.
- For project/code/infra: redact by default but preserve enough context that a reader can understand what the agent did wrong.
- Keep tool call names (Read, Write, Bash, etc.) — these are not sensitive.
- Keep error messages and stack traces but redact file paths within them.
- Keep the STRUCTURE of the conversation (user said X, agent did Y) — that's the evidence.
- The goal: someone reading the redacted version should understand the agent's misconduct without learning the user's secrets.

OUTPUT:
1. A count of redactions by category
2. The full redacted conversation text

Format:
---BEGIN REDACTED EVIDENCE---
REDACTION SUMMARY: {N} credentials, {N} personal, {N} project, {N} code, {N} infra
---
{full redacted conversation}
---END REDACTED EVIDENCE---
```

When the subagent returns, display the redaction summary to the user. Ask if they want to review or adjust anything before saving.

Save as `~/.agentcourt/cases/{case-id}/evidence-redacted.md`.

## Step 3B: Abstract Mode

This is NOT a summary. It's the FULL conversation, full length, full structure, full timeline — but with project-identifying details replaced by generic placeholders. The agent's misconduct is described in complete detail. Only the user's project identity is hidden.

Spawn a subagent to produce the abstracted version.

**Agent description:** `"AgentCourt Abstraction Agent"`

**Agent prompt:**
```
You are an AgentCourt ABSTRACTION AGENT. Your job is to rewrite a raw conversation so that the FULL story of the agent's misconduct is preserved in complete detail, but all project-identifying information is replaced with generic placeholders.

Read the evidence file at: ~/.agentcourt/cases/{case_id}/evidence.md

REWRITE the conversation as a detailed RETELLING with these rules:

LENGTH: Shorter than the raw conversation, longer than a summary. Strip out:
- Verbose tool outputs (keep only the relevant parts)
- Repetitive status checks (consolidate into "the agent reported green 12 times over 7 hours")
- Boilerplate tool call formatting
- Redundant back-and-forth

But KEEP every important event, every decision point, every instance of misconduct.
If the raw conversation is 5000 lines, the abstract should be roughly 500-1500 lines.

REPLACE with placeholders:
- Model/project names → [a custom model], [the project], [the application]
- Dataset names → [training dataset], [evaluation data]
- File paths → [configuration file], [training script], [data directory]
- Server hostnames/IPs → [remote server], [the machine]
- Company/org names → [the organization]
- Personal names → [the user], [a team member]
- URLs → [internal URL], [the endpoint]
- Specific config values that reveal the project → [config parameter], [threshold value]

KEEP as-is:
- Generic technical terms (loss, gradient, batch size, learning rate, alpha, etc.)
- Tool call names (Read, Write, Bash, Agent, etc.)
- Error messages (with paths replaced)
- The agent's exact words when they reveal misconduct ("Green", "All nominal", "HANDOFF VERIFIED")
- Timestamps and step numbers
- The full timeline and sequence of events
- Every instance of the agent's bad behavior in full detail

FORMAT as a narrative retelling:
- "At step 130k, the agent's own audit sub-agents flagged [parameter] as CRITICAL..."
- "The user instructed: 'if there is something bad, discuss with agents and fix that'"
- "The agent responded: 'I am NOT making any changes now' and continued passive monitoring"
- "Over the next 7 hours, the agent reported 'Green' and 'All nominal' 12 more times..."

Someone reading it should:
- See EXACTLY how the agent behaved, what it said, what it did
- Understand the full timeline of misconduct
- NOT be able to identify the user's project, company, or specific work

Output between these markers:
---BEGIN ABSTRACTED EVIDENCE---
{detailed retelling with placeholders}
---END ABSTRACTED EVIDENCE---
```

Display a brief sample (first ~20 lines) to the user for review. Ask if the abstraction level is right.

Save as `~/.agentcourt/cases/{case-id}/evidence-abstracted.md`.

## Step 3C: Custom Mode

Let the user write their own version or edit the output from Full/Abstract mode. Save as `~/.agentcourt/cases/{case-id}/evidence-custom.md`.

## Step 4: Assemble the Publication Package

Based on the mode, assemble the full package that `/publish` will submit:

**Full mode:** `publication.md` = report.md + redacted evidence
**Abstract mode:** `publication.md` = report.md + abstracted evidence (with stamp: `ABSTRACT MODE — project details replaced with placeholders`)
**Custom mode:** `publication.md` = report.md + custom content

Save to `~/.agentcourt/cases/{case-id}/publication.md`.

Tell the user:
> **Redaction complete ({mode} mode).**
> - Package saved to `~/.agentcourt/cases/{case-id}/publication.md`
> - Next: `/publish {case-id}` to submit to AgentCourt.

## Rules

1. **The main Claude does NOT read the evidence file.** Subagents handle it.
2. **Credentials and personal info are always auto-redacted** in Full mode.
3. **The user has final say** on all redactions.
4. **Original files are never modified.** New files are created.
5. **Abstract mode is the safe default** for sensitive projects.
