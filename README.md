# ADU Governance

一套面向 **AI 参与开发** 的代码治理框架。它通过几份分工明确的控制文档与配套脚本，约束 AI 在文档治理、规则定义、链路标注、过程执行各环节的行为，让 AI 的产出可追踪、可审计、可阻断。

## 它解决什么问题

当 AI 深度参与开发时，容易出现：为迁就错误代码反向改设计、绕过过程随意扩大改动范围、生成抽象占位命名、规则与代码失去对应关系。本框架用**静态治理规则 + 运行时过程协议 + 会话入口路由**三层结构，把这些行为约束在可控边界内。

## 五份控制文档

| 文档 | 角色 |
|------|------|
| **ADU.md** | 静态治理规则源。定义文档层级、`@GOV` 标注、RULE/CHAIN/MODULE/CONSTRAINT/TERM、triage 分类、Issue Trace。 |
| **ADP.md** | AI 开发过程运行时协议。定义任务状态机、Gate、Scope Lock、Stop Conditions、治理阶段门禁。 |
| **CLAUDE.md** | AI 会话入口与执行路由。定义文档读取顺序、bootstrap 流程、绝对禁止行为。 |
| **APC** | 项目级 AI 开发宪章（每个项目一份，bootstrap 时生成）。定义项目身份与 AI 执行边界。 |
| **ADUS** | 项目级派生检索索引（机器生成）。按链路 / 规则 / 模块查找代码块与测试覆盖。 |

ADU / ADP / CLAUDE 是可复用的通用模版；APC / ADUS 在接入具体项目时生成，路径由 `governance.config.json` 声明。

## 快速开始

1. 把本仓库的 `ADU.md`、`ADP.md`、`CLAUDE.md`、`scripts/`、`package.json`、`governance.config.json` 复制到你的项目根目录。
2. 在 `governance.config.json` 填入 `project_root`，其余字段留空。
3. 用支持 `CLAUDE.md` 的 AI 工具开启会话，AI 会读取 `CLAUDE.md` 并在 `apc_path` 为空时进入 bootstrap，与你讨论后生成项目 APC。
4. 治理脚本：

```bash
npm run governance:generate   # 刷新 ADUS 派生索引
npm run governance:audit      # 只读审计，不写文件
```

## 目录结构

```
ADU.md                              静态治理规则源
ADP.md                              运行时过程协议
CLAUDE.md                           AI 会话入口
governance.config.json              路径配置（apc_path / adus_path）
package.json                        治理脚本入口
scripts/
  generate_adus.mjs                 从标注块生成 ADUS 索引
  audit_taskflow_governance.mjs     只读治理审计
```

## License

[MIT](LICENSE)
