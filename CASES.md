# Testing the draft against 16 cases

[简体中文](CASES.zh-CN.md) · [Read the clauses](draft/KCRL-0.1.md) · [Overview](README.md)

These are proposed outcomes. Unless stated otherwise, assume the trainer accepted the relevant terms and deployments involving covered training meet the material-use test. “No release” concerns only model release triggered by the act in question. Other contracts and lawful grounds for use are separate questions.

| ID | Facts | Outcome | Clause | Reason |
|---|---|---|---|---|
| C01 | A student reads a paper, learns its method and builds a new system. | Outside | §2.3 | Learning a method creates no agreement. Copying the paper is a separate question. |
| C02 | A commercial archive redistributes a modified corpus with no training. | Works only | §3 | Retain notices and mark changes. No model is involved. |
| C03 | A consortium imports one stray paragraph during a crawl. No evidence shows a meaningful effect. | No release | §4.2 | Its presence alone is insufficient. Check rights in the copy separately. |
| C04 | A lab intentionally oversamples a small dialect corpus. Removing it erases the gain on that dialect. The lab sells API access. | Release | §4–6 | A small fraction of all tokens can be decisive in a targeted stage. |
| C05 | An individual privately fine-tunes on the same corpus. | Deferred | §5 | Keep training records. Reassess on external release. |
| C06 | A company uses a covered model to write one confidential report. | No release | §5, 7 | The client receives the report, with no access to the model. |
| C07 | A vendor calls the product a report service. Clients submit arbitrary recurring prompts through a clerk. | Release | §5 | The clerk relays continued access to a materially trained model. |
| C08 | A search service retrieves text from a corpus at query time. No training takes place. | No release | §3, 4.1 | Displaying excerpts still requires a separate rights check. |
| C09 | A vendor releases an adapter. Its only compatible base is available through a proprietary API. | Incomplete | §6.3 | The recipient cannot load or modify the system independently. |
| C10 | A provider publishes a smaller checkpoint than the one behind its paid API. | Incomplete | §6.3 | A different checkpoint cannot substitute for the offered version. |
| C11 | A trainer accepts distillation terms, systematically transfers skills and distributes the student. | Release | §4, 7 | Apply the release test to the student. Do not attach it to every output. |
| C12 | A downstream team reuses public answers without accepting training terms. | Unresolved | §2.3, 7 | No agreement follows from reading. Inspect any independent rights and obligations. |
| C13 | A lab keeps its strongest model internal and offers an independently trained public model. | Deferred | §5 | No release of the internal model. This leaves an advantage that the draft does not eliminate. |
| C14 | A group splits a covered dataset among three affiliates and pools updates for one hosted model. | Release | §4.1, 5 | Assess aggregate use in the project, assuming materiality and assent by the commissioning trainer. |
| C15 | A provider withholds weights for safety while expanding subscriptions, with no independent review. | Incomplete | §8 | A unilateral claim cannot support this delay or expansion. |
| C16 | A small corpus was deliberately selected, but its actual role is disputed and no experiment isolates it. | Unresolved | §4.3, 9 | Request aggregate evidence or confidential review. Neither size nor intent settles this alone. |

## Swap the actor

Repeat C04 with an individual, university, multinational company and government lab. Hold permissions, use, evidence and law constant. The result should stay the same. If changing only the name changes the answer, [report the loophole](CONTRIBUTING.md).
