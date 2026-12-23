# Memory78 CLI

**English | [中文](README.md)**

High-performance local knowledge base engine for managing code knowledge and project memory.

## Why Memory78?

| Problem | Memory78 Solution |
|---------|------------------|
| AI reads full documents every time | QMD smart search returns only relevant fragments, saves 75-95% tokens |
| Knowledge scattered everywhere | 4-level classification structure for quick navigation |
| Memory saving not intuitive | Auto-classification, just input content |
| Knowledge not organized | SQLite + file dual storage |

## Installation

Download from [Releases](https://github.com/www778878net/memory78/releases).

**Windows:** Download `m78.exe`, place in project directory or add to PATH.

**Linux / macOS:** Download the matching binary, place it in a directory or add to PATH.

**Claude Skill:** Copy `skills/memory78` directory to `.claude/skills/`.

### Deployment & First Setup

- **No toolchain required for end users:** the Release ships prebuilt binaries — no Rust, LLVM, or compiler needed. Models are fetched on demand the first time semantic / QMD search runs (L1 ~64MB; L2 adds ~1.8GB), or pre-downloaded manually with `m78 model download`; downloads support resuming from a breakpoint. The Linux binary statically links OpenSSL and does not depend on a system libssl.
- **Two ways to connect an AI** are described under "AI Coding Assistant Integration" above: the skill carries the rules, the MCP connector provides retrieval and single-entry write.
- **Current state:** on an MCP-capable host, the connector's binary path and `mcp` argument are filled in once during first setup; afterward the AI calls tools automatically, no manual command each time.
- **About auto-registration:** m78 is a local binary over a STDIO local subprocess. The host plugin protocol only accepts remote HTTPS MCP endpoints, and CLI connectors only support package-manager installs; neither can register a local subprocess with the package. So the command path and `mcp` argument still have to be filled in once on first setup. A remote-hosted HTTPS MCP service could be registered with the package, but that would no longer be a purely local private library.

## Quick Start

```bash
# Add memory (auto-classified)
m78 add "API Design" "User authentication using JWT..."

# Manual classification
m78 add "Config" "Database config..." project config db

# Search memory
m78 search "keyword"

# QMD mode (saves 75-95% tokens)
m78 search "keyword" --mode qmd

# List memories
m78 list --limit 10

# Get details
m78 get <id or title>

# Delete memory
m78 delete <id or title>

# Import existing files
m78 import

# Export data
m78 export

# Daily log
m78 daily "Today's work"
```

## Core Features

### 1. Smart Search (Save Tokens)

```bash
# QMD mode: returns only relevant fragments, saves 75-95% tokens
m78 search "base78" --mode qmd

# FTS5 full-text search
m78 search "keyword"

# Semantic search (vector similarity)
m78 search "keyword" --mode semantic
```

### 2. 4-Level Classification Storage

Memories are organized as `{apisys}/{apimicro}/{apiobj}/{title}.md`:

```
memory78/
├── project/           # apisys: system
│   ├── api/           # apimicro: microservice
│   │   ├── user/      # apiobj: entity/class
│   │   │   └── login_design.md
│   │   └── config/
│   │       └── database_config.md
│   └── workflow/
│       └── order_flow.md
└── steam/
    └── buff/
        └── price_strategy.md
```

### 3. Auto Classification (name78 Algorithm)

```bash
# No need to specify classification, auto-detected
m78 add "API Design" "User authentication using JWT..."
# → Auto-classified as project/api/api_design

# Or manually specify
m78 add "Config" "Database config..." project config db
```

### 4. AI Coding Assistant Integration

There are two integration forms — **not either/or, but two layers of responsibility**:

| | **Skill** | **Connector (MCP server)** |
|---|---|---|
| What it is | Prompt/rule docs (`skills/memory78`, `memory78-for-ai.md`): when to record, how to classify, CLI conventions | Runs `m78 mcp` as a persistent MCP server, exposing retrieval and write tools to the host |
| Provides | Rules, classification, **write conventions**, CLI usage | Tool channel: `search / get / list / review / add / delete` |
| Requires | Host can run the command line | Host supports stdio MCP |
| Writes | Batch and human-review ops (`daily / digest / mark / import`) go through the CLI | MCP provides `add` for single-entry write and `delete` for removal; entries stay pending human review |

**How to choose:**

- MCP-capable hosts (Doubao, Cursor, Trae, Claude Desktop, CodeBuddy, etc.) → use the **MCP connector** for retrieval and single-entry write; the skill carries the rules. The two coexist.
- Hosts that only run the command line and don't support MCP → install the **skill** only; the agent calls `m78` via the CLI.
- On first setup, the MCP connector is configured once (binary command path + `mcp` argument); afterward the AI calls tools automatically. See "MCP Integration" below.

## Command Reference

### add - Add memory

```bash
m78 add "title" "content" [apisys] [apimicro] [apiobj]

# Options
--mode <insert|append|update|overwrite>  Operation mode
--format <md|json>                       File format
--tags <tag1> <tag2> ...                 Custom tags
```

### search - Search memory

```bash
m78 search "keyword"

# Options
--apisys <value>     Filter by system
--apimicro <value>   Filter by microservice
--apiobj <value>     Filter by entity
--tags <tag1,tag2>   Filter by tags
--limit <n>          Limit results
--mode <text|semantic|hybrid|qmd|auto>  Search mode
```

### model - Model management

Manage AI model downloads, checks, and removal.

```bash
# Check current search level and upgrade guide
m78 model check

# Download models (1=L1 semantic, 2=L2 QMD, no arg=upgrade to next level)
m78 model download 1
m78 model download 2
m78 model download              # Auto-upgrade to next level

# Download options
--huggingface                   # Use huggingface.co (for users outside China)

# List all models and download status
m78 model list

# Remove downloaded models
m78 model remove embedding      # Remove specific model
m78 model remove all            # Remove all models
```

**model check output example:**

```
Memory78 Search Level: L0 (Text Search)

Model Status:
  ✗ embedding - Text vectorization (semantic search core) (64MB) [L1]
  ✗ query-expansion - Query expansion (QMD component) (1223MB) [L2]
  ✗ reranker - Result reranking (QMD component) (610MB) [L2]

Available modes: text, list, wiki

Upgrade to L1 (Semantic Search):
  m78 model download 1    # Download ~64MB, enable semantic/hybrid
```

### embed - Embedding management

Manage vector embeddings for knowledge entries, providing data for semantic search.

```bash
# Generate embeddings for entries without vectors
m78 embed build

# Show embedding status
m78 embed status

# Rebuild all embeddings (use after model change)
m78 embed rebuild
```

**embed status output example:**

```
Embedding Status:
  Total:     150
  Embedded:  120 (80%)
  Not embedded: 30

Run m78 embed build to generate embeddings
```

### list - List memories

```bash
m78 list --limit 10 --order desc
```

### get / delete / import / export / daily / scan

See `--help` for details.

## MCP Integration (for AI agents)

`m78 mcp` starts an MCP (Model Context Protocol) server over stdio. The host agent calls retrieval tools via JSON-RPC 2.0 without loading the whole library into context.

### Start

```bash
m78 mcp
```

- stdio: read JSON-RPC requests line by line on stdin, write protocol frames to stdout; no extra arguments.
- Library location: `MEMORY78_PATH` → config file (project `docs/config/memory78.ini` → `memory78.ini` in cwd → home `~/.config/memory78.ini`) → existing project-root db → built-in default `$HOME/.memory78`; it does not depend on the host working directory. If the connector has no `cwd` field, set `MEMORY78_PATH` in the connector env to point at a specific library.
- Model directory: models are a user-level shared asset (L2 ~1.8GB), kept in one global copy and not drifting with the project library. It prefers the `MEMORY78_MODELS_PATH` env var (non-empty, created if missing), falling back to the fixed user-level `$HOME/.memory78/models`. When models are missing, semantic / QMD modes degrade automatically to the highest available level.
- Both env vars are optional: without `MEMORY78_PATH` the library falls back to the built-in `$HOME/.memory78`; without `MEMORY78_MODELS_PATH` models reuse the user-level `$HOME/.memory78/models`, rather than copying a set under each project library.

### Exposed tools

| Tool | Inputs | Description |
|------|--------|-------------|
| `search` | `query` (required), `mode` (text/semantic/hybrid/qmd/auto, default hybrid), `limit`, `apisys`/`apimicro`/`apiobj`/`tags` filters | Retrieve active memories; ranked by relevance, within a tier by reviewed > source > recency |
| `get` | `id` | Full entry detail (closed-loop fields, relation edges) |
| `list` | `limit` | Active memories, newest updated first |
| `review` | `limit` | Review queue (pending / to merge / expired / near-duplicates); list only, no auto-merge |
| `add` | `title` (required), `content` (required), `mode` (insert/append/update/overwrite, default insert), `format` (md/json), `weight`, `tags` (array), `apisys`/`apimicro`/`apiobj`, `force` | Write one entry; stored pending human review, no auto-merge |
| `delete` | `id` (required, entry ID or title), `mode` (physical/soft, default physical) | Remove one entry; `physical` hard-deletes (db row + dual-written MD, irreversible), `soft` archives (keeps row and MD, hidden from normal lists) |

Protocol methods: `initialize` / `ping` / `tools/list` / `tools/call`. Returned entries do not include the raw embedding vector.

### Host config (stdio)

Claude Desktop / Claude Code (`claude_desktop_config.json` or project `.mcp.json`); other stdio MCP hosts (Cursor / Trae / CodeBuddy, etc.) follow the same shape. `command` points to the binary, `args` is fixed to `["mcp"]`; set `cwd` only when resolving via a project ini is needed.

**Windows:**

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

**Linux / macOS:**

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
      "cwd": "/absolute/path/to/project-dir (optional, ini lookup only)"
    }
  }
}
```

> Replace `<you>` and `/absolute/path/to/...` with real paths; both `env` entries can be omitted to use the built-in defaults above.

### Write boundary

MCP exposes `add` for single-entry write and `delete` for removal; entries stay pending human review and are not auto-merged. Batch, distillation, and review ops — `daily` / `digest` / `mark` / `import` — still go through the CLI.

### Self-check

After connecting, `tools/list` should list the six tools above; calling `search` with `{"query": "test"}` returning entry JSON means it works.

## Remote hosted MCP (public instance, no local binary)

Besides local stdio, m78 also offers a centralized hosted instance: users self-register, memory libraries are isolated by space (cid), and members of a space share read/write. No local binary or model download is needed; the AI host connects over HTTPS.

### Connect

1. **Register / log in for a token** (curl or any REST client):
   - Register: `POST https://<host-domain>/api/register`, body `{"uname":"yourname","password":"password"}`, returns `token` / `uid` / `uname` / `cid`.
   - Existing account: `POST /api/login`, same body, returns a new `token`.
