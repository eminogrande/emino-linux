---
name: session-to-agent-kit
description: Distill a completed or in-progress coding agent session—including every failure, workaround, safety rule, and verified command—into a reusable, zero-fluff Agent Kit (one or more portable SKILL.md files, root AGENTS.md, deterministic runbook, and README index) and install/push it so the user never has to re-explain the workflow. Use whenever the user asks to preserve a session, turn what we solved into a skill or agent tutorial, optimize a repo for agent-UX, or capture a repeatable life/work workflow.
metadata:
  created: "2026-12-15"
---

# Session-to-Agent-Kit

Convert raw problem-solving sessions into deterministic, zero-fluff agent artifacts so future agents execute the workflow end-to-end with zero unnecessary questions.

## 1. Hard Invariants

1. **Zero secrets in artifacts.** Before writing or committing any file, scrub private hostnames/IPs, API keys, tokens, passwords, private keys/handles, personal transcripts, and private identifiers. Replace with explicit `<placeholder>` tokens.
2. **Preserve only verified truth.** Every command, path, and workaround must come from what actually worked. Tag anything not executed on the current environment as `UNVERIFIED` with the test date.
3. **Never delete safety boundaries.** If a step failed because of a missing human prerequisite (backup file, OAuth approval, physical action), encode it as an explicit **STOP gate**—never invent a destructive shortcut.
4. **One skill per distinct trigger.** If the session covered multiple independent capabilities (e.g., hardware setup + deployment + auth), create separate `skills/<name>/SKILL.md` directories so each `description` routes cleanly.
5. **Zero human fluff.** Strip narrative, apologies, and filler prose. Prefer tables, exact shell blocks, explicit pass/fail checks, and `symptom -> fix` maps.

## 2. Phase 1 — Distill the Session

Extract these 6 items from the session before writing files:

1. **Goal & trigger conditions:** What problem was solved, and what keywords/files/USB IDs/errors should trigger this skill next time?
2. **Environment facts:** OS/distro, versions, tool paths, repo paths, hardware IDs.
3. **Golden path:** Exact ordered commands that succeeded, with redundant/failed detours removed.
4. **Traps & fallbacks:** Every error hit during the session (timeouts, wrong flags, missing libs, permission issues) paired with its exact fix.
5. **Hard invariants & STOP gates:** Actions forbidden forever + exact conditions where the agent must stop and ask the user for one specific input.
6. **Verification criteria:** Exact commands and expected outputs (`exit 0`, exported symbols, health check string) that prove success.

## 3. Phase 2 — Write the 4-Layer Agent Kit

Generate or update only the layers that fit the target repo:

### Layer A: Portable Agent Skill(s) (`skills/<skill-name>/SKILL.md`)

Follow the [Agent Skills specification](https://agentskills.io/specification):
- Directory name MUST match `name` in YAML frontmatter (lowercase letters, numbers, hyphens, <= 64 chars).
- `description` (<= 1024 chars) MUST state **both** what the skill does **and** exact trigger situations/errors/keywords.
- Body structure:
  1. `# <Title>` (1-line purpose)
  2. `## Hard Invariants` (numbered NEVER/ALWAYS rules + STOP gates)
  3. `## Deterministic Execution Sequence` (numbered steps, copy-pasteable commands, explicit pass conditions)
  4. `## Failure Map` (`| Symptom | Fix |` table from every real failure hit in the session)
  5. `## Evidence Boundary` (date, OS/versions verified, and what remains `UNVERIFIED`)

### Layer B: Repository Root Router (`AGENTS.md`)

For any repository storing the workflow:
- Keep concise and scannable.
- Include: **Router table** (how to map detected environment/task -> skill & doc), **Hard Invariants**, and **Fast-path commands**.
- Explicitly instruct agents: *"Do not ask the user questions that inspecting the host or repo can answer."*

### Layer C: Deterministic Runbook (`docs/agent-tutorial.md` or `docs/<topic>.md`)

Full copy-pasteable reference for agents pointed at a GitHub URL before local skills are installed:
- Same invariants, exact distro/OS variants, fallback paths, STOP gates, verification checks, and failure map.
- Keep strictly consistent with `SKILL.md` and `AGENTS.md` (no contradictory commands or paths).

### Layer D: Concise Entrypoint (`README.md`)

- Put `**AI Agents: read [AGENTS.md](AGENTS.md) first.**` near the top.
- Include the 3-line `~/.agents/skills/` symlink install snippet.
- Provide a compact index table linking each skill, runbook, and verified status.

## 4. Phase 3 — Agent-UX Quality Checklist

Before finalizing, verify every item:

- [ ] Can a brand-new agent with zero chat history execute from top to bottom without asking clarifying questions?
- [ ] Is every real error from this session captured in the Failure Map with its exact fix?
- [ ] Does every `SKILL.md` have valid YAML frontmatter, matching folder name, and a high-signal routing `description`?
- [ ] Are all destructive actions guarded and all human-only prerequisites marked as explicit `STOP` gates?
- [ ] Are all claims bounded with test date, OS/versions, and `UNVERIFIED` labels where applicable?
- [ ] Did a secret-hygiene scan confirm zero leaked hostnames, IPs, tokens, keys, handles, or passwords?

## 5. Phase 4 — Install Locally & Persist to Git

1. **Install skill(s) for local agents:**
   ```sh
   mkdir -p "$HOME/.agents/skills"
   ln -sfn "<repo>/skills/<skill-name>" "$HOME/.agents/skills/<skill-name>"
   ```
   (In Pi, tell the user `/reload` loads new skills immediately.)
2. **Run hygiene grep** across all new/edited files for sensitive strings from the session.
3. **Commit & push** to the target repository (on `main` or via PR per repo convention) so the workflow is preserved across machines and OS reinstalls.
