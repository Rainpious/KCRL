# Knowledge Commons Reciprocity License · Discussion draft 0.1

[简体中文](KCRL-0.1.zh-CN.md) · [Overview](../README.md) · [Cases](../CASES.md) · [Design notes](../DESIGN.md)

> These proposed rules are for testing. Version 0.1 has not undergone legal review, grants no training rights and should not be installed as a project LICENSE. “Must” and “may” describe the proposed regime. Compare translations by clause number and report discrepancies for public revision.

## 1　Freedoms

Everyone should be able to access lawfully shared knowledge, study and test it, choose tools for thought, develop their own AI systems and pass these freedoms on. Individuals and organizations follow the same rules. Commercial use, paid services and competition with the original provider are allowed.

## 2　Work license and training agreement

**2.1 Work license.** A rights holder may offer everyone worldwide, nonexclusive, royalty-free permission to use, copy, modify and redistribute identified materials, subject to §3. The manifest must choose general training permission or the reciprocal route in §2.2. General permission includes training without a model release duty. The grant covers only rights the grantor controls. It cannot be withdrawn unilaterally while the recipient complies.

**2.2 Training agreement.** A provider seeking the obligations in §§4–9 must present explicit terms before supplying the relevant training resources. A person authorized to bind the trainer must affirmatively accept. Both parties keep the material manifest, version, date and evidence of assent. On this route, copying and use for training that require the grantor’s permission are authorized only upon acceptance. An ambiguous manifest cannot establish a reciprocity obligation. Prior permissions cannot be changed retroactively.

**2.3 Limits.** Browsing a page, reading a paper, obtaining an ordinary copy or seeing a label does not by itself constitute assent to the training agreement. Independent lawful uses, other permissions, independent discoveries, facts, ideas and methods remain available on their own terms. No assumption is made that model weights are necessarily copyright adaptations of the inputs.

## 3　Passing on works

Redistribution of listed materials or adaptations must identify the source, preserve supplied attribution, identify the version and changes, and provide the terms or a stable link. Apply the same terms to adaptations to the extent authorized. A searchable manifest suffices for large collections. Independent items in a collection keep their own terms. Do not relicense other people's work without authority or impose contracts or technical locks that remove rights already granted.

## 4　Material training use

**4.1** A trainer bound under §2.2 must assess pretraining, fine-tuning and planned distillation across the same training project together. Count deliberately split batches and work delegated to contractors or affiliates. Ordinary queries, inference-only retrieval, standalone benchmarking and independent human study ordinarily fall outside this test. Copying source material still requires a separate rights check.

**4.2** Record the total volume of covered material, repeated sampling, share of the relevant stage, selection purpose and availability of substitutes. Use can qualify through scale sufficient to materially affect that stage or evidence of a critical contribution to a particular capability. Accidental inclusion without evidence of material impact does not require release of the whole model. A single work's share of all training tokens cannot settle the question.

**4.3** A claimant should identify the resource, evidence of assent and plausible training use. The trainer should supply verifiable aggregate records or accept confidential review. If evidence is insufficient or the parties materially disagree about contribution, record an unresolved case and follow §9. This draft sets no universal numerical threshold.

## 5　When to release

After material use under the agreement, the trainer must meet §6 when first supplying a copy of the model outside its organization or giving external users direct access to its capabilities. Paid and free services, APIs, downloads and delegated operation follow the same rule. A contractor acting solely under instructions and confidentiality, with no independent use rights, does not count as an external user.

Private experiments and use within one organization defer public release. Keep the §4 records. Delivering a one-off report ordinarily does not deliver the model. If clients can continually select tasks and receive model responses, assess the arrangement as external access even when a person relays requests.

## 6　What to provide

**6.1** Give the public the materials needed to run, test and continue training the offered version independently. Permit copying, modification, retraining, competing use and redistribution. Pass the same reciprocal conditions to those distributing or externally deploying improvements. Independent operation must not depend on the provider's account, keys or proprietary inference service. Allow mirrors. Deliver the terms, change notes and a way for downstream participants to accept the agreement explicitly. Recipients passing on improvements must follow §3 for licensed materials. Contractual obligations for new training still require assent under §2.2.

**6.2** Provide at least these four groups of materials.

- Weights for the version offered, architecture, tokenizer or equivalent components, runtime configuration and dependency versions.
- Code and key settings for inference, data processing, training or fine-tuning and evaluation, with minimal examples of running and modifying the model.
- Data sources, license composition, selection and filtering methods, materials or access routes that can lawfully be shared, and an account of missing inputs and their impact.
- Version identifiers, file checksums, hardware requirements, known limitations and repeatable tests. Explain how retrieval, tools and policy layers affect the service's results.

**6.3** For an adapter-only change, supply the delta and identify the exact base version, provided anyone can independently obtain and use the base as required. An adapter alone fails this test if the base is unavailable on lawful terms. A weaker substitute cannot stand in for the served model. Separate billing, interfaces, customer records and unrelated business code remain outside scope.

**6.4** Obtaining the materials must require neither a license fee nor a service purchase. Physical media and shipping may be charged at cost. Maintain an accessible copy or reliable mirror throughout availability and for at least three years after withdrawal. The three-year period is open for review. No obligation to supply free compute or guarantee bitwise reproduction follows.

## 7　Outputs and distillation

Diaries, reports, programs and creative work do not inherit these terms simply because someone used a tool. Rights in copied material within an output still apply. Where a trainer systematically generates training examples to transfer capabilities from a covered model, apply §5 to the student only if the trainer expressly accepted terms covering that activity and §4 is met. Merely seeing outputs does not bind a third party.

## 8　Privacy, safety and equal treatment

No one must disclose personal data, third-party secrets or materials they lack authority to supply. Document gaps through redaction, public substitutes or confidential verification. Do not claim full compliance if missing parts prevent independent operation or modification. Where essential components cannot be shared, secure compatible rights, change the plan or decline this training route in advance.

A request for delay over a specific serious risk must identify the affected components, evidence, mitigations and review date. A conflict-free reviewer chosen by both parties may approve up to 90 days, with fresh reasons required for renewal. During a delay, do not launch or expand the affected service under this exception. Account for continued operation of existing services and their safeguards at review. Follow binding legal restrictions and report to the extent lawful. Nationality, ethnicity, viewpoint or company name alone cannot prove risk.

## 9　Correction and accountability

Anyone may report a specific gap. The party identified should respond within 30 days. Once a breach is confirmed, it must notify known recipients and, within 60 days, cure or suspend further external provision of the affected version. Parties may jointly appoint an independent reviewer. Publish reasons, conflicts and findings without sensitive information. Unresolved disputes retain access to lawful remedies. Upstream breaches do not cancel rights already held by compliant recipients.

There is no central exclusion list. Maintainers may neither change an accepted version retroactively nor decide disputes unilaterally. Governing law, formation, remedies, termination and reinstatement, patents, warranties and liability still require legal design.