2. **Fill in the AI host's MCP connector**:
   - Remote URL: `https://<host-domain>/mcp`
   - Auth: Bearer Token, paste the `token` from the previous step.
3. After connecting, `tools/list` should list five tools: `search` `get` `list` `review` `add`.

### Spaces and sharing

- Registration creates a personal space; the token binds to the current space, and reads/writes land in that space's library.
- Owner invites a member: `POST /api/spaces/:cid/members`, body `{"target_uname":"their-username"}` (by username, no internal id needed).
- An invited member first switches to the shared space: `POST /api/spaces/:cid/switch` (with their own token), which returns a **new token** bound to that space; reconnect MCP with the new token to read/write the shared library.
- Members of a space can all read/write; `add` records the operator's username.

### REST API (hosted instance)

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| GET | `/health` | Public | Liveness probe, no auth |
| POST | `/api/register` | Public | Self-register, returns token / uid / uname / cid |
| POST | `/api/login` | Public | Log in for a token |
| GET | `/api/me` | Bearer | Current identity and space |
| GET | `/api/spaces` | Bearer | Spaces I joined |
| POST | `/api/spaces/:cid/members` | Bearer(owner) | Invite a member by username |
| POST | `/api/spaces/:cid/switch` | Bearer | Switch to a joined space, return a new token |
| POST | `/api/memories` | Bearer | Write a memory, record operator |

