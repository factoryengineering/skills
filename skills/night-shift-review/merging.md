# Ordering the merges

The person merges. Your part is an order in which every merge leaves the next one ready, and the steps between merges that keep it so.

## The order

**A chain merges bottom-up.** Closing keywords close an issue only when the pull request merges into the default branch, so an upper layer merged into the branch below it closes nothing, and its issue stays open and labelled. Merging bottom-up puts every layer onto the default branch in turn.

**A registered stack merges as one operation**, bottom-up, through the host's own stack merge. Recommend it as one item, and name the layers in it. If only some layers are ready, recommend merging up to the highest ready layer and say which stay open.

**Unless a layer's base is stale**, meaning its `base.sha` is not its lower layer's current head. A one-shot stack merge is safe only when each layer's CI ran on top of the lower layer's current head. A lower layer often gains a commit in its review round after the upper layer was cut from it, and then the upper layer's green CI tested a tree that no longer exists, and nobody has built the combined tree. Before recommending the stack as one item, read each upper layer's pull request individually and compare its `base.sha` with the current head SHA of the layer below it. A list response is not enough.

- **Every layer's base matches its lower layer's head:** recommend the stack merge as one item, as above.
- **Any layer's base differs from its lower layer's head**, whether older or diverged: recommend merging layer by layer, bottom-up, through the lowest stale layer, with *After each merge* steps 0 and 3 to 5 before each next merge. Merging the layer below on its own makes the host rebase the stale layer on the server, and the `synchronize` that fires runs CI on the combined tree before anyone merges it. Once the lowest stale layer has merged, run this check again on the layers left: they may merge as one item only if every base now matches. Say in the report which layer is stale, the two SHAs that differ, and that this is why the merge is split.

**A stack merged layer by layer can need one merge commit per layer.** Each merge makes the host rebase the next layer up, and any layer above that one which merged its old head in now carries commits the rebase rewrote. *The layer above a restacked one*, below, says how to find it and fix it before the next merge. When an upper layer of the stack merged a lower layer's head in, say in the report that this can happen at each step, so the person expects a push between merges and approves it with the plan.

**An unregistered chain merges one layer at a time**, bottom first, with *After each merge* below between each.

**Independent pull requests that share no files merge in any order.** Put them first, because nothing after them depends on them.

**Independent pull requests that touch the same files conflict in whichever order they go.** Order them so that the one other issues' **Depends on** lines name goes first. Where none does, put the smaller diff first, because the larger one is more likely to absorb a conflict without a change of meaning. Say in the report which ones overlap, so the person expects the conflict.

**A pull request whose verdict is not Merge stays out of the order**, and so does every layer above it in its chain. Name what it is waiting for.

## After each merge

Do these before the person merges the next pull request. Each one is cheap, and skipping one is how a green pull request merges red.

**What the host does on its own depends on whether the chain is a registered stack.** Read that from the hosting API, never from the pull request body, which may not say. The repository's stack list (`GET repos/<owner>/<repo>/stacks`), which needs only read access, is the test: a chain is registered when one stack there lists both the merged pull request and the next layer up. The timeline's `added_to_stack` event says only that a pull request joined a stack once, and it stays after the pull request leaves, so it never decides the path. The worker's `register-stack.sh` is not installed beside this skill, so do not reach for it.

- **A registered stack restacks itself.** When a lower layer merges, the host retargets the next layer up to the default branch and rebases its branch onto it on the server, whichever merge method was used and whether or not the lower branch was deleted. The force push fires `synchronize`, so CI runs on the rebased head from the pull request's own event. Nothing needs pushing. Your part is to confirm it happened: step 0, then steps 3 to 5.
- **An unregistered chain does not.** A host retargets an upper pull request on its own only when the lower branch is deleted, and it never rebases one. Do steps 1 to 5.

