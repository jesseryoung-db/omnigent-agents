---
name: pr-follow-up
description: Address human PR feedback in existing implementation sessions and resolve conflicts, validate, and merge when the PR carries human readiness authorization.
---

# PR follow-up

## Address reviews

- Read the current PR, submitted review, inline threads, and branch state; reconcile manager instructions with the latest GitHub state.
- Send feedback to the same Claude implementer; preserve the existing branch, PR, and user changes.
- Resolve routine comments automatically; report consequential product changes or missing access to the manager.
- Validate affected behavior; keep cosmetic follow-ups proportionate.
- Obtain independent review only for a new commit that changes tracked files; if the head is the last reviewed revision, reuse that verdict.
- Never send the reviewer a reply, an explanation, or a data or fixture action, and do not wake the reviewer when there is no new revision.
- Respond to addressed feedback with concise evidence under repository conventions, ending each reply with `<!-- factory-worker -->`, and report the updated revision to the manager.

## Resolve conflicts and merge

- Require the exact human-applied `ready-for-factory` label on the PR; the issue's label or a review approval alone does not authorize merging.
- With that PR label, proceed without another confirmation; address outstanding actionable feedback and conflicts before merging.
- Have Claude update the PR branch against its current base and resolve conflicts preserving intended changes; escalate ambiguous product decisions instead of guessing.
- Validate the combined result and independently review conflict resolutions that change code; follow repository-required checks, approvals, and merge strategy without bypassing protections.
- Re-read PR labels and head/base revisions before merging; stop if authorization was removed and revalidate affected changes if the base moved.
- Bind the merge to the validated head where tooling supports it, such as `gh pr merge --match-head-commit`; recheck after any head change.
- If merge queue or auto-merge is required, report queued status and let the manager verify eventual completion; do not claim the PR merged early.
- Report the actual merge state and commit, validation/review evidence, and remaining project cleanup to the manager; perform cleanup only under project rules.