- Tokens last 7 days; log in again after expiry.
- Missing / invalid / expired tokens are rejected with 401; no anonymous read-only access.
- `<host-domain>` is provided by the service operator; remote access is HTTPS only, no loopback / intranet tunnel domain direct connection.

## Data Storage

| Storage | Path | Description |
|---------|------|-------------|
| Database | `memory78/memory78.db` | SQLite + FTS5 full-text index + vector embeddings |
| Files | `memory78/{apisys}/{apimicro}/{apiobj}/{title}.md` | Markdown/JSON |
| Models | `~/.memory78/models/` (user-level, shared) | GGUF format AI models, one copy shared by all libraries |

Full directory structure:

```
memory78/ (project / default library: memory data, isolated per library)
├── memory78.db                      # SQLite + FTS5 + vector embeddings
├── index.md                         # Directory index
├── {apisys}/                        # Level 1: System
│   ├── {apisys}.md
│   └── {apimicro}/                  # Level 2: Microservice
│       ├── {apimicro}.md
│       └── {apiobj}/                # Level 3: Entity/Class
│           ├── {apiobj}.md
│           └── {knowledge_entry}.md
```

Model files live outside the library directory, in the user-level `~/.memory78/models/` (`bge-base-zh-v1.5-q4_k_m.gguf`, `qmd-query-expansion-1.7B-q4_k_m.gguf`, `qwen3-reranker-0.6b-q8_0.gguf`), shared by all libraries; a project library directory carries no `models/` of its own.

