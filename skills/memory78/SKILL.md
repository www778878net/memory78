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

## ⚠️ 编译说明（重要）

默认构建**不包含** embedding / model / embed 子命令，需要带 feature flag：

```bash
# 无 embedding（默认，只有 text 模式 + FTS5）
cargo build --release

# 完整功能（语义搜索 + QMD + 模型管理）
cargo build --release --features embedding
```

**没有 embedding feature 时**：`model` / `embed` 子命令不存在，搜索只能用 `text` 模式。
**有 embedding feature 时**：解锁 `semantic` / `hybrid` / `qmd` 模式，以及 `model` / `embed` / `scan` 子命令。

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
| delete | 删除记忆 | `m78 delete <id>` | 基础 |
| import | 导入目录下所有 .md 文件 | `m78 import --dir .,\crates,/docs` | 基础 |
| export | 导出数据 | `m78 export` | 基础 |
| daily | 每日日志 | `m78 daily "内容"` | 基础 |
| scan | 扫描目录问题（重名等） | `m78 scan --fix` | embedding feature |
| digest | 提炼短期知识到 mid 层 | `m78 digest` | 基础 |
| model check | 检查搜索级别和模型状态 | `m78 model check` | embedding feature |
| model download | 下载模型 | `m78 model download 1` | embedding feature |
| model list | 列出所有模型及下载状态 | `m78 model list` | embedding feature |
| model remove | 删除已下载的模型 | `m78 model remove embedding` | embedding feature |
| embed build | 为所有条目前生成嵌入向量 | `m78 embed build` | embedding feature |
| embed status | 查看已嵌入/未嵌入统计 | `m78 embed status` | embedding feature |
| embed rebuild | 重建所有嵌入向量（换模型后使用） | `m78 embed rebuild` | embedding feature |

### import 多目录导入

`import --dir` 支持逗号分隔的多个目录，方便跨项目索引：

```bash
m78 import --dir .                              # 当前项目全部
m78 import --dir .,/workspace/crates,/other/project  # 多项目
m78 import --dir m78project/system/static/short # 只扫短期目录
```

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
| qmd | 片段索引 + 重排序（三阶段占位实现） | **节省 75-95%** | **L2 query-expansion + reranker** |
| auto | 自动降级到可用最高级别 | 按可用级别 | 自动检测 |

> **关于 qmd 的说明**：目前实现为占位版本——查询扩展是规则同义词、重排序是相似度评分，未集成 LLM 推理。片段提取器已生效（从候选文档截取 200 字符相关片段）。真正 LLM 重排序待集成 candle-gguf 或 llama-cpp-rs。

---

## 渐进式升级

```bash
# L0（基础）：只有 text 模式 + FTS5
cargo build --release

# L1（语义搜索）：开启 hybrid / semantic 模式
cargo build --release --features embedding
m78 model download 1    # 下载 bge-base-zh-v1.5-q4_k_m.gguf (~61MB, 中文效果好)
m78 embed build         # 为所有条目生成嵌入向量

# L2（QMD 智能搜索）：片段级索引 + 重排序
m78 model download 2    # 再下载 query-expansion (~1.2GB) + reranker (~610MB)
```

---

## 模型配置

### 默认模型优先级（智能探测）

| 优先级 | 模型 | 适用场景 |
|--------|------|----------|
| 1 | `bge-base-zh-v1.5-q4_k_m.gguf` | **默认**，中文 + Rust 代码效果好 |
| 2 | `embeddinggemma-300M-Q8_0.gguf` | 英文为主的场景（旧模型，319MB） |
| 3 | `bge-base-zh-v1.5-q8_0.gguf` | 中文高精度版本 |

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
| `system/static/mid/` / `long/` | 1.0 | 手工精选，最高权重 |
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
├── models/
│   ├── bge-base-zh-v1.5-q4_k_m.gguf  # ← 当前首选 embedding
│   ├── embeddinggemma-300M-Q8_0.gguf # ← fallback
│   ├── qmd-query-expansion-1.7B-q4_k_m.gguf
│   ├── qwen3-reranker-0.6b-q8_0.gguf
│   └── llama-embedding           # llama.cpp embedding 推理工具
├── m78nas/                        # SQLite DB（派生索引，不进 Git）
│   ├── memory78.db                # 个人知识库
│   └── projects/<project>.db      # 项目独立库
└── docs/config/memory78.ini      # 配置文件（模型路径等）
```

**文件是 source of truth**，SQLite DB 是派生索引（含 FTS5 全文 + 向量 JSON + SHA256 content_hash）。
import 时比对 SHA256 判定变化，避免重复重嵌入。

---

## 模型仓库

所有 gguf 大文件存在独立仓库，git-lfs 追踪：

```
https://cnb.cool/778878/models
```

