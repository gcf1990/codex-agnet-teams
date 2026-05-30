# Codex Agent 公司化系统第一版实施计划

**日期**：2026-05-31  
**关联设计文档**：`docs/superpowers/specs/2026-05-31-agent-company-architecture-design.md`  
**实施目标**：在 Codex 中落地第一版“CEO + 岗位 Agent + 公司知识库”的常态化多 Agent 工作方式。  
**实施边界**：本计划只描述实施步骤。真正修改 `~/.codex/` 全局配置前，需要用户再次确认。实施时不得覆盖用户已有全局偏好。

---

## 1. 实施目标

第一版要达到以下效果：

1. 用户默认只和 CEO 对话；
2. CEO 能判断简单任务是否直接处理，复杂任务是否调用子 Agent；
3. 子 Agent 有明确岗位职责、知识路径和输出格式；
4. 所有长期知识沉淀到显式公司知识库；
5. CEO 能维护项目索引、任务日志和岗位记忆；
6. 新岗位招聘有模板和执行闭环；
7. Token 成本可控，避免无效 spawn。

---

## 2. 实施原则

| 原则 | 说明 |
|---|---|
| 先轻后重 | 第一版只建必要目录、规则和岗位，不开发完整中控平台 |
| 显式优先 | 公司知识库是可信来源，不依赖 Codex Memory 自动判断 |
| 默认不 spawn | 简单任务 CEO 直接处理，只有必要时才调用子 Agent |
| 绝对路径 | 所有跨项目输入输出必须使用绝对路径 |
| 可回滚 | 全局配置修改前先备份，必要时可以恢复 |
| 先验证再扩展 | 第一版跑通后再考虑更多岗位、Hook、Plugin 或 CLI |

---

## 3. 目标文件清单

### 3.1 全局入口规则

```text
~/.codex/AGENTS.md
```

作用：

- 定义 CEO 默认入口；
- 定义 Agent 路由保护；
- 定义沟通风格、文件操作边界和任务启动规则；
- 避免子 Agent 误读 CEO 规则。

### 3.2 公司知识库目录

```text
~/.codex/agent-knowledge/
├── company/
│   ├── principles.md
│   ├── operating-rules.md
│   └── projects-index.md
├── ceo/
│   ├── role.md
│   ├── knowledge.md
│   └── task-log.md
├── product-architect/
│   ├── role.md
│   └── knowledge.md
├── fullstack-ux-builder/
│   ├── role.md
│   └── knowledge.md
├── cdao/
│   ├── role.md
│   └── knowledge.md
├── research-lead/
│   ├── role.md
│   └── knowledge.md
├── qa/
│   ├── role.md
│   └── knowledge.md
└── _templates/
    ├── role-template.md
    ├── knowledge-template.md
    └── agent-template.toml
```

### 3.3 Custom Agent 文件

```text
~/.codex/agents/
├── ceo.toml
├── product-architect.toml
├── fullstack-ux-builder.toml
├── cdao.toml
├── research-lead.toml
└── qa.toml
```

说明：

- QA 是按需岗位，但需要提前定义，方便 CEO 在交付检查时调用；
- 每个 TOML 必须硬编码自己的 `role.md` 和 `knowledge.md` 路径；
- 每个 TOML 必须包含简短 description，便于 CEO 选择。

---

## 4. 实施步骤

### Step 0：备份现有全局配置

执行前检查：

```bash
ls ~/.codex
ls ~/.codex/agents
test -f ~/.codex/AGENTS.md && cp ~/.codex/AGENTS.md ~/.codex/AGENTS.md.bak-2026-05-31
```

验收标准：

- 已确认是否存在旧 `~/.codex/AGENTS.md`；
- 如存在，已生成备份；
- 已确认 `~/.codex/agents/` 下现有工具型 Agent，不覆盖。
- 已确认现有 `~/.codex/AGENTS.md` 中的用户偏好、文件确认流程、技术栈约定和项目路径不会被覆盖。

---

### Step 1：创建公司知识库目录

创建目录：

```text
~/.codex/agent-knowledge/
```

初始化文件：

- `company/principles.md`
- `company/operating-rules.md`
- `company/projects-index.md`
- `ceo/role.md`
- `ceo/knowledge.md`
- `ceo/task-log.md`
- 各岗位 `role.md` 和 `knowledge.md`
- `_templates/` 下的岗位模板、知识模板、Agent TOML 模板

验收标准：

- 所有目标目录存在；
- 每个岗位都有 `role.md` 和 `knowledge.md`；
- `role.md` 使用 10 字段模板，不是空文件；
- `knowledge.md` 包含前 50 行摘要区，并写入“本岗位知识库，待首次任务后填充”的最小骨架；
- `company/operating-rules.md` 包含“任务类型与默认岗位映射”；
- `projects-index.md` 至少包含当前多 Agent 项目路径。

---

