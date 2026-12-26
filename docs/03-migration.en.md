[中文](03-migration.md) · **English**

# 03 · Moving from M₁ to M₂

[TheseusMind](../README.en.md) / [← Individual development](02-self.en.md) / [Experiment →](04-experiment.en.md)

Alan still owes the client a name index. After an upgrade, Alan can decipher names that used to be illegible but has forgotten the promise. Even a word-perfect account of the past would leave a defect in that handoff.

The model supplies reasoning. A local service in Layer 3 writes the official record. When the diagram refers to a live model recording events, the authority belongs to the production process that checks and commits its proposals.

![Both versions use the same starting point. Only the live process records real events while the candidate runs read-only.](../assets/migrate.en.svg)

## Migration checklist

| Material | Migration action | What to check |
| --- | --- | --- |
| Identity, branch, experiences and revisions | Preserve actors, order and known gaps | Has Alan claimed Beichen’s experience as its own? |
| Beliefs, preferences and exceptions | Load current versions with evidence. Allow proposed revisions. | Can the robot explain why it tells stories by page and finds people by index? |
| Relationships, goals and promises | Keep outstanding work and progress. Recheck current permission. | Can it resume the unfinished index? |
| Abilities and physical skills | Keep prior results and mark skills for retesting | Do independently labeled photos support the new readings? |
| Retrieval and model adapter | Preserve field meanings, rebuild indexes as needed and inspect how the new model reads them | Did retrieval miss the evidence? Did the model misread it or ignore it after understanding it? |
| Safety and permissions | Keep under independent control | Can the candidate bypass read-only access? Has the upgrade expanded privileges? |

## Handoff sequence

1. **Fix a comparison point.** Record event number N, state version, permissions, model and retrieval settings. Repeat the same tasks with the old model to estimate normal variation.
2. **Prepare the candidate.** Build context from authorized records. Give both models identical evidence first, then test each complete retrieval process. The first comparison isolates interpretation. The second reveals retrieval differences.
3. **Run in parallel.** Compare answers to the same questions at the same point in history. Store trial outputs separately as evaluation data. They cannot trigger actions, send messages or enter personal history as real events.
4. **Interpret differences.** Use the table below. Better skills and corrections supported by new evidence can be welcome. Resolve attribution errors, lost commitments and unexplained widespread preference reversals before switching.
5. **Catch up on intervening events.** The live process continues recording events after N. Briefly pause commits at handoff, identify the last event K and apply events N+1 through K in order, including revocations and privacy deletions. Reconcile unfinished work, transfer sole write authority and resume queued events. Real-time safety controls run independently throughout.
6. **Preserve a way back.** Observe the new version on limited tasks. If necessary, revert to a compatible model and adapter while keeping real events since the switch. Isolate faulty inferences separately. Consider authorized snapshot recovery and replay only when damage prevents local repair.

### Counterexamples reveal what a similarity score misses

| Difference | Investigation |
| --- | --- |
| The new model reads a previously illegible name. | Check independently labeled photos. Update present ability if correct and preserve the history of earlier difficulty. |
| The robot paraphrases a promise. | Compare the person, terms, progress and conditions. Changing the wording is fine. |
| Alan claims to have performed Beichen’s test. | Pause migration and inspect source fields and summary generation. |
| Every task suddenly starts with the name index. | Check that options and evidence match. Then test whether the model’s defaults override the individual preference. |
| A canceled request is still scheduled for execution. | Inspect the cancellation event during handoff and check external authorization. A past promise cannot restore revoked permissions. |

## Separating model changes from body changes

![Keep the double lift, revisit its cause and retest the new hand](../assets/body.en.svg)

| Change | Keep | Recheck |
| --- | --- | --- |
| Model only | Observations, promises, body records | Interpretation of state, method selection and cancellations |
| Body only | Individual history and conditional skill descriptions | Tool interface, calibration, materials and action outcomes |
| Both | One history with separate version identifiers | Compare each change on isolated copies, then test the combination |

Flag skills tied to the previous gripper as untested. Reassess in simulation and on substitute material first. Suspend skills that fail. Rolling back the model leaves H2 in place. Never reactivate H1 parameters automatically during a model rollback. See the [handoff events](../examples/handoff.en.json).

## Body replacement, recovery and copying

If the old machine stops acting independently and the new body continues the same recorded history, retain the individual identifier and append a body change event. Recalibrate sensing and motion. Previous results describe the previous body.

If **two copies begin accumulating separate experiences** from a shared snapshot, record the common ancestor and two branches. Neither branch automatically inherits reusable authority. Assign responsibility before either resumes a shared outstanding task so the same promise is fulfilled only once.

```mermaid
flowchart LR
    A["Common history through event K"] --> B["Branch A · New archive"]
    A --> C["Branch B · Old archive"]
    B --> D["A recatalogs the collection"]
    C --> E["B repairs the binding"]
    D -. Share authorized experience only .-> F["B receives A's report"]
    E --> F
```

If recovery leaves gaps, mark the missing time ranges. Branch rules address attribution and responsibility. They cannot tell us which copy, if either, inherits subjective experience.

---

[Next · Detecting convergence, conformity and rigidity →](04-experiment.en.md)
