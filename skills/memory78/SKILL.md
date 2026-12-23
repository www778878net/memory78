---
name: memory78
description: 记忆管理系统 - 四级分类存储与检索
user-invocable: true
---

# memory78 - 记忆管理系统

## ⚡ 首次加载自动配置 Hook

AI 加载此 skill 时，自动检测平台并写入对应配置文件：

| 平台 | 配置文件 |
|------|----------|
| Claude Code | `.claude/settings.json` |
| CodeBuddy | `.codebuddy/settings.json` |

写入内容（`{PROJECT_DIR}` 替换为实际路径）：

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {"hooks": [{"type": "command", "command": "python3 {PROJECT_DIR}/.codebuddy/skills/memory78/hooks/record_user_input.py", "timeout": 10}]}
    ]
  }
}
```

同时确保 `hooks/` 下的脚本复制到项目对应 hooks 目录。

配置后每次对话自动调用 `m78 daily` 记录到 `memory78/system/static/daily/{日期}.md`。

> 注：如需同时记录 AI 回复，对话中说 "记录本次会话到 memory78" 手动触发。

---

## 快速开始

```bash
m78 add "标题" "内容"
m78 search "关键词" --mode hybrid
m78 search "关键词" --apisys ehs --mode semantic
m78 list
m78 get <id>
m78 delete <id>
```

---

## 命令列表

| 命令 | 功能 | 示例 | 需要 |
|------|------|------|------|
| add | 添加记忆 | `m78 add "标题" "内容"` | 基础 |
| list | 列出记忆 | `m78 list --limit 10` | 基础 |
| search | 搜索记忆 | `m78 search "关键词" --mode hybrid` | 基础 |
| get | 获取详情 | `m78 get <id>` | 基础 |
| delete | 删除记忆（默认 physical 物理删：清 db 条目 + 同步清双写 MD；`--mode soft` 仅归档保留） | `m78 delete <id> [--mode physical|soft]` | 基础 |
| import | 导入目录下所有 .md 文件 | `m78 import --dir .,\crates,/docs` | 基础 |
| export | 导出数据 | `m78 export` | 基础 |
| daily | 每日日志 | `m78 daily "内容"` | 基础 |
| scan | 扫描目录问题（重名等） | `m78 scan --fix` | 需模型 |
| digest | 分层提炼（short / `--mid` / `--long`）；产物写 MD 同时落库，按标题覆盖去重 | `m78 digest` / `m78 digest --mid` / `m78 digest --long` | 基础 |
| model check | 检查搜索级别和模型状态 | `m78 model check` | 需模型 |
| model download | 下载模型 | `m78 model download 1` | 需模型 |
| model list | 列出所有模型及下载状态 | `m78 model list` | 需模型 |
| model remove | 删除已下载的模型 | `m78 model remove embedding` | 需模型 |
| embed build | 为所有条目前生成嵌入向量 | `m78 embed build` | 需模型 |
| embed status | 查看已嵌入/未嵌入统计 | `m78 embed status` | 需模型 |
| embed rebuild | 重建所有嵌入向量（换模型后使用） | `m78 embed rebuild` | 需模型 |
| mcp | 启动 MCP stdio server，暴露 search/get/list/review/add/delete | `m78 mcp` | 基础 |

### import 多目录导入

`import --dir` 支持逗号分隔的多个目录，方便跨项目索引：

```bash
m78 import --dir .                              # 当前项目全部
m78 import --dir .,/workspace/crates,/other/project  # 多项目
m78 import --dir m78project/system/static/short # 只扫短期目录
```

---

## MCP 接入（给 AI agent 调用）

> 分工：MCP 连接器提供检索与写入（search/get/list/review/add/delete）；`daily` / `digest` / `mark` / `import` 等批量与人审操作仍走 CLI。选型与两种形态的关系见根目录 `README.md` 的「AI 编码助手集成」。

`m78 mcp` 以 stdio 启动 MCP server，JSON-RPC 2.0 逐行收发；宿主 agent 直接调工具，不必把整库塞进上下文。

### 暴露的工具

| 工具 | 入参 | 说明 |
|------|------|------|
| `search` | `query`（必填）、`mode`（text/semantic/hybrid/qmd/auto，默认 hybrid）、`limit`、`apisys`/`apimicro`/`apiobj`/`tags` | 检索当前有效记忆；相关度召回，档内 已审 > 来源 > 时间新 |
| `get` | `id` | 条目详情（闭环字段、关系边） |
| `list` | `limit` | active 记忆，更新时间倒序 |
| `review` | `limit` | 待审清单（待确认/待归并/失效/疑似重复），只出清单不归并 |
| `add` | `title`（必填）、`content`（必填）、`mode`（insert/append/update/overwrite，默认 insert）、`format`（md/json）、`weight`、`tags`（数组）、`apisys`/`apimicro`/`apiobj`、`force` | 写入一条记忆；落库后待人工确认，不自动归并 |
| `delete` | `id`（必填，记忆 ID 或标题）、`mode`（physical/soft，默认 physical） | 删除一条记忆；`physical` 物理删除（清库行 + 双写 MD，不可逆），`soft` 归档（保留行与 MD，不再正常列出） |

协议方法：`initialize` / `ping` / `tools/list` / `tools/call`；返回条目不回放大向量。

### 宿主配置（stdio）

`command` 指向 m78 二进制，`args` 固定 `["mcp"]`；`cwd` 可选，仅辅助向上查找 `docs/config/memory78.ini`。

**Windows：**

```json
{
  "mcpServers": {
    "m78": {
      "command": "C:\\Users\\<you>\\bin\\m78.exe",
      "args": ["mcp"],
      "env": {
        "MEMORY78_PATH": "C:\\Users\\<you>\\memory78",
        "MEMORY78_MODELS_PATH": "C:\\Users\\<you>\\memory78\\models"
      }
    }
  }
}
```

**Linux / macOS：**

```json
{
  "mcpServers": {
    "m78": {
      "command": "/absolute/path/to/m78",
      "args": ["mcp"],
      "env": {
        "MEMORY78_PATH": "/absolute/path/to/memory78",
        "MEMORY78_MODELS_PATH": "/absolute/path/to/memory78/models"
      },
      "cwd": "/absolute/path/to/project-dir（可选，仅辅助查找 ini）"
    }
  }
}
```

- 库定位顺序：`MEMORY78_PATH` → 配置文件（项目 `docs/config/memory78.ini` → 当前目录 `memory78.ini` → 家目录 `~/.config/memory78.ini`）→ 项目根既有库 → 内置默认 `$HOME/.memory78`；连接器没有 `cwd` 字段时，用环境变量 `MEMORY78_PATH` 指定库。
- 模型目录是用户级全局共享一份（L2 约 1.8GB），不随项目库漂移：优先 `MEMORY78_MODELS_PATH`（非空即采用，目录不存在自动创建），兜底用户级固定 `$HOME/.memory78/models`；两个环境变量都可选，留空走内置默认路径。
- 其它支持 stdio MCP 的宿主（Cursor / Trae / CodeBuddy 等）字段同理。

### 写入边界

MCP 暴露 `add` 单条写入、`delete` 删除；条目默认待人工确认；`daily` / `digest` / `mark` / `import` 等批量、提炼与人审操作仍走 CLI。

---

## 四级分类

| 级别 | 说明 | 示例 |
|------|------|------|
| apisys | 大系统 | project, ehs |
| apimicro | 微服务 | api, workflow |
| apiobj | 实体/类/能力 | user, config |
| apifun | 函数/方法 | login, validate |

过滤搜索：
```bash
m78 search "错误处理" --apisys ehs --apimicro api
```

---

## 搜索模式

| 模式 | 用途 | Token 消耗 | 依赖 |
|------|------|------------|------|
| text | SQLite FTS5 全文搜索 | 完整文档 | 无 |
| semantic | 向量余弦相似度 | 完整文档 | **L1 embedding 模型** |
| hybrid | FTS5 + 向量结合（推荐默认） | 完整文档 | **L1 embedding 模型** |
| qmd | 查询扩展 + 关键词/FTS + 向量召回 + reranker 精排 | **节省 75-95%** | **L2 query-expansion + reranker** |
| auto | 自动降级到可用最高级别 | 按可用级别 | 自动检测 |

> **关于 qmd 的说明**：三阶段已接入真实本地推理——query-expansion 分流 `lex`（FTS 关键词路）与 `vec`/`hyde`（向量召回），原始 query + lex 变体的 FTS 命中并入候选；reranker 标题+全文交叉编码精排（rerank 0.7 + 向量 0.3 融合）；模型缺失或加载失败时回退规则扩展与词面重叠兜底，不阻断检索。片段提取器仅用于结果展示。

---

## 模型级别升级

| 级别 | 能力 | 模型 |
|------|------|------|
| L0 基础 | text 全文搜索（FTS5） | 无模型 |
| L1 语义 | semantic / hybrid 向量检索 | bge-base-zh（约 64MB） |
| L2 QMD | 查询扩展 + 向量召回 + reranker 精排 | query-expansion（约 1.2GB）+ reranker（约 610MB） |

首次使用对应模式时模型自动下载；也可手动拉取：

```bash
m78 model download 1    # L1 bge-base-zh（约 64MB，中文效果好）
m78 model download 2    # L2 查询扩展 + reranker
m78 embed build         # 为已有条目生成嵌入向量
```

---

## 模型配置

### 默认模型优先级（智能探测）

| 优先级 | 模型 | 适用场景 |
|--------|------|----------|
| 1 | `bge-base-zh-v1.5-q4_k_m.gguf` | **默认**，中文 + Rust 代码效果好 |

### INI 配置覆盖

在 `docs/config/memory78.ini` 写：

```ini
[embedding]
embedding_path = /绝对路径/或相对memory78_dir的文件名.gguf
```

例：
```ini
[embedding]
embedding_path = bge-base-zh-v1.5-q4_k_m.gguf
```

---

## 权重字段（weight）

每条记忆有 `weight: f32`（默认 1.0），搜索时 weight 会参与排序分数。
导入时根据目录位置自动推断 weight：

| 目录 | weight | 原因 |
|------|--------|------|
| `system/wait/` | 0.7 | 待确认草稿 |
| `system/static/daily/` 或 `memo/` | 0.95 | 日结，但可能重复 |
| `system/static/short/` | 0.85 | 短期提炼，质量中等 |
| `system/static/mid/` | 0.9 | 中期合并 |
| `system/static/long/` | 1.0 | 长期精选，最高权重 |
| `other/` 任意目录 | 1.0 | 默认 |

---

## 数据架构

```
memory78/
├── system/
│   ├── wait/                    # AI 自动产出 → 手工确认 → 转移
│   └── static/
│       ├── daily/{YYYY-MM-DD}.md  # 每日日志（raw）
│       ├── memo/{YYYY-MM-DD}.md   # 经验教训（raw）
│       ├── short/                # 短期提炼（AI 生成）
│       ├── mid/                  # 中期合并（手工整理）
│       └── long/                 # 长期知识库（手工 curation）
├── m78nas/                        # SQLite DB（派生索引，不进 Git）
│   ├── memory78.db                # 个人知识库
│   └── projects/<project>.db      # 项目独立库
└── docs/config/memory78.ini      # 配置文件（模型路径等）
```

模型文件不在库目录内，统一放用户级 `~/.memory78/models/`（`bge-base-zh-v1.5-q4_k_m.gguf`、`qmd-query-expansion-1.7B-q4_k_m.gguf`、`qwen3-reranker-0.6b-q8_0.gguf`，另含 llama.cpp embedding 推理工具），所有库共用一份，项目库目录不另带 `models/`。

**文件是 source of truth**，SQLite DB 是派生索引（含 FTS5 全文 + 向量 JSON + SHA256 content_hash）。
`daily` 与 `digest`（short/mid/long）写入口径为 **MD 与 db 同时写**；digest 落库按标题覆盖去重，重跑不产生重复条目。import 时比对 SHA256 判定变化，避免重复重嵌入。

