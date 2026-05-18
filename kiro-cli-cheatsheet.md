# Kiro CLI Cheatsheet

## CLI Commands

| Command | Description |
|---------|-------------|
| `kiro-cli chat` | Start interactive AI chat session |
| `kiro-cli chat --agent <name>` | Start with specific agent |
| `kiro-cli chat --model <id>` | Start with specific model |
| `kiro-cli chat --resume` | Resume most recent session |
| `kiro-cli chat --resume-picker` | Interactive session picker |
| `kiro-cli chat --list-sessions` | List saved sessions |
| `kiro-cli chat --delete-session <ID>` | Delete a session |
| `kiro-cli chat --no-interactive "query"` | Headless mode (automation) |
| `kiro-cli chat --trust-all-tools` | Auto-approve all tools |
| `kiro-cli chat --trust-tools=a,b` | Auto-approve specific tools |
| `kiro-cli chat --legacy-mode` | Use legacy terminal UI |
| `kiro-cli agent list` | List all agents |
| `kiro-cli agent create <name>` | Create new agent |
| `kiro-cli agent edit <name>` | Edit agent config |
| `kiro-cli agent validate --path <path>` | Validate agent config |
| `kiro-cli agent set-default <name>` | Set default agent |
| `kiro-cli settings list --all` | List all settings |
| `kiro-cli settings <key> <value>` | Set a setting |
| `kiro-cli settings --delete <key>` | Delete a setting |
| `kiro-cli settings open` | Open settings in editor |
| `kiro-cli mcp` | Manage MCP servers |
| `kiro-cli login` | Authenticate (Builder ID / Identity Center) |
| `kiro-cli logout` | Sign out |
| `kiro-cli whoami` | Show current user info |
| `kiro-cli diagnostic` | Run diagnostic tests |
| `kiro-cli acp` | Start Agent Client Protocol agent |

---

## Slash Commands (In-Chat)

### Session & Navigation

| Command | Description |
|---------|-------------|
| `/help` | Show all available commands |
| `/quit` or `/exit` | Exit chat session |
| `/chat new [prompt]` | Start fresh conversation |
| `/chat save <path>` | Save session to file |
| `/chat load <path>` | Load session from file |
| `/clear` | Erase conversation history |
| `/compact` | Summarize history to free context |
| `/context` | View context window usage |
| `/context add <path>` | Add file to context |
| `/context remove <path>` | Remove file from context |
| `/context clear` | Clear all context files |
| `/transcript` | Open full transcript in $PAGER |
| `/copy` | Copy last response to clipboard |
| `/usage` | Show billing/usage info |

### Agent & Model

| Command | Description |
|---------|-------------|
| `/agent [name]` | Switch agent |
| `/agent create` | Create new agent (AI-assisted) |
| `/agent edit [name]` | Edit agent config |
| `/model [name]` | Switch AI model |
| `/plan [prompt]` | Switch to Planning agent |
| `/guide [question]` | Switch to Guide agent |
| `/spawn <task>` | Spawn parallel agent session |

### Tools & MCP

| Command | Description |
|---------|-------------|
| `/tools` | View available tools & permissions |
| `/tools trust <names>` | Trust tools for session |
| `/tools untrust <names>` | Revert to per-request approval |
| `/tools trust-all` | Trust all tools |
| `/tools reset` | Reset to default permissions |
| `/mcp` | Show MCP server status |
| `/prompts` | List/execute MCP prompts |

### Code Intelligence

| Command | Description |
|---------|-------------|
| `/code init` | Initialize LSP servers |
| `/code status` | Show code intelligence status |
| `/code logs` | View LSP logs |
| `/code overview` | High-level codebase structure |
| `/code summary` | Summarize codebase |

### Knowledge Base

| Command | Description |
|---------|-------------|
| `/knowledge show` | Show knowledge bases |
| `/knowledge add <name> <path>` | Add knowledge base |
| `/knowledge remove <name>` | Remove knowledge base |
| `/knowledge update <path>` | Re-index knowledge base |
| `/knowledge clear` | Clear all knowledge |
| `/knowledge cancel` | Cancel indexing |

### Editing & Misc

| Command | Description |
|---------|-------------|
| `/editor [text]` | Open $EDITOR to compose prompt |
| `/reply` | Open editor with last response quoted |
| `/paste` | Paste image from clipboard |
| `/hooks` | View configured hooks |
| `/theme` | Change terminal color theme |
| `/feedback` | Submit feedback/bug report |

---

## Built-in Tools

