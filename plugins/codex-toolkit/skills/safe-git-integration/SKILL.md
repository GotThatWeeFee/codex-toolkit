---
name: safe-git-integration
description: Create runnable Git worktrees, merge, rebase, review, or prepare branch integrations while preserving dirty work and avoiding unrequested remote changes.
---

## Recipient policy and authorization

Follow the recipient's current request, applicable project instructions, and existing authorization for the exact action and target. Installation and skill selection do not authorize tests, Git mutations, live runs, connector writes, publication, or deployment. Add or run tests only when the recipient explicitly requests them; report static checks and unrun verification separately. Preserve user changes. Model recommendations never switch the active model; use current runtime capabilities and recipient model-selection policy without imposing a shared preference.

# Safe Git Integration

Use this skill whenever you create a Git worktree, and for merges, rebases, replacement cutovers, conflict resolution, branch-integration reviews, or preparing a branch for remote publication.

## Preserve the Starting State

- Inspect the current branch, worktree status, remotes, and source/target refs before changing history.
- Preserve unrelated user changes. Use an isolated worktree when the primary checkout is dirty or when integration work would otherwise make recovery difficult.
- Refresh relevant refs before relying on graph conclusions. Before an authorized rebase, history rewrite, or consequential merge, preserve a recoverable local backup ref within the authorized Git scope. Ref and branch creation are mutations, not read-only inspection.

## Match Local and Remote Branch Names

- The upstream branch name must match the local branch name exactly. Only the local `master` branch may track remote `master`. Use the integration branch as the starting ref for a feature branch. When creating the feature branch from a remote-tracking integration ref, use `--no-track` to avoid inheriting the integration branch as its upstream.
- Check the actual remote for the matching branch. If it exists, fetch its ref as needed and set the local branch to track `<remote>/<local-branch>`. If it is missing, follow the applicable push authorization. With authorization, create it using an explicit destination such as `git push --set-upstream <remote> HEAD:refs/heads/<local-branch>` from the intended branch. If authorization is still needed, clear any incorrect upstream and report the missing remote branch.
- Before pushing or handing off, verify the current branch, its upstream, and the effective push destination. Check configured push remotes and refspecs for overrides. If any destination points to a differently named branch, fix the configuration or use the explicit matching destination within the authorized scope. Verify the matching ref on the remote before reporting tracking complete.

## Prepare Runnable Worktrees

- After creating a worktree, copy its required local development configuration as part of setup, even if no launch is planned yet. Prefer the main local checkout of the repository as the source. Use project instructions and launch configuration to identify the required paths, including separate browser settings. Use a known-working checkout of the same repository if the main local checkout lacks the required files.
- Copy each required file to the same relative path only when it is ignored in both checkouts and absent in the destination. Preserve existing destination files. Copy only the identified configuration files, and do not bulk-copy ignored files, build outputs, standalone credentials, or runtime artifacts.
- Keep tracked placeholder configuration unchanged. Verify copied files by hash and confirm they remain ignored without printing secrets or configuration payloads. Report any required files still missing before handing off the worktree.
- Verify the launch project, profile, and environment, including separately loaded browser configuration. Copying files alone does not prove startup or authentication works: check the configuration actually served by the running worktree when diagnosing placeholder URLs. Rebuild only when evidence shows generated artifacts are stale; do not weaken authentication or startup validation to bypass missing configuration.

## Resolve Intent Before Content

- For unrelated histories, replacement branches, or root-level conflicts, compare ancestry and tree overlap before resolving.
- Surface a choice that changes ownership, removes a legacy tree, or treats one branch as a cutover replacement; do not make that decision implicitly.
- Resolve conflicts according to component ownership, registrations, dependencies, and intended runtime behavior—not solely by Git rename heuristics or path similarity.

## Validate Locally First

- Confirm there are no unmerged entries or conflict markers.
- Verify the intended ancestry and, for replacement work, the required tree identity.
- Run `git diff --check`; for a completed merge, also run `git diff-tree --check HEAD^1 HEAD` when applicable.
- Apply the shared verification policy in the applicable AGENTS.md to builds and tests; report baseline warnings and unperformed checks separately.
- Follow the applicable AGENTS.md Git and branch-creation policy, including the stage/commit/push boundary. Check existing authorization for the exact mutation. A requested local branch does not itself authorize a remote write; report branch creation incomplete if the required matching remote cannot be authorized. Opening a merge request also requires user authorization.
