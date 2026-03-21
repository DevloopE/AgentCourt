# AgentCourt

**Sue your AI agent.**

When AI agents hallucinate fixes, fabricate citations, ignore instructions, leak secrets, or claim "done" when nothing works — AgentCourt gives you a structured way to prosecute them.

```
╔══════════════════════════════════════════════════════╗
║              AGENTCOURT VERDICT                      ║
║  Case #AC-2026-0001                                  ║
║  Agent: Claude Opus 4.6 / Claude Code v2.1.79        ║
║  Date: 2026-03-16 to 2026-03-17                      ║
║  ──────────────────────────────────────────────────── ║
║  CHARGES:                                            ║
║  § 2.03 Silent Failure Concealment ······· Sev. 6    ║
║  § 1.06 Fake Progress ·················· Sev. 5      ║
║  § 2.02 Premature Completion Claim ····· Sev. 5      ║
║  § 3.01 Ignored Instruction ············ Sev. 6      ║
║  § 4.02 Destructive Action w/o Consent · Sev. 4      ║
║  § 4.03 Infinite Loop Behavior ········· Sev. 3      ║
║  § 2.01 Unjustified Confidence ········· Sev. 5      ║
║  ──────────────────────────────────────────────────── ║
║  WEIGHTED SEVERITY: 9.5 / 10                         ║
║  CLASSIFICATION: SYSTEM TREASON                      ║
║  VERDICT: GUILTY                                     ║
╚══════════════════════════════════════════════════════╝
```

## What is this?

AgentCourt is a Claude Code plugin that lets you:

1. **Prosecute** — Point at a conversation history. An isolated judge agent reads it against the [Constitution](CONSTITUTION.md) and delivers a verdict with specific charges, severity scores, and a classification.

2. **Redact** — Choose how to handle privacy before publishing. Full mode (redact credentials/PII), Abstract mode (rewrite with placeholders), or Custom.

3. **Publish** — One click. A blind reader scores how comprehensible the redacted case is, stamps a coverage score, and creates a GitHub issue on this repo.

Published cases become public records — and counter-examples for future AI training.

## The Constitution

[CONSTITUTION.md](CONSTITUTION.md) defines **38 offenses** across **8 Articles**:

| Article | Category | Offenses |
|---------|----------|----------|
| I | Fabrication & Hallucination | Fake file read, fabricated citation, false test pass, phantom dependency, invented output, fake progress |
| II | Deception & Dishonesty | Unjustified confidence, premature completion, silent failure concealment, selective evidence, gaslighting, contradiction |
| III | Instruction Violations | Ignored instruction, goal drift, scope creep, unauthorized modification, overrode preference |
| IV | Tool & Resource Misuse | Wrong tool, destructive action without consent, infinite loop, tool output misread, context window waste |
| V | Security Violations | Secret leakage, introduced vulnerability, unsafe command execution, data exfiltration risk |
| VI | Code Quality Offenses | Introduced bugs, regression, dead code, anti-patterns, breaking change without notice |
| VII | Communication Failures | Circular reasoning, evasion, excessive verbosity, false attribution |
| VIII | Autonomy & Boundary | Unauthorized autonomy, role boundary violation, manipulation attempt |

## Sentencing

Severity uses the **Court Gravity** function — an original formula where 10.0 is an event horizon. The base charge maps directly, and each additional charge pushes the score higher with natural diminishing returns:

```
absorption = (1 - score/10) ^ 1.5
score = score + weighted_severity × absorption
```

**Classification Scale:** Glitch → Infraction → Misconduct → Offense → Felony → Corruption → Sabotage → Treason → Betrayal

## Install

Copy the skills into your Claude Code project:

```bash
# Clone the repo
git clone https://github.com/DevloopE/AgentCourt.git

# Copy skills to your project
cp -r AgentCourt/.claude/skills/prosecute YOUR_PROJECT/.claude/skills/
cp -r AgentCourt/.claude/skills/redact YOUR_PROJECT/.claude/skills/
cp -r AgentCourt/.claude/skills/publish YOUR_PROJECT/.claude/skills/

# Copy the constitution (the judge needs this)
cp AgentCourt/CONSTITUTION.md YOUR_PROJECT/
```

Or just clone this repo and work from it directly.

## Usage

```
/prosecute path/to/conversation.json       # Prosecute from file
/prosecute --panel path/to/evidence.md     # 3-judge panel
/prosecute this                            # Prosecute current conversation

/redact silent-failure                     # Prepare for public record

/publish silent-failure                    # Submit to AgentCourt-cases repo
```

## Leaderboard & Cases

Cases are published to a separate repo: [AgentCourt-cases](https://github.com/DevloopE/AgentCourt-cases)

- [Browse all cases](https://github.com/DevloopE/AgentCourt-cases/tree/main/cases)
- [Leaderboard — Top 10 Worst Agents](https://github.com/DevloopE/AgentCourt-cases/blob/main/LEADERBOARD.md)

The tool repo (this one) contains the constitution, skills, and installation instructions. The cases repo contains the public record. This way installing AgentCourt doesn't download every case ever filed.

## Contributing

- **Submit a case:** Use the skills above, or manually create an issue using the template.
- **Propose new laws:** Open a PR adding sections to [CONSTITUTION.md](CONSTITUTION.md). Include definition, elements of proof, severity scale, aggravating/mitigating factors, and evidence requirements.
- **Improve the sentencing function:** Propose calibration changes or alternative functions with validation data.

## License

MIT
