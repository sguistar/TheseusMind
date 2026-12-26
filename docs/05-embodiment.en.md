[中文](05-embodiment.md) · **English**

# 05 · Embodied continuity

[TheseusMind](../README.en.md) / [← Experiment](04-experiment.en.md) / [Handoff events](../examples/handoff.en.json)

Alan has a new gripper. Reading a record of lifting two photo sheets together, Alan says, “I remember what happened. I haven't tried separating them with this hand yet.”

The event can be established, its cause can remain disputed, and the new body needs fresh evidence of competence. This fictional example shows how six studies inform v0.2. The design choices remain untested.

![Keep the event, revisit the explanation and retest the skill](../assets/body.en.svg)

## From touch to autobiography

```mermaid
flowchart TD
    A["Expect one page"] --> B["Local sensing and control"]
    B --> C["Independent safety check"]
    C --> D["Action and new observations"]
    D --> B
    D --> E["Compare prediction with outcome"]
    E --> F["Extract key clips and sources"]
    F --> G["Layer 3 records the double lift and body version"]
    G --> H["Retrieve conditions and counterexamples"]
    H --> I["Propose a method for the next task"]
    I --> B
```

**At contact.** The local controller responds to changing grip feedback under a validated policy. A tactile change can flag an anomaly. If images then show two pages lifting, record that observation. If evidence is weak, mark it as suspected. Whether the sheets stuck together is a separate question.

**During downtime.** Layer 2 aligns timestamps and bundles the prediction, outcome, corrective action and evidence references into an event. Layer 3 keeps H1’s hardware and calibration revisions. Compress routine successes and give review priority to first failures and counterexamples that challenge earlier explanations.

**Next time.** When Beichen repeats the story, the source is still `alan/P01`. On H2, the same event can suggest checking the page edge first. H1’s control parameters remain disabled.

![Five uses of memory determine which details to retain](../assets/scales.en.svg)

## Six studies and their design implications

| Study and scope | Mechanism adopted in v0.2 | Limit |
| --- | --- | --- |
| [RETAF](https://arxiv.org/abs/2602.10013) separates grip force regulation from pose prediction on real robots. | Layer 1 responds locally to touch while memory processing runs asynchronously. | A reported control rate cannot serve as another gripper’s safety specification. |
| [MEM](https://arxiv.org/abs/2603.03596) combines recent video with longer-term text memory. | Keep short-lived detail, summarize task progress and link turning points to clips. | Single-task performance cannot establish continuity over years. |
| [H²-EMV](https://arxiv.org/abs/2604.11306) evaluates feedback-guided forgetting on simulations and robot recordings. | Use feedback to tune summaries while considering personal turning points and counterexamples. | Question answering cannot substitute for skill tests. Privacy deletion takes priority over retention scores. |
| [RoboMME-Interference](https://arxiv.org/abs/2606.22338) tests cross-session interference and visual retrieval. | Filter by permissions and task, then rank by material, body and visual similarity. | Test the added filters separately with lookalike materials that behave differently. |
| [PHILIA](https://arxiv.org/abs/2607.11377) demonstrates a robot capability interface on Astribot S1. | Provide a common interface to query abilities, track progress, cancel work and obtain results. | Compatible interfaces cannot guarantee equivalent physical ability. Retest a new gripper. |
| [RoboOS-NeXT](https://arxiv.org/abs/2510.26536) shares spatial, event and embodiment information. | Layer 2 exchanges task state, experience summaries and equipment conditions. | Personal histories, preferences and private relationships stay local by default. Recipients judge applicability. |

## What does one record establish?

| [Event](../examples/handoff.en.json) | Supported | Still unproven |
| --- | --- | --- |
| P01 · H1 lifted two sheets | An outcome differed from the prediction. | The sheets must have stuck together. |
| P02 · Beichen repeated P01 | A peer received the information. | A second independent failure occurred. |
| P03 · H2 replaced H1 | Single-page handling needs a new test. | The robot now prefers slower operation. |
| P04 · A simulated substitute sheet separated | The method worked in that simulation. | The robot can safely handle originals. |

Read the handoff alongside the [original album events](../examples/album.en.json). The E03 commitment remains open. Alan can continue indexing authorized digital copies. Pending gripper tests leave the memory of that promise intact.

**A hypothesis worth challenging.** If group C tells better stories than group B but repeats the same mistakes, personal history has yet to improve action selection. Inspect which evidence actually reached the action selector before increasing storage.

[Return to the experiment](04-experiment.en.md) · [Home](../README.en.md)
