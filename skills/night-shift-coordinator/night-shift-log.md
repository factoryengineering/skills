# Reading and recording a sweep in the Night Shift Log

A run that leaves no trace teaches nothing, and a run that reads no trace repeats. The host keeps the artifacts — a pull request, a comment, a label — but not the judgments: what you considered and passed over, why you ordered the work as you did, what a verdict rested on. Those die with the container unless you record them, and they help nobody unless the next run reads them.

The log is a Jinaga application reached through the Factual MCP server. Open a console, run `applications`, and open the one whose routing matches. That console is yours to close, and *Close the console, on every exit path* below says when and why. **Its manifest carries the full action catalog with argument guidance, so run `describe <action>` there rather than trusting an argument list in this file.**

This file is mechanics. The log is not an epilogue: you open it before the claim check and read it before you sequence.

## The whole shape, for orientation

You perform steps 1 to 5. The worker performs 6, in its own session, after yours has ended. A person performs 7 in the morning, through `night-shift-review`.

1. **`practicesForAdministrator`** — the entry point, before the claim check. Find the repository whose current name matches the one you are sweeping and take its reference, and take the practice's reference too.
2. **`startNightlySweep`** — once per repository, for every repository in one step, before any repository's queue is listed, any other branch is read or any claim is checked. The one read before it is the default branch's head SHA, which it takes as `headCommit`. *Start every sweep before you read* and *File the sweep under tonight's night*, below, say why and what to pass.
3. **The corrections view, and the previous sweep's considerations** by way of the sweeps view, before you sequence.
4. **`considerIssue`**, then exactly one finding action, matching what the claim check turned up.
5. **`dispatchWork` or `skipIssue`.** Creating the fact *is* the decision; there is no decision value to set.
6. `openPullRequest`, `raiseQuestion`, or `findNoChange`. *(worker)*
7. `answerQuestion`, or `correctVerdict`. *(a person, in the morning review)*

## Setup is not your job, and calling it is destructive

If no practice exists, or no repository in it matches the one you are sweeping, **stop and say so.** Creating a practice and registering a repository are one-time setup owned by `night-shift-setup`, and calling either speculatively mints a duplicate that splits the history across two records nothing joins.

More than one match is also a stop. Two practices, or two repositories carrying one name, mean an earlier setup ran twice, and guessing which to use writes this sweep into whichever you picked.

## Start every sweep before you read

**A sweep's `startedAt` bounds the reads it records.** `startNightlySweep` stamps the sweep with the moment it is called, and that stamp is the record's claim about when its view of the queue was taken. The morning review relies on it: `night-shift-review`'s *Tying an artifact to its dispatch* credits a pull request or a question to a dispatch only when the artifact's `created_at`, or the question's time, is later than the dispatch's sweep's `startedAt`. A read taken before `startedAt` makes the record claim a fresher view than the run had, and an artifact created in the gap sits in no read the record admits to.

So nothing in a repository is read before that repository's sweep has started: not its labelled issues, not its branches, not its claims. **The one exception is the default branch's head SHA**, which `startNightlySweep` takes as `headCommit` and so must be read before it. Read it from the hosting API immediately before the call, and read nothing else with it. It records where the sweep started from, not what was in the queue, and nothing in the review ties an artifact to it. Phase 2's cut wants every queue in hand, and that is no reason to read early. Start every repository's sweep in one step, after you have read the instant for `nightOf` and before you list any queue, and the cut has every queue without breaking the order.

## File the sweep under tonight's night

**Read the instant your run began once, before the first `startNightlySweep`, and pass that same value as `nightOf` for every repository.** The log files each sweep under a **Night**, one per practice per UTC date, and the morning review starts from the night rather than from every sweep ever recorded. A run that read the clock afresh for each repository would split itself across two nights whenever it crossed midnight UTC, and the review reading one of them would see half the run.

Write the instant with its offset, such as `2026-11-09T04:10:00Z`. A date-time with no offset names a different instant in every time zone, and the log refuses it.

**Never fall back to `startSweep`.** It still exists, so that a copy of this skill installed before the Night existed keeps recording, but a sweep it starts belongs to no night and is invisible to the morning review. If `startNightlySweep` is not in the log, the log predates the upgrade in `night-shift-setup`'s `creating-the-log.md`: stop before sweeping and say so, as you would for a missing practice. A night the review cannot see is worse than a night that did not run, because a person reads the second as a miss and the first as a quiet night.

## The branch on a dispatch is a glob

`dispatchWork` takes a branch argument, and you cannot know the branch, because its slug is the worker's to choose. Write the pattern the worker's branch will match:

```
claude/issue-<N>-*
```

This is deliberate and the worker knows to expect it. **The log records no actual branch at all** — `PullRequestOpened` carries a number, a summary and a time, and no branch — so this glob is the only branch the log holds. What ties a dispatch to the work that came of it is the pull request number.

## Two console forms that cost a retry each

**A `call` yields a frame of named bindings, so it cannot be bound to one name.** Destructure what you need:

```
let { $sweep as $sweepA } = call startSweep($repository, $headCommit)
```

`let $sweepA = call startSweep(...)` is a parse error, not a runtime one, so it takes the whole batch with it.

**Every variable carries `$`,** including the bound name and a specification's own variables. One statement per line; `;` only joins two on one line. A view that reads like it takes no argument may still take one, so `describe` it rather than calling it bare.

## Close the console, on every exit path

