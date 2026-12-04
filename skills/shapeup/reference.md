# Shape Up branch reference

Branch mechanics for the `shapeup` run. Each section is reached from the step named in its heading, when that step's condition holds.

## Cycle setup (Step 5)

### Two tracks

- Shaping cannot be scheduled, because unshaped work is risky and unknown. Run it on its own track in parallel with building: while builders spend a cycle on shaped work, shapers prepare what might be bet next, one cycle ahead.
- Keep work on the shaping track away from the wider team until it is bet, so that every concept stays free to be shelved or dropped.
- The track's only output is a pitch. It never emits a spec, a ticket list, a wireframe, or a promise.
- Shaping takes interface, technical, and business judgment in one or two heads. As a team grows, someone moves from in-cycle work to shaping out of cycle.

### Cycle, team, and project size

- Six weeks is long enough to finish something meaningful end-to-end and short enough to feel the deadline from the first day; two-week sprints are too short for that and multiply planning overhead. Another length can suit another team, as long as every bet stays deliberate and capped.
- A team is the designer and programmers the appetite was sized for, plus a QA person for integration testing.
- One team takes one slot per cycle. A big-batch team carries exactly one project for all six weeks. A small-batch team carries a set of small projects that are not scheduled individually: the team orders them itself so that all ship before the cycle ends.
- Form teams per cycle from the pool of builders. A team stays together for the whole cycle, and the next cycle can combine people differently.

### Cool-down

- It is unscheduled on purpose. The end of a cycle is the worst moment to plan, because everyone is busy finishing, and back-to-back cycles leave no room to think about what comes next.
- Builders choose their own work: fixing bugs, exploring ideas, trying technical possibilities.
- Regrouping and planning conversations belong here, so the cycle itself runs without meetings.

### Lists without a backlog

- Anyone may keep a private list: support its recurring requests, product the ideas it hopes to shape, programmers the bugs they want to fix.
- Ideas travel through people. In occasional one-on-ones a department lobbies the shapers for its top issue, and whoever revives an old idea brings its context and purpose along.
- Repetition is the filter: heard once and never again, it was not a real problem; heard again and again, it earns shaping time.

## Screening questions (Step 5)

Stay at high altitude while probing a pitch: design or technical debate gets a few moments, then "we're not doing design here" and back up.

1. **Does the problem matter?** A solution is irrelevant when its problem is not worth solving, and there are always more problems than time, so rank this one against the others on the table. Judgment depends on the seat: a problem touching few customers can still load support disproportionately. A sprawling solution usually means a problem not yet narrow enough: look for the 20% of change that brings 80% of the benefit.
2. **Is the appetite right?** When the time is doubted, the shaper adds context the pitch left out: the case is rare but hurts how customers see the product, or support spends eleven steps on each one. A no on time is often a no on something else, such as a new dependency in a sensitive area: probe with "how would you feel if we could do it in two weeks?" If interest stays low, the shaper lets the pitch go, or returns to shaping for a smaller version or more research.
3. **Is the solution attractive?** Price what the solution occupies for good: a button on a prime screen may solve the problem, but that real estate cannot be spent twice.
4. **Is this the right time?** Weigh the recent mix: too long without a splash of news, too many new features while long-standing requests wait, or a team that has spent several cycles in one area and needs a change. A well-shaped, valuable pitch can lose on timing alone.
5. **Are the right people available?** Staffing is part of the bet. Match people to the project's risk (front-end depth, back-end depth, or a strong scope hammerer where creep is likely), alternate people between small and big batches, and check vacations and leave.

## Betting modes (Step 5)

Locate the product before betting: the same six weeks buy different things in each mode. A new product moves through R&D, production, and cleanup over many cycles; the modes may overlap, and the one-cycle horizon holds in all of them.

### Existing product

- The standard run: shape, bet, build, and ship to customers at the end of the cycle. Everything that is not changing defines the space the new thing must fit, which is what makes shaping in advance reliable.

### New product: R&D mode

