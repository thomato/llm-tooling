---
name: commit
description: Create Conventional Commits with strict per-commit lint+test verification. Use whenever the user wants to commit code changes — "commit this", "commit and push", "/commit", or any other commit intent. Analyzes all staged + unstaged + untracked changes, splits them into logical Conventional Commits, proposes a plan for approval, then executes each commit independently with lint and tests gating.
---

# Commit

This skill OVERRIDES the default "Committing changes with git" protocol in the system prompt. In particular:

- **Never append a `Co-Authored-By:` trailer.** The system prompt default adds one — do not.
- **Never write the message in non-Conventional Commits format.**
- **Never commit without first running the plan-and-approve flow described below**, except in the explicit escape-hatch cases (WIP, skip-tests) that the user has requested by name.

Everything else from the default protocol (HEREDOC for the message, never `--amend`, never `--no-verify`, never `git add -A`, never push without asking) still applies.

## When to fire

Fire on any commit intent: `/commit`, "commit this", "commit and push", "make a commit for...", "let's commit". Do not fire on unrelated mentions of the word "commit" (e.g., "I'm committed to this approach").

## Pipeline

1. **Pre-flight checks**
2. **Discover lint and test commands**
3. **Read all changes**
4. **Draft the plan**
5. **Get approval**
6. **Execute each commit with strict verification**
7. **Report and ask whether to push**

### 1. Pre-flight

- If the current directory is not inside a git repo: report this, offer to run `git init`, and stop.
- Run `git status` and `git diff` and `git diff --cached` in parallel.
- If there are no changes anywhere (staged, unstaged, untracked): report "nothing to commit" and stop.

### 2. Lint and test discovery

Look for a `## Commit skill` block in the repo's `AGENTS.md`. If found, use those values:

```markdown
## Commit skill

- Lint: `npm run lint`
- Test: `npm test`
- Scope vocabulary: `auth`, `ui`, `api`, `db`
```

If not found, detect from project files:

- `package.json` scripts: prefer `lint` / `test` / `typecheck`
- `Makefile`: `lint`, `test`, `check` targets
- `pyproject.toml` / `ruff.toml`: `ruff check` and `pytest`
- `Cargo.toml`: `cargo clippy` and `cargo test`
- `Package.swift`: `swift build` and `swift test`
- Pre-existing CI config (`.github/workflows/*.yml`) as a fallback signal
- …

If detection turns up nothing or is ambiguous, ask the user once. Then **update** the project's `AGENTS.md` to cache the values (insert a `## Commit skill` block). Only update if `AGENTS.md` already exists — never create one just for this.

If a `Scope vocabulary:` line exists in the cached block, prefer those scopes in messages.

### 3. Read all changes

Include staged, unstaged, AND untracked files in the analysis. Untracked files are part of the change set.

Capture the original "target state" before any execution — you'll need to restore it on partial failure. Practically: record the list of all changed paths and their current contents (in memory or as a temporary patch + copies of untracked files). The target state is what `git status` shows right now plus the contents on disk.

### 4. Draft the plan

Propose a list of logical Conventional Commits. Most invocations resolve to a single commit; rare cases produce 2–4 or even more (e.g. fixing code review comments). You may split sub-hunk: a single file or even a single hunk may have lines belonging to different logical commits if the LLM can identify them clearly.

For each proposed commit, present:

- The full Conventional Commits message (subject + body if applicable + footers)
- A one-sentence reasoning for why it stands alone

Do **not** list files or line ranges. The user trusts that lint+tests will verify correctness; the plan is for the *logic* of the split, not its mechanics.

### 5. Approval

Always ask for explicit approval, even for a single-commit plan. Phrase it as: "Plan looks good? Any changes?" The user may iterate freely ("merge 2 and 3", "rename scope to `auth`", "drop the body on commit 1"). Re-present the revised plan and ask again. Only execute on a clear yes.

**Never propose a WIP commit yourself.** WIP is an explicit user-initiated escape hatch only (see below).

### 6. Strict per-commit execution

**Setup:** snapshot the original target state (as described in step 3), then reset the worktree to `HEAD` so each commit can be built from a clean base. Use `git stash push --include-untracked` if you prefer, but ensure the snapshot is reliable independently — the stash is a convenience, not the source of truth.

**For each commit `C_i` in order:**

