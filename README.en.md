[中文](README.md) · **English**

![TheseusMind — a ship replacing planks as it sails](assets/voyage.en.svg)

# TheseusMind · 心智系统

**Two robots share their experiences and upgrade to the same model. Why might they still make different choices?**

TheseusMind is a bilingual design proposal for continual learning and individual continuity in robots. Its name comes from the Ship of Theseus. A ship can have every plank replaced over time. A robot can change its body and its foundation model. We ask a question we can test experimentally. After an upgrade, can we still recognize the path each robot took by looking at the decisions it makes?

**v0.2 · Embodied Continuity** · Architecture and proposed simulation study · No working implementation or experimental results yet

[Architecture](docs/01-system.en.md) · [Individual development](docs/02-self.en.md) · [Model handoff](docs/03-migration.en.md) · [Experiment](docs/04-experiment.en.md) · [Sample data](examples/album.en.json)

## v0.2 · Alan gets a new gripper

Alan once lifted two pages at a time. After a gripper swap, the incident still matters, but Alan needs fresh evidence about what the new hand can do. A new **embodied experience and capability model** in Layer 3 tracks hardware, materials and test outcomes for each attempt.

![What to remember, reconsider and retest](assets/body.en.svg)

[Read about embodied continuity](docs/05-embodiment.en.md) · [Inspect handoff events](examples/handoff.en.json) · [Compare four experimental groups](docs/04-experiment.en.md)

## Two robots and an old photo album

Alan groups the photos by person. A reader points to a caption that says “the same day” and asks, “Which day?” The date was on the facing page. From then on, Alan tends to keep the original page order when telling a story.

Beichen hears what happened. At the archive where Beichen works, the question people ask most often is “Which photos show my grandmother?” Beichen adds the original page numbers to the name index and keeps looking up people first.

Now imagine they both get better at reading handwriting after an upgrade. We would like both robots to recognize more names. Their own experiences should still help them decide which page to open first.

![In this fictional example, Alan and Beichen both keep page numbers but use different ways to organize photos across an upgrade.](assets/lineage.en.svg)

**Hypothesis.** Continuity depends on traceable links between experiences, judgments, choices and revisions. A robot can reject an earlier judgment while remembering why it changed its mind. The proposal addresses observable memory and behavior. It cannot establish whether subjective experience persists.

## How the system works

![A fast path for action and a slower path for learning, with an independent safety check before actuation.](assets/system.en.svg)

The first layer senses the environment and the robot’s own state. The second receives peer reports, checks evidence and tries out new methods. The third stores personal history and current judgments. Real-time control has independent safety limits. An adapter lets the system change the model it uses for reasoning.

Each experience raises four separate questions. **What do I remember? How much do I believe it? Can I do it reliably? May I do it now?** Beichen can trust Alan’s warning and learn a new method on a digital copy while still lacking permission to move the originals.

## What travels to a new model?

> Between “I promised to build an index” and “I finished the index” lies a real action.

Layer 3 keeps events, evidence sources, preferences, relationships and open commitments. A new model can revisit an experience and offer a different explanation. The record distinguishes what happened, how the robot understood it then and how it sees it today. Previously acquired skills need fresh tests in the new environment.

![The candidate runs read-only comparisons while the live system continues to record events.](assets/migrate.en.svg)

## Four design trade-offs

| Goal | Cost | Design choice |
| --- | --- | --- |
| Autonomy over personal memory | Track sources and revisions | Ordinary external messages cannot rewrite a life history. Authorized corrections and privacy deletions remain possible. |
| Cooperation and independent judgment | Allow disagreement and some duplicate checks | Share traceable reports. Distinguish firsthand observations from retellings. |
| Continuity across models | Spend time and compute on handoff | Run the candidate read-only. Check commitments, counterexamples and skills before switching. |
| Continued development | Accept that preferences can change | Keep the reasons for choices and the evidence against them. Reconsider when conditions change. |

## Reading guide

| Chapter | Central question |
| --- | --- |
| [01 · One experience, four decisions](docs/01-system.en.md) | How many observations are behind ten copies of one report? |
| [02 · How an individual develops](docs/02-self.en.md) | How do eight components distinguish a preference from a limitation or an obligation? |
| [03 · Model handoffs and identity branches](docs/03-migration.en.md) | Who records events during a trial? What happens when two copies live separately? |
| [04 · Two robots, two model generations](docs/04-experiment.en.md) | How can we detect conformity, rigidity, convergence and unexplained changes? |
| [05 · Embodied continuity](docs/05-embodiment.en.md) | How do six studies inform page turning, memory selection and cooperation across bodies? |
| [Appendix · Album events](examples/album.en.json) | How do five fictional records support a tentative preference, a commitment and an exception? |

## Research context and limits

- [Generative Agents](https://arxiv.org/abs/2304.03442) connects observation, retrieval, reflection and planning. We ask how to retain the sources of those memories across changes in the reasoning model.
- [LongMemEval](https://arxiv.org/abs/2410.10813) evaluates temporal reasoning, knowledge updates and abstention in long interactions. Chapter 4 extends those questions to attribution, commitments and individual choices.
- [CLEAR · Experience Replay for Continual Learning](https://proceedings.neurips.cc/paper/2019/hash/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Abstract.html) studies replay and forgetting in multitask reinforcement learning. Keeping event records alone cannot guarantee skill retention.
- [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) and [NASA’s technical report on runtime assurance](https://ntrs.nasa.gov/citations/20220015734) inform access control and independent monitoring. Physical robots still require safety measures designed and validated for their operating conditions.

These sources inform individual mechanisms. Continuity across models remains a hypothesis for this project to test.
