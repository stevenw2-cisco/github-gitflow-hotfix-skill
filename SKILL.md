---
name: github-gitflow-hotfix-skill
description: Manage GitHub hotfixes in Gitflow repositories — prove Gitflow, create or validate a production-based hotfix branch (hotfix/KEY-n_desc in Jira-tracked repos), then commit, push, and open hotfix PRs to production, development, and release branches. Use when the user asks for a Gitflow hotfix or hotfix PRs. Not for ordinary feature PRs (use pr-create) or repos that do not use Gitflow.
---

# Gitflow Hotfix

Use this workflow for Gitflow repositories when a production hotfix must be made from a hotfix branch and then proposed back to production, development, and any active release branches.

Git, attribution, and validation rules come from the `agent-policy` skill (`references/git.md`, `references/attribution.md`, `references/validation.md`). This skill adds the Gitflow-specific steps. Commits go through `git-commit`; PRs go through `pr-create`.

## Hard Gates

- First prove the repository uses Gitflow. If Gitflow cannot be determined, stop and ask the user.
- Do not assume Gitflow from a lone `develop` branch.
- Require a known production branch, usually `main` or `master`.
- Require a known development branch that differs from production, usually `develop`.
- Require hotfix branches to use `hotfix/<branchname>`. In Jira-tracked repositories (`github.com/cisco-sbg`), the name must be `hotfix/<KEY>-<number>_<description>` and match the branch regex in `agent-policy` → `references/git.md`, for example `hotfix/DISC-123_fix_timeout`. Ask for the Jira key; never invent one.
- Existing hotfix branches must be production-reachable and must not contain development-only history. If lineage is ambiguous or development-based, stop and ask the user.
- Commit, push, and create PRs only while the current branch is the hotfix branch.
- Worktrees and alternate checkouts follow `git-worktree-safety`.
- Never force push, and never push directly to `main`, `master`, `develop`, `release/*` or the resolved production, development or release branches, without explicit approval (`agent-policy` → `references/git.md`). A non-force push of the hotfix branch itself is a safe operation, made only after validation and the duck pass (step 6).
- If repo-local instructions conflict with the mandatory hotfix branch pattern, stop and ask the user.

## Audit Helper

Run the read-only helper before creating, switching to, committing on, or creating PRs from a hotfix branch:

```bash
scripts/gitflow_hotfix_audit.py --hotfix hotfix/<branchname>
```

Useful options:

```bash
scripts/gitflow_hotfix_audit.py --hotfix hotfix/<branchname> --remote origin --json
scripts/gitflow_hotfix_audit.py --hotfix hotfix/<branchname> --main main --develop develop
scripts/gitflow_hotfix_audit.py --hotfix hotfix/DISC-123_fix_timeout --require-jira
```

The helper enforces the Jira-keyed name automatically when the remote URL is under `github.com/cisco-sbg`. Pass `--require-jira` to enforce it for any other remote.

Exit codes:

| Code | Meaning |
| --- | --- |
| 0 | Gitflow was proven and the hotfix branch is either absent or has valid lineage. |
| 2 | Gitflow, production branch, or development branch could not be determined. |
| 3 | The hotfix branch name is invalid (including a missing Jira key when one is required). |
| 4 | Required git repository data could not be read. |
| 5 | The hotfix branch exists but does not satisfy production lineage. |

The helper does not fetch, create branches, check out branches, or edit files. If it warns that `FETCH_HEAD` is missing or stale, run `git fetch --prune origin` and rerun the audit before creating or tracking any hotfix branch.

## Workflow

1. Prepare repository context.
   - Confirm the worktree is clean before switching or creating branches:
     ```bash
     git status --short
     ```
   - If the checkout is dirty, stop and ask. If a separate worktree seems useful, follow `git-worktree-safety` before creating one.
   - Refresh remote refs when network access is available:
     ```bash
     git fetch --prune origin
     ```
   - Read repo-local rules first: `AGENTS.md`, `.github/copilot-instructions.md`, `CLAUDE.md`, `GEMINI.md`, `CONTRIBUTING.md`, and root README files when present.

