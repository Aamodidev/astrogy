# AGENTS.md — Team & AI Collaboration Rules

This repository (`astrogy`) is built collaboratively by a **4-person team** working alongside AI coding assistants (Antigravity). Every AI agent working in this workspace **MUST** follow these rules strictly to prevent broken builds, overwritten work, and Git disasters.

---

## 1. Git & Branching Safety Rules (CRITICAL)

Since multiple teammates work in parallel and rely on AI for Git operations:

1. **NEVER work or push directly on `main`**
   - Before making any code changes, run `git status` and `git branch --show-current`.
   - If currently on `main`, **sync first** and create a feature branch before editing:
     ```bash
     git checkout main
     git pull origin main
     git checkout -b feat/<short-task-name>
     ```
   - Use clear branch prefixes: `feat/...`, `fix/...`, `chore/...`, `docs/...` (e.g., `feat/kundli-form`, `fix/navbar-mobile`).

2. **Always sync before starting new work**
   - At the start of a new task, fetch/pull `origin/main` so the branch starts from the latest team code.
   - If the user is already on an existing feature branch, check if `origin/main` has new commits and inform the user before merging/rebasing.

3. **NEVER run destructive Git commands without explicit user confirmation**
   - Strictly forbidden unless the user explicitly approves after seeing the risk:
     - `git push --force` / `git push -f`
     - `git reset --hard`
     - `git clean -fd`
     - `git checkout -- .` / discarding uncommitted user changes
   - **Never silently overwrite a teammate's work during merge conflicts.** If a conflict happens, explain what both sides changed and ask the user how to resolve it.

4. **Safe Commit & Push Workflow**
   - Keep commits small, focused, and clear using conventional prefixes (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`).
   - Never stage sensitive or generated files (`git add -A` only after verifying `git status` is clean of `.env`, secrets, logs, or build artifacts).
   - After pushing a feature branch (`git push -u origin <branch-name>`), remind the user to:
     1. Open a **Pull Request (PR)** on GitHub targeting `main`.
     2. Get at least **1 teammate** to review and merge it.
     3. Switch back to `main` and run `git pull origin main` once merged.

---

## 2. Secrets, Environment & `.gitignore` Rules

1. **NEVER commit secrets or local config**
   - Never commit `.env`, `.env.local`, API keys, passwords, service account JSONs, or local database dumps.
2. **Maintain `.gitignore` & `.env.example`**
   - When initializing or adding tools/frameworks, immediately ensure `.gitignore` covers `node_modules/`, `.env*` (except `.env.example`), build outputs, OS files (`.DS_Store`, `Thumbs.db`), and editor/cache folders.
   - Whenever a new environment variable is introduced, add its key (with a dummy/placeholder value, never a real secret) to `.env.example` and document it in `README.md`.

---

## 3. Team Coordination & Code Boundaries

1. **Don't touch unrelated files**
   - Only modify files directly required for the current user's task. Do not reformat, rename, or refactor unrelated files that another teammate may be editing.
2. **Inspect before creating**
   - Before creating a new file, component, helper, or API route, search the repo to see if one already exists and reuse existing patterns.
3. **Keep shared files conflict-free**
   - Be extra careful with shared entry files (e.g., `package.json`, main router, global styles, layout files, schema files). Keep edits minimal and clean.

---

## 4. Engineering & Quality Gate (Verify Before Saying "Done")

1. **Complete implementation, no half-wired stubs**
   - Update all affected imports, types, callers, and configs.
   - Handle loading states, empty states, validation, and error recovery — never build happy-path-only code.
2. **Mandatory verification before commit/push**
   - Run the project's available checks (typecheck, linter, tests, build) after the final edit and confirm they pass before committing or pushing.
   - Never claim a command, build, or test passed unless you actually ran it after the last edit and observed it succeed.
   - If no test/build setup exists yet, state that clearly.

---

## 5. Communication Style for Teammates

- Assume teammates may not know Git or terminal commands deeply.
- Keep explanations simple, clear, and action-oriented.
- Before running `git push`, clearly summarize:
  - Current branch name
  - Files modified/added
  - Checks that passed (or weren't run)
- Whenever a task finishes, briefly tell the user what branch their code is on and whether it is ready for a GitHub PR.
