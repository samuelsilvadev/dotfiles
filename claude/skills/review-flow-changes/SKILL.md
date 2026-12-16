---
name: review-flow-changes
description: Review a change by following each changed method, callback, job or query through its real callers, end to end, to find bugs in the order of steps, retries after a partial failure, duplicate or concurrent runs, and records that change between steps. Use when reviewing a PR or branch for flow bugs a line-by-line read misses, when asked how a change behaves across its callers, or before merging work that touches jobs, callbacks, syncs or webhooks.
---

# Review flow changes

A line-by-line review reads the diff. The bugs this skill looks for usually sit outside it: in the order of steps across callers, in what is already saved when a step fails, and in what happens when the same work runs twice. Follow how the changed code is actually called and find what breaks along the way.

This is not a style, naming, test or convention review. Leave those to other reviews and report only broken paths.

## How to work

1. **List the behaviour the change adds or alters**: methods, callbacks, jobs, queries, scopes, webhooks. Skip renames, moves and tests.
2. **Find every caller**, up to an entry point: a controller action, a job, a webhook, a scheduled task, a one-off script. Search for the method name, the job class, the callback and any dynamic dispatch. Include callers the change did not touch: they are the ones nobody re-read.
3. **Walk each path in order**, across files, including the change's other edits on that path. Note what each step reads and what it writes (rows, caches, cursors, timestamps, flags, messages sent, jobs enqueued).
4. **At each step, ask:**
   - **Order:** does an earlier step change data a later step relies on (a record re-keyed, an id resolved, a flag set, a contact merged)?
   - **Failure halfway:** if the work fails after this step, what is already saved (digests, timestamps, cursors, flags, emails or webhooks sent), and does a retry finish the work or skip it because the saved marker says it is done?
   - **Repeats and concurrency:** the same event delivered twice, a job retried, two workers at once: duplicates, lost updates, unique-index errors, double sends?
   - **Records that change underneath:** deleted, merged, converted, reassigned or re-synced between steps, or between one run and the next.
   - **Guards and early returns:** does a new branch skip a step that used to always run, or let a caller through that a guard used to stop?
   - **Transactions and callbacks:** work enqueued or sent before the commit, a rollback that leaves an external side effect behind, a callback that also fires on another path.
5. **Check what the change relies on**, not only what it does: if it assumes a column is set, a record exists or a job ran first, find the path where that is not true.

## What counts as a finding

Report a finding only when you can name the path: the entry point, the steps in order, and the wrong result, with the `file:line` of each step. "This might race" or "consider idempotency" without a path is not a finding.

Give each one:

- a short title saying what goes wrong ("Retry after a failed send skips the digest");
- the path as numbered steps from the entry point;
- one concrete case: the input or sequence of events and the wrong result;
- the smallest fix you can see, in one or two sentences.

If every path holds up, say so plainly and list the paths you traced, so a reader knows what was covered. A clean trace is a good outcome; do not invent findings to look thorough.

## Reporting

If you were given an output format, use that one. Otherwise list the findings most severe first, then the paths you traced that hold up, one line each.
