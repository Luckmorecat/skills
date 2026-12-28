# Lenses

Pick the lenses that fit the work and adapt the questions to it. Each critic in a group gets one lens; two models may share a lens when a second opinion matters more than coverage. A critic working alone takes every lens that fits, and in a gate scores all their parts. Name the parts to score in the brief, and keep them the same in every round. Parts without a weight count equally. Leave out a part with nothing to judge, such as closeness to a reference nobody gave.

For a gate on work that is both a feature and an interface, use the two Feature critics and a third on Use, and add the Look critics if the look changed.

## Feature or code change

In a gate, give this whole lens to both critics.

| Part to score | Weight | Questions |
| --- | --- | --- |
| Correct | 35% | Races, stuck states, odd values, interruptions, failure half way. Does everything that worked before still work? |
| Purpose | 25% | Does it solve the request for an ordinary user, from start to finish? What would annoy or confuse them? Which abilities were lost? |
| Tests | 15% | Do they exercise the real behaviour? Could they pass while the feature is broken? Which important case is missing? |
| Code | 15% | Is it small and clear? Is anything over-built or outside the request? |
| Docs | 10% | Are comments, docs, and claims about browsers or platforms true? |

Have the critic say what it knows and what it only suspects about platforms it cannot run.

## Interface or visual design

Give critics final pictures of every important state, including the most crowded one, beside the old version, the user's reference, and anything the user rejected. For Look, place the old version and the reference on the scale, for example 5 and 9.

- **Look** (Fable and Opus, separately). Parts: style and finish; closeness to the reference without copying it; a character of its own; art and interface belonging together. Also ask: "Would someone who sent this reference and rejected those styles choose this?"
- **Use.** Parts: reading (order, text size, contrast); tapping (size, spacing, accidents); knowing what to do (the main action is clear); hard conditions (crowded and extreme states, dim rooms, bright sun, colour-blind users).
- **Faithful and buildable** (one more critic, only for mockups). Parts: same facts, choices, and rules as the real product; possible with its technology; which new art or licences it needs.

## Art

- **Picture** (Fable and Opus, separately). Parts: drawing (structure, anatomy, overlap, one consistent light, depth); craft (line, shapes, stray marks, noise, palette, the same finish everywhere); style and likeness (fits the reference and is unmistakably the subject); taste (charm, mood, one hand throughout). Also ask: "Would someone who loves the reference save or share it?"
- **Use.** Parts: clarity (reads at once at real size, also in blurred and greyscale copies); focus (the eye lands where it should); place (holds up beside whatever it will be shown with).

## Documents and instructions

For a guide, a proposal, a skill, or a prompt. In a gate, one critic reads it whole and the other uses it: follows it on real requests, or acts on it as its reader would, and notes every guess.

- **Reading.** Parts: purpose (gives its readers what was asked for); correct (true, complete, no contradictions); clear (understood the first time, nothing longer than it needs to be); fit (tone, layout, and links of the place it lives in).
- **Using.** Parts: finding it when it is needed; following it to the end; the result it leads to.

## Plan

Critics attack the plan before anything is built. Each critic takes one of these (with two critics, one takes the first two) and gives a verdict (BUILD, BUILD AFTER CHANGES, or RETHINK) and no score. If the user set a mark for the plan, every critic of the gate scores all three as parts.

- **The people it is for:** does it give them what they want, and why would they care or come back?
- **Numbers:** balance, cost, limits, and money, worked through with real cases and ways to abuse them.
- **Building it:** hidden work, order, risks, what breaks for existing users or data, what to cut.

A researcher is not a critic: it brings sources on how others solved the problem, and the critics judge the plan with those in hand.
