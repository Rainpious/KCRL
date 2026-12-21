# How to review 0.1 · 参与讨论

[English](README.md) · [简体中文](README.zh-CN.md)

Open an issue with a counterexample, or suggest a focused change in a pull request. A short note in either language is enough. Include only information you have permission to share. Use fictional inputs in place of personal or confidential data.

可以通过 Issue 提出反例，也可以用 Pull Request 建议一处修改。中英文任选其一。只提供获准分享的信息，个人资料和保密数据请用虚构例子替代。

## A useful report · 建议格式

- Clause and case ID / 条款及案例编号
- One fact you changed / 改动的一个事实
- Current outcome and why it fails / 按现有规则得到的结果及问题
- Proposed wording and who bears the cost / 建议措辞和成本承担者
- A case that must keep its old outcome / 必须保持原结论的另一个案例

For legal claims, specify the jurisdiction, date and primary source. Separate what the law currently requires from what you would like this proposal to require.

涉及法律判断时，请注明法域、日期和一手来源，区分现行要求与制度建议。

## Worked example · 示例

In C09, replace the API-only base with the exact base available for lawful local modification. Keep all other conditions fixed. If the adapter and instructions now reconstruct the served model, §6.3 should allow that delivery. C10 should still reject an unrelated, weaker checkpoint.

在 C09 中，把只能在线调用的底座换成可以合法取得、在本地修改的确切版本，其他条件不变。若适配器和说明足以还原服务模型，第 6.3 条应允许这种交付。C10 中较弱的替代权重仍然不合格。

## Revisions · 修订

Keep the clause numbers aligned in both languages. A substantive change should include one case that distinguishes the old and new rule. Label the missing translation if you can only supply one language. Use a new draft number for changed obligations and keep earlier drafts available for comparison.

两种语言的条款编号保持对应。实质修改请附一个能区分新旧规则的案例。只熟悉一种语言时，可标注待翻译部分。改变义务时应使用新版本号，保留旧稿供对照。

## Submitting text · 提交文稿

By submitting text for inclusion in this repository, you agree to make that contribution available under [CC BY 4.0](LICENSE.md). Please submit only material you have authority to license. Writing an issue does not put your data or models under KCRL.

提交拟收入仓库的文稿，表示同意将该贡献按 [CC BY 4.0](LICENSE.md) 许可。请确保你有权授予相应许可。提交 Issue 不会使你的数据或模型适用 KCRL。
