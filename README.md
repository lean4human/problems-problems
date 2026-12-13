# Lean4Human 题仓问题

题面与原文不符、单题 Lean 命题有误，或某个旧题仓的工作流影响投稿时，先[按题号查找已有记录](https://github.com/lean4human/problems-problems/issues?q=is%3Aissue)，再[报告题仓问题](https://github.com/lean4human/problems-problems/issues/new?template=problem.md)。同一问题补充到原单。

附上公开题号、题页或原仓、出错的步骤、影响和预期结果。能定位到原文时给出版本与页码。涉及 CI 时给出 PR、提交、运行和尝试次数。不要公开私人稿件、凭据、内部管理 ID 或匿名评审信息。

## 维护者怎样处理

| 观察到的情况 | 处理和验收 |
| --- | --- |
| 单题输入错误，允许归档 | 管理员按[主站归档规则](https://github.com/the-omega-institute/lean4human/blob/dev/spec/catalog.zh.md#L199)确认归档成功。纠正输入后重建，关联新旧题号，核对新题正式准入和公开题页。 |
| 无法归档，且题目、投稿或回执有实际问题 | 管理员通过原题仓的受保护维护流程直接更新，保留原题号、投稿与历史。按原问题复验。 |
| 仅模板较旧，功能正常 | 保持现状，等维护者或管理员更新模板。无需为版本差异单独开单。 |

题目归档会撤下题目，证明回执归档保存的是已验收的证据。核验后者时要对上原 PR、实际合并提交、原 CI 运行及同次尝试的产物。题仓正式验收仍按[题仓契约](https://github.com/the-omega-institute/lean4human/blob/dev/spec/template-contract.zh.md)执行。

## 其他入口

建仓结果未知、投稿接口异常或榜单故障请到[主站](https://github.com/the-omega-institute/lean4human/issues/new/choose)。确认共性故障后在[模板](https://github.com/the-omega-institute/lean4human-prover-template/issues)或对应工具仓修复，互链受影响的案例。提交证明和否证请向原题仓开 PR。
