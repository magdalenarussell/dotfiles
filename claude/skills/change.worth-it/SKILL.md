---
name: change.worth-it
description: Decide whether a proposed change is worth making before making it. Use whenever a change to an existing working component is proposed — a rewrite, a redesign, a swap of approach, or a "while we're here" improvement — especially to training, convergence, data handling, or evaluation machinery. Also use when the same component is about to be changed again.
---

A gate, not a review. It runs **before** implementation and ends in one of three
verdicts: do it now, defer it to an issue, or drop it.

The failure mode this exists to catch is not bad changes. It's *plausible* changes —
each one defensible on its own, which together consume a project without moving it.
A change that makes the code better and the result no closer is a loss.

Be blunt. The default verdict is **defer**, and the burden of proof is on the change.

## 1. State the change in one sentence

Plain English, no identifiers. If it can't be stated in one sentence, it's several
changes — split them and run each separately. A bundled change always passes, because
the one good part carries the rest.

## 2. Check the ledger first

```sh
ls temp_notes/change-ledger/ 2>/dev/null
cat temp_notes/change-ledger/<component>.md 2>/dev/null
git log --oneline --since="6 months ago" -- <paths the change would touch>
```

Count how many times this component has already been reworked. Churn is the single
strongest signal available, and it is the one that's invisible in the moment.

- **Third or later rework of the same component** → say so explicitly, with the dates
  and the stated reason each previous time. Then ask the question that matters: did
  the earlier changes deliver what they promised? If the ledger says "this will fix
  the plateau" three times and the plateau is still there, the problem is not in that
  component and a fourth change won't find it either. Verdict leans **drop**.
- **Reverting or re-litigating a decision made in a previous round** → stop. Surface
  the original reasoning before anything else.

## 3. The five questions

Answer each concretely. "Probably" and "it would be cleaner" are failures, not answers.

1. **What observation prompted this?** A specific failure, a number, a diagnostic plot
   — or a feeling that the current approach is inelegant? Name the evidence. If the
   honest answer is "no new evidence, I just thought of a better way," that is a strong
   drop signal on its own.
2. **Is the problem diagnosed or suspected?** A change aimed at a suspected cause is a
   guess wearing an implementation. If undiagnosed, the correct next action is almost
   always a diagnostic — a plot, an ablation, a logged quantity — not a redesign. Say
   what that diagnostic is.
3. **What breaks if nothing changes?** Describe the concrete consequence for the actual
   goal — the result, the figure, the claim. If the answer is "nothing breaks, it's
   just not ideal," defer.
4. **What result would tell you afterwards that this was right?** State the criterion
   *before* implementing, as a number or a comparison you'd actually run. If no such
   criterion can be stated, the change can never be evaluated, only re-litigated later
   — which is exactly how a component gets rewritten ten times. No criterion, no change.
5. **What does it cost?** Implementation, yes, but also: re-running completed
   experiments, invalidating saved results or checkpoints, downstream code, and the
   days of attention it takes off the actual question. Count the re-runs explicitly —
   they are usually the real cost and usually the forgotten one.

## 4. Perfectionist checks

Flag any that apply. Each is a reason to downgrade the verdict, and all of them feel
like good engineering from the inside:

- The change improves the code's design without changing any output.
- It's prompted by reading the code rather than by a result.
- It generalizes for a case that isn't needed yet.
- It's bundled onto an unrelated task that's already in flight.
- It's the Nth attempt to make something "principled" that already works.
- It would be invisible in the paper, the figure, or the decision this project exists
  to support.

The counterweight — reasons a change genuinely is worth it: it unblocks something that
can't proceed otherwise, it fixes a result that is wrong (not merely imperfect), it
removes duplication that's already caused an inconsistency, or it makes a currently
impossible experiment possible.

## 5. Verdict

One short block, no essay:

```
Change:    <one sentence>
Prior reworks: <n> (<dates / reasons, or "first">)
Evidence:  <what prompted it, or "none — design intuition">
Success criterion: <what would prove it worked, or "none statable">
Cost:      <implementation + re-runs + invalidated work>
Verdict:   DO NOW | DEFER | DROP
Because:   <one sentence>
```

- **DO NOW** — diagnosed problem, blocks real progress, testable criterion stated.
  Hand off to `task.start`.
- **DEFER** — real but not blocking. Offer to draft an issue so it stops occupying
  attention. Then return to what was interrupted.
- **DROP** — no evidence, no criterion, or churn on an already-reworked component.
  Say so plainly and name what to do instead (usually the diagnostic from question 2).

If I push back on a DEFER or DROP, that's my call to make — record the decision in the
ledger with my reasoning and proceed. Don't argue twice.

## 6. Record it

Append to `temp_notes/change-ledger/<component>.md` for every verdict, including the
dropped ones — the dropped ones are what make the pattern visible later:

```
## <YYYY-MM-DD> — <one-sentence change>
Verdict: <DO NOW | DEFER | DROP>
Evidence: <what prompted it>
Success criterion: <what would prove it worked>
Outcome: (filled in later)
```

When a DO NOW change has been implemented and run, come back and fill in **Outcome**
against the criterion recorded here — plainly, including "criterion not met." A ledger
of unverified changes is just a diary. The one with outcomes in it is what makes the
next verdict honest.
