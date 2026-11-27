# Toolbox of Ideas

Eleven tools, all serving the design of the output artifacts.
Each includes: what it is, how to use it, when not to use it.

## 1. Pyramid decomposition

**What it is**: a layered document structure—vision (why) → approach (why we can)
→ milestones (what more the customer gets at this step)
→ batches (two forms: feature batch = the smallest perceivable feature / foundation batch = pinning down contracts and structural shape, living in batches/).
Upper layers are stable, lower layers change often; when an upper layer changes, all lower layers are rewritten.

**How to use**: write top-down, verify bottom-up—every lower-layer decision can point to a basis in an upper layer;
anything that can't point to one is either over-design or something the upper layer missed.
Milestones are cut by progressive customer value: each stop the product becomes able to do one more thing it couldn't do before, demonstrable on the spot.
Customer means the person who judges the product's value (for self-use products, the product owner). Things the customer can't perceive (scaffolding,
resource pipelines, logging) do not get milestones; they go to batches.
The approach layer answers "what does the product rely on to deliver its promises" (the third of the six questions: how and why that way)—vision,
milestones, and batches do not answer it. It lives in architecture.md; one file with two parts, each with a reason to stay:
- **Approach** (golden rules, structure, key mechanisms): the product's promise to the customer, written in product language,
  readable and judgeable by the product owner
- **Execution reference** (stable contracts, technology choices): not a layer of the pyramid but material laid under the approach.
  It is in this file because a new session starting work reads only the bible and batch plans and has no tech lead to ask—
  if it isn't written into the file it will certainly read, every new session will decide it all over again

To decide which part a piece of content belongs to, ask: if it changes, does what changes the product's promise to the customer, or just the way of doing things?
Technology choices that determine whether the customer can use the product are promoted to golden rules; the rest are only recorded as choices.

**When not to use**: one-off small tool/script projects, where the pyramid is only its tip (a single README is the bible).

## 2. Boundaries first, then scope

**What it is**: before starting design, write down "what not to do"—Non-Goals and key constraints (platform/environment/technical prerequisites).
Once boundaries are clear, the doable scope emerges by itself.

**How to use**: Non-Goals are as serious as goals; each boundary is paired with "what it guards against"
(which kind of rework/loss of control).

**When not to use**: exploratory projects (the goal is to probe the boundaries)—here the boundary itself is the output; write it into TBD.

## 3. Golden-rule thinking

**What it is**: converge the approach into ≤5 golden rules, each a **judgeable rule** rather than a slogan.

**How to use**: format = one rule sentence + one "what it guards against". Example: "The orchestrator is deterministic code, not an LLM
(guards against loop control running away and uncontrollable consumption)". More than 5 means the priorities aren't clear yet.

**When not to use**: domains where rules can't hold (e.g., visual/copy style)—use a rubric there instead of rules.

## 4. Acceptance picture

**What it is**: every milestone and batch must be describable as "a picture the user sees"; a feature list alone is not enough.
Pictures have three layers, same shape, different levels:

- **Success picture** (vision): what the customer can do when everything is finished
- **Milestone picture**: what more the customer gets at this stop—it holds only when several batches are combined; it is what the customer looks at to see progress
- **Batch picture**: what this batch produces—it holds within a single batch and is the basis for accepting the work

**How to use**: format = one plain sentence describing a scenario. Example: "'I don't understand ML, I just state my wish' → the system drafts a contract
→ the user approves and it starts running". If you can't write a picture, the definition doesn't hold yet.
To decide which level a picture belongs to, ask two questions: is it a promise or the work—saying "what the customer can get now" is a milestone picture,
saying "which piece we are going to build" is a batch picture; will it change with scheduling—what changes with scheduling is a batch picture,
what doesn't change with scheduling and means a direction change when it does is a milestone picture. The number of batches is not a criterion; one stop may have only one batch.

**When not to use**: internal refactoring/infrastructure work—give measurable criteria (measurable acceptance for foundation batches is
the proper form, not a regret, see tool 11).

## 5. ADR ledger discipline

**What it is**: all decisions go into the ledger (ADR); an entry = decision + rationale + **rejected alternatives** + evidence pointer.
Living document: revisions must cite implementation evidence and leave a superseded chain.

**How to use**: rejected alternatives are as important as the decision—they record "why we didn't take that path" and prevent stepping into the same pit
when overturning. Revising an old entry adds a note only and does not change the original text.