- Enter while the product idea is still a theory: the team learns what it wants by building it, so nothing can be reliably shaped in advance.
- Bet the time, not a shaped pitch: a cycle spent spiking the key pieces, with a much fuzzier shape.
- Staff it with the most senior people. Nobody can delegate what they cannot yet describe, and these architectural decisions set the frame every later feature fits into.
- Expect no ship. The best outcome is committed UI and code that become load-bearing structure. Expect scrapwork, and decide cycle by cycle whether to continue, pause, or abandon.

### New product: production mode

- Enter when the main architectural decisions are settled and the product does the few essential things that define it.
- Shaping is deliberate again: the pitch says what to expect at the end of the cycle, and several teams can be bet in parallel, because the R&D precedent shows newcomers where things belong.
- Shipping means merging to the main codebase with no plan to touch it again; customers do not see it yet.
- Features can still be cut before launch. Say so when betting: this cycle is the best swing at the idea, and it may not make the final cut.

### New product: cleanup mode

- Enter in the last phase before launch, for at most two cycles.
- Drop shaping and team boundaries. Leadership directs attention throughout, everyone helps where needed, and fixes merge continuously in the smallest possible bites.
- Test every fix: is it a must-have, or cold feet asking to delay launch?
- Decide the final cut here, with all features visible together. A smaller V1 surface means fewer questions, less to support, and less to maintain.

### Experimental feature in an existing product

- When releasing it to customers feels too risky to bet on, frame it as a production-mode bet: one cycle on a version just functional enough to use internally.
- Bet a second cycle to round it out and ship only if the first one earns confidence; otherwise scrap it.

### Small teams (2–3 people)

- Everyone wears several hats and nobody can protect six uninterrupted weeks, while changing course costs one chat message. Drop fixed cycles, cool-down, formal pitches, and the betting table.
- Alternate instead of running two tracks: set an appetite, shape, build, then shape the next thing, and know at every moment which hat is on. Bets vary in size: two weeks here, three weeks there.
- Keep four invariants: an appetite before a design, shaping before building, a circuit breaker on every bet, and unknowns separated from knowns so the unknowns go first.
- Adopt the full structure when coordination starts eating the time and things slip through the cracks.

### First cycle for a team new to the method

- Shape one significant project that fits comfortably in six weeks; be conservative.
- Reserve one designer and two programmers for the whole six weeks with a guarantee of no interruptions, and give them a shared room or channel.
- Skip the betting table and plan this one project directly. Run Step 6 through its first slice, without the scope map and hill chart its criterion names; add scope maps in a later cycle and the hill chart after that, each once the previous practice is habit.
- With no control over builders' time, start by shaping one better-bounded project and send it through the existing scheduling process; or start with six-week cycles alone and let the breathing room create demand for shaping.
- Judge the cycle by whether the project shipped and felt worth six weeks, not by how each hour was spent.

## In-cycle mechanics (Step 6)

### Orientation

- The quiet looks like nothing: no tasks checked off, nothing deployed, little talk. Each builder is reading the relevant code, rereading the pitch, and trying short dead ends to find a starting point.
- Asking for visible progress in these days pushes that exploration underground. Make "I'm still figuring out how to start" an acceptable status.
- Programmers start at once: the pitch names the moving parts, which is enough for foundational modeling before any design exists. They cannot finish a piece until they know where it leads in the UI.
- Record every discovered task as it appears: an affordance with no obvious home on mobile, copy that breaks the first layout, a method elsewhere that will need updating.

### First slice

- Watch for the failure it prevents: design that is not wired stays hypothetical, back-end logic without a UI cannot be judged, and a team with many tasks done has nothing that works.
- Start in the middle. Skip login, setup, and creation flows, and stub whatever is needed to reach the interesting problem.
- Judge the first UI on three questions: does it make sense, is it understandable, does it do what we want? It may look like a breadboard, with default styling and just enough hierarchy to be usable.
- A patchy back end is the goal: a controller that renders templates without a model, a model fragment with mock data and no create or update, routes that only link stubbed screens, a hard-coded password in place of real authentication.
- Work as a loop on one piece: design and programming take turns adding affordances, wiring, and styling, and click through the live result after each turn to choose the next one.

