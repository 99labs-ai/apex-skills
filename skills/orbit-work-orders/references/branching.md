# Branching & worktrees

Work maps onto git so a slice's work orders stay together and integrate
predictably. The model is **one umbrella branch per slice, one feature branch per
work order, and the flow work order → slice umbrella → main.**

## Branch naming (id-based, for control)

- **Slice umbrella:** `slice/<NN>-<slug>` — e.g. `slice/01-foundation`. Branched
  from `main`; it's the integration branch for everything in the slice.
- **Work-order feature branch:** `wo/<WO-id>-<slug>` — e.g.
  `wo/WO-001-scaffold-auth`. **The WO id is in the branch name on purpose**, so
  every branch, PR, and commit traces back to exactly one work order in
  `.orbit/`. Branched from the slice umbrella, not from `main`.

Keep the id exact and zero-padded (`wo/WO-007-…`) so branches sort and grep
cleanly and there's never ambiguity about which work order a branch belongs to.

## Integration flow — WO → umbrella → main

1. **Create the slice umbrella** from up-to-date `main`:
   `git switch main && git pull && git switch -c slice/<NN>-<slug>`
2. **Branch each work order off the umbrella:**
   `git switch slice/<NN>-<slug> && git switch -c wo/<WO-id>-<slug>`
3. **Build the work order**; when its Validation & Definition of Done passes,
   open a PR **into the slice umbrella** (not into main). Review and merge there.
4. **When the whole slice is done** — all its work orders merged and the slice's
   DoD holds (demoable, suite green) — PR the **umbrella into `main`**.
5. **Keep the umbrella fresh:** periodically merge/rebase `main` into it so the
   final merge to main is small and low-risk.

This keeps a slice's changes together so the slice integrates as one reviewable
unit, while every work order stays independently traceable by its id.

## Worktrees — propose when a slice has parallel work orders

When the work orders in a slice are **independent** (their `Depends on` lists
don't chain them), they can be built in parallel. Git worktrees give each one its
own working directory off the same repo, so parallel branches don't trample each
other's files or require constant stashing.

**Propose worktrees to the user when you detect parallel work orders in a slice —
don't set them up unilaterally.** If the user wants them:

```bash
# from the repo root, one worktree per parallel work order, branched off the umbrella
git worktree add ../<repo>-WO-007 -b wo/WO-007-<slug> slice/<NN>-<slug>
git worktree add ../<repo>-WO-008 -b wo/WO-008-<slug> slice/<NN>-<slug>
```

Each worktree is a separate folder checked out to that WO's branch, all sharing
one `.git`. When a work order is merged, remove its worktree:
`git worktree remove ../<repo>-WO-007`. If the user doesn't want worktrees, the
same branches work fine sequentially in the main working directory.

## Recording branches in the plan

Put the branch in each work order's **Branch** field (`wo/<WO-id>-<slug>` and the
umbrella it targets), and name the slice umbrella in the slice's summary, so the
executing agent knows exactly which branch to create and where it merges. You may
also note branches in `index.md`. The point is that the `.orbit/` plan and the
git history line up one-to-one through the work-order id.
