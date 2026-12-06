# Memleaf 开发约束

- 修复基于通用契约（核心文档：`docs/memory-state-contract.md`、`docs/candidate-reconciliation.md`、`docs/public-query-integrity.md`），不针对测试句式/项目名写特判。
- 依据缺失保持未知，冲突不得静默选值，不推断补造来源或授权。
- 优先确定性校验、减少大模型调用与 token 消耗；不向普通用户暴露开发诊断操作。
- Claude 禁止获取本项目 Git 信息或提交代码；Codex 提交前核对公司 Git 身份。
