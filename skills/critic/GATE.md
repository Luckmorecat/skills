# Gate

How to run scored rounds. [SKILL.md](SKILL.md) covers choosing the critics, briefing them, settling findings, and reporting.

## Before the first round

Critics who know or can guess the mark land on it: in two earlier gates that leaked it, nearly every score was exactly 8.5. So:

- Use the scale in `CRITIC.md`. You may place examples on it, such as the old version at 5 and the user's reference at 9, but never describe what the mark looks like.
- Keep the round out of agent, folder, and branch names and commit messages. Move scored versions and critics' notes to a folder no brief mentions. If the work itself names the mark, blank it in the critics' copy.
- Some runtimes copy the user's latest messages to every agent. If one of them names the mark, assume every critic saw it, and tell the user once that the scores are not blind.

Keep the brief, its lists, and every round's scores in a notes file outside the work, and reread it if your context was cut short.

## Passing

The work passes when, in one round and on the same version, every critic gives the mark or more overall (default 8.5), no part is more than half a point below the mark, and no blocker is open. Two checks first:

- Work out each overall from its parts and weights, rounded to a tenth. If the critic's own figure is higher, use yours.
- A critic that saw the mark and scored exactly that passes the work only if it has no should-fix open.

Never average the critics, soften the brief, or repeat a round on unchanged work in the hope of better scores. Only the user can lower the mark.

## After each round

**Not passed:** settle the findings and start a new round with new critics. Change only the target and the brief's three lists, because scores given under different lenses, parts, or wording cannot be compared. Resume an earlier critic only when it built measurements worth reusing, and ask it to score the whole work afresh, with no credit for effort or for following its advice. A score that rests on a claim you disproved still stands; if nothing else is left to fix, run the next round on the same version with the fact under "checked".

**Passed:** the gate is over, and this version is the result. Change nothing more, even for a should-fix; list what is still open, most serious first, and offer it. If the user wants it fixed, do it and run one more round. If the new version misses the mark, say why and let the user choose between the two.

**Stop without a pass** after two rounds in a row whose lowest overall score does not beat that of the best earlier round, or after five rounds. Do not stop after one flat round; work has gone on to pass from there. "Loop until it passes" does not lift this limit, but a number of rounds from the user does. Bring the user the version with the best lowest score, what holds it back, and your recommendation: more rounds with a clearer direction, accept it as it is, or change the mark.

**New direction:** when the user rejects the look or sends a new reference, start a new gate, with a new brief and rounds and best score counted from zero.

If anything else changes after the last scored round, say what, and run one more round if it touches what the critics judged.
