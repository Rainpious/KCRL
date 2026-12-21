# Design notes · 设计依据

[English overview](README.md) · [中文首页](README.zh-CN.md) · [Draft](draft/KCRL-0.1.md) · [条文](draft/KCRL-0.1.zh-CN.md)

## The question · 起点

A library shares a carefully transcribed dialect corpus. A team trains a speech model, then sells access. What can the next researcher still do if the endpoint closes tomorrow? KCRL proposes a practical test. An independent team should be able to obtain the version used, run it, test a claim, change it and share an improvement without the original operator's permission each time.

图书馆分享精心转写的方言语料，团队用它训练语音模型并收费。如果明天服务关闭，下一位研究者还能做什么？KCRL 提议用一个实际检验来回答。独立团队能否取得对应版本，运行、验证、修改它，再分享改进，而不必每一步都征求运营方的许可？

## Where the ideas come from · 借鉴与分歧

| Source / 依据 | What carries over / 借鉴 | Where this proposal goes further / 本稿的选择 |
| --- | --- | --- |
| [GPLv3 §§1, 5, 6, 10](https://opensource.org/license/gpl-3.0) | Preserve the form useful for modification and protect recipients from added restrictions.<br>保留适合修改的形式，限制下游加码。 | §6 asks what modification means for a trained system.<br>第 6 条把可修改性落实到模型和配套材料。 |
| [AGPLv3 §13](https://opensource.org/license/agpl-3-0) | Users interacting with a modified program over a network can obtain corresponding source under the clause's conditions.<br>在条款适用时，网络用户可以取得修改版的对应源码。 | §5 proposes a public offer for covered model services, even without a download.<br>第 5 条拟把受约定模型的对外调用纳入，不要求发生下载。 |
| [ODbL 1.0 §§4.4–4.6](https://opendatacommons.org/licenses/odbl/1-0/) | Distinguish a derived database from work produced using it.<br>区分衍生数据库和使用数据库生成的成果。 | §7 separates everyday outputs from deliberate capability transfer.<br>第 7 条区分日常输出和有计划的能力转移。 |
| [Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition) | Data information, code and parameters make modification possible.<br>数据信息、代码与参数共同支持修改。 | §6 tests the actual offered version and dependence on proprietary services.<br>第 6 条还检验实际版本和对专有服务的依赖。 |
| [Open Source Definition §5](https://opensource.org/osd) · [MITNC §2](https://github.com/the-shop/mitnc/blob/main/LICENSE) | These texts take different positions on excluding named actors.<br>两者对按主体身份排除使用者持不同立场。 | §§1 and 8 use the same conduct test for every participant.<br>第 1、8 条对所有参与者采用相同的行为标准。 |

These are sources of ideas. No compatibility or endorsement is claimed. See also [OSI on training data licenses](https://opensource.org/ai/webinars/new-licensing-initiatives-for-ai-training-data) and [Creative Commons on AI training](https://creativecommons.org/using-cc-licensed-works-for-ai-training-2/). Whether a particular use needs permission, whether assent is valid and whether an output is an adaptation depend on the facts and applicable law.

以上材料提供设计参照，不表示协议兼容或得到相关组织背书。具体使用是否需要许可、当事人是否有效同意、输出是否构成改编，均须结合事实和适用法律判断。参见上方 OSI 与 Creative Commons 对训练数据许可的讨论。

## Three choices to challenge · 三项值得反驳的选择

### A · Separating training from reading / 分开阅读与训练

A manifest binds an offer to a version of a resource. It cannot substitute for assent. A trainer may already have an independent right to use the material. If a public mirror omits the agreement, what evidence should count, and who bears the cost of finding it?

清单用于界定材料及版本，不能替代同意。训练者也可能已有独立使用权。镜像漏掉约定时，什么证据才足够，谁承担查证成本？

### B · Internal use / 内部使用

The private-use boundary protects personal experiments and confidential research. It also leaves room for a private research lead. An alternative would require confidential review only for large internal runs. How would a threshold avoid penalizing small labs or encouraging corporate restructuring?

保护个人实验和保密研究，也会给内部领先模型留下空间。一种替代方案是仅对大型内部训练要求保密审核。门槛如何避免误伤小团队或鼓励企业拆分主体？

### C · Releasing the actual version / 交付实际版本

A weaker substitute can prevent verification. Full release can expose private information or deter contributors. What evidence would justify a temporary delay? Could an independent reviewer verify a narrow claim without turning a paid service into the permanent gatekeeper?

公开弱化版本可能妨碍验证，完整交付也可能泄露个人资料或使贡献者退出。什么证据足以支持暂缓？能否让独立审查人验证具体主张，同时避免付费接口成为永久的唯一入口？

## Before adoption · 正式采用前

1. Test enforceability, standing, termination, liability, patents and license compatibility in relevant jurisdictions. / 分法域检验执行依据、主张资格、终止、责任、专利及兼容性。
2. Pilot the evidence process on permissioned corpora. Measure compliance costs for individuals as well as labs. / 用权属清晰的语料试行取证，分别测算个人和机构的履行成本。
3. Give recipients a way to challenge excessive demands, select reviewers when the parties disagree and appeal decisions. / 设计接收者反对过度要求、双方僵持时选任审查人及复核决定的程序。
4. Validate privacy and safety exceptions with affected communities. Revisit the proposed deadlines using pilot results. / 与受影响群体检验隐私及安全例外，依据试行结果重新确定期限。
