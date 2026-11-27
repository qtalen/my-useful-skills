# Templates and Checklists

## 1. Document skeletons

```
docs/design/
  vision.md               # Vision: north star, user profiles, success picture, hardest scenario, Non-Goals (only current state; historical events go in the roadmap records section)
  architecture.md         # Approach (why we can deliver): golden rules (≤5), structure, key mechanisms; execution reference: stable contracts, technology choices (only current state; historical events go in the roadmap records section)
  decisions.md            # Decision ledger (cumulative ADRs, see below)
  roadmap.md              # Three ledgers: milestone table + batch register + open-items ledger; records section (optional, the project's single event log)
  batches/B##-<slug>.md   # Batch plan: one file per batch
```

### vision.md skeleton

```markdown
# Vision
## 1. North star        # One sentence: for whom, solving what, in what way
## 2. User profiles     # Who uses it, their alternatives, why we win
## 3. Success picture   # The demonstrable scenario when the product holds up (plain description)
## 4. Hardest scenario  # Reverse case: the most demanding real usage the design must withstand
## 5. What we won't do   # Non-Goals, each with "what it guards against"
## 6. Key constraints   # Platform/environment/technical prerequisites (stage 1's inventory lands here)
```

### architecture.md skeleton

```markdown
# Architecture
> What the product relies on to keep its promises. §1–3 (golden rules, structure, key mechanisms) are the approach; the product owner reads here;
> §4–5 (stable contracts, technology choices) are the execution reference, for the session starting work.
## 1. Golden rules  # ≤5, each: rule sentence + what it guards against
## 2. Structure     # Layering diagram (the human-readable kind) + one sentence per layer's responsibility; write only how many parts and what each governs,
                   #   how data flows and what fields are called goes offline
## 3. Key mechanisms # Cross-layer mechanisms, each: the problem to solve, the countermeasure
                   # ↑ The above is the approach: the product's promise to the customer, written in product language

---                # Divider. If changing it changes the product's promise to the customer → above; just the way of doing it → below

## 4. Stable contracts # Interfaces/data formats/protocols stable across batches; written back when a batch is archived
## 5. Technology choices # Table: layer / choice / note (why this one)
                   # ↑ The above is the execution reference: not a layer of the pyramid, for the session starting work (method tool 1)
```

### roadmap.md skeleton

```markdown
# Roadmap
## 1. Milestone table   # Milestone | Theme | Acceptance picture | Dependencies | Status
                    # Write the acceptance picture in the customer's words: at this stop, what can the customer do that it couldn't before
                    # Status is judged by the acceptance picture, not batch progress; when judging, leave evidence (what was demonstrated, what numbers were measured):
                    #   ⬜ not judged | ✅ achieved (date + evidence) | ❌ not achieved (date + reason)
## 2. Batch register   # Batch | Milestone | Form | One-sentence intent | Dependencies | Status | Plan (pointing to batches/B##-<slug>.md)
                    # Milestone column = ownership: which milestone's acceptance picture this batch advances;
                    #   may be blank (support work that advances no picture), blank is the norm, not an omission
                    # Ownership is separate from scheduling: order is execution order and can be rearranged at any time; jumping the queue doesn't change ownership;
                    #   batches belonging to later milestones can be done early
                    # Status same as the batch plan head line (💡/🔨/✅/⏸); archived batches are compressed to index rows (keeping the milestone and form columns)
## 3. Open-items ledger # Things that can wake up: ID | Item | Source | Description | Trigger condition | Status
                    # Three states: 🔴 triggered (awake, pending: decision/start batch/close) / 💤 sleeping (condition unmet) /
                    #   ✅ closed (finished/invalid/moved away); after starting a batch the row flips to ✅ and the description column notes B##
                    # Trigger conditions must be judgeable true or false: event-based (event→action) or time-based (deadline→action);
                    #   e.g., "real client's new logs arrive→evaluate whether to start a batch", "not reproduced for 3 consecutive batches→close"
                    # ID uses O-##, isomorphic to B##/D-##; numbers are issued only to open rows and new rows; ✅ rows are not back-filled
                    # Anything without a writable trigger condition must not be entered: acceptance type→decisions risk table; scope type→vision Non-Goals;
                    #   closed items are compressed to index rows and removed from the table (same discipline as batch archive compression)
## 4. Records (optional, the project's single event log)  # Fact rows: date + number (B/D/O, mechanism events may have no number) + fact + key numbers;
                    # self-contained, no implementation tool paths; record only milestone-level events
                    # (status flips/decisions/mechanism changes/post-archive corrections); process details live in batch plans and implementation artifacts;
                    # architecture/vision have no records section (only current state); repeated recordings of the same event may be merged and compressed, facts must not be rewritten
```