| Tool | Description |
|------|-------------|
| `fs_read` | Read files, directories, and images |
| `fs_write` | Create and modify files (create, strReplace, insert) |
| `execute_bash` | Execute shell commands |
| `grep` | Regex pattern search in files |
| `glob` | Find files matching glob patterns |
| `code` | Code intelligence (tree-sitter + LSP) |
| `use_aws` | Make AWS CLI API calls |
| `knowledge` | Store/retrieve from knowledge base |
| `web_search` | Search the web |
| `web_fetch` | Fetch content from URLs |
| `subagent` | Spawn sub-agents in a pipeline (DAG) |
| `todo_list` | Task tracking for multi-step work |
| `introspect` | Search Kiro's own documentation |
| `session-management` | Agent-to-agent orchestration |
| `summary` | Report sub-agent results back |

---

## Built-in Agents

| Agent | Description |
|-------|-------------|
| `kiro_default` | Default general-purpose agent |
| `kiro_guide` | Answers questions about Kiro CLI features |
| `kiro_planner` | Structured implementation planning |

### Planning Agent Shortcuts
- `Shift + Tab` — Toggle between planning and execution modes
- `/plan [prompt]` — Switch to planner with optional prompt

---

## Agent Configuration

Agents are JSON files in `.kiro/agents/` (workspace) or `~/.kiro/agents/` (global).

```json
{
  "name": "my-agent",
  "description": "Agent description",
  "prompt": "System prompt or file:///path/to/prompt.txt",
  "model": "<model-id>",
  "tools": ["fs_read", "fs_write", "execute_bash", "grep", "glob", "code"],
  "allowedTools": ["fs_read", "grep"],
  "toolsSettings": {
    "fs_write": { "allowedPaths": ["src/**"], "deniedPaths": ["target/**"] },
    "execute_bash": { "allowedCommands": ["cargo test"], "autoAllowReadonly": true }
  },
  "resources": ["file://src/**/*.rs", "skill://.kiro/skills/**/SKILL.md"],
  "hooks": {
    "agentSpawn": [{ "command": "git status" }],
    "userPromptSubmit": [{ "command": "date" }],
    "preToolUse": [{ "matcher": "fs_write", "command": "validate.sh" }],
    "postToolUse": [{ "matcher": "execute_bash", "command": "log.sh" }],
    "stop": [{ "command": "echo done" }]
  },
  "mcpServers": {
    "git": { "command": "mcp-server-git", "args": ["--stdio"] }
  },
  "keyboardShortcut": "ctrl+shift+r",
  "welcomeMessage": "Ready to help!"
}
```

### Key Agent Fields

| Field | Description |
|-------|-------------|
| `name` | Agent identifier |
| `description` | Human-readable description |
| `prompt` | System prompt (inline or `file://` URI) |
| `model` | Model override |
| `tools` | Available tools list |
| `allowedTools` | Auto-approved tools (supports wildcards: `fs_*`, `@server`) |
| `toolsSettings` | Per-tool configuration |
| `resources` | Context files (`file://` always loaded, `skill://` on-demand) |
| `hooks` | Lifecycle hook commands |
| `mcpServers` | MCP server definitions (stdio or HTTP) |
| `toolAliases` | Remap tool names for collision resolution |
| `keyboardShortcut` | Quick-switch shortcut (e.g., `ctrl+shift+a`) |
| `welcomeMessage` | Message shown on agent switch |
| `useLegacyMcpJson` | Load servers from legacy mcp.json files |

---

## Hooks System

### Triggers

| Trigger | When | Can Block? |
|---------|------|------------|
| `agentSpawn` | Agent initializes | No |
| `userPromptSubmit` | User sends message | No |
| `preToolUse` | Before tool runs | Yes (exit 2) |
| `postToolUse` | After tool runs | No |
| `stop` | Assistant finishes responding | No |

### Exit Codes
- **0** — Success, STDOUT added to context
- **2** — Block tool (preToolUse only), STDERR sent to LLM
- **Other** — Warning shown, execution continues

### Hook Options
- `command` (required): Command to execute
- `matcher` (optional): Tool pattern (`fs_write`, `fs_*`, `@git`, `@git/status`, `*`)
- `timeout_ms` (optional): Max execution time (default: 10000)
- `max_output_size` (optional): Max output bytes (default: 10240)
- `cache_ttl_seconds` (optional): Cache duration (default: 0)

---

## Settings Reference

### Key Settings

```bash
kiro-cli settings chat.defaultAgent <name>
kiro-cli settings chat.defaultModel <model-id>
kiro-cli settings chat.enableKnowledge true
kiro-cli settings chat.enableCodeIntelligence true
kiro-cli settings chat.enableSubagent true
kiro-cli settings chat.enableTodoList true
kiro-cli settings chat.enableThinking true
kiro-cli settings chat.enableNotifications true
kiro-cli settings chat.greeting.enabled false
kiro-cli settings chat.disableAutoCompaction true
kiro-cli settings chat.autoExpandToolOutput true
kiro-cli settings telemetry.enabled false
kiro-cli settings hooks.showStatus false
```

