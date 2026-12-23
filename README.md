# Memory78 CLI

**[English](README_EN.md) | 中文**

高性能本地知识库引擎，用于管理代码知识和项目记忆。

## 最简实现

**把 AI 变成你的知识整理助手：**

在与 AI 开始会话之前/聊一段时间之后/结束会话之前，把 `memory78-for-ai.md` 直接扔给 AI，它就会自动整理本次会话中产生的知识。

```
用户：把 memory78-for-ai.md 扔给 AI
AI：了解，我会按照这个指南整理知识
用户：帮我实现XXX功能
...（正常对话）...
AI：好的，已完成。关于这个功能有几点知识我帮你存一下：
     - m78 add "XXX功能实现" "实现细节..."
用户：好的
```

## 为什么需要 Memory78？

| 痛点                    | Memory78 解决方案                               |
| ----------------------- | ----------------------------------------------- |
| AI 每次都要读取完整文档 | QMD 智能搜索，只返回相关片段，节省 75-95% Token |
| 知识散落各处，难以查找  | 四级分类结构，人和 AI 都能快速定位              |
| 记忆保存不直观          | 自动分类存储，用户只输入内容即可                |
| 知识无法形成体系        | SQLite + 文件双存储，结构化组织                 |

## 安装

从 [Releases](https://github.com/www778878net/memory78/releases) 下载对应平台可执行文件。

**Windows:** 下载 `m78.exe`，放到项目目录或添加到 PATH。

**Linux / macOS:** 下载对应平台二进制，放到目录或加入 PATH。

**Claude Skill:** 复制 `skills/memory78` 目录到 `.claude/skills/`。

### 部署形态与首次接入

- **终端用户不需要编译链**：Release 包已提供编译好的二进制，无需安装 Rust、LLVM 或编译器；模型在首次使用语义 / QMD 检索时按需自动下载（L1 约 64MB，L2 再加约 1.8GB），也可手动 `m78 model download` 预先拉取；下载支持断点续传。Linux 二进制已静态编入 OpenSSL，不依赖系统 libssl。
- **接入 AI 的两种形态**见上文「AI 编码助手集成」：技能负责规则口径，MCP 连接器提供检索与单条写入。
- **现状**：在支持 MCP 的宿主上，首次接入连接器需手动填写一次二进制命令路径与 `mcp` 参数；配好后 AI 自动调用，无需每次敲命令。
- **关于随包自动注册**：m78 是本地二进制 + STDIO 本地子进程；宿主插件发布协议的 MCP 仅支持远程 HTTPS 端点、CLI 连接器仅支持包管理器安装，均不支持随包注册本地子进程，因此首次接入仍需在连接器管理页手动填一次命令路径与 `mcp` 参数。若改为远程托管的 HTTPS MCP 服务，才可随插件包自动注册，但那不再是纯本地私有库形态。

## 快速开始

```bash
# 添加记忆（自动分类）
m78 add "API设计" "用户认证使用JWT..."

# 手动指定分类
m78 add "配置说明" "数据库配置..." project config db

# 搜索记忆
m78 search "关键词"

# QMD 模式（节省 75-95% Token）
m78 search "关键词" --mode qmd

# 列出记忆
m78 list --limit 10

# 获取详情
m78 get <id或标题>

# 删除记忆
m78 delete <id或标题>

# 导入已有文件
m78 import

# 导出数据
m78 export

# 每日日志
m78 daily "今日工作内容"
```

## 核心功能

### 1. 智能搜索（节省 Token）

```bash
# QMD 模式：只返回相关片段，节省 75-95% Token
m78 search "base78" --mode qmd

# FTS5 全文搜索
m78 search "关键词"

# 语义搜索（向量相似度）
m78 search "关键词" --mode semantic
```

### 2. 四级分类存储

记忆按 `{apisys}/{apimicro}/{apiobj}/{title}.md` 自动组织：

```
memory78/
├── project/           # apisys: 大系统
│   ├── api/           # apimicro: 微服务
│   │   ├── user/      # apiobj: 实体/类
│   │   │   └── 登录设计.md
│   │   └── config/
│   │       └── 数据库配置.md
│   └── workflow/
│       └── 订单流程.md
└── steam/
    └── buff/
        └── 价格策略.md
```

### 3. 自动分类（name78 算法）

```bash
# 不用指定分类，自动识别
m78 add "API设计" "用户认证使用JWT..." 
# → 自动分类为 project/api/api_design

# 也可以手动指定
m78 add "配置说明" "数据库配置..." project config db
```

### 4. AI 编码助手集成

m78 对 AI 有两种接入形态，**不是二选一，而是两层分工**：

| | **技能（Skill）** | **连接器（MCP server）** |
|---|---|---|
| 本质 | 提示词规则文档（`skills/memory78`、`memory78-for-ai.md`）：告诉 AI 什么时候记、怎么分类、命令口径 | 把 `m78 mcp` 常驻成一个 MCP server，向宿主暴露检索与写入工具 |
| 提供能力 | 规则、分类、**写入口径**、CLI 用法 | 工具通道：`search / get / list / review / add / delete` |
| 依赖 | 宿主能跑命令行 | 宿主支持 stdio MCP |
| 写入 | `daily / digest / mark / import` 等批量与人审操作走 CLI | MCP 提供 `add` 单条写入、`delete` 删除，条目待人工确认 |

**怎么选：**

- 宿主支持 MCP（豆包、Cursor、Trae、Claude Desktop、CodeBuddy 等）→ 用 **MCP 连接器**做检索与单条写入；规则口径由 **技能** 承担，两者可并存。
- 宿主只能跑命令行、不支持 MCP → 只装 **技能**，由 AI 用 CLI 调 `m78`。
- 首次接入 MCP 连接器需配置一次（二进制命令路径 + `mcp` 参数）；配好之后 AI 调用自动完成，无需每次敲命令。详见下文「MCP 接入」。

## 命令详解

### add - 添加记忆

```bash
m78 add "标题" "内容" [apisys] [apimicro] [apiobj]

# 选项
--mode <insert|append|update|overwrite>  操作模式
--format <md|json>                       文件格式
--tags <tag1> <tag2> ...                 自定义标签
```

### search - 搜索记忆

```bash
m78 search "关键词"

# 选项
--apisys <value>     按大系统过滤
--apimicro <value>   按微服务过滤
--apiobj <value>     按实体过滤
--tags <tag1,tag2>   标签过滤
--limit <n>          限制数量
--mode <text|semantic|hybrid|qmd|auto>  搜索模式
```

### model - 模型管理

管理 AI 模型的下载、检查和删除。

```bash
# 检查当前搜索级别和升级指引
m78 model check

# 下载模型（1=L1语义搜索，2=L2 QMD，不指定=升级到下一级）
m78 model download 1
m78 model download 2
m78 model download              # 自动升级到下一级

# 下载选项
--huggingface                   # 使用 huggingface.co 原始源（国外用户）

# 列出所有模型及下载状态
m78 model list

# 删除已下载的模型
m78 model remove embedding      # 删除指定模型
m78 model remove all            # 删除全部模型
```

**model check 输出示例：**

```
Memory78 搜索级别: L0 (文本搜索)

模型状态:
  ✗ embedding - 文本向量化（语义搜索核心） (64MB) [L1]
  ✗ query-expansion - 查询扩展（QMD组件） (1223MB) [L2]
  ✗ reranker - 结果重排序（QMD组件） (610MB) [L2]

可用搜索模式: text, list, wiki

升级到 L1 (语义搜索):
  m78 model download 1    # 下载 ~64MB，开通 semantic/hybrid
```

### embed - 嵌入管理

管理知识条目的向量嵌入，为语义搜索提供数据。

```bash
# 为未嵌入的条目生成向量
m78 embed build

# 查看嵌入状态
m78 embed status

# 重建所有嵌入（模型更换后使用）
m78 embed rebuild
```

**embed status 输出示例：**

```
嵌入状态:
  总条目:   150
  已嵌入:   120 (80%)
  未嵌入:   30

运行 m78 embed build 生成嵌入向量
```

### list - 列出记忆

```bash
m78 list --limit 10 --order desc
```

### get / delete / import / export / daily / scan

详见 `--help`。

## MCP 接入（给 AI agent 调用）

`m78 mcp` 以 stdio 方式启动一个 MCP（Model Context Protocol）server，宿主 agent 通过 JSON-RPC 2.0 调用检索工具，无需把整库文档塞进上下文。

### 启动

```bash
m78 mcp
```

- stdio 通信：stdin 逐行读 JSON-RPC 请求，stdout 回协议帧；子命令无额外参数。
- 库定位：`MEMORY78_PATH` → 配置文件（项目 `docs/config/memory78.ini` → 当前目录 `memory78.ini` → 家目录 `~/.config/memory78.ini`）→ 项目根既有库 → 内置默认 `$HOME/.memory78`，不依赖宿主工作目录；连接器无 `cwd` 字段时，要指向特定库就在连接器环境变量里设 `MEMORY78_PATH`。
- 模型目录：模型是用户级共享大资产（L2 约 1.8GB），全局只存一份，不随项目库漂移。优先环境变量 `MEMORY78_MODELS_PATH`（非空即采用，目录不存在自动创建），兜底用户级固定目录 `$HOME/.memory78/models`；模型未下载时，语义 / QMD 模式自动回退到可用级别。
- 两个环境变量都可选：不设 `MEMORY78_PATH` 时库落到内置默认 `$HOME/.memory78`；不设 `MEMORY78_MODELS_PATH` 时模型复用用户级 `$HOME/.memory78/models`，不会在每个项目库下各复制一份。

### 暴露的工具

| 工具 | 入参 | 说明 |
|------|------|------|
| `search` | `query`（必填）、`mode`（text/semantic/hybrid/qmd/auto，默认 hybrid）、`limit`、`apisys`/`apimicro`/`apiobj`/`tags` 过滤 | 检索当前有效记忆；相关度召回，档内按 人工确认 > 来源等级 > 时间新 仲裁 |
| `get` | `id` | 取条目详情（含闭环字段、关系边） |
| `list` | `limit` | 列出 active 记忆，按更新时间倒序 |
| `review` | `limit` | 待审清单（待确认 / 待归并 / 失效 / 疑似重复），只出清单，不自动归并 |
| `add` | `title`（必填）、`content`（必填）、`mode`（insert/append/update/overwrite，默认 insert）、`format`（md/json）、`weight`、`tags`（数组）、`apisys`/`apimicro`/`apiobj`、`force` | 写入一条记忆；落库后待人工确认，不自动归并 |
| `delete` | `id`（必填，记忆 ID 或标题）、`mode`（physical/soft，默认 physical） | 删除一条记忆；`physical` 物理删除（清库行 + 双写 MD，不可逆），`soft` 归档（保留行与 MD，不再正常列出） |

协议方法：`initialize` / `ping` / `tools/list` / `tools/call`。返回条目不回放大向量。

### 宿主配置

Claude Desktop / Claude Code（`claude_desktop_config.json` 或项目 `.mcp.json`），其它支持 stdio MCP 的宿主（Cursor / Trae / CodeBuddy 等）字段同理。`command` 指向 m78 二进制，`args` 固定为 `["mcp"]`；`cwd` 仅在需要按项目 ini 定位时配置。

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

> 路径里的 `<you>`、`/absolute/path/to/...` 替换为实际安装位置；`env` 内两个变量均可留空，留空即走上面的内置默认路径。

### 写入边界

- MCP 暴露 `add` 单条写入、`delete` 删除，条目默认待人工确认，不自动归并。
- `daily` / `digest` / `mark` / `import` 等批量、提炼与人审操作仍走 CLI。

### 自检

连上后 `tools/list` 应列出上述 6 个工具；调 `search` 传 `{"query": "测试"}` 能返回条目 JSON 即接入成功。

## 远程托管 MCP（公共实例，无需本地二进制）

除本地 stdio 外，m78 也提供集中式托管实例：多个用户自助注册、按帐套（cid）隔离记忆库，帐套内成员共享读写。本机不需要下载二进制和模型，AI 宿主通过 HTTPS 远程连接即可。

### 接入步骤

1. **注册 / 登录拿 token**（curl 或任意 REST 客户端）：
   - 注册：`POST https://<托管域名>/api/register`，body `{"uname":"你的用户名","password":"密码"}`，返回 `token` / `uid` / `uname` / `cid`。
   - 已有账号：`POST /api/login`，body 同上，返回新 `token`。
2. **在 AI 宿主的 MCP 连接器里填**：
   - 远程 URL：`https://<托管域名>/mcp`
   - 鉴权方式：Bearer Token，填入上一步得到的 `token`。
3. 连上后 `tools/list` 应列出 5 个工具：`search` `get` `list` `review` `add`。

### 帐套与共享

- 注册即分配个人帐套；token 绑定当前帐套，读写都落在该帐套库。
- 所有者邀请成员：`POST /api/spaces/:cid/members`，body `{"target_uname":"对方用户名"}`（按用户名邀请，无需内部 id）。
- 被邀请成员先切换到共享帐套：`POST /api/spaces/:cid/switch`（带自己的 token），返回绑定该帐套的**新 token**；用新 token 再连 MCP，即可读写共享库。
- 帐套内成员都可读写；`add` 写入会记录操作人用户名。

### REST 接口（托管实例）

| 方法 | 路径 | 鉴权 | 说明 |
| --- | --- | --- | --- |
| GET | `/health` | 公开 | 探活，不鉴权 |
| POST | `/api/register` | 公开 | 自助注册，返回 token / uid / uname / cid |
| POST | `/api/login` | 公开 | 登录换 token |
| GET | `/api/me` | Bearer | 当前身份与帐套 |
| GET | `/api/spaces` | Bearer | 我加入的帐套 |
| POST | `/api/spaces/:cid/members` | Bearer(owner) | 按用户名邀请成员 |
| POST | `/api/spaces/:cid/switch` | Bearer | 切换到已加入帐套，返回新 token |
| POST | `/api/memories` | Bearer | 写入记忆，记录操作人 |

- token 有效期 7 天，过期重新登录即可。
- 缺失 / 无效 / 过期 token 一律 401，不提供匿名只读。
- `<托管域名>` 由服务提供方给出；远程接入只走 HTTPS，不接本地回环 / 内网隧道域名直连。

## 数据存储

| 存储方式 | 路径                                               | 说明                   |
| -------- | -------------------------------------------------- | ---------------------- |
| 数据库   | `memory78/memory78.db`                             | SQLite + FTS5 全文索引 |
| 文件     | `memory78/{apisys}/{apimicro}/{apiobj}/{title}.md` | Markdown/JSON          |
| 模型     | `~/.memory78/models/`（用户级全局共享）             | GGUF 格式 AI 模型，所有库共用一份 |

完整目录结构：

```
memory78/（项目 / 默认库：记忆数据，按库隔离）
├── memory78.db                      # SQLite + FTS5 + 向量嵌入
├── index.md                         # 目录索引
├── {apisys}/                        # 一级：系统
│   ├── {apisys}.md
│   └── {apimicro}/                  # 二级：微服务
│       ├── {apimicro}.md
│       └── {apiobj}/                # 三级：类/能力
│           ├── {apiobj}.md
│           └── {知识条目}.md
```

模型文件不在库目录内，统一放在用户级 `~/.memory78/models/`（`bge-base-zh-v1.5-q4_k_m.gguf`、`qmd-query-expansion-1.7B-q4_k_m.gguf`、`qwen3-reranker-0.6b-q8_0.gguf`），所有记忆库共用一份，项目库目录不另带 `models/`。

## 搜索模式分级

### L0 零模型（开箱即用，无需下载）

| 模式   | 用途                  | Token 消耗 | 依赖 |
| ------ | --------------------- | ---------- | ---- |
| text   | FTS5 全文搜索         | 完整文档   | 无   |
| list   | 三级标签定位          | 完整文档   | 无   |
| wiki   | 目录浏览(index.md)    | 手动阅读   | 无   |

### L1 语义搜索（下载 1 个模型 ~64MB）

| 模式     | 用途                  | Token 消耗 | 依赖                      |
| -------- | --------------------- | ---------- | ------------------------- |
| semantic | 向量相似度搜索        | 完整文档   | bge-base-zh-v1.5       |
| hybrid   | text + semantic 结合  | 完整文档   | bge-base-zh-v1.5       |

### L2 QMD 智能搜索（下载 3 个模型 ~2GB）

| 模式 | 用途                       | Token 消耗       | 依赖      |
| ---- | -------------------------- | ---------------- | --------- |
| qmd  | 查询扩展 + 向量 + 重排序   | **节省 75-95%**  | 3 个模型  |

### auto 自动模式

```bash
m78 search "关键词" --mode auto
```

自动按可用性降级：qmd → hybrid → text，哪个能用用哪个。

## 渐进式升级

```
安装 m78 → m78 model check → 显示 L0，提示升级步骤
           ↓
m78 model download 1 → 下载 bge-base-zh (~64MB)
m78 embed build → 生成嵌入向量 → semantic/hybrid 搜索可用
           ↓
m78 model download 2 → 下载 query-expansion + reranker (~1.8GB)
m78 search "关键词" --mode qmd → QMD 搜索可用
```

```bash
# 第一步：零模型即可使用
m78 add "标题" "内容"
m78 search "关键词"              # text 模式，无需任何模型

# 第二步：一条命令升级到 L1 语义搜索
m78 model download 1            # 下载 bge-base-zh (~64MB)
m78 embed build                 # 生成嵌入向量
m78 search "自然语言描述" --mode semantic  # 开通！

# 第三步：一条命令升级到 L2 QMD
m78 model download 2            # 下载剩余模型 (~1.8GB)
m78 search "关键词" --mode qmd  # 省 75-95% Token
```

## 模型说明

| 模型文件                               | 用途         | 参数量 | 大小     | 被谁使用                  |
| -------------------------------------- | ------------ | ------ | -------- | ------------------------- |
| bge-base-zh-v1.5-q4_k_m.gguf         | 文本向量化   | 110M   | ~64MB   | semantic / hybrid / qmd   |
| qmd-query-expansion-1.7B-q4_k_m.gguf  | 查询扩展     | 1.7B   | ~1.2GB     | qmd                       |
| qwen3-reranker-0.6b-q8_0.gguf         | 结果重排序   | 0.6B   | ~610MB   | qmd                       |

**各模型做什么：**

- **文本向量化(bge-base-zh)**：把文字转成数字向量，让"路由机制"和"route handler"这样的语义相近的词能匹配上
- **查询扩展(query-expansion)**：把简短查询扩展成多个变体，如"路由"→["路由机制", "route handler", "API路由"]，提升召回率
- **结果重排序(reranker)**：对搜索结果重新排序，把最相关的排到最前面

**模型下载源：**

- 国内用户：自动从 hf-mirror.com 下载（直连，无需代理）
- 国外用户：`m78 model download --huggingface` 使用 huggingface.co
- 支持断点续传

## 四级分类说明

| 级别     | 说明           | 示例                        |
| -------- | -------------- | --------------------------- |
| apisys   | 大系统         | project, steam, data        |
| apimicro | 微服务         | api, workflow, config       |
| apiobj   | 实体/类        | user, order, payment        |
| apifun   | 函数/属性/方法 | login, validate, get_config |