2. Establish Gitflow.
   - Identify production as exactly one of `main` or `master`, unless the user supplies a repo-specific production branch.
   - Identify development from `origin/HEAD` when it differs from production, or from root README/CONTRIBUTING Gitflow wording plus a real development branch.
   - Treat README or CONTRIBUTING wording such as `gitflow`, `git flow`, `hotfix/`, or Gitflow-style release/hotfix process descriptions as Gitflow evidence.
   - Treat `--main` and `--develop` as branch overrides only. They do not prove Gitflow by themselves.
   - If signals are missing or mixed, stop and ask the user to confirm production and development branches.

3. Resolve the hotfix branch.
   - If the user gives only a suffix, use `hotfix/<suffix>`. In Jira-tracked repos the suffix must be `<KEY>-<number>_<description>`; if the key is missing, ask for it.
   - Run the audit helper for the final branch name.
   - If the branch exists locally, switch to it only from a clean worktree:
     ```bash
     git switch hotfix/<branchname>
     ```
   - If the branch exists only on the remote, create a local tracking branch only after the audit confirms lineage:
     ```bash
     git switch --track origin/hotfix/<branchname>
     ```
   - If the branch does not exist, create it from the production branch:
     ```bash
     git switch -c hotfix/<branchname> origin/main
     ```
     Replace `origin/main` with the proven production ref.

4. Apply the fix.
   - Make the minimum hotfix changes on the hotfix branch.
   - Follow `agent-policy` → `references/coding-standards.md`.
   - Validation runs in step 6, through `pr-create`.

5. Commit.
   - Reconfirm the current branch:
     ```bash
     git branch --show-current
     ```
   - If it is not the expected hotfix branch, stop.
   - Commit with the `git-commit` skill. It handles identity, the branch gate, hooks, and the `Co-Authored-By:` trailer.
   - Do not push yet: the first `pr-create` run pushes the branch after validation, the pre-PR review and the duck pass.

6. Create pull requests.
   - Ask the user to list release branches, or confirm that there are none.
   - Create PRs from the hotfix branch to:
     - production, such as `main` or `master`
     - development, such as `develop`
     - each user-specified release branch
   - Create each PR through the `pr-create` skill with the target as an explicit base, one per target, production first. It validates, runs the pre-PR review, pushes the hotfix branch, enforces the repository's PR template (wherever GitHub finds it), adds the attribution footer, and runs `steves-rubber-duck` on each PR body before pushing or creating it (its step 4.5).
   - Avoid repeating work across targets: a later `pr-create` run may reuse an earlier run's result only where its inputs are identical (same head SHA, and for base-dependent checks such as CI gate scoping, the pre-PR review, `helm-enforce` and `cloudsec-discovery-changelog-release`, the same base content). Rerun anything whose inputs differ, and say in each PR body which results were reused.
   - Tell `pr-create` that this workflow owns the Jira update. After the PRs open, or when a target fails, add one comment through `jira-access` listing every PR URL with its target branch and any blocked target, with the attribution footer and a `steves-rubber-duck` pass before posting. A later merge-forward PR gets a follow-up comment.
   - If `pr-create` is unavailable, run validation per `agent-policy` → `references/validation.md` and stop on failure, write the filled body non-interactively (never open `$EDITOR`), end it with the attribution footer, invoke `steves-rubber-duck` on it, then push the hotfix branch without force and create each PR with the resolved branch names:
     ```bash
     git push -u origin <hotfix-branch>
     gh pr create --base <production> --head <hotfix-branch> --title "<title>" --body-file <body-file>
     gh pr create --base <development> --head <hotfix-branch> --title "<title>" --body-file <body-file>
     gh pr create --base <release-branch> --head <hotfix-branch> --title "<title>" --body-file <body-file>
     ```
   - If the direct development PR conflicts, keep the production PR as the source of truth. After the production PR merges, create a separate merge-forward branch from development (named per `agent-policy` → `references/git.md`) that merges production back into development, then open that PR to development via `pr-create`.
   - Return every PR URL with its target branch. When the hotfix spans several repositories or DCs, group the URLs under a heading per repository or DC:
     ```markdown
     ## <repository or dc>
     <production pr url> <<-- main
     <development pr url> <<-- develop
     <release pr url> <<-- release/<name>
     ```
