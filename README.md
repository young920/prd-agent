# prd-agent

需求分析与 PRD 文档生成专家。将模糊需求转化为结构化 PRD 文档。

## 功能特性

- **5 阶段工作流** - 需求澄清 → 需求清单 → 成功标准 → 业务流程 → 技术规格
- **双向追溯** - 需求到功能的双向追溯链
- **标准化编号** - PRJ/REQ/SC/BPF/FR/NFR/TC 编号体系
- **模板化输出** - 标准化的文档模板

## 快速开始

```bash
# 在 Claude Code 中使用
/prd-agent 我想做一个内部用的文件管理系统
```

## 标准工作流

| 阶段 | 名称 | 输出文件 |
|------|------|---------|
| P1 | 需求澄清 | `01-clarification/clarification.md` |
| P2 | 需求清单 | `02-requirements/requirements-list.md` |
| P3 | 成功标准 | `03-success-criteria/success-criteria.md` |
| P4 | 业务流程 | `04-business-processes/processes.md` |
| P5 | 技术规格 | `05-technical-spec/` |

## 项目结构

```
PRJ-001/
├── README.md
├── 01-clarification/
│   ├── clarification.md
│   └── review-report.md
├── 02-requirements/
│   ├── requirements-list.md
│   └── review-report.md
├── 03-success-criteria/
│   ├── success-criteria.md
│   └── review-report.md
├── 04-business-processes/
│   ├── processes.md
│   └── review-report.md
└── 05-technical-spec/
    ├── functional-requirements.md
    ├── non-functional-requirements.md
    ├── technical-constraints.md
    └── review-report.md
```

## 核心原则

1. **先澄清后执行** - 收到需求后先澄清，不得直接执行
2. **阶段不可跨越** - 必须完成上一阶段才能进入下一阶段
3. **追溯链完整** - 上下游文档必须相互引用
4. **编号唯一** - 所有编号必须唯一且连续

## 编号体系

| 类型 | 格式 | 示例 |
|------|------|------|
| 项目编号 | `PRJ-NNN` | `PRJ-001` |
| 需求编号 | `REQ-NNN` | `REQ-001` |
| 成功标准 | `SC-NNN-N` | `SC-001-1` |
| 业务流程 | `BPF-NNN` | `BPF-001` |
| 功能需求 | `FR-NNN` | `FR-001` |
| 非功能需求 | `NFR-类别 -NNN` | `NFR-PERF-001` |
| 技术约束 | `TC-类别 -NNN` | `TC-STK-001` |

## 文件说明

| 文件 | 说明 |
|------|------|
| `AGENTS.md` | Agent 执行规范 |
| `SKILL.md` | 完整技能文档 |

## License

MIT