0. **Confirm the host's restack**, for a registered stack. Read the next layer's base individually, and its timeline (`issues/<number>/timeline`) to the last page: it is paginated, and the two events come late in a long one, so a first page alone can show them missing. The base must be the default branch, and the timeline must show `automatic_base_change_succeeded` followed by `head_ref_force_pushed`, both after the merge. Passing CI, a clean `mergeable` and a closed issue do not show this: a retarget without the rewrite, or someone else's push, satisfies all three. If either event is missing, or the timeline shows the base change failed, the host did not restack the layer. When the layer was stranded before this merge, as *The layer above a restacked one*, below, tests it from git, that section names the cause and the fix. Otherwise, stop there and report it. Steps 1 and 2 would then be writes the person has not approved, because approving the merge plan for a registered stack approved no push, so ask before doing them.
1. **Retarget the next layer up to the default branch**, for an unregistered chain whose host has not already done it. Read that pull request's base individually. With the lower branch kept, the upper one still targets it, and merging it then lands nothing on the default branch and closes nothing.
2. **Bring the default branch into that layer**, for an unregistered chain. Merge `origin/<default>` into the layer's branch and push. Use a merge, not a rebase: a squash or rebase merge wrote new commits, so the upper branch still carries the old ones, and merging resolves them without rewriting the branch. Where the host retargeted the layer to the default branch on its own, this step is still needed.
3. **Confirm CI ran on the new head by its `event`.** Read the pull request's head individually, then the run of the `## CI workflow` file for the branch, and match its `head_sha`. For a registered stack, the head is the host's rebased commit, not the one the review read. For an unregistered chain, a retarget alone fires `edited`, which the usual `opened`, `synchronize` and `reopened` triggers do not include, so only the push in step 2 brings a run.
4. **Re-read each remaining pull request individually for `mergeable`.** A merge can make any later one conflict. A list response does not carry the field, so a list read cannot tell you. For a registered stack, check the layer above the restacked one as *The layer above a restacked one*, below, says, before the next merge.
5. **Confirm the merged pull request's issue closed.** If it did not, its closing keyword did not fire, usually because it merged into a branch that is not the default. Report it, and leave the issue for the person to close. Either way, record the merge with `observeMerge`, so the pull request leaves `currentVerdicts`.

Steps 1 and 2 are phase 2 writes, so do them only once the person has approved the merge plan. A push to a worker branch takes the liveness check and the claim in *Modify a pull request*, in `SKILL.md`, like any other.

### The layer above a restacked one

**A host's restack strands any layer above it that merged the old head in.** The worker and *Modify a pull request* bring a lower layer's changes into an upper one with a merge, so an upper branch holds the lower layer's commits by their SHAs. When a merge makes the host rebase the next layer up, that layer gets new commits with new SHAs, and the layer above it still holds the old ones. It now diverges from its own base: the host reads its diff as the old commits re-applied over their rewritten copies, so it can conflict at once. When the restacked layer merges in turn, the host retargets the stranded layer and does not rebase it. Its timeline then shows `automatic_base_change_succeeded` with no `head_ref_force_pushed`, which is step 0's missing event.

**Check it after each restack, before the next merge.** Take the restacked layer's head as the review read it before the merge, its old head. After `git fetch origin`, test the layer above it from git: it is **stranded** when `git merge-base --is-ancestor <old head> origin/<upper branch>` exits 0 and the restacked layer's new head is not an ancestor of it. A stranded layer carries the old commits beside their rewritten copies, so it can conflict now or when the layer below it merges, and the host's restack of it then fails. Run the test whatever the layer's state: a stranded layer is not always `dirty` yet, and the merge below costs one push now where it would otherwise cost a failed restack later.

**`dirty` is a reason to look, not the diagnosis.** Read the layer above individually for `mergeable_state`. A `dirty` layer that the test shows stranded takes the fix below. A `dirty` layer that is not stranded conflicts with its base for some other reason, which this fix will not resolve: report it and stop, as *When a merge goes wrong* says.

**The fix is a merge of the restacked layer's new head into the layer above.** Check out the upper branch afresh, merge `origin/<restacked branch>` into it, and where the two conflict, keep the upper layer's own changes. Its side already holds the lower layer's text, as it merged it, with its own added. Before pushing, read `git diff origin/<restacked branch> HEAD`: it must show the upper layer's own changes and nothing else, so nothing of the lower layer was lost or reverted in the resolution. Then push and confirm CI by `event`, as step 3 says. Done before the next merge, it lets the host's later restack of that layer succeed.

This is a push to a worker branch, so it takes *Modify a pull request* in `SKILL.md` in full: the liveness check, the claim, the verification commands green, and the comment saying what was merged and why. It is a phase 2 write the person approves. Step 0 says that approving a merge plan for a registered stack approves no push, so this one is approved only where the report named it, as *The order* says, and the person approved it there. Otherwise ask first. A conflict where the upper layer's own changes cannot be told from the lower layer's is not this case: report it and stop, as *When a merge goes wrong* says.

**A host's restack rewrites the upper branch.** Every commit on it has a new SHA, so a checkout made before the merge can no longer push to it. Before any later change to that layer, fetch and check out the branch afresh rather than pulling into an old checkout. **A head that moved without a push of yours is a possible live session until its timeline shows otherwise.** Read it as the host's restack only when step 0 holds and the `head_ref_force_pushed` event names the commit that is the head now. Anything else, including a later push, takes the liveness check in *Modify a pull request*, in `SKILL.md`, and you push nothing until that check clears.

**A restack does not end a `finished` claim's cover.** A head the host's restack moved, as step 0 confirms it, is not a new push, so a `finished` claim that named the head before the restack still covers it, as *What a finished claim covers* in `night-shift-worker`'s `SKILL.md` says. That section and this one apply the same test.

## When a merge goes wrong

A conflict, a red check after a restack, or a merge that closed the wrong issue stops the plan at that point. Report what happened and what is still unmerged, and let the person decide whether the rest goes ahead.
