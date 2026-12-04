---
name: shapeup
description: "Shape Up planning method. Use when planning a feature: shaping a raw idea, setting an appetite with fixed time, hunting rabbit holes, writing a pitch for a betting table, or running kickoff and handoff to builders."
license: "MIT; see SOURCES.md"
metadata:
  adapted-from: "Shape Up by Ryan Singer, https://basecamp.com/shapeup"
---

# Shape Up

Shaping targets one risk: failing to ship on time. Stay between two failure modes: **wireframes are too concrete** (they lock in premature layout, strip designer room, and hide implementation complexity) and **words are too abstract** (builders lack boundaries for trade-offs and scope grows unchecked). Every shaped concept holds three properties:

- **Rough:** unfinished details leave visible open spaces for designers and programmers to apply judgment.
- **Solved:** the main macro elements connect end-to-end with known traps removed.
- **Bounded:** an explicit **appetite** and **no-gos** tell the team where to stop.

## Boundaries

This skill shapes bets; it is not an estimator and not a spec writer.

- **Estimate ask** ("how long will X take?"): invert to an **appetite** ("how much time is X worth?"), then run Step 1 to shape a solution within that budget.
- **Detailed spec ask** (wireframes, pixel mocks, up-front ticket lists): refuse premature concreteness; run Steps 1–4 to produce a rough, solved, bounded **pitch**, leaving visual craft and task discovery to builders.
- **Already-bet project:** skip Steps 1–4; enter at Step 5 while the bet is still being placed, at Step 6 once builders have it.
- **Feedback on shipped work:** apply *Post-ship* in [`reference.md`](reference.md) before promising anything, then re-enter at Step 1.

## 1. Set boundaries

A request arrives as a **raw idea**: words, no shape. Settle what it is worth and what is actually broken before any solution talk.

1. Hold the raw-idea stance on first contact:
   - Answer with a soft "no" ("interesting, maybe some day"). A yes commits to something nobody understands yet; a flat no shuts out what tomorrow's information could change.
   - Keep it out of any backlog, and show no enthusiasm that reads as a promise.
   - Shape the idea the human asked to plan; every other idea that surfaces along the way gets the same soft no.
2. Set the **appetite** before designing: ask "how much time is this worth?" An estimate starts with a design and ends with a number; an appetite starts with a number and ends with a design.
   - The appetite is the human's call. Weigh with them why the idea matters, which customers it affects, what counts as success, and what else the same time could buy; propose a size when they have none, and get it confirmed.
   - Size it for one team of one designer and one or two programmers.
   - **Small batch:** 1–2 weeks, shipped alongside other small projects inside one six-week **cycle**.
   - **Big batch:** one full six-week cycle.
   - No six-week shape conceivable: narrow the problem; if it still does not fit, break off one meaningful part that ships in six weeks and shape only that.
3. Hold **fixed time, variable scope** from here to the end of the cycle: the appetite stays put. In shaping it decides what kind of solution gets designed; in the cycle it forces the choice between core and peripheral.
4. Judge every option by **"good" is relative**: the best solution is the one that fits this appetite and this priority, so a flat text field beats a modeled schema when the idea is worth two weeks.
5. Narrow the problem to a **baseline**: the specific moment someone's current workflow breaks down without the thing they asked for.
   - Ask "what's really going wrong?" instead of "what could we build?", and ask *when* the need came up (what the person was doing), never what the feature should look like.
   - Write it as one story: who, doing what, stuck where, with what workaround today.
   - A feature label alone ("add a calendar", "group notifications") carries no problem: get the story from the human, support cases, or usage data before shaping.
   - Shrink the appetite when the story exposes a smaller problem than the request named (a warning on a destructive action instead of a permission system).
   - No concrete pain surfaces within the research the appetite justifies: stop and walk away until a later request brings the story.
6. Break up every **grab-bag**:
   - Tells: "redesign X", "refactor Y", an "X 2.0" label, or a list of unrelated complaints. Nobody can say where it starts, where it ends, or what done looks like.
   - Ask what is not working, in what context, and which parts of the existing design stay.
   - Split the answers into separately named projects, each with its own baseline story and appetite, and shape one.

**Complete when:** the raw idea has a written appetite the human confirmed (small batch with its week count, or big batch), one baseline story naming the exact moment the current workflow fails, and every grab-bag is split into separately named projects of which exactly one is being shaped.

## 2. Rough out the elements

Turn the bounded problem into the elements of a solution. This is private shaping between you and the human, plus at most one trusted partner who keeps pace: nothing drawn here is a deliverable or a handoff.

