---
name: critic
description: Use when the user asks for a critic, critic gate, or critique gate.
---

A critic answers "is this good enough for the person who asked for it?" It is only worth its cost while it stays independent, so protect that first: critics judge the work itself, without your opinion of it.

You coordinate: choose the critics, brief them, check their claims, get the fixes made, and report. Critics never edit the work.

## 1. Read the request

Take the first row that fits:

| The user says | Run |
| --- | --- |
| "critic answering the questions you would ask me" | **Stand-in**: see [Stand-in](#5-stand-in) |
| "critique before implementing", even when they call it a gate | **Plan critique**: critics give a verdict on the plan. Revise it, show it, and build nothing until the user approves, unless they already said to go ahead. Only a mark for the plan makes it a scored gate |
| "critics gate", "critique gate", a mark, "loop until" | **Gate**: critics score in rounds until the work passes |
| "run independent critic", or any other request for a critic | **One critic**: one pass, ending in a verdict and no score |

Anything else in the message, another kind of gate included, is separate work and does not change the row. If it asks for two runs, such as a plan critique and later a gate on the result, do them in order.

Critics judge finished work, unless the user names an earlier point.

The user's own numbers, models, and critics win. If they say exactly who judges, use only those, even one critic alone in a gate; "at least one" leaves room for the defaults below. Before you start, say in one line which defaults you picked and, for a gate, the mark and when the rounds stop.

When the work goes to another session, that session runs the critics: tell it to use this skill, or give it these files if it lacks them, and pass on the models, mark, limits, and merge rule the user gave.

## 2. Choose the critics

Give each critic one lens from [LENSES.md](LENSES.md); one working alone takes every lens that fits.

- **One critic:** the runtime's default model.
- **Plan critique:** 2–3 critics, one of them Fable at high effort (Agent tool: `model: "fable"`, `effort: "high"`). A researcher, if asked for, reports before the plan is written.
- **Gate:** read [GATE.md](GATE.md) first. Two critics, one of them Fable at high effort.
- **Gate for an interface or art:** three critics. Fable and Opus, both at high effort, separately judge how it looks; the third judges real use, such as on a phone.

The others run on the default model, or on Opus where Fable is the default.

A builder on your model shares its taste, so more than one critic means more than one model. If a model the user named is unavailable, say so and ask; if it was only a default here, pick another that is not yours and say so. If you cannot start agents, say there is no independent critic, and call your own judgement a self-check.

## 3. Brief them

Start a round's critics in parallel, each as a fresh agent. Give each the absolute path of [CRITIC.md](CRITIC.md) to follow (paste its text when the critic runs on another machine) and a brief with:

- the user's request for the work, word for word: what they want made, not what they said about critics, marks, or merging;
- the target, pinned: commit and base, or the final files, plus what to compare it with (the old version, a reference picture, styles the user rejected, a researcher's sources);
- its lens, with the questions copied in, and where to start looking;
- in a gate, the parts to score and their weights; any other critic gives only a verdict;
- **decided, do not reopen**: choices the user made, directions their stand-in chose, and your rulings on conflicts. How well a choice is carried out stays open;
- **known, do not report**: problems the user accepted, or that cannot be fixed here;
- **checked**: facts you verified after someone got them wrong, and how to verify them again;
- its own scratch folder, and what the machine can take while others are working.

A finding you declined yourself goes in none of these lists, or the next critics would skip it and the work could pass with the fault still in it.

**Keep them blind.** Leave out the mark, the round, earlier scores, other critics' findings, and your own view. A critic who knows what you hope to hear tends to say it.

For visual work, show the user a first version before the critics start, then carry on without waiting. Critics can pass a direction the user dislikes at first sight.

## 4. Settle the findings

- **Check before you act.** Reproduce the claim, write the failing test, or look at the spot. Critics are sometimes wrong, or compare unlike things.
- **Settle every finding:** fix it, or write one line on why not. Fix blockers, should-fixes, and minor points that are plain faults. Offer the user the ones that are only taste; in a gate below the mark, also fix those that held a score down. Once a gate has passed, fix nothing more without asking.
- **Rule on conflicts once,** or the work goes back and forth between critics without improving. Decide by what the user has said, or ask. A ruling picks between two wishes; never use one to silence a fault.
- **Hand the builder** (the agent that made the work, or you) **a short ranked list**, not the reports: place, cause, fix, and what must not be touched.
- **Ask the user** before a fix that changes something they approved, widens the scope, or needs a fact or choice only they have. Meanwhile do what does not depend on the answer.

Then run the affected tests or checks yourself. If a critic sends no usable report, for example because it could not open the target, correct its brief and start a fresh one. After a DO NOT SHIP, or a RETHINK on a plan, have one fresh critic judge the new version once, without mentioning the first verdict. If it says the same again, stop and bring it to the user, and hold any merge they asked for.

## 5. Stand-in

One agent (Fable at high effort unless the user names another) answers the questions you would otherwise ask the user, within the area they gave it, such as taste. Tell it what the user liked, rejected, and approved, and that it decides without handing the question back, scoring, or editing. It does not need `CRITIC.md`. Resume the same agent for later questions so its answers stay consistent.

It may choose directions and send the work back for changes, up to five times in all. It does not score, because it would be judging its own choices: if the user set a mark, the finished work goes through a gate, as in [GATE.md](GATE.md), with one fresh critic on the stand-in's model, taking every lens that fits. Add others only if the user asked for them.

Overrule it where it contradicts something the user approved. Merging, publishing, spending, and the last word on the result stay with the user.

## 6. Report

Report after each round of a gate, then carry on without waiting, and report again at the end. Use plain words, short enough for a phone:

- the result first: passed, not passed, or the verdict;
- for a gate, a line or short table row per critic: overall score, lowest part, and what held it down;
- what was fixed, which fixes no critic has seen, and what you declined and why;
- what the critics still dislike, and anything they were told to skip that the user did not decide, such as a stand-in's choices;
- what nobody could test, such as real phones or other browsers.

A pass is not permission to merge or publish. Do that only if the user said so, for example "merge once Fable passes"; then first confirm that the named model gave the passing score on the exact version you are merging. If the critic they named passes but another does not, merge that version as they asked, end the gate, and report the other score. Ask first only if any critic has a blocker open. End with what you need the user to decide, if anything.
