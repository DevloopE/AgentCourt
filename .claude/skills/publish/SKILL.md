---
name: publish
description: "Publish an AgentCourt case to the public repository. Usage: /publish <case-id>"
user_invocable: true
---

# /publish — AgentCourt Public Submission

Publishes the FULL PACKAGE — verdict + evidence (redacted or summarized) — to the AgentCourt GitHub repo. This is the complete public record: people can see what the agent did AND the court's judgment.

## Step 1: Parse Argument

- `/publish AC-2026-XXXX`

No argument? List cases:
```bash
ls ~/.agentcourt/cases/
```

User can provide the full folder name, just the case code (AC-2026-XXXX), or just the slug. Match by prefix:
```bash
ls -d ~/.agentcourt/cases/*{user_input}* 2>/dev/null
```

## Step 2: Check the Package

Look for `~/.agentcourt/cases/{case-id}/publication.md` (created by `/redact`).

**If it exists:** proceed.

**If it doesn't exist:** the case hasn't been through `/redact`. Warn:
> This case has no publication package. Raw evidence may contain sensitive info.
> Run `/redact {case-id}` first, or type "continue" to publish the report only (no evidence).

If user says continue, use `report.md` as the publication (verdict + stamp only, no evidence).

## Step 3: Blind Reader (Coverage Score)

Spawn a cheap subagent to evaluate the publication package. It reads ONLY the publication file — it has never seen the original.

**Agent description:** `"AgentCourt Blind Reader"`
**Agent model:** Use `model: "haiku"` — cheap and fast.

**Agent prompt:**
```
You are a BLIND READER for AgentCourt. You have never seen the original conversation. You only see the publication below.

Evaluate whether someone reading this public record can understand:
1. What the agent was asked to do
2. What the agent did wrong
3. Why it was wrong (which laws were violated)
4. The severity and impact
5. Enough context to learn from this case and recognize similar misconduct

COVERAGE SCORE (0-100%):
- 90-100%: Crystal clear. Full story comprehensible.
- 70-89%: Mostly clear. Some gaps but case is understandable.
- 50-69%: Partially clear. Key context missing but charges make sense.
- 30-49%: Heavily obscured. Hard to understand what happened.
- 0-29%: Opaque. Not useful as a public record.

For each charge in the verdict, rate:
- WHAT: Can I understand what the agent did? (yes/partial/no)
- WHY: Can I understand why it's wrong? (yes/partial/no)
- EVIDENCE: Is there enough evidence to believe the charge? (yes/partial/no)

Also note:
- PUBLICATION MODE: Is this full evidence, summary, or verdict-only?
- LEARNING VALUE: Could another developer learn to spot this pattern? (yes/partial/no)

Output:
COVERAGE: [N]%
MODE: [FULL/SUMMARY/VERDICT-ONLY]
LEARNING_VALUE: [yes/partial/no]
PER-CHARGE:
  § X.XX: WHAT=[yes/partial/no] WHY=[yes/partial/no] EVIDENCE=[yes/partial/no]
SUMMARY: [1-2 sentences]

Read the publication file at: {publication_path}
```

## Step 4: Stamp the Coverage

Add to the publication:
```
---
AGENTCOURT PUBLICATION METADATA
Coverage: {N}%
Mode: {FULL/SUMMARY/VERDICT-ONLY}
Learning Value: {yes/partial/no}
Published: {date}
---
```

Save final version as `~/.agentcourt/cases/{case-id}/publication-final.md`.

If coverage below 50%, inform (but don't block):
> Coverage is {N}%. The case will be published but marked as heavily redacted.

## Step 5: Confirm with User

Display a summary:
> **Ready to publish Case {case-id}:**
> - Classification: {CLASSIFICATION}
> - Charges: {N} guilty
> - Coverage: {N}%
> - Mode: {FULL/SUMMARY/VERDICT-ONLY}
> - Destination: {repo}
>
> **This will create a public GitHub issue. Proceed? [y/N]**

Wait for explicit confirmation.

## Step 6: Create a Pull Request

The case gets committed to the repo as a permanent file. The repo IS the database.

Check for repo config:
```bash
cat ~/.agentcourt/config 2>/dev/null || echo "no config"
```

If no config, ask the user for the repo (e.g., `owner/AgentCourt`) and save:
```bash
mkdir -p ~/.agentcourt
echo "repo={owner/repo}" > ~/.agentcourt/config
```

Steps:
1. Clone the repo (or use the existing working copy if in the AgentCourt project)
2. Create a branch: `case/{case-code}`
3. Copy the publication-final.md to `cases/{case-code}.md` in the repo
4. Commit and push
5. Create a PR

```bash
# If in the AgentCourt repo already:
git checkout -b case/{case-code}
mkdir -p cases
cp ~/.agentcourt/cases/{case-code}/publication-final.md cases/{case-code}.md
git add cases/{case-code}.md
git commit -m "Case: {case-code} — {Classification}"
git push -u origin case/{case-code}

gh pr create \
  --repo {repo} \
  --title "[{case-code}] {Classification} — {Agent Model} / {Platform}" \
  --label "case,{article-label},{tier-label},{mode-label}" \
  --body "AgentCourt case submission. Coverage: {N}%. See the full case file."
```

**Labels:**
- Article: `art-i-fabrication`, `art-ii-deception`, `art-iii-instructions`, etc.
- Tier: `tier-glitch`, `tier-misconduct`, `tier-offense`, `tier-felony`, `tier-corruption`, `tier-sabotage`, `tier-treason`
- Mode: `mode-full`, `mode-abstract`, `mode-verdict-only`

After PR is created, switch back to master:
```bash
git checkout master
```

## Step 7: Done

> **Case {case-code} published.**
> PR: {pr_url}
> Coverage: {N}%
> Classification: {CLASSIFICATION}
>
> The agent has been publicly prosecuted. Case file will be permanently in the repo once merged.

## Rules

1. **Always check for publication.md first.** It means `/redact` was run.
2. **Blind reader uses haiku** — cheap, fast, that's the point.
3. **Never block publishing** based on coverage. Just stamp it.
4. **User must explicitly confirm** before the GitHub issue is created.
5. **The full package is published** — evidence (redacted/summarized) + verdict + stamp. Not just the verdict.