1. Move at the right speed: stay between the two failure modes (a wireframe decides too much, a sentence too little) with drawings concrete enough to play the baseline story end-to-end and too rough to carry layout. Draw whole flows fast, breadth before depth.
2. Answer the four orientation questions from the existing system (its real screens, flows, and code):
   - Where in the current system does the new thing fit?
   - How does the user get to it?
   - What are the key components or interactions?
   - Where does it take the user next?
3. Draw in the medium the problem calls for:
   - **Breadboard** when the problem is a flow. Use words and arrows for three things:
     - **Places** the user can navigate to: screens, dialogs, menus that pop up.
     - **Affordances** the user acts on or reads: buttons, fields, and any copy that informs the next action.
     - **Connections** that take the user from an affordance to the next place.
   - **Fat marker sketch** when the 2D arrangement itself is the problem and a breadboard would miss the point: strokes too thick to hold detail, each part labeled. It constrains less than a breadboard, so flag every drawn region that is only context.
4. Play the baseline story through the drawing and settle every question the flow raises: what gets asked for here, what is already on file, where a behavior gets explained. When a variant complicates another place, draw the alternative whole and keep the simpler flow.
5. Fit the appetite:
   - **Cut back** every extra that excites but that the baseline story does not need; the project must be worth doing without it.
   - Declare adjacent use cases **out of bounds** (the other places the same behavior could also go) and keep the one flow that carries the core value.
6. Reduce the drawing to a short list of **elements**: each new affordance or behavior and the existing place it joins, with a fallback where a choice may not hold up visually. The list reads narrow and specific beside the raw idea's label.
7. Leave visual design open: fix no positions, styling, or final copy. The shape is the boundaries and rules of a game, not a spec, and every detail drawn now reads as direction to whoever inherits it.

Fill **Breadboard** or **Fat marker sketch** for the drawing, then **Shaped concept** for the result, all in [`templates.md`](templates.md). Keep them in the conversation: only the pitch gets placed.

**Complete when:** each of the four orientation questions has an answer naming a real place in the existing system; every place, affordance, and connection of the core flow (or every labeled part of the fat marker sketch) is named end-to-end and the baseline story plays through it; every extra is cut back or declared out of bounds; no layout or styling decision is fixed; and the Shaped concept form holds the result.

## 3. Hunt risks and rabbit holes

Slow down. Well-shaped work is **thin-tailed**: independent, well-understood parts that assemble in known ways, a week over at worst. One **rabbit hole** makes it **fat-tailed**: a two-week surprise burns a third of a big batch, and an unsolved one stretches the project to 3x the appetite or leaves it with no solution at all.

1. Walk the baseline story through the shaped concept in slow motion, from the user's starting point to the end, one affordance at a time. Log every gap, missing piece, and unstated assumption as a worksheet row, especially existing behavior the drawing never mentioned.
2. Interrogate every element. A rabbit hole is a **technical unknown**, an **unsolved design problem**, or a **misunderstood interdependency**, and four questions expose them:
   - Does this need technical work never done here before?
   - Does it assume parts fit together that nobody has checked against the existing system?
   - Does it assume a design solution exists that you have not sketched yourself?
   - Does it leave open a hard decision that would stall builders under deadline?
3. Back every answer with evidence: read the code path the element touches, check usage data against each assumption about current behavior, and mark what only a person can confirm.
4. Remove every rabbit hole with one of three moves, choosing basic quality and low risk over the ideal design:
   - **Patch:** dictate a concrete, simpler behavior in the concept (keep the old behavior, take the plain variant) so builders never meet the open question. A slightly messy patch that keeps what makes the project worth doing beats an elegant unknown.
   - **Cut back:** drop the element that carries the hole.
   - **Declare out of bounds:** fence the use case off as a **no-go**.
5. Present the concept to technical experts, the people who know the code, for everything still unconfirmed:
   - Frame it as an idea being shaped, a potential bet, not work coming down the pipe.
   - **Keep the clay wet:** rebuild the concept from the beginning at a whiteboard, or step by step in the conversation, instead of handing over a finished document.
   - Ask "is this possible within the appetite?", never "is this possible?": in software everything is possible and nothing is free. Ask for the time bombs that would blow the appetite.
   - Hold the concept fixed while collecting feedback, then open it up and invite simplifications.
6. Act on the result. A hole that no move removes sends the concept back to Step 2. No bet exists yet, so reshaping, shelving, and dropping the idea all stay open.

Fill **Rabbit-hole worksheet** in [`templates.md`](templates.md), and carry each decision into the shaped concept's patches, cut-backs, and out-of-bounds lines.

**Complete when:** every element of the shaped concept and every step of the walkthrough has a worksheet row naming its risk category (or none), the test applied, and evidence from code, data, or a named expert; every rabbit hole carries a patch, a cut, or a no-go; and the shaped concept lists no open risk.

## 4. Write and place the pitch

The pitch presents the shaped concept as a potential bet to people who were not in the room. Write all five ingredients, each to its bar:

