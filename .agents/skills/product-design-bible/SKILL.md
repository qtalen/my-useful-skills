---
name: product-design-bible
description: Product strategy design methodology. Turn a rough idea into a complete product design and break it into batches for continuous iteration (what the goal is, what it will and won't do, how and why it is done that way, where it stands now, how success is measured, what is being bet on). Implementation methodologies govern how to get a single change right; this skill governs the product's timeline—where it came from, what happened in the past, where it is now, and what it will do next. Use when starting a new project or when product strategy design is needed. It defines only the output contract; the host leads the conversation style.
---

# Product Design Bible

## Positioning

Change-based implementation methodology answers "**how to get this one change right**". This skill answers the four timeline questions of a product:

- Where did the product come from, and why does it exist? — vision
- What happened in the past, and why did it become this way? — decisions (decision ledger)
- Where is it now? — the status column of the roadmap batch register
- What will happen in the future? — the roadmap batch queue and the open-items ledger

A product has two layers of documents:

- **Design bible (for humans)**: answers the audience's six questions—what the goal is, what it will and won't do,
  how and why it is done that way, where it stands now, how success is measured, what is being bet on.
  By reading **only this document**, the product owner can fully understand how the product will be built and where it currently stands.
- **Implementation artifacts (for LLMs)**: change documents escaped from batch plans, which guide the model into turning them into code implementation.

This skill produces the bible and batch plans; batch implementation is taken over by any implementation methodology or human team.

Scope: this skill answers "how to do it and how success is measured"; "whether to do it and whether it can be done" are prior decisions
and are out of scope for this skill.

Conversation style (divergent/convergent/questioning rhythm) is led by the host; this skill defines the **output contract**:
what must exist at the end of each stage and what criteria it must meet.

## Document system

```
docs/design/
  vision.md               # Vision: north star, user profiles, success picture, hardest scenario, Non-Goals (only current state; historical events go in the roadmap records section)
  architecture.md         # Approach (why we can deliver): golden rules (≤5), structure, key mechanisms; execution reference: stable contracts, technology choices (only current state; historical events go in the roadmap records section)
  decisions.md            # Decision ledger (cumulative ADRs)
  roadmap.md              # Three ledgers: milestone table + batch register + open-items ledger; records section (optional, the project's single event log)
  batches/B##-<slug>.md   # Batch plan: one file per batch
```

architecture.md has two parts: the upper part is the approach (why the product can keep its promises), for the product owner to read;
the lower part is the execution reference (stable contracts, technology choices), for the session that starts work (method tool 1).
Stable contracts (interfaces, data formats, protocols) are written back into the lower part when a batch is archived;
batch-level details live only in batch plans, and the bible does not duplicate them.

## Output contract

### Design phase (once; redo on a major pivot)

| Stage | Required artifacts | Completion criteria |
|---|---|---|
| 0 Intent clarification | Vision consensus (may be verbal/draft) | The three north-star questions are answered: who the user is, what success looks like, what the hardest scenario is |
| 1 A-priori boundaries | Boundary consensus | Non-Goals list is non-empty; key constraints (platform/environment/technical prerequisites) are written down |
| 2 Pyramid on disk | `docs/design/` skeleton + decision ledger | Golden rules ≤5 and each is paired with "what it guards against"; the ledger is open |
| 3 Deepening | Complete bible + first batch of batches | Each of the six questions has a verifiable answer (a demonstrable scenario or a measurable number); the first batches are registered and each has an acceptance picture |

Stages 0–1 can be completed in pure conversation (no disk writes required); from stage 2 on, every file **must be reviewed by the user before being written to disk**.

### Batch loop (repeat until the product stops iterating)

| Step | Action | Discipline |
|---|---|---|
| Register | The user says "this is a batch" → create `batches/B##-<slug>.md` (five sections may be empty), add a row to the register (fill the milestone column with the owner; may be left blank) | Registration has zero threshold; plan quality is the user's responsibility; mark the form—feature batch/foundation batch (foundation batches pass the three admission questions, see method tool 11); any 🔴 item already triggered before registration must first be cleared or explicitly rescheduled (discipline 8) |
| Complete | Decisions, parameters, and boundaries from discussion are written into the corresponding plan sections at any time | Decisions are recorded on disk as they happen (writing discipline 6); conclusions of pre-work exploration all go into §3/§5, and anything not on disk is considered unexplored |
| Start | The user directly says "implement batch N" in a new session, and the implementation methodology takes over | This skill does not define this action; the new session relies only on the bible + that batch's plan |
| Accept | The user judges the result against the batch's acceptance picture | Archive only when it meets the bar; if not, the user decides (fix and re-verify, or overturn into the ledger) |
| Archive | Freeze the plan and only append notes; flip the register row to ✅; write back new contracts to architecture; add new decisions to the ledger; move leftovers to the open-items ledger (with trigger conditions that can be judged true or false); sweep the ledger: items whose trigger conditions are already met are handled/rescheduled/escalated on the spot (💤→🔴), no skipping; judge milestones: if no unarchived batches remain under a milestone, judge it against the acceptance picture—mark ✅ with evidence (what was demonstrated, what numbers were measured) if met, or ❌ with the reason if not | Archived batches are compressed to index rows in the register (keeping the milestone and form columns) |

Scheduling is free: the order in the register is the execution order and can be rearranged at any time (the dependency column helps judge);
any batch can have a detailed plan written first—plan depth is unrelated to scheduling.
Ownership is recorded separately: the milestone column answers "which milestone's acceptance picture does this batch advance" and may be left blank; jumping the queue does not change ownership (method tool 11).

## Writing discipline (human readability first)

1. **Audience check (six questions)**: before the whole bible is written to disk, ask yourself—can a product owner who doesn't understand implementation answer these by reading only this documentation:
   1. **What is the goal?** (for whom, what problem it solves, what success looks like)
   2. **What will it do, and what won't it do?** (both sides—scope and boundaries; Non-Goals must not be downgraded)
   3. **How is it done, and why that way?** (the big direction + rejected alternatives and reasons)
   4. **Where is it now?** (milestones + batch register + real progress)
   5. **How is success measured?** (overall success criteria + acceptance picture for each step)
   6. **What is being bet on?** (key assumptions; what happens if the bet is wrong; what was given up for it)

   If you can't answer all of them, it's not finished.
2. **Write plainly**: the bible is for humans; write in language an ordinary person understands at a glance—short sentences that make clear who does what when
   and what result they get; don't pile up jargon or write convoluted abstract sentences; put explanations into the sentences, not in a separate
   "plain-language version". Plainness must not be bought by deleting things: exceptions, thresholds, parameters, terms, interface names, and file paths
   should stay as they are—the AI develops against the bible, so drifting meaning equals changing the contract.
   Example: "Event-sourcing spine—all operations are recorded in an append-only ledger; replay the ledger to reconstruct the current state".
3. **Status visible**: roadmap (milestone table and batch register) always reflects real progress.
   Humans can open the bible at any time and know "where my product stands".
4. **Decision = ADR**: every decision written to disk is an entry in the ledger: decision, rationale, rejected alternatives (task-level execution details don't go in).
   Revisions must cite implementation evidence and leave a superseded chain; overturning without evidence is forbidden.
5. **Signpost and map separated**: AGENTS.md holds only pointers (must-read every session, must be stable);
   the bible holds content (a living document). The two do not duplicate, to avoid contradicting each other.
6. **Record decisions on disk as they happen**: batch decisions made in conversation (fixed parameter values, boundary behavior, rejected options) are written into the batch plan on the spot.
   The batch plan is the only handoff surface—**a decision not on disk does not exist for a new session**.
7. **Red-line subtraction**: the roadmap sets a line-count red line (set by the project, e.g., 300 lines); hitting it triggers subtraction—
   archived batches are compressed to index rows, started/closed items are removed from the ledger, completed items are struck out.
   Event log as a single point: record entries live only in the roadmap records section (and the batch plan records section);
   architecture/vision hold only current state; repeated recordings of the same event in multiple places may be merged and compressed into one, but facts must not be rewritten.
8. **Open items can be woken up**: the ledger holds only things that can wake up. Each item = an O-## number + a trigger condition
   that can be judged true or false (event-based `event→action` / time-based `deadline→action`) + a three-state
   (🔴 triggered · pending (decision/start batch/close) / 💤 sleeping / ✅ closed);
   trigger conditions may reference other numbers (e.g., "O-02 decision finalized→re-judge downstream items").
   Anything without a writable trigger condition must not be entered—"when needed/as necessary" cannot be judged true or false: acceptance-type items go to the
   decisions risk table, scope-type items go to vision Non-Goals. Before registering a new batch,
   already-triggered 🔴 items must first be cleared or explicitly rescheduled.

## Host collaboration

- Conversation style is entirely led by the host mode (e.g., planning mode, exploration mode, brainstorming mode)
- This skill's role in conversation: at any moment it can answer "which artifact's which criterion are we working on"
- When the host is in read-only mode (e.g., planning/exploration mode): outputs are presented in conversation first, and writing to disk is deferred
  until after switching out; confirmation points are merged into one (one content confirmation serves as the basis for both writing to disk and mode switching)
- Topic level determines leadership: strategic level (vision/boundaries/approach/milestones/batch planning) → this
  skill's contract applies; implementation level (a change/interface/bug) → yield to the implementation methodology
- Host hard constraints always take priority over this skill's process preferences

## Batch plan (batches/B##-<slug>.md)

The only handoff surface for a batch—when a new session starts work, it has only the bible and this file. Five sections:

1. **Acceptance picture**: a one-sentence plain description of the scenario, the basis for user acceptance (foundation batches downgrade to measurable criteria)
2. **Boundaries**: what this batch does not do (pointing to bible Non-Goals)
3. **Implementation points**: discussion decisions—modules/contracts involved, fixed parameter values, boundary behavior, rejected options
4. **Dependencies and relations**: prerequisite batches, related decision numbers
5. **Records**: appended as they happen (decisions, completions, acceptance conclusions, archive notes)

The title is the one-sentence intent (`# B## <slug> —— <one-sentence intent>`).
Registration has zero threshold: all five sections may be empty when the file is created, and completion has no time limit. After archiving it is frozen, and only notes may be appended.

## Closing retrospective

Enter when a milestone is reached or the user requests it:

1. Check the ledger item by item: annotate each decision with its implementation status and evidence pointer
2. Annotate deviations truthfully (append a note to the original entry; do not rewrite history)
3. Move leftovers to the open-items ledger (with trigger conditions that can be judged true or false)
4. Update milestone status markers

Method tools see `references/method.md`, document skeletons and checklists see `references/templates.md`.