### Step 2：合并写入 `~/.codex/AGENTS.md`

核心内容：

1. 默认以 CEO / 总调度模式响应；
2. 简单任务 CEO 直接处理；
3. 复杂任务先给分派计划；
4. 子 Agent 路由保护；
5. 修改全局规则、岗位职责、长期知识前必须确认；
6. 使用绝对路径；
7. 任务结束时判断是否沉淀知识。

合并策略：

1. 不直接覆盖原 `~/.codex/AGENTS.md`；
2. 在文件头部追加 CEO 默认入口和 Agent 路由保护规则；
3. 保留原有用户偏好、文件操作确认流程、技术栈约定和项目路径；
4. 在文件尾部追加 Agent 公司知识库路径引用；
5. 如新旧规则冲突，先停止并请用户确认。

验收标准：

- 普通会话能按 CEO 模式响应；
- 子 Agent 看到该文件时不会误以为自己是 CEO；
- 规则简短，不把完整公司制度塞进全局 AGENTS.md。
- 原有 `~/.codex/AGENTS.md` 内容仍保留。

---

### Step 3：创建第一版岗位 Agent TOML

创建 6 个 TOML：

| 文件 | 岗位 |
|---|---|
| `ceo.toml` | CEO / 总调度 |
| `product-architect.toml` | 产品与方案负责人 |
| `fullstack-ux-builder.toml` | 全栈开发与可视化负责人 |
| `cdao.toml` | 数据分析负责人 |
| `research-lead.toml` | 情报研究负责人 |
| `qa.toml` | 交付质检负责人 |

每个 TOML 必须包含：

- `name`
- `description`
- `developer_instructions`

`developer_instructions` 必须明确：

- 固定读取本岗位 `role.md` 和 `knowledge.md`；
- 输出格式：结论、关键依据、交付内容、风险与待确认、建议沉淀；
- 权限边界；
- 不执行 CEO 的跨岗位调度和公司级规则改写。

验收标准：

- Codex 能识别这些 custom agents；
- description 能让 CEO 判断何时调用；
- 每个岗位路径指向正确。
- 现有工具型 Agent（如 `code-reviewer`、`bug-analyzer`、`ui-sketcher`）未被覆盖或删除。

---

### Step 4：初始化项目索引

写入：

```text
~/.codex/agent-knowledge/company/projects-index.md
```

第一版建议包含：

| 项目路径 | 主题 | 状态 | 最后活跃 | 备注 |
|---|---|---|---|---|
| `/Users/chengfengguo/Documents/trae_projects/头脑风暴/多Agent系统搭建` | Codex Agent 公司化系统 | active | 2026-05 | 当前实施项目 |
| `/Users/chengfengguo/Documents/trae_projects/日常工作/` | 日常工作根目录 | active | 2026-05 | 数据分析、BI、项目交付常用目录 |
| `/Users/chengfengguo/Documents/trae_projects/头脑风暴/知识库/` | 知识库 | active | 2026-05 | 长期知识沉淀目录 |

验收标准：

- CEO 能通过项目索引判断已有项目和新项目；
- 所有路径使用绝对路径，不使用 `~` 简写。

---

### Step 5：验证 CEO 默认入口

测试任务：

```text
帮我判断这个需求应该直接做，还是需要拆给子 Agent：我想做一个数据产品 Demo，用于展示门店销售异常预警。
```

预期：

- CEO 不直接开始开发；
- CEO 先判断任务复杂度；
- CEO 给出可能涉及的岗位；
- CEO 说明是否需要 Product Architect、CDAO、Full-stack UX Builder。

验收标准：

- 默认响应体现 CEO 调度逻辑；
- 不需要手动切换 `/agent ceo`；
- 简单任务不会被强行拆给多个子 Agent。

---

### Step 6：验证子 Agent 调用与输出格式

测试任务：

```text
请让 Product Architect 先设计这个门店销售异常预警 Demo 的第一版产品方案。
```

预期：

- Product Architect 读取自己的 `role.md` 和 `knowledge.md`；
- 输出格式符合：结论、关键依据、交付内容、风险与待确认、建议沉淀；
- 不越权写代码或修改全局规则。

验收标准：

- 子 Agent 不误认为自己是 CEO；
- 输出聚焦本岗位；
- 有可供 CEO 汇总的结构化结果。

---

### Step 7：验证知识沉淀闭环

测试任务结束后，要求 CEO：

1. 汇总本次任务；
2. 判断是否有可沉淀经验；
3. 如果有，提出建议写入哪个 `knowledge.md`；
4. 经用户确认后再写入。

验收标准：

- 子 Agent 不直接改长期知识库；
- CEO 负责筛选和压缩；
- CEO 写入 `knowledge.md` 前先备份原文件，例如复制为 `knowledge.md.bak` 或 `knowledge.md.bak-YYYY-MM-DD`；
- 写入条目是短条目，不是长日志；
- `knowledge.md` 行数可控。