1. **Problem:** one specific baseline story showing why the status quo fails. It is the fitness test: readers swap the solution into the story and check for a better outcome. Without it nobody can judge the solution's fit, or whether the right customers have the problem.
2. **Appetite:** the time budget and how it constrains the solution, so readers debate "is this a good two-week answer?" instead of proposing bigger ones.
3. **Solution:** the elements, presented so a reader gets them at once. A problem without a solution is unshaped work: return it to Step 2, never hand it to builders.
4. **Rabbit holes:** each hole with the patch that removes it, in a line or two, including details that look minor (a v1 limit, a behavior left as it is).
5. **No-gos:** every piece of functionality and every use case deliberately left out to fit the appetite, including ones some readers will think better.

Help readers see the solution. Go a notch more concrete than private shaping, never as far as a wireframe:

- Redraw every sketch for an outsider: a working breadboard reads as a soup of words and arrows to anyone who missed its making.
- **Embedded sketch:** when a linchpin part must be seen to be understood, draw its new affordances in fat marker detail onto a picture of the existing screen they join. Spend this extra detail on linchpins only.
- **Annotated fat marker sketch:** for an inherently visual idea, redrawn clean with the labels its form asks for.
- Attach a layout disclaimer to every sketch: it shows which elements exist and how they connect, and designers may arrange them differently.
- Keep out pixel mockups, color, and proportions: they box in the designers and drag the discussion into layout.
- Show the problem where possible: a screenshot or recording of today's workaround, and usage data behind any trade-off the pitch makes.

Pass the ready-to-bet checklist:

- [ ] Swapping the solution into the baseline story fixes the workflow breakdown.
- [ ] The solution fits the stated appetite with no hidden dependency.
- [ ] No rabbit hole is open: each carries a patch or sits in the no-gos.
- [ ] Every sketch stays at breadboard or fat marker fidelity; visual design and task breakdown are left to builders.
- [ ] A stakeholder absent from shaping can judge the bet from the page alone, with no live narration.

Place the pitch: write it into the repository's planning docs (`docs/`, `rfcs/`, `pitches/`, or the repo's equivalent) when the repo has them; otherwise return it in the conversation. Stakeholders read it on their own time before the betting table. Treat their comments as holes to patch or facts to add, never as a yes or no.

Fill **Pitch** in [`templates.md`](templates.md).

**Complete when:** all five ingredients are written to their bars, every checklist item passes, and the pitch is saved in the repo's planning docs or delivered in the conversation.

## 5. Run the betting table

Stop after Step 4 when the human only asked for a pitch. Run this step to decide what gets built next. The people at the table make the calls; you prepare the screening, press the questions, and record the outcome.

1. Pick the betting mode. An existing product whose team is big enough to shape and build in parallel runs this step as written. A new product, an experimental feature, a team of 2–3 people, or a team's first cycle changes what a bet buys: read the matching mode under *Betting modes* in [`reference.md`](reference.md) first.
2. Set the calendar: a six-week **cycle** followed by a two-week **cool-down** with no scheduled work. The **betting table** meets during cool-down and plans exactly the next cycle. Setting this rhythm up for the first time (two tracks, cycle and team sizes, cool-down, lists without a backlog): *Cycle setup* in [`reference.md`](reference.md).
3. Seat the few people with final say over the product and over builders' time, and circulate the pitches beforehand so the meeting stays short. Their cycle plan is final: no second approval, no later interference.
4. Put only a few **potential bets** on the table: pitches shaped since the last table, plus any older pitch an advocate deliberately revives. No central backlog exists to review or groom; personal lists of requests and bugs stay personal and reach the table only as a pitch.
5. Screen every pitch with the five questions and record each answer (how to probe each: *Screening questions* in [`reference.md`](reference.md)):
   - Does the problem matter right now, more than the other problems on the table?
   - Is the appetite right?
   - Is the solution attractive?
   - Is this the right time?
   - Are the right people available?
6. Place each **bet** with a named team, a slot in the cycle the size of its appetite, and four terms:
   - **Payout:** the pitch names the meaningful thing that is finished and shipped at the end. Test it: if only this ships, will the time feel well spent? A time box filled with tasks is not a bet.
   - **Uninterrupted time:** the team works on nothing else for the whole slot. "Just a few hours" requests wait, and anything new waits at most six weeks.
   - **One-cycle horizon:** bet the next cycle only. A vision that needs several cycles gets a shaped six-week target with something fully working at its end, and the next bet is decided on that result. Plans beyond the next cycle stay informal and uncommitted.
   - **Clean slate:** nothing carries over. Leftover or unfinished work enters a later cycle only as a freshly shaped pitch.
