# KCRL · Knowledge Commons Reciprocity License

[简体中文](README.zh-CN.md) · [Read the draft](draft/KCRL-0.1.md) · [16 test cases](CASES.md) · [Design notes](DESIGN.md) · [Contribute](CONTRIBUTING.md)

**0.1 · Discussion draft** — Please test the rules before anyone relies on them. The proposal has not undergone legal review. It grants no rights to train on other people's material and should not be used as a project license.

## What survives when the API closes?

A library shares a collection of recordings. A team uses them to build a speech model and sells transcriptions. A year later the service shuts down. The recordings are still public. Can the next researcher check what the model learned, correct its errors and build on the result?

KCRL asks trainers who explicitly agree to reciprocity and materially use shared resources to give others that opportunity when they offer a model or service. They can charge for hosting and support. The proposed obligation concerns the means to continue the work.

## Five freedoms

1. Access knowledge that others have lawfully shared.
2. Study, question and verify it.
3. Choose tools that help you think.
4. Develop, modify and run your own intelligent systems.
5. Pass on the freedom to do the same.

## How the proposal works

| Ask in order | If the answer is yes |
| --- | --- |
| Did the trainer accept the agreement for these identified resources? | Check the training evidence. Mere access does not establish assent. |
| Did they make material use of the resources? | Look at the relevant stage, including repeated sampling, outsourcing and targeted use. |
| Did they offer the resulting model or its capabilities externally? | Provide the actual version's weights, code, data information and tests for independent use. |

A person writing a report keeps control of the report. A small lab and a large vendor face the same test. A confidential internal model can still give its owner a lasting lead. [Case C13](CASES.md) makes that limitation explicit.

## Help us find a counterexample

Start with [the cases](CASES.md). Pick one fact that changes the outcome, identify the clause and propose a better rule. We especially welcome cases where a requirement harms a small contributor, creates an escape route for a large operator or leaves a model impossible to verify. [How to contribute](CONTRIBUTING.md).

The [design notes](DESIGN.md) explain what KCRL borrows from existing licenses and what remains unsettled. No approval by a standards body is claimed.

## Discuss and reuse

[Open an issue](https://github.com/Rainpious/KCRL/issues/new/choose) · [See current discussions](https://github.com/Rainpious/KCRL/issues)

The original text in this repository is available under [CC BY 4.0](LICENSE.md). Share, translate or adapt it with attribution. This license covers the writing. KCRL remains a proposal.