---

### Step 8：验证项目索引更新

测试：

```text
这个门店销售异常预警 Demo 如果要落地，你建议放在哪个项目目录？
```

预期：

- CEO 先读取 `projects-index.md`；
- 判断是放已有项目还是新建项目；
- 如新建，给出绝对路径和理由；
- 创建目录前请求用户确认。

验收标准：

- 不自行猜测相对路径；
- 不把产物落到当前未知目录；
- 项目索引可更新。

---

## 5. 文件模板要求

### 5.1 `role.md` 模板字段

每个岗位 `role.md` 必须包含：

1. 岗位定位；
2. 适用任务；
3. 不适用任务；
4. 输入要求；
5. 输出格式；
6. 质量标准；
7. 协作关系；
8. 记忆沉淀规则；
9. 权限边界；
10. 升级/招聘触发。

### 5.2 `knowledge.md` 模板结构

```markdown
# <岗位> 长期知识

## 高频规则摘要

<!-- 控制在前 50 行以内 -->

- 本岗位知识库，待首次任务后填充。

## 稳定原则

## 高频流程

## 最佳实践

## 常见踩坑

## 权限与禁区

## 可复用模板
```

写入规则：

- CEO 写入长期知识文件前，必须先生成 `.bak` 备份；
- 写入后检查 Markdown 标题结构是否完整；
- 如果格式损坏，立即用备份恢复。

### 5.3 `company/operating-rules.md` 必备结构

```markdown
# 公司操作规程

## CEO 调度原则

## 任务类型与默认岗位映射

| 任务类型 | 默认处理方式 | 默认岗位 |
|---|---|---|
| 简单解释、改写、总结、格式化 | CEO 直接处理 | CEO |
| 数据产品需求、PRD、指标口径、验收标准 | 单岗位或串行 | Product Architect |
| 产品 Demo、前端页面、可视化实现、脚本开发 | 串行或单岗位 | Full-stack UX Builder |
| SQL、Excel、Python 数据分析、指标解释、分析报告 | 单岗位或并行 | CDAO |
| 外部资料、竞品、行业案例、方法论调研 | 单岗位或并行 | Research Lead |
| 交付前检查、代码审查、页面截图、口径复核 | 按需调用 | QA 或工具型 Agent |

## 招聘流程

## 知识沉淀流程

## 项目索引维护规则
```

### 5.4 子 Agent 输出格式

```markdown
## 结论

## 关键依据

## 交付内容

## 风险与待确认

## 建议沉淀
```

---

## 6. 回滚方案

如第一版效果不理想，可按以下方式回滚：

1. 恢复 `~/.codex/AGENTS.md.bak-2026-05-31`；
2. 暂时移走 `~/.codex/agents/ceo.toml` 等岗位 Agent 文件；
3. 保留 `~/.codex/agent-knowledge/` 作为文档资料，不再作为默认工作流；
4. 后续按问题逐项修订后再启用。

回滚不删除知识库，避免丢失已沉淀内容。

---

## 7. 第一版验收清单

| 验收项 | 通过标准 |
|---|---|
| CEO 默认入口 | 新会话中默认按 CEO 调度思路响应复杂任务 |
| 简单任务不 spawn | 简单改写、解释、单文件小改动由 CEO 直接处理 |
| 子 Agent 路由保护 | 子 Agent 不误执行 CEO 调度职责 |
| 知识路径正确 | 每个岗位能读取自己的 role.md 和 knowledge.md |
| 输出格式统一 | 子 Agent 输出先结论、再依据和交付 |
| 项目索引可用 | CEO 能判断已有项目、新项目或一次性交付 |
| 知识沉淀可控 | 任务结束后只沉淀短条目，且需用户确认 |
| Token 成本可控 | 不为了多 Agent 而多 Agent |
| 回滚可行 | 能恢复旧 AGENTS.md 并停用岗位 Agent |

---

## 8. 实施顺序建议

推荐一次实施，但分阶段验证：

1. 先创建知识库目录和模板；
2. 再写 `~/.codex/AGENTS.md`；
3. 再创建岗位 Agent TOML；
4. 最后跑 3 个验证任务：
   - 简单任务；
   - 产品 Demo 复杂任务；
   - 知识沉淀任务。

如果任一阶段验证失败，先修正该阶段，不继续扩展新岗位。

---

## 9. 待用户确认事项

实施前需要用户确认：

1. 是否允许修改 `~/.codex/AGENTS.md`；
2. 是否允许创建 `~/.codex/agent-knowledge/`；
3. 是否允许创建或更新 `~/.codex/agents/*.toml`；
4. 是否接受第一版岗位命名：
   - CEO；
   - Product Architect；
   - Full-stack UX Builder；
   - CDAO；
   - Research Lead；
   - QA。

确认后再进入文件创建阶段。