## Search Mode Tiers

### L0 Zero Model (Works out of the box, no download needed)

| Mode | Use Case              | Token Usage  | Dependencies |
|------|-----------------------|--------------|--------------|
| text | FTS5 full-text search | Full document | None        |
| list | 3-level tag lookup    | Full document | None        |
| wiki | Directory browsing (index.md) | Manual reading | None |

### L1 Semantic Search (1 model download ~64MB)

| Mode     | Use Case              | Token Usage  | Dependencies             |
|----------|-----------------------|--------------|--------------------------|
| semantic | Vector similarity     | Full document | bge-base-zh-v1.5      |
| hybrid   | text + semantic combo | Full document | bge-base-zh-v1.5      |

### L2 QMD Smart Search (3 model downloads ~2GB)

| Mode | Use Case                              | Token Usage         | Dependencies |
|------|----------------------------------------|---------------------|--------------|
| qmd  | Query expansion + vector + reranking   | **Saves 75-95%**   | 3 models     |

### auto Mode

```bash
m78 search "keyword" --mode auto
```

Automatically degrades by availability: qmd → hybrid → text.

## Progressive Upgrade

```
Install m78 → m78 model check → Shows L0, suggests upgrade steps
              ↓
m78 model download 1 → Downloads bge-base-zh (~64MB)
m78 embed build → Generates embeddings → semantic/hybrid search available
              ↓
m78 model download 2 → Downloads query-expansion + reranker (~1.8GB)
m78 search "keyword" --mode qmd → QMD search available
```

```bash
# Step 1: Works without any models
m78 add "Title" "Content"
m78 search "keyword"              # text mode, no models needed

# Step 2: One command to upgrade to L1 semantic search
m78 model download 1            # Download bge-base-zh (~64MB)
m78 embed build                 # Generate embeddings
m78 search "natural language query" --mode semantic  # Enabled!

# Step 3: One command to upgrade to L2 QMD
m78 model download 2            # Download remaining models (~1.8GB)
m78 search "keyword" --mode qmd  # Saves 75-95% tokens
```

## Model Details

| Model File                              | Purpose          | Params | Size     | Used By                   |
|-----------------------------------------|------------------|--------|----------|---------------------------|
| bge-base-zh-v1.5-q4_k_m.gguf          | Text embedding   | 110M   | ~64MB   | semantic / hybrid / qmd   |
| qmd-query-expansion-1.7B-q4_k_m.gguf   | Query expansion  | 1.7B   | ~1.2GB     | qmd                       |
| qwen3-reranker-0.6b-q8_0.gguf          | Result reranking | 0.6B   | ~610MB   | qmd                       |

**What each model does:**

- **Text Embedding (bge-base-zh)**: Converts text to numeric vectors, so semantically similar terms like "routing mechanism" and "route handler" can match
- **Query Expansion (query-expansion)**: Expands short queries into multiple variants, e.g. "routing" → ["routing mechanism", "route handler", "API routing"], improving recall
- **Result Reranking (reranker)**: Reorders search results to put the most relevant ones first

**Model download source:**

- China users: Auto-downloads from hf-mirror.com (direct access, no proxy needed)
- International users: `m78 model download --huggingface` to use huggingface.co
- Resume support for interrupted downloads

## 4-Level Classification

| Level | Description | Examples |
|-------|-------------|----------|
| apisys | System | project, steam, data |
| apimicro | Microservice | api, workflow, config |
| apiobj | Entity/Class | user, order, payment |
| apifun | Function/Method | login, validate, get_config |
