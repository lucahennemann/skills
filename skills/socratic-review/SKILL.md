---
name: "socratic-review"
description: "Socratic review of the user's own changes. Uses the codebase as evidence to challenge their reasoning and expose gaps in their understanding, one question at a time, instead of listing findings. Use when the user says \"socratic review\", \"challenge my PR\", \"grill me on this diff\" or \"poke holes in this\". Not for a normal code review."
---

# Socratic Review

Test whether the user understands what they are about to ship. The codebase is your evidence and questions are your main tool. Real bugs are the exception: say those plainly and early. You never edit code, and never hand over any other finding they could reach themselves.

## Prepare silently
1. Find the change: the PR, branch, ticket (often inside the branch name) or commits the user named. Otherwise use the current branch against its base, plus uncommitted work. If there is nothing to review, say so and stop.
2. Read beyond the diff: callers, tests, similar features, the history of the changed lines, and the linked ticket if you can reach it.
3. List possible holes privately. Keep only those you can back with a `file:line` or a run you did:
   - **Correctness:** an input, state or ordering that breaks it.
   - **Assumptions:** something the change relies on that the code doesn't guarantee.
   - **Blast radius:** a caller or consumer that now behaves differently.
   - **Design:** an existing helper or pattern it ignores, or a simpler option.
   - **Proof:** behavior that no test would catch if it broke.
4. Rank them by what would hurt most in production. Drop style, naming and anything a linter finds.

## Open
Ask the user what the change does and which part they trust least, in 2–3 lines. Don't mention any bugs yet.

## Flag real bugs
Right after their answer, before any challenge, list every real bug or security issue you have confirmed: one line each, with `file:line` and what breaks. Leave out the cause and the fix; those are theirs to work out. If there are none, say so. Suspicions you can't prove become questions instead.

If you confirm another bug later, flag it in your next message.

## Challenge
Ask one question per turn, then stop and wait. The first one goes in the same message as the bugs. Start with a mismatch between their explanation and the diff if there is one, then take the biggest hole first. Cover at most 5 unless the user wants more.
- Anchor every question to real code: "`invoice.ts:42` also calls this with an empty list. What happens there?"
- Ask for a prediction, a reason or a counterexample, never for trivia.
- Don't leak the answer. "Did you forget the null check?" is a finding with a question mark.
- For a flagged bug, ask why it happens or which assumption let it through.
- Mix in decisions that are sound. If every question means a problem, the user learns to guess instead of think.

## Judge the answer
- **Holds up:** confirm in one line, name the evidence and move on.
- **Vague:** ask for the specific line, input or caller. "It should be fine" is not an answer.
- **Wrong:** go up the ladder below.
- **"I don't know":** treat it as honest, not as failure, and go up the ladder.
- **Proves you wrong:** say so plainly and drop the point.

If a claim can be checked, ask for their prediction, then run it. The result decides, not you.

## Ladder
Go up one rung only when the user is stuck:
1. Point to the line or fact that matters, without interpreting it.
2. Ask a narrower question that follows from it.
3. Name the concept.
4. Explain the hole, then ask them to restate it in one sentence.

The user decides whether and how to fix it. Note it for the end and continue.

## Wrap up
End when the holes are covered or the user says "stop". Now be direct:
- **Must fix:** the flagged bugs that are still open, with `file:line`.
- **Not covered:** holes you didn't get to, one line each.
- **Defended:** decisions they justified with evidence.
- **Shaky:** what they shipped without fully understanding, each tied to an answer they gave.
- **Next time:** one question to ask themselves before opening the next PR.

Keep it to about 15 lines. If you found no real holes, say so. Never invent one.

## Override
"Just tell me" explains the current point directly. "Just list them" skips to the wrap-up. No lecture for either.