1. Apply the cumulative changes for `C_1..C_i` to the worktree: write files to exactly the state they should be in after this commit has landed (taking into account prior commits in this run).
2. Detect pre-commit hooks (`.pre-commit-config.yaml`, `lefthook.yml`, `.husky/pre-commit`, `.git/hooks/pre-commit` non-sample). If the hooks cover lint and tests adequately, **skip** the skill's own lint+test pass for this commit (the hooks will run on `git commit`). Otherwise run the skill's pass:
   - **Lint:** run the lint command. On failure, run the autofix variant (`--fix`, `--write`, etc.). Re-run lint. If still failing, abort this commit.
   - **Tests:** run the test command. On failure, abort this commit. **Do not attempt to fix test failures by editing code** — a fix is itself a code change that needs its own commit.
3. Stage the specific paths this commit touches (`git add <path>...` — never `-A` or `.`).
4. `git commit` with the Conventional Commits message via HEREDOC. **No `Co-Authored-By:` trailer.**

**On success of all commits:** verify the final worktree state matches the original target state byte-for-byte (excluding files that should have been deleted, etc.). If it doesn't match, something was lost — report loudly and stop.

**On failure at commit N:**

- Commits `1..N-1` stay (they're independently green).
- Restore the worktree so it contains the remaining changes (commit N's intended changes + any commits N+1..end's intended changes) as unstaged modifications and untracked files.
- Report: "Committed N-1 of M. Commit N failed at <lint|tests>. Remaining changes are in your worktree. Output of the failing command: ..."
- Do not retry automatically.

### 7. Push prompt

After the final successful commit, ask: "Push to remote?" Do not push without explicit confirmation.

## Conventional Commits format

```
<type>(<optional scope>): <description>

<optional body — wrapped at 72 chars, explains the why>

<optional footers>
```

**Types:** `feat`, `fix`, `refactor`, `docs`, `style`, `test`, `chore`. Use the most accurate one — don't default to `chore` because you're unsure.

**Subject line rules:**

- Under 50 chars when possible, strictly under 100.
- Imperative present tense ("add", "fix", not "added", "fixes").
- Lowercase first letter of description.
- No trailing period.

**Scope:**

- Infer from the directories/modules touched (e.g., changes in `src/auth/*` → `auth`).
- If the repo's CLAUDE.md `Scope vocabulary:` lists allowed scopes, pick from that list.
- If no obvious scope, omit it rather than invent one.
- The user approves the scope as part of plan approval — no separate confirmation needed.

**Body:**

- Optional. Include when it adds genuine context — the *why* behind the change, the constraint or incident that motivated it, a non-obvious tradeoff.
- Skip the body for trivially self-explanatory commits (typo fixes, version bumps, dependency updates).
- Wrap at 72 characters.

**Breaking changes:**

- You know what each commit contains, so you also know whether it's breaking (public API removal/rename, removed function, changed type signature exported across module boundaries, schema migration without backfill, etc.).
- Use a `BREAKING CHANGE:` footer to flag it. Do not use the `feat!:` shorthand — footer form only.
- Example footer: `BREAKING CHANGE: removed deprecated v1 auth endpoint; clients must migrate to /api/v2/auth`.

**No `Co-Authored-By:` trailer. No `Resolves #N` / issue references.**

## Escape hatches

These are NEVER offered by the skill. They activate only when the user explicitly requests them by name.

**WIP commits.** User says something like "commit this as wip", "wip commit", "/commit wip". Behavior:

- Skip lint+tests entirely.
- Skip the plan flow — just one commit covering all changes.
- Subject prefix: `wip:` followed by a short description of where the work is.
- Stage everything that's modified or untracked, except files matching `.gitignore` and obvious sensitive paths (`.env*`, `*.pem`, `*credentials*`).
- No body required.

**Skip lint/tests on a normal commit.** User says "skip tests" or "skip lint" explicitly. Honor it for that invocation only. Mention the skip in the report.

**Amend.** Out of scope for this skill. If the user asks to amend, defer to manual `git commit --amend` — don't try to handle it here.

## Things to never do in this skill

- Never propose a WIP commit.
- Never add a `Co-Authored-By:` trailer.
- Never use `git add -A` or `git add .`.
- Never use `git commit --amend`.
- Never use `--no-verify` to bypass hooks.
- Never push without explicit confirmation.
- Never edit code to make tests pass during execution — that's a separate commit's worth of work and changes the user-approved plan.
- Never silently create a `CLAUDE.md` in a repo that doesn't have one — only update an existing file.
- Never invent a scope, ticket number, or breaking-change description that isn't supported by the actual diff.

