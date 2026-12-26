[中文](01-system.md) · **English**

# 01 · One experience, four decisions

[TheseusMind](../README.en.md) / Architecture / [Next · Individual development →](02-self.en.md)

Alan finds two photos in a family album. One says “Spring outing.” On the back of the other someone has written “the same day.” Grouping by person puts them in different folders. Keeping the original pages together gives the reader the missing date.

Alan tells Beichen about the discovery. Beichen still needs a name index to find people in the archive, and can now keep the original page numbers too. **A useful report gives its recipient another option.**

## How information moves through three layers

![The fast path handles real-time action. The learning path cannot change safety limits.](../assets/system.en.svg)

| Layer | Role in the album task | Authority |
| --- | --- | --- |
| 1 · Sensing and response | Read page numbers and handwriting, track page turns and grip, briefly buffer raw inputs | Attach time and uncertainty to observations. Text on a page cannot issue control commands. |
| 2 · Communication and learning | Isolate incoming reports, check sources, recover context and compare methods on copies | Propose knowledge and skills. Cannot write firsthand memories for a peer or activate a new skill directly. |
| 3 · Individual state | Record experience, revise beliefs and maintain preferences and commitments for future decisions | Only the local update process can commit changes. Models and peers can propose them. |

### The fast and slow paths

**The fast path** handles time-sensitive actions. If the grip becomes unstable, the local controller follows a response validated for the device. It need not wait for a model to interpret the photo. Independent monitoring checks operating limits and can transfer control to a fallback. Network outages and model upgrades must leave this path available.

**The slow path** turns a page turn into reusable experience. Layer 2 extracts events from the buffer, records where evidence came from, compares predictions with outcomes and passes candidate explanations to Layer 3. Later, Layer 3 retrieves beliefs with their conditions and counterexamples. An action still requires authorization.

The paths can share selected observations. The learning process has no interface for modifying emergency stops, fallback control or device permissions. Response deadlines, sensor redundancy and safe states depend on the physical platform.

## How much of a page turn should survive?

![Five uses of memory from contact sensing through individual development](../assets/scales.en.svg)

Layer 1 buffers changes around contact. The local controller handles immediate feedback such as slip. Layer 2 aligns predictions, observations and corrections, extracting clips at mismatches, turning points or reusable successes. Layer 3 selects events and their scope. The five memory types describe purposes. The three layers divide responsibility.

Retrieval checks task and permissions first, then material, tool and sensor versions. A similar-looking sheet of another material can serve as a counterexample. After a recurring failure, prioritize corrections that changed the outcome and retain uncertainty. See [research and decisions](05-embodiment.en.md).

## Keep four decisions separate

| Decision | Question | After Beichen receives Alan’s report |
| --- | --- | --- |
| Remember | What happened, and who saw it? | I received a report from Alan about a caption spanning two pages. |
| Believe | Under what conditions does it hold? | Captions that refer back may depend on the original sequence. |
| Learn | Can I reproduce the result reliably? | Test a name index that also retains page numbers on a copy. |
| Act | Am I authorized to do this now? | I may edit the approved index. I cannot move the originals. |

Suppose the captions later turn out to be unrelated. Withdraw this example as support and recalculate the affected recommendations. Preserve evidence from any other album that independently supports the claim. One correction should leave unrelated experiences intact.

## How silent communication avoids double counting

“Silent” means robots exchange structured messages directly. Keep the meaning and origin inspectable. The first version shares only the description needed for a task. Private photos, complete personal histories and model weights stay local.

```json
{
  "report_id": "relay-03",
  "sender": "peer-C",
  "origin_event": "alan/E01",
  "kind": "retold_observation",
  "claim": "A caption spanning pages may depend on the original sequence.",
  "scope": "Consecutive album pages with referring expressions",
  "observed_by": "alan",
  "forwarded_by": ["peer-B", "peer-C"],
  "sharing": "abstract_only"
}
```

```mermaid
flowchart LR
    A["Alan observes E01"] --> B["Peer B retells it"]
    A --> C["Peer C retells it"]
    B --> D["Beichen groups by origin"]
    C --> D
    D --> E["One external observation"]
    F["Beichen observes a different album"] --> G["Assess separately"]
    E --> H["Revise the scope"]
    G --> H
```

Deduplication only solves part of the problem. Independent observers might share a faulty annotation or the same recognition model. Layer 2 should record those common conditions. Treat an unknown source as a lead until it can be checked.

For nonurgent judgments, record a local prediction before reading the group’s opinion. If a peer reports an immediate obstacle, follow local safety policy first and assess the evidence later. Group agreement cannot grant local operating permissions.

## What deserves long-term storage?

During downtime, revisit consequential events, counterexamples and unresolved conflicts. Summarize frequent duplicates and retain some rare counterexamples for review. A candidate memory can become active, dormant or isolated. New evidence can prompt reassessment.

Keep a correction history for ordinary updates. For privacy deletions, track the original, summaries, search indexes and backup retention. Remove content within scope and prevent it from reappearing during a rebuild. Minimize what the audit trail retains. If training used the material, deleting a retrieval entry alone does not prove the model has forgotten it.

---

[Next · How Layer 3 preserves the reasons for change →](02-self.en.md)
