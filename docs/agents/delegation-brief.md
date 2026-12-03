# Delegation brief template

Paste these lines into every coding task handed to another model, below the task-specific goal. They fix the failures seen when workers ran unattended.

- Start from a fresh `origin/main` in your own worktree; follow main later with `git merge origin/main`, never rebase or force-push.
- Quote specs instead of paraphrasing them; if the brief and the current code or accepted spec disagree, verify against the code and call it out in the PR.
- Run tests in the foreground and wait for them to finish before ending your turn. Do not end a turn while a build or test runs in the background.
- Commit and push after each finished group of fixes, so nothing is left uncommitted if the session stops. A provider error can end a run mid-edit (Codex has returned repeated HTTP 400s on long threads), and a pushed WIP commit is what the next worker resumes from.
- Before opening or updating a PR, run `bash scripts/check.sh --changed` (it already runs the full macOS Swift unit suite whenever macOS files change; reserve full `bash scripts/check.sh` for cross-cutting or release sweeps).
- When the orchestrator runs in T3 Code, the worker stops after opening the PR: the orchestrator watches checks with `watch_pull_request` and merges. Delegated children never watch PRs, and a long blocking wait can outlive a worker's command timeout. Otherwise wait for checks with `bash scripts/pr-ready.sh --wait --max-codex-rounds 2 <pr>` (default timeout 1800 s; exits 3 immediately when CI is green if Codex was not triggered on a subsequent push—comment `@codex review` or run local `codex review` instead of waiting idle). If it prints `base: behind main ... overlapping files`, run `git merge origin/main`, push, and wait again before calling the PR ready; after two Codex rounds, fix only reachable security, data-loss or crash issues and file the rest as issues.
- Your last line is: PR <full URL>, head <SHA>, checks <state>.

## Orchestrator notes

- One delegate task per PR, not one long task for a whole series. Long threads are where provider errors (HTTP 400) recur; a fresh task with a short brief that points at a brief file and the pushed branch recovers cleanly.
- If a worker dies, commit and push whatever is in its worktree before starting the replacement, and hand the replacement that worktree path and branch.
- `pr-ready.sh --wait` dispatches `ci.yml` itself when GitHub has started no CI run for the PR head after 240 s (`--ci-kick-after`), so a dropped push event no longer stalls the wait.
