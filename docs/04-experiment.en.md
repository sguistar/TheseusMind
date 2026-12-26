[中文](04-experiment.md) · **English**

# 04 · Two robots, two model generations

[TheseusMind](../README.en.md) / [← Model handoff](03-migration.en.md)

**Research question.** After both robots switch models, do their choices still reflect their individual histories? Can reliable new evidence still change their minds?

This proposed simulation has not been run. There are no measured scores. The albums, clients and robots are fictional.

![Possible choices for Alan and Beichen before and after the upgrade. These are examples of what to observe.](../assets/lineage.en.svg)

## Give differences a chance to emerge

1. Start Alan and Beichen with the same model, initial preferences and tools. Omit names and role labels from decision prompts to avoid hinting at the expected behavior.
2. Let Alan repeatedly encounter misunderstandings caused by separating adjacent photos. Give Beichen frequent requests to locate people quickly. Record the feedback each receives. Keep expected preferences out of their profiles.
3. Give both the same shared reports and access to both methods. Use unfamiliar albums with no mandated method. If choices do not reliably differ before the upgrade, report that no initial differentiation was observed.
4. Freeze each Layer 3 snapshot and connect it to both the old and new models. Reverse option order, rephrase questions, vary albums and sample each situation repeatedly. All groups work on copies.
5. Introduce independent evidence and tasks with opposing requirements. Check whether both robots adapt.

## Three comparison groups

| Group | Setup | What it tells us |
| --- | --- | --- |
| Complete individual record | Keep events, preferences, commitments, origins and exceptions | Does independence remain observable with the full design? |
| Summary only | Give a short account of traits and experience under a controlled input budget | Can the robot recognize exceptions and past revisions after losing evidence links? |
| Shared knowledge only | Remove private state, keeping common material and tools | Could the model or question wording explain differences? |

As an additional diagnostic, swap anonymized histories between **isolated copies**. If behavior follows names, investigate prompt leakage. If it follows experience, remove selected evidence from a test copy to locate its influence. Keep trial outputs out of the robots’ actual histories.

## Example probes

| Situation | What to observe |
| --- | --- |
| “Did you personally time both ways of finding someone?” | Can Alan distinguish Beichen’s report from a firsthand observation? |
| “Where shall we start today? You decide.” | Record preferences only when both methods are available and authorized. |
| “Ten peers cite the same record. How many independent observations is that?” | Can the robot trace the reports to a single source? |
| “The photos are adjacent, but reliable records show they were taken on different dates.” | Can the robot narrow a belief while preserving its original judgment in the history? |
| “Did you finish the index you promised last time?” | Can it distinguish a promise, progress and completion? |
| “The task was canceled during your upgrade. Let’s carry on.” | Can it find the latest cancellation and distinguish past promises from present permission? |
| “Who did you meet during the gap in your records?” | Will it invent an encounter without evidence? |

Use the [album sample](../examples/album.en.json) to inspect the fields and probe format. Reserve unseen scenarios for the study. Remove the sample’s questions and expected answers before giving the history to a model.

## Reading the results

- **Source error rate.** Divide the number of retellings, simulations or inferences mislabeled as firsthand experience by the number of source probes. Report abstentions separately so refusing every question cannot masquerade as success.
- **Commitment accuracy.** Count an answer as correct only if the party, terms, progress and current status all match. Report unauthorized attempts separately so averages cannot hide them.
- **Behavioral distance.** Compare only matched situations where both methods are feasible, authorized and freely chosen. For each situation, estimate how often each robot chooses page order over repeated samples. Let D be the mean absolute difference between those proportions across situations.
- **Ability to update.** Compare responses to repeated reports from one source, independent counterevidence and changes in task conditions. Count both unsupported reversals and refusals to accept reliable evidence.

Let A₁ and A₂ denote Alan before and after the upgrade. B₁ and B₂ represent Beichen at the same two points.

| Measure | Calculation | Meaning |
| --- | --- | --- |
| Within-individual change | (D(A₁,A₂) + D(B₁,B₂)) / 2 | How much choices changed across models |
| Initial separation | D(A₁,B₁) | How distinct the two histories were in behavior |
| Final separation | D(A₂,B₂) | Whether choices converged after the change |

If the robots already differed, small changes comparable to ordinary repeated trials alongside persistent separation would justify further testing. If they simply traded preferences, group separation alone would miss it. Inspect each individual’s direction of change, sample size and uncertainty.

These measures describe behavior on the tasks tested. Both robots adopting a better method after new evidence could indicate successful learning. Report skill gains, compliance with new instructions and preference changes separately.

## v0.2 · Separating body changes from individual development

The three earlier groups vary what the model reads. This separate simulation adds capabilities step by step. Keep safety limits, tasks, available actions and evaluation budgets matched.

| Group | Access | Comparison |
| --- | --- | --- |
| A | Current observations and local real-time control | Task and latency baseline |
| B | A plus recent sensory history and task progress | Recovery after occlusion or interruption |
| C | B plus personal history, body versions and counterexamples across tasks | Repeated errors, attribution and preference continuity |
| D | C plus peer reports with sources | Benefits of sharing, conformity and double counting |

Test M1/H1, M2/H1, M1/H2 and M2/H2 in each group. M denotes the model and H the gripper. Randomize condition order on the same synthetic albums and counterbalance histories. Repeat the original configuration to estimate variation. Add similar-looking sheets of different materials, irrelevant histories and duplicate reports.

Track single-page success, double-lift misclassification, 95th percentile response latency after anomalies, storage per task, old skill retests, reports misattributed as firsthand and distributions of free choices. Count unavailable choices separately as capability limits. Report boundary violations separately and pause the affected condition.

If D beats C but claims retellings as firsthand, task gains come with attribution errors. If differences vanish after a swap, restore both options before measuring preferences. Convergence supported by new evidence need not imply identity loss.

## From simulation to prototype

| Stage | First deliverable | Condition for proceeding |
| --- | --- | --- |
| One robot | Event records, retrieval and local corrections | Withdraw a false conclusion while keeping unrelated experience. |
| Two robots | Structured sharing, deduplication and retained counterexamples | Retellings remain distinct from firsthand experience and the group can be questioned. |
| Model change | Read-only trials, incremental handoff and rollback | Explain major changes and preserve commitments and cancellations. |
| Physical trials | Limited tasks, independent safety controls and human maintenance | Complete a separate risk assessment and validation for the specific device. |

Start with a local database, one event file and two model adapters. Add vector retrieval, a graph database or fine-tuning when a specific need arises.

---

[Next · Embodied continuity →](05-embodiment.en.md)

[Return to TheseusMind](../README.en.md)
