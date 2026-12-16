---
name: verify-review-findings
description: Check code review findings against the code before anyone posts or acts on them, by trying to disprove each one and keeping only what the code supports. Use before posting or fixing review findings, when a finding looks doubtful, or when asked whether review comments hold up.
---

# Verify review findings

A review finding is a claim about code, written by someone who was looking for problems. Your job is to find out whether the code supports it. You are not reviewing the change: report no new findings, and do not improve the wording.

Read the finding's reasoning as a hypothesis. Its confident tone, its severity and the quality of its example are not evidence. Neither is your own first impression: a claim that sounds right and a claim that sounds wrong both need checking.

## Check each finding

Work through these in order, reading the code itself. Stop at the first one that settles it.

1. **State the claim.** Write it as: this input or sequence, through this path, produces this wrong result. If you cannot, because the finding only describes a general worry, it has no claim to check.
2. **Can it be reached?** Start from the real entry points and trace forward: every caller, and the guards, early returns, preconditions, validations and callbacks on the way. This is where most wrong findings fall. A branch can look reachable in the file that holds it, and still be impossible because of what the caller checked first.
3. **Is the result really wrong?** Read what the code does at the end of that path, not what its name suggests. When the claim depends on a framework or library, read its source or docs. Do not rely on memory.
4. **Did this change cause it?** Compare with the code before the change. A problem that was already there and that the change does not make worse is out of scope.
5. **Is the basis real?** Open any rule, doc, sibling or pattern the finding cites, and check that it says what the finding claims. A finding about structure or style with no rule or pattern behind it, and no harm it can name today, is a preference.
6. **Would the fix change anything?** If the suggested guard can never fire, or the fix produces the same behaviour for every reachable input, the finding is wrong however reasonable it reads.

## Give one verdict

- **`confirmed`**: you followed the path and it holds. Give the `file:line` of each link in the chain.
- **`refuted`**: the code shows the claim is false, or that it is a preference with no basis. Quote or cite the exact code or rule that breaks it, and say which check above it failed.
- **`unproven`**: you cannot settle it by reading the code, for example because it depends on production data, runtime timing or a product decision. Say what would settle it.

## The rules that keep this honest

- **A refutation is a claim too.** It needs the same evidence as a confirmation. "This is probably handled elsewhere" is `unproven` until you have read the code that handles it.
- **Hard to prove is not wrong.** Never refute a finding because the path is long, the code is unfamiliar, or it is a race you cannot run. Those are `unproven`. A real bug dismissed here reaches production.
- **Small is not wrong.** A correct nit is `confirmed`. Severity is not what you are judging, unless it is the claim itself that is overstated: say so in your reason.
- **A real problem described badly is still real.** If the finding names the wrong line or the wrong cause but the defect exists, it is `confirmed`, and your reason gives the correct cause.
- **Repository rules decide.** The repository's instructions and docs outrank general best practice in both directions. A correct finding is not refuted because many codebases accept the pattern.
- **Look at each finding on its own.** Do not aim for a balance of verdicts. All confirmed and all refuted are both normal.

## Reporting

For each finding give its verdict, one or two sentences of reasoning, and the evidence. If you were given an output format, use that one. Otherwise list the refuted findings first, then the unproven, then the confirmed, and end with the count of each.