**`close_console` is the last log step of every run, including a run that stops early.** Every routine in a practice runs as one identity, and the server lets that identity hold 16 consoles that hold work: unpublished definitions or manifest edits, or staged facts, which is the `dirty` flag `list_consoles` reports. A console holding nothing takes no slot, whether it is bound or not. So a run that stops with staged facts it never committed, inside a `begin` or after a batch cut short, keeps a slot the next run needs, until the server's retention period closes the console and discards its working copy. The server's own `create_console` description states both periods. Closing the console is what gives the slot back, and it also discards anything the run staged and never meant to keep.

**The paths that leak are the ones that stop early**, because the close sits at the bottom of a procedure they never reach. A stop because no practice or no repository matches, a stop because two do, a dry run that dispatches nothing, a sweep cut short by a failed fire. Close the console on each of them.

**A refused `create_console` means 16 consoles hold work, and none of them is yours.** `console_limit` comes back with a `candidates` list naming those consoles, each with its binding, its `dirty` flag and its staged-fact count. Every one belongs to a session that is not yours. Running a batch in one would commit or publish its work under cover of your own, and closing one would discard it. **So work in none of them and close none of them**, and the same holds for a console you find through `list_consoles`.

**A pool full of work is not an outage, and it does not block the run.** Do the hosting-platform work, and report the run unrecorded, naming a full console pool as the reason and listing the candidates the refusal named, so a person can see which sessions hold the slots. The two read alike in a report and have different remedies: a full pool was caused by earlier runs that stopped while holding staged facts or unpublished edits, and an outage belongs to whoever owns the connector.

## When the log is unreachable

**Unreachable means the server cannot be reached at all**, and it has exactly two shapes: its tools are absent from the session, or its connector reports that it needs authorization. A `console_limit` refusal is neither, because the server answered; a full pool is the section above.

**Do the hosting-platform work anyway.** A missing log entry is a gap; a blocked run is a worse one.

**Then raise it where a person will see it the same day.** Send a push notification as well as saying it in your final report. A scheduled routine's final report lives in a session transcript that nobody reads by default, which is how a connector that had lost its authorization cost two consecutive unrecorded nights before anyone noticed. The notification names the repository, this session, and that the run is unrecorded.

**Send it before your first dispatch, not at the end.** An unrecorded `Dispatch` cannot be resolved by anything that later looks one up, so every worker you fire past this point stops for a reason its own transcript cannot explain, and each one reads as a separate mystery to whoever opens it. A reader who checks the log for the sweep finds none and concludes the issue was never dispatched. The notification is what joins them, and it is worth nothing after the night is over.

**Then send a second one when the sweep ends, listing every dispatch you fired while unrecorded**, each with its issue number and the session id the fire returned. Your final report carries that same list. It is the only record those dispatches have, and it is what lets a person record them afterwards or re-fire them. A push notification is one short line, so where the pairs will not fit in one, **send several rather than dropping the ids**, numbered `1/3`, `2/3` so a batch that arrives incomplete is visible as incomplete. An outage is rare by construction, and a handful of notifications on such a night costs less than a person who cannot re-fire without first finding a transcript.

**If you have no push-notification tool, the job that runs you raises the outage instead.** A coordinator run as a scheduled job outside a Claude session has no such tool. Its job checks the log before you start: if the log is unreachable, it opens an issue before you run and fails when you finish (`night-shift-setup` describes this). Your part is the report, which the job publishes where a person reads it. Open it by saying the run is unrecorded, and list every dispatch you fired while unrecorded, each with its issue number and session id. Do not spend the run looking for a tool you were not given.

## Rules about what goes in

- **Record what you skipped, not just what you dispatched.** A skip with its reason is the evidence the claim rule is working, and it is the only record that an issue was looked at at all.
- **Never record availability.** The hosting platform is the queue and the only authority on what is currently ready. The log holds what was observed and decided, and when. Storing "this issue is available" would create a second source of truth that can go stale, which is the exact failure the claim rule exists to catch.
- **Write a rationale you can support.** A rationale is your own account, so quote a rule only after reading it, and name the file it comes from. A confident paraphrase of a rule that does not exist reads as evidence to every later run. The figures in it follow *Write figures you read*, below.
- **A sweep owes nothing to a later sweep beyond its records.** Do not leave tasks for the next run, and do not take up one a previous run left. A finding that needs follow-up goes in your report, for the person who runs `night-shift-review` in the morning. A finding that shows the protocol is wrong goes in a correction, and a correction settles a question rather than opening one.
- **If the server is unreachable, do the hosting-platform work anyway**, and raise the outage the same day rather than only in your final report. *When the log is unreachable* above says what counts as unreachable and what raising it takes.

## Write figures you read

A rationale is the permanent record of why an issue was dispatched or skipped, and every later sweep reads it for reasoning. A figure in it that the run never read, such as a SHA retyped from memory or a count estimated before the listing came back, reads as evidence to all of them. Correcting one costs a `Correction` that every later sweep then reads before sequencing, and corrections exist to teach the night something, not to fix transcription.

1. **Write each rationale after the reads it reports, never before.** Compose it from this run's tool output, not from what a read is expected to return.
2. **Copy, never retype.** Copy a SHA, a pull request number, a timestamp or a label from the response that returned it. Write a SHA in full or as its first 8 characters, never a length in between.
3. **Leave out a figure the decision does not turn on.** "A complete listing holds no `claude/issue-N-*` branch" says everything a branch count would, and it cannot be wrong by four. State a count only when the verdict depends on it, and then name the call that produced it.
4. **Name the evidence, not its size.** Say which artifact settled the verdict, such as a pull request's number and state or the head SHA it was read at, so a later run can check it with one read.
5. **Read the rationale back before recording it.** Check every figure in it against the output it came from. A figure you cannot check comes out. Do not estimate it.