### Knowledge Settings

```bash
kiro-cli settings knowledge.indexType Fast          # Fast (BM25) or Best (semantic)
kiro-cli settings knowledge.maxFiles 10000
kiro-cli settings knowledge.chunkSize 512
kiro-cli settings knowledge.chunkOverlap 128
kiro-cli settings knowledge.defaultIncludePatterns '["**/*.rs", "**/*.md"]'
kiro-cli settings knowledge.defaultExcludePatterns '["target/**", "node_modules/**"]'
```

### API & Service Settings

```bash
kiro-cli settings api.timeout 30000
kiro-cli settings mcp.initTimeout 60000
```

### Settings Scopes
- **Global**: `~/.kiro/settings/cli.json`
- **Workspace**: `.kiro/settings/cli.json` (overrides global)
- **Priority**: Session > Workspace > Global

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current operation or exit |
| `Ctrl+R` | Search command history |
| `Shift+Tab` | Toggle plan/execution mode |
| `Up/Down` | Navigate command history |
| Custom agent shortcuts | `ctrl+shift+<key>` (configured per agent) |

---

## MCP Servers

### Stdio (Local)
```json
{
  "mcpServers": {
    "git": {
      "command": "mcp-server-git",
      "args": ["--stdio"],
      "env": { "KEY": "value" },
      "timeout": 120000,
      "disabled": false,
      "disabledTools": ["dangerous_tool"]
    }
  }
}
```

### HTTP (Remote)
```json
{
  "mcpServers": {
    "remote": {
      "url": "https://mcp.example.com/sse",
      "headers": { "Authorization": "Bearer $TOKEN" },
      "oauthScopes": ["mcp", "profile"]
    }
  }
}
```

---

## Code Intelligence

### Tree-sitter (Built-in, No Setup)
- 18 languages: Bash, C, C++, C#, Elixir, Go, Java, JavaScript, Kotlin, Lua, PHP, Python, Ruby, Rust, Scala, Swift, TSX, TypeScript
- Operations: `search_symbols`, `pattern_search`, `pattern_rewrite`, `generate_codebase_overview`, `search_codebase_map`, `get_document_symbols`, `lookup_symbols`

### LSP (Optional, requires `/code init`)
- Operations: `find_references`, `goto_definition`, `rename_symbol`, `format`, `get_diagnostics`, `get_hover`, `get_completions`

---

## Session Management

- **Auto-save**: Every conversation turn saved automatically
- **Storage**: `~/.kiro/sessions/cli/`
- **Scope**: Per-directory (each project has own sessions)
- **Resume**: `kiro-cli chat --resume` restores model state

---

## File Locations

| Purpose | Path |
|---------|------|
| Global agents | `~/.kiro/agents/` |
| Workspace agents | `.kiro/agents/` |
| Global settings | `~/.kiro/settings/cli.json` |
| Workspace settings | `.kiro/settings/cli.json` |
| Sessions | `~/.kiro/sessions/cli/` |
| Knowledge bases (macOS) | `~/Library/Application Support/kiro-cli/knowledge_bases/` |
| Knowledge bases (Linux) | `~/.local/share/kiro-cli/knowledge_bases/` |
| Logs (macOS) | `$TMPDIR/kiro-log/kiro-chat.log` |
| Logs (Linux) | `$XDG_RUNTIME_DIR/kiro-log/kiro-chat.log` |

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `EDITOR` / `VISUAL` | Editor for `/editor` and `/reply` commands |
| `KIRO_CHAT_LOG_FILE` | Override log file location |
| `KIRO_LOG_NO_COLOR` | Disable ANSI colors in logs (set to `1`) |

---

## Tool Permission Levels

1. **allowed** — Auto-approved (via `/tools trust`, `--trust-all-tools`, or agent `allowedTools`)
2. **requires-approval** — Prompts before each use (default)
3. **denied** — Tool is blocked

---

## Tips

- Local agents (`.kiro/agents/`) override global agents with the same name
- Use `--trust-all-tools` in headless/CI mode to prevent hanging
- Agent keyboard shortcuts toggle: pressing again switches back to previous agent
- Skills (`skill://`) are loaded on-demand vs `file://` resources loaded immediately
- Use `/compact` when approaching context limits
- `@server_name` in allowedTools trusts all tools from that MCP server
- `@builtin` in allowedTools trusts all built-in tools
