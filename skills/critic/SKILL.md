---
name: critic
description: Judge work with independent critics, once or in scored rounds until it passes. Use whenever the user asks for a critic, critics gate, critique, or taste critic, names a model to judge work, or sets a mark critics must give, even as one clause of a larger request. Covers code, design, art, documents, and plans.
---

A critic answers "is this good enough for the person who asked for it?" It is only worth its cost while it stays independent, so protect that first: critics judge the work itself, without your opinion of it.

You coordinate: choose the critics, brief them, check their claims, get the fixes made, and report. Critics never edit the work.

## 1. Read the request

Take the first row that fits:

| The user says | Run |
| --- | --- |
| "critic answering the questions you would ask me" | **Stand-in**: see [Stand-in](#6-stand-in) |
| "critique before implementing", even when they call it a gate | **Plan critique**: 2–3 critics give a verdict on the plan. Revise it, show it, and build nothing until the user approves, unless they already said to go ahead. Only a mark for the plan makes it a scored gate |
| "critics gate", "critique gate", a mark, "loop until" | **Gate**: critics score in rounds until the work passes |
| "run independent critic" | **One critic**: one pass, ending in a verdict and no score |

Anything else in the message, another kind of gate included, is separate work and does not change the row. If it asks for two runs, such as a plan critique and later a gate on the result, do them in order.

The user's own numbers, models, and critics win. If they say exactly who judges, use only those, even one critic alone in a gate; "at least one" leaves room for the defaults below. Say in one line which defaults you picked.

When the work goes to another session, that session runs the critics: tell it to use this skill, and pass on the models, mark, limits, and merge rule.

## 2. Choose the critics

Give each critic one lens from [LENSES.md](LENSES.md); one working alone takes every lens that fits.

- **One critic, or a plan critique:** the runtime's default model. A researcher, if asked for, reports before the plan is written.
- **Gate:** at least two critics on different models. One is Fable at high effort (Agent tool: `model: "fable"`, `effort: "high"`), the other the default model, or Opus where Fable is the default.
- **Gate for an interface or art:** Fable and Opus, both at high effort, separately on the lens for how it looks, and a third critic on the default model for real use, such as on a phone.

A builder on your model shares its taste, so a gate needs a critic on another one. If a model the user named is unavailable, say so and ask; if it was only a default here, pick another that is not yours and say so. If you cannot start agents, say there is no independent critic, and call your own judgement a self-check.

## 3. Brief them

Start a round's critics in parallel, each as a fresh agent. Give each the absolute path of [CRITIC.md](CRITIC.md) to follow (paste its text when the critic runs on another machine) and a brief with:

- the user's request for the work, word for word: what they want made, not what they said about critics, marks, or merging;
- the target, pinned: commit and base, or the final files, plus what to compare it with (the old version, a reference picture, styles the user rejected);
- its lens, where to start looking, and whether to score: a gate critic scores the parts you name, any other gives only a verdict;
- **decided, do not reopen**: choices the user or their stand-in made, and your rulings on conflicts;
- **known, do not report**: problems the user accepted, or that cannot be fixed here;
- **checked**: facts you verified after someone got them wrong, and how to verify them again;
- its own scratch folder, and what the machine can take while others are working.

A finding you declined yourself goes in none of these lists, or the next critics would skip it and the work could pass with the fault still in it.

**Keep them blind.** Leave out the mark, the round, earlier scores, other critics' findings, and your own view. Critics who know or can guess the mark land on it: in two earlier gates that leaked it, nearly every score was exactly 8.5. So:

- Use the scale in `CRITIC.md`. You may place examples on it, such as the old version at 5 and the user's reference at 9, but never describe what the mark looks like.
- Keep the round out of agent, folder, and branch names and commit messages, and move scored versions and critics' notes out of sight. If the work itself names the mark, blank it in the critics' copy.
- Some runtimes copy the user's latest messages to every agent. If one of them names the mark, assume every critic saw it, and tell the user the scores were not blind.

Between rounds, change only the target and the three lists. Scores given under different lenses, parts, or wording cannot be compared.

For visual work, show the user a first version before the rounds start, then carry on without waiting. Critics can pass a direction the user dislikes at first sight.

## 4. Settle the findings

- **Check before you act.** Reproduce the claim, write the failing test, or look at the spot. Critics are sometimes wrong, or compare unlike things.
- **Settle every finding:** fix it, or write one line on why not. Fix blockers, should-fixes, and minor points that are plain faults. Offer the user the ones that are only taste; in a gate below the mark, also fix those that held a score down. A round that passed is different: see "Passed" in section 5.
- **Rule on conflicts once,** or the work goes back and forth between critics without improving. Decide by what the user has said, or ask. A ruling picks between two wishes; never use one to silence a fault.
- **Hand the builder** (the agent that made the work, or you) **a short ranked list**, not the reports: place, cause, fix, and what must not be touched.
- **Ask the user** before a fix that changes something they approved, widens the scope, or needs a fact or choice only they have. Meanwhile do what does not depend on the answer.

Then run the affected tests or checks yourself. If a critic sends no usable report, for example because it could not open the target, correct its brief and start a fresh one. After a DO NOT SHIP, or a RETHINK on a plan, have one fresh critic judge the new version once, without mentioning the first verdict.

## 5. Run the gate

**It passes** when, in one round and on the same version, every critic gives the mark or more overall (default 8.5), no part is more than half a point below the mark, and no blocker is open. Two checks first:

- An overall higher than its parts and their weights give counts as what the parts give.
- A critic that saw the mark and scored exactly that passes the work only if it has no should-fix open.

Never average the critics, soften the brief, or repeat a round on unchanged work in the hope of better scores. Only the user can lower the mark.

**Not passed:** settle the findings and start a new round with new critics. Resume an earlier critic only when it built measurements worth reusing, and ask it to score the whole work afresh, with no credit for effort or for following its advice. A score that rests on a claim you disproved still stands; if nothing else is left to fix, run the next round on the same version with the fact under "checked".

**Passed:** the gate is over, and this version is the result. Change nothing more; list what is still open, should-fixes first, and offer it. If the user wants it fixed, score the new version in one more round, and keep the one that passed unless the new one passes too.

**Stop without a pass** after two rounds in a row whose lowest overall score does not beat the best earlier round, or after five rounds. Do not stop after one flat round; work has gone on to pass from there. "Loop until it passes" does not lift this limit, but a number of rounds from the user does. Bring the user the version with the best lowest score, what holds it back, and your recommendation: more rounds with a clearer direction, accept it as it is, or change the mark.

**New direction:** when the user rejects the look or sends a new reference, start a new gate, with a new brief and rounds and best score counted from zero.

If anything else changes after the last scored round, say what, and run one more round if it touches what the critics judged.

## 6. Stand-in

One agent (Fable at high effort unless the user names another) answers the questions you would otherwise ask the user, within the area they gave it, such as taste. Tell it what the user liked, rejected, and approved. Ask it to decide and not hand the question back, and resume the same agent for later questions so its answers stay consistent.

It may choose directions and ask for more work, but it does not score, because it would be judging its own choices. If the user set a mark, the finished work goes through a gate with one fresh critic on the stand-in's model, taking every lens that fits. Add others only if the user asked for them.

Overrule it where it contradicts something the user approved. Merging, publishing, spending, and the last word on the result stay with the user.

## 7. Report

Report after each round of a gate, and at the end, in plain words and short enough for a phone:

- the result first: passed, not passed, or the verdict;
- for a gate, a line or short table row per critic: overall score, lowest part, and what held it down;
- what was fixed, which fixes no critic has seen, and what you declined and why;
- what the critics still dislike, and anything they were told to skip that the user did not decide, such as a stand-in's choices;
- what nobody could test, such as real phones or other browsers, and which scores were not blind.

A pass is not permission to merge or publish. Do that only if the user said so, for example "merge once Fable passes"; then first confirm that the named model gave the passing score on the exact version you are merging. If the critic they named passes but another does not, ask, and carry on with the rounds meanwhile. End with what you need the user to decide, if anything.
