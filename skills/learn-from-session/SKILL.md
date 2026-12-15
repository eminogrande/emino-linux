---
name: learn-from-session
description: Convert a completed coding session into verified project code, README, CHANGELOG, AGENTS.md, runbooks, skills, memory, and trainer datasets; create or link the correct GitHub repository when project work is not yet published; push the complete project and mirror learnings into agent-fine-tuning. Use after meaningful fixes, implementations, discoveries, operator corrections, or when the user asks to preserve a session.
metadata:
  created: "2026-12-15"
  updated: "2026-12-15"
  scope: global
  source_repo: "eminogrande/agent-fine-tuning"
---

# `learn-from-session`

AUDIENCE: AI CODING AGENTS ONLY. Zero fluff.

## 1. Hard Invariants

1. **NOTHING LOCAL-ONLY:** Project-related work MUST be committed and pushed to the project GitHub repository, then mirrored into private `eminogrande/agent-fine-tuning`. Global-only sessions update only the hub.
2. **PUBLISH COMPLETE PROJECT:** Push code, configuration, tests, docs, README, CHANGELOG, AGENTS.md, runbooks, and applicable project skills—not merely session metadata.
3. **CREATE/LINK REPOSITORY IF NEEDED:** If project code is not in a Git repository, initialize it and create a GitHub repository. If Git exists without a GitHub remote, create/link the remote and push. Default new repositories to private. STOP if owner, name, or visibility is ambiguous; never guess.
4. **README + CHANGELOG:** For every project-related run, inspect both. Update `README.md` with purpose, usage, prerequisites, and verification state. Create/update `CHANGELOG.md` with dated factual changes, safety boundaries, and `UNVERIFIED` items.
5. **NO SECRETS:** Never commit private keys/handles, PINs, passwords, tokens, Wi-Fi/relay credentials, private hostnames/IPs, personal transcripts, or private identifiers. Public repositories require an additional privacy scan.
6. **VERIFIED ONLY:** Record exact commands/results that ran. Mark untested claims `UNVERIFIED` with date. Preserve STOP gates for missing physical/human prerequisites.
7. **SKILL GATE:** `CREATE` only for repeatable workflows with non-obvious commands/traps/safety rules; `UPDATE` an existing matching skill; otherwise `MEMORY-ONLY`.
8. **SUPERSESSION:** Resolve contradictions before writing. Overwrite active skills/preferences; mark contradictory memory/dataset rows `superseded` with bidirectional lifecycle links.

## 2. Phase 1 — Classify

Before modifying files, explicitly record:

- `PROJECT: <owner/repo or local project>` or `GLOBAL`.
- `VISIBILITY: public | private | unknown`.
- `SKILL DECISION: CREATE <name> | UPDATE <name> | MEMORY-ONLY` with reason.
- `SCOPE: project | general` for each learning.
- `[symptom -> cause -> verified fix]` traps.
- Operator catches, misunderstandings, routing decisions, and verification boundaries.

Identify the project from `pwd`, changed files, package metadata, repository root, and remotes before asking questions:

```sh
pwd
find . -maxdepth 2 -type f | sort | head -200
git rev-parse --show-toplevel 2>/dev/null || true
git remote -v 2>/dev/null || true
```

## 3. Phase 2 — Complete and Publish the Project

Execute this phase whenever the session produced project code, config, tests, docs, skills, or project-specific learning.

### 3.1 Existing repository

- Pull/rebase before writing when a remote exists.
- Confirm repository identity and visibility with `gh repo view <owner>/<repo> --json nameWithOwner,isPrivate,visibility`.
- Scrub public artifacts before commit.
- Keep project-specific skills under `skills/<name>/SKILL.md` with `metadata.scope: project` and `metadata.source_repo: <owner/repo>`.

### 3.2 Missing repository

After safely inferring identity from project metadata/operator topology:

```sh
git init
git add -A
git diff --cached --check
git commit -m "<project implementation>"
gh repo create <owner>/<repo> --private --source=. --remote=origin --push
```

Use `--public` only when public visibility is explicitly established. If identity or visibility is unclear: STOP and request exactly that decision.

### 3.3 Project-facing artifacts

1. Commit all completed code/config/tests.
2. Update/create `README.md`: purpose, capability, prerequisites, install/run/use commands, verification status.
3. Update/create `CHANGELOG.md`: dated `Unreleased` or version entry; user-visible changes, fixes, safety boundaries, and unverified checks.
4. Update `AGENTS.md`, `docs/`, and project skills when they reduce future rediscovery.
5. Run existing project tests/lint/build/checks; record exact results; label unavailable/manual checks `UNVERIFIED`.

### 3.4 Push complete project

```sh
git add -A
git diff --cached --check
# run public secret/privacy scan before pushing public repositories
git commit -m "<concise project change>"
git -c http.version=HTTP/1.1 push origin <main-branch>
git status --short
```

Pass: empty status and branch synchronized with GitHub.

## 4. Phase 3 — Persist in Global Hub

```sh
if [ -d /opt/agent-fine-tuning/.git ]; then
  git -C /opt/agent-fine-tuning -c http.version=HTTP/1.1 pull --rebase origin main
else
  git -c http.version=HTTP/1.1 clone https://github.com/eminogrande/agent-fine-tuning.git /opt/agent-fine-tuning
fi
```

1. Audit `preferences.md`, `skills/`, `memory/index.jsonl`, and datasets for contradictions/supersession.
2. Mirror every global and project skill into `skills/<name>/SKILL.md`; preserve scope/source metadata; update the hub README skill index.
3. Append `memory/projects/<project>/YYYY-MM-DD-<slug>.md` and `memory/index.jsonl`.
4. Update generalized rules in `preferences.md`.
5. Append validated rows to `dataset/sessions.jsonl`, `sft_orchestration.jsonl`, `dpo_preferences.jsonl`, and `decision_routing.jsonl` as applicable. Training rows require `status`, lifecycle fields, and `scope: general|project`.
6. Filter superseded rows out of training; never mix eval prompts into training.

## 5. Phase 4 — Install, Validate, Push Hub

```sh
mkdir -p "$HOME/.agents/skills"
for d in /opt/agent-fine-tuning/skills/*/; do
  ln -sfn "${d%/}" "$HOME/.agents/skills/$(basename "$d")"
done
python3 /opt/agent-fine-tuning/scripts/validate_datasets.py
cd /opt/agent-fine-tuning
git add -A
git diff --cached --check
git commit -m "<session learning summary>"
git -c http.version=HTTP/1.1 push origin main
git status --short
```

If authentication is missing, use `gh-agent-auth`. Do not declare success until the project repository (if applicable) AND the hub are pushed and clean.

## 6. Pass Criteria

- [ ] Project/global classification recorded.
- [ ] Explicit `CREATE` / `UPDATE` / `MEMORY-ONLY` decision recorded.
- [ ] Project repository exists or STOP reason recorded.
- [ ] Complete project code and artifacts pushed.
- [ ] Project README and CHANGELOG updated.
- [ ] Project-specific skills pushed and mirrored.
- [ ] Hub memory, preferences, and applicable datasets updated.
- [ ] Validator exits 0; no secrets or train/eval leakage.
- [ ] Both repositories clean and synchronized with GitHub.
