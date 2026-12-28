---
name: critic
description: Run independent critics over work and act on what they find, once or in scored rounds until it passes. Use whenever the user asks for a critic, critics gate, critique gate, independent critique, or taste critic; names a model to judge the work ("fable 5.2 high as critic"); or sets a mark or threshold that critics must give, even as one clause of a larger request ("orchestrate this, use a critics gate"). Covers features, code, UI and visual design, art, documents, and plans before they are built.
---

A critic answers "is this good enough for the person who asked for it?" Critics are only worth their cost while they stay independent, so protect that first: they judge the work itself, without your opinion of it.

You coordinate: choose the critics, brief them, check their claims, get the fixes made, and report. Critics never edit the work.

## 1. Read the request

Take the first row that fits:

| The user says | Run |
| --- | --- |
| "critic answering the questions you would ask me" | **Stand-in**: see [Stand-in](#6-stand-in) |
| "critique before implementing", even when they call it a gate | **Plan critique**: 2–3 critics give a verdict on the plan. Revise it, show it, and build nothing until the user approves, unless they already said to go ahead. Only a mark from the user turns it into a scored gate |
| "critics gate", "critique gate", a mark, "loop until" | **Gate**: several critics score in rounds until the work passes |
| "run independent critic" | **One critic**: one pass, ending in a verdict and no score |

Anything else in the same message, another kind of gate included, is separate work and does not change the row.

The user's own numbers, models, and critics win. Otherwise use the defaults below, and say in one line which ones you picked.

## 2. Choose the critics

Give each critic one lens from [LENSES.md](LENSES.md).

- **One critic, or a plan critique:** the runtime's default model. A researcher, if asked for, reports before the plan's critics start.
- **Gate:** at least two critics on different models, one of them Fable at high effort (Agent tool: `model: "fable"`, `effort: "high"`). The other uses the default model, or Opus where Fable is the default.
- **Gate for visual work:** Fable and Opus, both at high effort, separately on the same visual lens, and a third critic on the default model for real use, such as on a phone.

The builder usually runs on your model and shares its taste, which is why a gate needs a critic on another one. If a model the user named is unavailable, say so and ask. If it was only a default here, take another model than your own and say so. If you cannot start agents at all, tell the user there is no independent critic. Judging the work yourself from the brief is still useful, but call it a self-check.

## 3. Brief them

Start each critic as a fresh agent, all of a round's critics in parallel. Give each the absolute path of [CRITIC.md](CRITIC.md) to follow (paste its text when the critic runs on another machine) and a brief with:

- the user's request for the work, word for word. Quote what they want made, not their words about critics, marks, or merging;
- the target, pinned: commit and base, or the files of the final version, plus what to compare it with (the old version, a reference picture, styles the user rejected);
- its lens, where to start looking, and whether to score: a gate critic scores the parts you name, any other gives only a verdict;
- **decided, do not reopen**: choices the user made or approved, and your rulings on conflicts;
- **known, do not report**: problems the user accepted, or that cannot be fixed here;
- **checked**: facts you verified after someone got them wrong, and how to verify them again;
- its own scratch folder, and what the machine can take while others are working.

A finding you declined yourself goes in none of these lists. The next critics would skip it, and the work could pass with the fault still in it.

**Keep them blind.** Leave out the passing mark, the round number, earlier scores, other critics' findings, and your own view. Critics who know or can guess the mark land on it: two earlier gates leaked it, one by naming it and one by a scale that described an 8.5, and nearly every score came back as exactly 8.5. Blind critics gave about 7 to 9, which told the versions apart. So:

- Use the scale in `CRITIC.md`. If you place examples on it, such as the old version at 5 and the user's reference at 9, never place one at the mark.
- Use neutral agent and folder names, not `round-3`. Once a version is scored, move its files and the critics' notes out of the next critics' sight. If the work itself names the mark, blank it in their copy.
- Some runtimes copy the user's latest messages, mark included, to every agent, and you cannot stop that. When a critic reports it, tell the user its score was not blind.

Keep the lens, parts, and wording the same from round to round, because scores given under different instructions cannot be compared. Only the target and the three lists change.

For visual work, show the user a first version before the rounds start, then carry on without waiting. Critics can pass a direction the user dislikes at first sight.

## 4. Settle the findings

- **Check before you act.** Reproduce the claim, write the failing test, or look at the spot. Critics are sometimes wrong, or compare unlike things.
- **Settle every finding:** fix it, or write one line on why not. Fix blockers and should-fixes. List the minor ones for the user and offer to do them; in a gate below the mark, fix those that held a score down.
- **Rule on conflicts once.** When critics pull in opposite directions, the work goes back and forth without improving. Decide by what the user has said, or ask. A ruling settles which of two wishes wins; never use one to silence a fault that is still there.
- **Hand the builder** (the agent that made the work, or you) **a short ranked list**, not the reports: place, cause, fix, and what must not be touched.
- **Ask the user** before a fix that changes something they approved, widens the scope, or needs a fact or choice only they have. Do the part that does not depend on the answer.

Then run the affected tests or checks yourself. After a DO NOT SHIP, or a RETHINK on a plan, have one fresh critic judge the new version once, without mentioning the first verdict.

## 5. Run the gate

**It passes** when, in one round and on the same version, every critic gives the mark or more overall (default 8.5), no part is more than half a point below the mark, and no blocker is open. Check that each overall follows from its parts and their weights; where it is higher, use the figure the parts give.

Never average the critics, soften the brief, or repeat a round on unchanged work in the hope of better scores. Only the user can lower the mark.

After fixes, start a new round with new critics. Resume an earlier critic only when it built measurements worth reusing, and then ask it to score the whole work afresh, up or down, with no credit for effort or for following its advice.

A score that rests on a claim you disproved still stands. If that claim is all that is left, run the next round on the same version with the fact under "checked".

**Stop without a pass** after two rounds in a row whose lowest overall score does not beat the best earlier round, or after five rounds. One flat round is not enough: work has passed two rounds after one. "Loop until it passes" does not lift this limit, but a number of rounds from the user does. Bring the user the version with the best lowest score, what holds it back, and your recommendation: more rounds with a clearer direction, accept it as it is, or change the mark.

When the user changes the direction, for example rejects the look or sends a new reference, that is a new gate: new brief, with rounds and best score counted from zero.

If anything changes after the last scored round, say what. If it touches what the critics judged, score it again.

## 6. Stand-in

One agent (Fable at high effort unless the user names another) answers the questions you would otherwise ask the user, within the area they gave it, such as taste. Give it what you know of the user: what they liked, rejected, and approved. Ask it to decide and not hand the question back, and resume the same agent for later questions so its answers stay consistent.

It may choose directions and ask for more work, but it does not score, because it would be judging its own choices. If the user set a mark, the finished work goes through a gate with fresh critics, one of them on the stand-in's model, under the limits in section 5.

Overrule it where it contradicts something the user approved. Merging, publishing, spending, and anything outside its area still go to the user. Tell the user each decision it made, and leave them the last word on the result.

## 7. Report

Report after each round while a gate runs, and at the end. Use plain words and keep it short enough for a phone:

- the result first: passed, not passed, or the verdict;
- for a gate, a table with each critic, its overall score, its lowest part, and what held it down;
- what was fixed, and what you declined and why;
- what the critics still dislike, minor points included;
- what nobody could test, such as real phones or other browsers, and which scores were not blind.

A pass is not permission to merge or publish. Do that only if the user said so, for example "merge once Fable passes"; then first confirm that the named model gave the passing score on the exact version you are merging. If the critic they named passes but another does not, ask. End with what you need the user to decide, if anything.
