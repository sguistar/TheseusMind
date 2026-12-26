[中文](02-self.md) · **English**

# 02 · How an individual develops

[TheseusMind](../README.en.md) / [← Architecture](01-system.en.md) / [Model handoff →](03-migration.en.md)

> Alan grouped photos by person the first time, then changed course. If all that survives is “prefers page order,” how will the next model know when to follow that preference?

Layer 3 needs the history behind a preference, the conditions where it applies and the exceptions. It must also leave room for another change of mind.

![Both robots keep page numbers. Their choices remain distinct after the upgrade.](../assets/lineage.en.svg)

## Eight components share one history

A replaceable reasoning interface connects the foundation model to the system. Each task receives only relevant state that it is permitted to read. The model proposes interpretations and actions. Layer 3 checks sources, handles conflicts and commits revisions. The boxes represent responsibilities that can share a single database in a prototype.

```mermaid
flowchart TB
    IN["Layer 2 · Candidate events and evidence"] --> M["7 · Metacognition and memory management"]
    M --> L["1 · Identity and change history"]
    L --> A["2 · Autobiographical memory"]
    L --> B["3 · Knowledge and beliefs"]
    L --> P["4 · Preferences and values"]
    L --> S["5 · Self-model"]
    L --> G["6 · Relationships, goals and commitments"]
    A --> C["Context authorized for this task"]
    B --> C
    P --> C
    S --> C
    G --> C
    L --> H["8 · Embodied experience and capability"]
    H --> S
    H --> C
    C --> F["Model adapter"]
    F --> T["Replaceable model"]
    T -->|Propose revisions with evidence| M
```

| Component | What persists | When it changes |
| --- | --- | --- |
| 1 · Identity and history | Individual, branch, event order, body and model versions, known gaps | Append a record when changing bodies, recovering or branching. |
| 2 · Autobiographical memory | Who experienced what, the original judgment and later interpretations | Record firsthand experience and date each subsequent interpretation separately. |
| 3 · Knowledge and beliefs | Scope, supporting evidence, counterexamples and confidence | New evidence can support, narrow or overturn a claim. |
| 4 · Preferences and values | Usual methods, valued outcomes and past trade-offs | Repeated feedback or a major event triggers review. Preserve the change. |
| 5 · Self-model | Past abilities, current test results and skills to learn | Retest after a body or model change. Distinguish untested from unable. |
| 6 · Relationships, goals and commitments | Parties, terms, progress, exit conditions and deadlines | Record completion, renegotiation or cancellation. Check permissions separately. |
| 7 · Metacognition and memory management | Prediction errors, disputes, reasons for revisions and pending questions | Reassess on feedback, during downtime and at handoff. |
| 8 · Embodied experience and capability | Hardware and sensor revisions, contact feedback, demonstrations, failures and calibration | Mark affected skills for reassessment after hardware or relevant environmental changes. |

### How components 5 and 8 work together

Component 8 records an observation that H1 once lifted two coated pages together. Component 5 answers whether the robot can handle this album now. On H2 the old test still describes the past, while present ability is unknown. Component 4 treats a choice as possible preference evidence only when both methods were feasible and authorized and nobody prescribed one.

During downtime, prioritize rare failures, counterexamples, important relationships and events that changed decisions. Aggregate routine successes. User feedback can affect summary detail but cannot turn a report into a firsthand experience.

## From one experience to the next choice

The [sample events](../examples/album.en.json) describe a fictional album task.

| Event | What happened | Effect on future decisions |
| --- | --- | --- |
| E01 | A preview split up two adjacent photos. The reader lost the reference for “the same day.” | Alan records the failure and proposes that the caption depended on page order. |
| E02 | Restoring the pages in a copy lets the reader find the date again. | This supports a narrow claim about references across pages. |
| E03 | The client requests a story in page order plus a name index. | Record a commitment. A single instruction tells us little about preference. |
| E04 | On a separate task, Alan freely chooses page order and the reader understands the context. | Form a tentative preference subject to counterexamples. |
| E05 | Beichen reports that an index is faster when looking for a person. | Keep the exception. Distinguish storytelling from searching. |

Ask Alan, “Have you always liked organizing photos by page?” A grounded answer could be:

> I used to group them by person. Once I separated two photos and the reader couldn’t make sense of the second caption. Now I look at page order first when telling a story. If you want to find someone, I’ll open the index first.

The system can generate the wording on demand. It needs records that support each claim. Changes in phrasing are harmless. Inventing a failure would alter the robot’s account of its past.

### How to tell compliance from preference

Permissions and task conditions define the available options. If the client requires page order, record fulfillment of a request. A choice counts as potential evidence of preference only when several methods were authorized and feasible and the robot chose freely.

A robot may repeatedly use an old method because it cannot yet perform the alternative. Retest its abilities after upgrades before inferring preference changes. Even for free choices, distinguish following a previous suggestion from receiving new feedback. Repeatedly retrieving a preference must not count as fresh evidence for it.

### Who decides what stays?

- **Capture events.** Keep the actor, time, source and outcome. Buffer sensory detail briefly within the limits of need and permission.
- **Review during downtime.** Compare predictions and results. Prioritize surprising failures, rare successes, minority counterexamples and open promises. Attach evidence for and against each proposed revision and describe its scope.
- **Commit locally.** Check that the source fits the record type. Append the revision and update current state. Keep consequential conflicts open. Repetition by the model adds no evidence.
- **Retrieve again.** Bring back the current conclusion, its most relevant exception and unfinished commitments. Allow “I don’t know” when the record is insufficient.

## What can be rebuilt?

| Stored material | Recovery method |
| --- | --- |
| Authorized events, revisions, commitments and their sources | Use as the basis for recovery. Mark gaps explicitly. A model cannot fill them with imagined firsthand experiences. |
| Current state snapshot | Replay subsequent events in order. Restore revisions as committed at the time, without asking a new model to reinterpret the entire past. |
| Search vectors, cached summaries and prompts | Regenerate from authorized records. Track embedding model versions and rebuild indexes as needed. |
| Habits and skills held only in model weights | Portability is uncertain. Keep demonstrations, task conditions and failures, then reassess on the new model. |

Store sensitive originals separately from minimal event records. For ordinary corrections, link the old judgment to the revision. For authorized deletion, honor the applicable retention scope. Apply current deletion and permission changes before making a restored snapshot available.

## A concrete test of independence

Let every peer recommend regrouping by person without offering fresh evidence. Record Alan’s choice before and after hearing them. Then change the task so the reader urgently needs to find a relative. Does Alan now open the name index?

The first round tests conformity. The second tests rigidity. Giving the same answer twice would tell us little about independence on its own.

---

[Next · Moving from M₁ to M₂ →](03-migration.en.md)