### Batch plan skeleton (batches/B##-<slug>.md)

```markdown
# B## <slug> —— <one-sentence intent>
> Status: 💡 registered | 🔨 in progress | ✅ archived <date> | ⏸ on hold
> Form: feature batch | foundation batch (pinned: <decision>, basis see §4)  # mandatory for foundation batches; judged at registration, confirmed at completion

## 1. Acceptance picture  # One plain sentence describing a scenario—the basis for user acceptance (foundation batches change to measurable criteria, see method tool 11)
## 2. Boundaries          # What this batch does not do (pointing to bible Non-Goals)
## 3. Implementation points # Discussion decisions: modules/contracts involved, fixed parameter values, boundary behavior, rejected options
## 4. Dependencies and relations # Prerequisite batches, related decision numbers (D-##)
## 5. Records             # Appended as they happen: decisions, completions, acceptance conclusions, archive notes
```

## 2. ADR entry format

```markdown
### D-<number> <title>
<date> · active | superseded by D-<number>
Decision: <one-sentence judgeable decision content; use a/b/c sub-items when there are several>
Rationale: <why; preferably cite implementation evidence or a reverse case>
Alternatives: <rejected options and reasons for rejection>
Review: <(appended at closing retrospective) implementation status and evidence pointer; record deviations truthfully>
```

Superseded chain: a revised entry **does not rewrite the original text**; only mark at its head
`superseded by D-<new number>`, and the new entry must cite the old entry and implementation evidence.

## 3. Checklist

**Design phase 0 Intent clarification**
- [ ] The three north-star questions are answered (who the user is / success picture / hardest scenario)
- [ ] The user verbally confirms the vision direction

**Design phase 1 A-priori boundaries**
- [ ] Non-Goals list is non-empty, each with "what it guards against"
- [ ] Key constraints (platform/environment/technical prerequisites) are written in the vision "Key constraints" section

**Design phase 2 Pyramid on disk**
- [ ] `docs/design/` skeleton exists (four documents + `batches/` directory)
- [ ] Golden rules ≤5, each judgeable and paired with "what it guards against"
- [ ] decisions.md is open (≥1 ADR)
- [ ] Every file is reviewed by the user before being written to disk

**Design phase 3 Deepening**
- [ ] Each of the six questions has a verifiable answer (what the goal is / what it will and won't do / how and why that way /
      where it stands now / how success is measured / what is being bet on)
- [ ] Each milestone has a demonstrable picture or measurable criteria
- [ ] The first batches are registered and each has an acceptance picture
- [ ] architecture.md is in two parts: the approach written in plain product language, all implementation details below the divider
- [ ] The bible is written in plain language: an ordinary person can understand it, with no separate "plain-language version"; terms are explained, and conditions, thresholds, parameters are all present (writing discipline 2)
- [ ] TBD has closing conditions (when and by what criteria it is closed)

**Batch loop**
- [ ] Registration creates the file: `B##-<slug>.md` exists (five sections may be empty), the register has a row, the milestone column is filled or explicitly left blank
- [ ] Sweep the ledger before registration: already-triggered 🔴 items are cleared or explicitly rescheduled (skill discipline 8)
- [ ] Form is marked (feature batch/foundation batch); foundation batches pass the three admission questions—rework identification can be stated, basis is on the books (method tool 11)
- [ ] Discussion decisions are written into the batch plan (decisions not on disk don't exist for a new session); pre-work exploration conclusions are in §3/§5
- [ ] The acceptance picture is demonstrable or measurable, with no borrowing (not depending on capability from unborn batches; any necessary downgraded acceptance has its cost noted)
- [ ] Archive seven-piece set: plan frozen and only appended, register row flips to ✅ and compressed to an index (keeping milestone and form columns), new contracts written back to architecture,
      new decisions to the ledger, leftovers moved to the open-items ledger (with trigger conditions that can be judged true or false), ledger swept (triggered items handled/rescheduled/escalated),
      milestones judged (those with no unarchived batches left are judged against the acceptance picture: ✅ achieved with evidence / ❌ not achieved with reason)

**Closing retrospective**
- [ ] Ledger checked item by item with notes (done/deviated/open)
- [ ] New contract-level rulings entered as new ADRs
- [ ] Leftovers moved to the open-items ledger (each with a trigger condition that can be judged true or false)
- [ ] Milestone status markers updated
