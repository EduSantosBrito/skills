# Shape Up templates

Blank forms for the documents the `shapeup` run produces. Open a form at the step in `SKILL.md` that names it, copy the block, and replace every `<placeholder>`. The bullets under a block are fill notes: they guide the filling and stay out of the output.

## Shaped concept

Fill at the end of Step 2 and keep it current through Step 3: it is the private working record the pitch is written from.

```markdown
# Shaped concept: <working name>

- **Raw idea:** <the request, in the requester's words>
- **Appetite:** <small batch: N weeks | big batch: six weeks>
- **Baseline:** <the baseline story>
- **Fits in:** <existing place the new thing joins> · **Reached by:** <affordance that leads to it> · **Leads to:** <where the user lands afterwards>
- **Elements:**
  1. <new affordance or behavior> on <existing or new place>
- **Patches:** <rabbit hole: the behavior decided up front>
- **Cut back:** <extras removed; note any worth a nice-to-have mention>
- **Out of bounds:** <adjacent use cases not supported>
- **Open risks:** <each with its worksheet row number>

<breadboard (places, affordances, connections) or fat marker sketch of the flow>
```

## Pitch

Fill in Step 4 from the shaped concept.

```markdown
# <Pitch title>

- **Appetite:** <small batch: N weeks | big batch: six weeks>
- **Team:** <one designer, one or two programmers; names once bet>
- **Status:** <draft | ready to bet | bet for cycle N | not bet>

## Problem

<The baseline story, with evidence of today's workaround: screenshot, recording, or usage data.>

## Appetite

<N weeks, and what that budget rules in and out.>

## Solution

<Each element, in the order the user meets it.>

<Sketch: breadboard, embedded sketch, or annotated fat marker sketch, with its layout disclaimer.>

## Rabbit holes

- **<hole>:** <patch: the behavior decided up front>

## No-gos

- <excluded functionality or use case>
```

## Breadboard

Draw in Step 2 when the problem is a flow; redraw it clean for the pitch.

```text
<Place>
-------
- <affordance>
- <affordance> --> <Place>
```

Example:

```text
Report
------
- Email me this weekly --> Schedule

Schedule
--------
- Day of the week
- "Only you receive this email" (copy)
- Save --> Report
```

- **Place:** a name on a rule. **Affordance:** a line under the place where the user finds it. **Connection:** `-->` from one affordance to the place it opens.
- Words and arrows only: no boxes, positions, sizes, or styling.
- Leave open whether a place becomes a screen, a dialog, or a menu: the flow is the same.
- Every connection starts at an affordance and ends at a named place, and every new place has a connection leading into it.

## Fat marker sketch

Draw in Step 2 when the 2D arrangement is the problem; add the labels before it goes into a pitch.

```text
+----------------------------------------------+
| (1) <region>                                 |
+------------------------------+---------------+
| (2) <region>                 | (3) <region>  |
+------------------------------+---------------+

(1) <what it is; what the user does or reads there>
(2) <...>
(3) <...>

Context only: <regions drawn just to locate the idea>
Open for the designer: <exact layout, proportions, spacing, type, color, final copy>
```

- Draw whole regions and only the few affordances the concept turns on; a part that needs fine lines is too detailed for this sketch.
- Number a region only when the text discusses it.
- By hand: use the thickest pen or brush available and add the labels in a second color.

## Rabbit-hole worksheet

Fill in Step 3: one row per element and per walkthrough step, including the ones that pass.

```markdown
**Walkthrough:** <where the baseline story starts> to <where it ends>

| # | Element or walkthrough step | Risk category | Test | Patch / cut / no-go | Evidence |
|---|---|---|---|---|---|
| 1 | <element> | <technical unknown / unsolved design problem / misunderstood interdependency / none> | <question asked, and how it was checked> | <patch: the simpler behavior / cut / no-go: the excluded case / clear> | <file path, named expert, or data> |
```

- A row without evidence, or without a decision in the fifth column, is open.

## Betting table

Fill in Step 5: one sheet per cycle, one row per pitch on the table.

```markdown
# Betting table: cycle <N>

- **Cycle:** <start> to <end> (six weeks) · **Cool-down:** <start> to <end> (two weeks) · **Mode:** <existing product | R&D | production | cleanup>
- **At the table:** <names>
- **Teams:** <team A: designer, programmer(s)> · <team B: ...>

| Pitch | Appetite | Problem matters now? | Appetite right? | Solution attractive? | Right time? | Right people? | Decision | Team | Slot |
|---|---|---|---|---|---|---|---|---|---|
| <title and link> | <weeks> | <yes / no: why> | <...> | <...> | <...> | <...> | <bet / no bet / drop> | <names> | <big batch / small batch> |
```

- `no bet`: the pitch holds up but loses on timing or people. `drop`: it fails on problem, appetite, or solution.

## Kickoff message

Fill in Step 6 as soon as the bets are placed: one message per cycle, one block per bet.

```markdown
To: <everyone, for the cycle announcement | the project team>
Subject: Cycle <N> kickoff: <bet names>

<Two or three sentences on the kind of work this cycle holds.>

**Cycle:** <start> to <end> · **Cool-down:** <start> to <end>

**<Bet name>** (<small batch: N weeks | big batch>)

- **Team:** <designer>, <programmer(s)>; QA: <name>
- **Pitch:** <link or path>. The whole project is yours: you find and track the tasks.
- **Out of scope:** <the pitch's no-gos>
- **Done means deployed:** live by <cycle end>, tested inside the cycle
- **First check-in:** <date, about three days in>
- **Tracking:** first slice working by <date>; <scope map and hill chart from then on | first slice only>
- **Kickoff call:** <date and time>
```

## Scope map

Start in Step 6 once real work has exposed the first slice; redraw it whenever a scope fails its diagnostics.

```markdown
# Scope map: <project> (updated <date>)

**First slice:** <scope> · core: <why central> · small: <days> · novel: <uncertainty it removes>

**<Scope name>**: <what works end-to-end when this scope is done> · <open | done>

- [ ] <must-have task, design or programming>
- [ ] ~ <nice-to-have task>

**~ <Scope name>**: <a whole scope that is a nice-to-have> · <open | done | cut>

**Chowder**: loose tasks

- [ ] <task>

**Unscoped**: discovered tasks not yet mapped

- [ ] <task>
```

- Unmarked tasks are the must-haves: a scope is done when every one of them is checked, whatever `~` tasks remain.

## Hill chart

Start in Step 6 together with the scope map: one dot per scope, one new row per scope at every update.

```markdown
# Hill chart: <project>

| Position | A dot sits here when |
|---|---|
| unknown | uphill, bottom: not started, or an approach that exists only in thought |
| figured out | uphill: the approach is validated by something built; other unknowns may remain |
| known | top: built far enough that no unknown is left |
| executing | downhill: only known work remains |
| done | bottom: every must-have of the scope is finished |

| Date | Scope | Position | Note |
|---|---|---|---|
| <date> | <scope> | <position> | <what moved the dot, or the unknown that holds it> |
```

- Place a dot by what has been built, never by confidence: thinking alone moves no dot past `unknown`, and a dot placed on thought slides back.
- Append rows and never edit old ones: the reading is the movement between updates.
- The same position across several updates is a stuck dot; write the suspected unknown in its note.
