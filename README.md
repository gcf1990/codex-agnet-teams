# Codex Agent Teams 归档

本目录用于独立保存本轮关于“Codex 中搭建常态化多 Agent / Agent Teams 系统”的全部沉淀内容，和项目中原有汽车销量预测多 Agent Demo 内容区分开。

## 目录结构

```text
codex-agnet-teams/
├── README.md
├── docs/
│   ├── 2026-05-31-agent-company-architecture-design.md
│   └── 2026-05-31-agent-company-implementation-plan.md
├── visuals/
│   └── *.html
└── meta/
    └── manifest.md
```

## 推荐阅读顺序

1. `docs/2026-05-31-agent-company-architecture-design.md`
   - 总体架构设计；
   - CEO 默认入口；
   - 岗位设定；
   - 知识沉淀；
   - Token 成本控制；
   - 失败处理、招聘闭环和工具型 Agent 协作。

2. `docs/2026-05-31-agent-company-implementation-plan.md`
   - 第一版实施步骤；
   - 目标文件清单；
   - 验证任务；
   - 回滚方案；
   - 实施前确认事项。

3. `visuals/`
   - 讨论过程中生成的可视化 HTML 页面；
   - 用于回看架构演进过程和关键设计取舍。

## 当前状态

当前已完成设计和实施计划沉淀，尚未开始修改 `~/.codex/AGENTS.md`、`~/.codex/agents/*.toml` 或 `~/.codex/agent-knowledge/`。

进入实际实施前，需要再次确认是否允许修改全局 Codex 配置。