7. Arm the **circuit breaker**: a project that has not shipped at the end of its slot stops by default, so the most a bet can lose is its appetite. An overrun means shaping missed a rabbit hole: send the project back to shaping, and bet again only on a new pitch that removes the hole. Extension exists only behind the *Rare extension gate* in [`reference.md`](reference.md).
8. Keep **bugs** out of the cycle; being a bug earns no interruption:
   - Most wait for cool-down, when builders work through their own fix lists.
   - A bug too big for cool-down gets shaped and pitched like any other bet.
   - A pile of old ones can take a whole cycle as an occasional bug smash, about once a year.
   - Interrupt a running cycle only for a crisis: data being lost, the app grinding to a halt, or a large share of customers seeing the wrong thing.
9. Let go of every unbet pitch: nothing is filed or tracked centrally. An advocate may bring it back to a later table, and important ideas come back on their own.

Fill **Betting table** in [`templates.md`](templates.md).

**Complete when:** every pitch on the table has a recorded answer to all five screening questions and a decision; every bet has a named team, a slot in the cycle, its four terms, and an armed circuit breaker; and no unbet pitch sits in any backlog.

## 6. Kick off and hand off to builders

Run this step once a bet is placed. From here builders own the project inside the pitch's boundaries. Items 1–5 are the handoff; items 6–10 are the builders' practice: run them yourself when you build the bet, and walk a team through them when it does.

1. Post the **kickoff message**: the cycle dates, each bet, the builders assigned to it by name, and the pitch (whole or distilled) as the team's one reference. Follow it with a kickoff call for the questions the write-up leaves open.
2. **Assign projects, not tasks.** Hand over the whole pitch; builders define their own tasks and approach inside its boundaries. Splitting it into tickets up front puts the pitch through a paper shredder, and nobody stays responsible for how the pieces fit.
3. Hold **done means deployed**: the work is live by the end of the cycle, testing and QA included; a small-batch team deploys each of its projects whenever it is ready within the cycle. Only help docs, marketing updates, and announcements wait for cool-down.
4. Leave the orientation window alone: for about three days builders read the existing system and try dead ends, with nothing to show. Ask for status only when the silence holds past day three.
5. Trust **discovered tasks** over **imagined tasks**: tasks thought up before the work are a guess, and the ones found by doing real work are the true bulk of the project. The list grows as the work advances, so a task count says nothing about progress.
6. Get one piece done in the first week: a vertical slice with working UI wired to working code that anyone can click through.
   - Pick the first slice by three filters in order: **core** (the concept means nothing without it), **small** (finishable in a few days), **novel** (never done before, so finishing it removes uncertainty).
   - Affordances before pixel-perfect screens: wire up raw inputs, buttons, and copy first; styling waits until the piece works.
   - Program just enough for the next step: stub, hard-code, or mock everything that teaches nothing about the problem.
7. Map **scopes** by structure, never by person or role. A scope is a slice of the problem that can be built, integrated, and finished independently in a few days, front end and back end together.
   - Keep one to-do list per scope (together, the **scope map**) and talk about the project in scope names.
   - **Layer cake** (a thin back end spread evenly under the UI): design and programming tasks share one scope. This is the default.
   - **Iceberg** (far more back end than UI, or the reverse): challenge whether the complexity is necessary, then factor the heavy side into its own scopes.
   - **Chowder:** one list for loose tasks that fit no scope; past 3–5 items it hides a scope to draw.
   - Prefix every nice-to-have with `~`, whether a single task or a whole scope.
8. Track every scope as a dot on one **hill** chart: **uphill** is figuring out what to do, **downhill** is executing known work.
   - Report status as position on the hill, never as percent complete or tasks remaining.
   - Push the scariest scopes uphill first.
   - A dot that stops moving is a raised hand: ask which unknown holds it, about the work and never about the person.
9. Apply **scope hammering** all cycle:
   - Question every addition before it becomes work, starting with "is there time for this?"
   - Decide when to stop by comparing down to the **baseline** the customer lives with today, never up to an ideal: better than what they have now is shippable.
   - QA owns the edges; builders own core quality and their own tests.
10. End the cycle on the circuit breaker: deploy, or stop. The only way past it is the *Rare extension gate* in [`reference.md`](reference.md).

Fill **Kickoff message** at kickoff, then **Scope map** and **Hill chart** once real work exposes the first scopes, all in [`templates.md`](templates.md); keep the last two where the builders track their work. Operating detail for items 4–10: *In-cycle mechanics* in [`reference.md`](reference.md).

**Complete when:** the kickoff message is posted with every form field filled and no task breakdown attached. When the run also builds the bet, the project ends deployed inside its cycle or stopped by the circuit breaker, every discovered task sits on the scope map, and every scope has a dated hill-chart dot, except on the first-cycle path in [`reference.md`](reference.md) where the scope map and hill chart start in a later cycle.
