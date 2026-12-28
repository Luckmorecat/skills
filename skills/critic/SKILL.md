---
name: critic
description: Run independent critics over work and act on what they find, once or in scored rounds until it passes. Use whenever the user asks for a critic, critics gate, critique gate, independent critique, or taste critic; names a model to judge the work ("fable 5.2 high as critic"); or sets a passing mark or threshold for work to reach, even as one clause of a larger request ("orchestrate this, use a critics gate"). Covers features, code, UI and visual design, art, and plans before they are built. A plain "code review" or "review gate" with no critic belongs to code-review.
---

A critic answers "is this good enough for the person who asked for it?" Code review answers "is this diff correct?" Critics are only worth their cost while they stay independent, so protect that first: they judge the work itself, without your opinion of it.

You coordinate: choose the critics, brief them, check their claims, get the fixes made, and report. Critics never edit the work.

## 1. Read the request

| The user says | Run |
| --- | --- |
| "run independent critic" | **One critic**, one pass, ending in a verdict and no score |
| "critics gate", "critique gate", a mark, "loop until" | **Gate**: several critics score in rounds until the work passes |
| "critique before implementing" | **Plan critique**: 2–3 critics on the plan, plus a researcher if asked. Revise the plan, show it, and build nothing until the user approves it |
| "critic answering the questions you would ask me" | **Stand-in**: see [Stand-in](#6-stand-in) |

"Critic + review gate" is two separate passes on the same version, side by side. Run `code-review` as its own pass, show neither side the other's findings, then settle both lists together. When the user asks for the review after a critics gate, it runs on the final merged result with fresh reviewers.

The user's own numbers, models, and critics win. Otherwise use the defaults below, and say in one line which ones you picked.

## 2. Choose the critics

Give each critic one lens from [LENSES.md](LENSES.md).

- **One critic:** the runtime's default model, unless the user names one.
- **Gate:** at least two critics, one of them Fable at high effort (Agent tool: `model: "fable"`, `effort: "high"`). For visual work add Opus at high effort with the same visual lens, and one critic for real use, such as on a phone, on the default model.

The builder usually runs on your model and shares its taste, which is why a gate needs a critic on another one. If a model the user named is unavailable, say so and ask; never replace it silently. If you cannot start agents at all, tell the user there is no independent critic here. Judging the work yourself from the brief is still useful, but call it a self-check.

## 3. Brief them

Start each critic as a fresh agent without this conversation, all of a round's critics in parallel. Give each the absolute path of [CRITIC.md](CRITIC.md) to follow (paste its text when the critic runs on another machine) and a brief with:

- the user's request for the work, word for word. Quote what they want made, not their words about critics, marks, or merging;
- the target, pinned: commit and base, or the files of the final version, plus what to compare it with (the old version, a reference picture, styles the user rejected);
- its lens, where to start looking, and whether to score: a gate critic scores the parts you name, a single critic gives only a verdict;
- **decided, do not reopen**: choices the user made or approved; **known, do not report**: problems already accepted or in hand;
- its own scratch folder, and what the machine can take while others are working.

Leave out the passing mark, the round number, earlier scores, other critics' findings, and your own view. Critics who know the mark, or can guess it, land on it. Earlier gates leaked it twice, once by naming it and once by a scale that described what an 8.5 looks like, and both ended with nearly every score at exactly 8.5, which told the user nothing. Blind critics on a scale of whole numbers gave scores from about 7 to 9 that did tell the versions apart. So use the scale in `CRITIC.md`, and if you place examples on it, such as the old version at 5 and the user's reference at 9, never place one at the mark.

The round can leak too: agent descriptions, folder names such as `round-3`, commit messages, and old scratch folders. Use neutral names, and once a version has been scored, move its files and the critics' notes out of the next critics' sight.

Keep the lens, parts, and wording the same from round to round, because scores given under different instructions cannot be compared. Only the target and the decided and known lists change.

For visual work, show the user a first version before the rounds start, then carry on without waiting. Critics can pass a direction the user dislikes at first sight.

## 4. Settle the findings

- **Check before you act.** Reproduce the claim, write the failing test, or look at the spot. Critics are sometimes wrong, or compare unlike things.
- **Settle every finding:** fix it, or write one line on why not. Fix blockers and should-fixes. List the minor ones for the user and offer to do them.
- **Rule on conflicts once.** When critics pull in opposite directions, the work goes back and forth without improving. Decide by what the user has said, or ask, and add the ruling to "decided". A ruling settles which of two wishes wins; never use one to silence a fault that is still there.
- **Hand the builder** (the agent that made the work, or you) **a short ranked list**, not the reports: place, cause, fix, and what must not be touched.
- **Ask the user** before a fix that changes something they approved, widens the scope, or needs a fact or choice only they have. Do the part that does not depend on the answer.

Then run the affected tests or checks yourself. After a single critic's DO NOT SHIP, have a fresh critic judge the fixed version once; its brief does not mention the first verdict.

## 5. Run the gate

**It passes** when, in one round and on the same version, every critic gives the mark or more overall (default 8.5), no part is more than half a point below the mark, and no blocker is open.

Never average the scores, rerun a critic for a better one, or soften the brief. Only the user can lower the mark.

After fixes, start a new round with new critics. Resume an earlier critic only when it built measurements worth reusing, and then ask it to score the whole work afresh, up or down, with no credit for effort or for following its advice.

**Stop without a pass** after two rounds in a row whose lowest overall score does not beat the best earlier round, or after five rounds. One flat round is not enough: work has passed two rounds after one. "Loop until it passes" does not lift this limit, but a number of rounds from the user does. Bring the user the version with the best lowest score, what holds it back, and your recommendation: more rounds with a clearer direction, accept it as it is, or change the mark.

If anything changes after the last scored round, say what. If it touches what the critics judged, score it again.

## 6. Stand-in

The critic (Fable at high effort unless the user names another) answers the questions you would otherwise ask the user, within the area they gave it, such as taste. Ask it to decide and not hand the question back, and give it what you know of the user: what they liked, rejected, and approved.

It may choose directions, extra rounds, and when the work is finished. Overrule it where it contradicts something the user approved. Merging, publishing, spending, and anything outside its area still go to the user. Tell the user each decision it made, and leave them the last word on the result.

## 7. Report

Report after each round while a gate runs, and at the end. Use plain words and keep it short enough for a phone:

- the result first: passed, not passed, or the verdict;
- for a gate, a table with each critic, its overall score, its lowest part, and what held it down;
- what was fixed, and what you declined and why;
- what the critics still dislike, minor points included;
- what nobody could test, such as real phones or other browsers.

A pass is not permission to merge or publish. Do that only if the user said so, for example "merge once Fable passes"; then first confirm that the named model gave the passing score on the exact version you are merging. If the critic they named passes but another does not, ask. Otherwise end with the one question you need answered.