**When not to use**: purely task-level completions (those that don't touch contracts) are not entered, to keep the ledger from becoming an event log.

## 6. Signpost and map separated

**What it is**: AGENTS.md is the signpost (must-read every session, thin, stable, holds only pointers);
the design bible is the map (thick, alive, holds all content).

**How to use**: every fact that appears in the signpost must be "a pointer to the map";
the same content appearing in two places = they will certainly contradict someday.

**When not to use**: projects without a coding agent—the signpost degrades to a one-page README.

## 7. Reverse-case thinking

**What it is**: stress-test the design with a concrete "hardest user scenario"—it forces out mechanisms that ordinary discussion
cannot produce.

**How to use**: pick a real, demanding, sharply bounded scenario (e.g., quantitative investing—non-stationary,
backtests easily self-deceiving, long feedback cycles), ask "where does the current design lie/fail in this scenario",
and turn the answers into mechanisms written into the bible.

**When not to use**: when the scenario has no intersection with the product—forcing it in creates irrelevant complexity.

## 8. Change layered routing

**What it is**: all feedback during product use is first classified by layer, then acted on:

- **L0 implementation bug**: already specified by the contract, implementation doesn't match → fix the code directly, don't touch documents
- **L1 behavior detail**: within existing capability but unspecified/ambiguous → complete the contract, then implement
- **L2 capability module**: a whole feature never designed → put it in the open-items ledger; after starting the batch, go through the batch loop
- **L3 architecture mechanism**: a cross-cutting structure is missing → ledger first → architecture addition → register a batch to implement
- **L4 product direction**: affects vision/milestone ordering → revise vision and roadmap + ledger

**How to use**: a rule of thumb for judging—some behavior (L1) / some capability (L2) / system skeleton (L3) / where we are going (L4);
the contract is not broken, just not met = L0. Hard rule: code first and documents afterwards is forbidden; the order is always
decision → contract → implementation.

**When not to use**: greenfield bootstrap phase (no contracts to violate yet; everything is inside the design loop).

## 9. Living-document discipline

**What it is**: the mechanism by which the bible evolves in sync with implementation—batch archive write-back (new contracts back to the architecture's execution reference, new decisions to the ledger,
register rows flip status), closing retrospective (check the ledger item by item, deviations documented), explicit TBD management (a blank is also a deliverable).

**How to use**: execute write-back at every batch archive and milestone close; do not bother the bible item by item during normal times.

**When not to use**: when documents are out of sync and nobody reads them back—fix "someone reads it" first, then talk about "keeping it fresh".

## 10. Audience six questions (decision completeness check)

**What it is**: the bible's acceptance standard—can a product owner who doesn't understand implementation answer these by reading the documents alone:

1. What is the goal? (for whom, solving what, what success looks like)
2. What will it do, and what won't it do?
3. How is it done, and why that way? (big direction + rejected alternatives)
4. Where is it now? (milestones + batches + real progress)
5. How is success measured? (overall success criteria + acceptance picture for each step)
6. What is being bet on? (key assumptions; what happens if the bet is wrong; what was given up for it)

**How to use**: as a self-check before the whole bible is written to disk; failing to answer all means the bible isn't finished,
not "ship first, fix later".

**When not to use**: internal technical proposal documents (the audience is engineers and can be simplified; success/failure criteria merge into acceptance).

## 11. Batch decomposition

**What it is**: the bottom layer of the pyramid—splitting milestones into batches. Batches have two forms:
- **Feature batch** (default): the smallest user-perceivable feature, with an independent acceptance picture, completable in one change
- **Foundation batch** (exception, explicitly marked): a batch that pins down contracts/structural shape at the opening of a new capability domain—
  the output is decisions, not features; code is just the carrier

**How to use**:
- Form three-way branch (judge in order, ensuring a unique answer):
  1. Has an independently demonstrable picture (without borrowing capability from unborn batches) → feature batch
  2. Picture not independent + core deliverable is contract/structure → foundation batch, pass the three admission questions
  3. Picture not independent + core deliverable is content/behavior → sign of over-splitting; reconsider boundaries and consider merging batches
- Feature batch granularity three questions—can the user perceive it? does it fit in one change? can it be accepted independently?
  "User" includes the product owner/operator (normal for self-use products). Only when all three are yes is it a batch;
  blocks that would take weeks of work continue to be split, cut by "the picture the user can demonstrate", not by technical layer
- Foundation batch admission three questions (the first two are substantive criteria—failing them means no batch may be started; the third is a formal requirement—
  if missing, write it rather than merge batches):
  1. **Rework identification**: it pins down structural shapes with high overturning cost (contract/interface/layering/lineage);
     when starting the batch, you can say "if we don't pin it down first, which later batch will be reworked"
  2. **Basis on the books**: the decision being pinned must point to an existing entry in the ledger/architecture.md; if it can't, add an ADR first
     (L3 path, see tool 8) and then register—after adding, it can still be a foundation batch
  3. **Explicit marking**: mark "foundation batch" in the register and the plan's head line; acceptance uses measurable criteria
     and does not package a product picture
- Over-splitting signals (limited to feature batches; picture downgrade for foundation batches is the proper form and doesn't count as a signal): the acceptance picture
  needs downgrading or borrowing to be judged within this batch—mock substitutes for real capability, real acceptance is postponed to later batches,
  the picture borrows capability from unborn batches. When it appears, reconsider boundaries and consider merging batches; if a downgraded acceptance itself has regression-
  defense value it may be kept, but at batch start you must know this is the cost of over-splitting
- Plan depth follows decision density, not volume, and is unrelated to scheduling—foundation batches are naturally deep to the contract-signature level,
  and feature batches with high decision density are equally deep
- Ideas first go into the open-items ledger; only when the user says "start the batch" is it registered as a batch. At registration, judge the form by the one-sentence intent,
  and confirm or re-mark when completing. Registration order is execution order and can be rearranged at any time—far-off batches can be just empty skeletons
- Ownership and scheduling separated: at registration, fill the milestone column—which milestone's acceptance picture this batch advances (if it advances several, fill in
  the one used first). Scheduling is separate: batches belonging to later milestones can be done early; jumping the queue does not change ownership.
  Support work that advances no picture (observability, configuration, test infrastructure) is left blank, and blank is the norm, not an omission.
  Signals: several blank-ownership batches pile up around the same theme, or a batch does something beyond its planned picture—the milestone layer missed something;
  add a milestone row (with a ledger entry), don't stuff it into an old milestone

**When not to use**: pure documentation edits, one-off small tasks—just do them, don't start a batch.