### Scope diagnostics

- Scopes cannot be planned. Collect the first discovered tasks in one unscoped list and expect real scopes at the end of week one or the start of week two, with lines redrawn and names changed as dependencies surface.
- Scopes are right when the whole project is visible and nothing worrying hides in the details, conversations flow in scope names, and a new task has an obvious scope to land in.
- Redraw when:
  - nobody can say how done a scope is: its tasks are unrelated, so factor one group out;
  - a name fits any project ("front-end", "bugs"): it is a grab-bag that never finishes, so slice by structure and file each bug under the scope it affects;
  - a scope is too big to finish in days: split it so the cycle has wins along the way.
- Before accepting an iceberg, ask: is this complexity irreducible, do we need that fancy UI, could the back-end process be built with fewer interdependencies? Factor the UI out only when it does not depend on the hard part.

### Hill-chart operation

- The builders who hold the context move the dots; everyone else reads the chart and its history instead of asking for status.
- A stuck dot has two possible causes. A real unknown: workshop that one problem, with senior help or by reworking the concept. A composite scope whose parts sit at different stages: split it into scopes that move independently.
- To sequence, ask of every uphill scope: if time ran out, could we still whip this together at the end? Take the scopes where the answer is no first. Get them over the top, check for anything else critical, and only then finish downhill work.
- Leave routine work for last, because work expands to fill the time: a notification email takes a day in the final week, or weeks when started early. A well-sequenced cycle ends with the important scopes done and a tail of nice-to-haves.

### Scope hammering

- Scope grows on its own as the work exposes detail; no one is at fault. The answer is constant cutting by the builders, who have the authority to do it.
- Hammer anything proposed mid-cycle with these questions:
  - Is this a must-have for the new feature? Could we ship without it? What happens if we do?
  - Is it a new problem, or one customers already live with?
  - How likely is the case, and what is the real impact when it happens?
  - Which customers see it: everyone, or an edge? How well does that use case match the intended audience?
- A must-have becomes a task on its scope. Marking an item `~` is itself the hammering: most marked items are never built.
- To compare down, ask how customers solve this today, which workaround the feature removes, and how much longer they should wait while design A is weighed against design B.
- Cutting scope lowers no standard: code, visual design, copy, and performance stay at full quality on everything that ships.

### QA edges

- QA comes in toward the end of the cycle and hunts edge cases outside the core flow. Leave room for it: finish the essential scopes early and coordinate the timing.
- QA is a level-up, not a gate: the project can ship without it.
- Every QA finding is a discovered task that starts as a nice-to-have. Keep findings on their own list; builders promote the true must-haves by moving each into the scope it affects, which reopens that scope.
- Code review follows the same logic: no checkpoint. A senior reviews when time allows, as teaching.

### Rare extension gate

- Extend by at most a couple of weeks, inside cool-down, and only when both conditions hold:
  1. Every outstanding task is a must-have that survived every attempt to hammer it.
  2. All outstanding work is downhill: no unsolved problem, no open question.
- Any uphill work at the end of the cycle is a hole in the shape: the gate stays shut, the circuit breaker fires, and the next cycle goes to something else.
- Even with both conditions met, prefer enforcing the appetite. Extensions that recur point to a shaping problem or a team performance problem.

## Post-ship (after a release)

- Let the storm pass. A release draws requests, bugs, and pushback, even for purely visual changes, and the loudest reactions come from a small minority. Wait a few days before reacting, and hold on to why the change was made and whom it helps.
- Stay debt-free. Every post-ship request and non-crisis bug is a raw idea and gets a gentle "no": a "yes" spends the next cycle's clean slate. The shipped project was one bet; more time on it takes a new bet, won at the next table against everything else.
- Shape feedback before acting on it. A request that truly matters becomes the first item on the next cycle's shaping track while the teams build something else; its pitch goes to the table after that. Urgency earns shaping priority, never a bypass.
