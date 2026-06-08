```yaml
---
name: build-claude-gui
description: Expert framework and step-by-step instructions for an agent to build a modern Windows GUI wrapper for the Claude Code CLI.
---

# Build Claude GUI — Skill Definition

## Overview

This skill guides an AI agent to build a native Windows desktop GUI application that wraps the official `claude` CLI (Claude Code by Anthropic). The application provides a modern frontend for interacting with Claude Code, including conversation management, file operations, real-time token/cost tracking, and a PTY-based terminal backend.

**Agent Role:** Senior Windows Desktop App Developer & PTY Architect  
**Target Platform:** Windows 10/11 (x64)  
**Output:** Fully packaged Electron + React application with native PTY support.

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend Framework** | React 18 + TypeScript | UI components and state management |
| **Desktop Shell** | Electron 28+ | Native window, menus, system integration |
| **Terminal Backend** | `node-pty` (Windows: winpty/conpty) | Spawn and communicate with `claude` CLI process |
| **Styling** | Tailwind CSS + shadcn/ui | Modern, accessible UI components |
| **State Management** | Zustand | Lightweight global state |
| **Data Persistence** | SQLite (via `better-sqlite3`) | Conversation history, settings, file metadata |
| **Diff Engine** | `diff-match-patch` | Visual diff rendering for code changes |
| **Packaging** | `electron-builder` | MSI/NSIS installer for Windows |

---

## Prerequisites

Before starting, verify the agent's environment:

1. **Node.js** >= 18.x and npm/yarn installed.
2. **Windows build tools** (`windows-build-tools` or Visual Studio Build Tools) for native modules (`node-pty`, `better-sqlite3`).
3. **Claude Code CLI** (`claude`) installed and available in `%PATH%`.
4. **Git** for version control.

---

## Project Structure

```
claude-gui/
├── electron/
│   ├── main.ts                 # Main process: window, PTY, IPC
│   ├── preload.ts              # Secure context bridge
│   └── utils/
│       ├── pty-manager.ts      # node-pty lifecycle & CLI communication
│       ├── parser.ts           # ANSI stream parser, thinking-block extractor
│       └── file-watcher.ts     # Workspace file change detection
├── src/
│   ├── main.tsx                # React entry
│   ├── App.tsx                 # Root layout (sidebar + main area)
│   ├── components/
│   │   ├── ChatView.tsx        # Primary AI interaction pane
│   │   ├── ThinkingBlock.tsx   # Collapsible reasoning visualization
│   │   ├── CommandPalette.tsx  # `/` command autocomplete popup
│   │   ├── Sidebar.tsx         # Conversation history navigation
│   │   ├── FileNavigator.tsx   # Workspace tree view
│   │   ├── DiffViewer.tsx      # Side-by-side code diff with Accept/Reject
│   │   ├── TerminalFallback.tsx # Raw PTY terminal (xterm.js)
│   │   ├── TokenCostHUD.tsx    # Real-time usage overlay
│   │   └── TaskTracker.tsx     # Active task list
│   ├── stores/
│   │   ├── conversationStore.ts
│   │   ├── uiStore.ts
│   │   └── settingsStore.ts
│   ├── hooks/
│   │   ├── usePTY.ts           # React hook for PTY I/O
│   │   ├── useClaudeParser.ts  # Stream parsing & thinking extraction
│   │   └── useFileOperations.ts
│   └── lib/
│       ├── db.ts               # SQLite schema & queries
│       ├── diff-engine.ts      # Diff generation & rendering
│       └── token-estimator.ts  # Heuristic token/cost calculator
├── assets/
│   └── icon.ico                # Windows app icon
├── package.json
├── electron-builder.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

---

## Phase 1: Foundation & PTY Backend

### 1.1 Initialize Project

1. Scaffold the project using `npm create vite@latest claude-gui -- --template react-ts`.
2. Integrate Electron: install `electron`, `@electron/remote` (if needed), `electron-builder`, `concurrently`, `wait-on`.
3. Configure `vite.config.ts` with a custom Electron plugin or use `electron-vite`.
4. Set up `package.json` scripts:
   - `dev`: Start Vite dev server + Electron in parallel.
   - `build`: Compile React, then package Electron.
   - `dist`: Build installer via `electron-builder`.

### 1.2 Implement PTY Manager (`electron/utils/pty-manager.ts`)

**Objective:** Spawn the `claude` CLI in a pseudo-terminal and bridge I/O to the renderer process.

**Requirements:**
- Use `node-pty` to spawn `claude` with the user's default shell (`cmd.exe` or PowerShell) on Windows.
- Support configurable shell arguments and environment variables.
- Emit events: `data` (raw ANSI output), `exit` (code, signal), `error`.
- Implement `write(data: string)` to send keystrokes/commands to the CLI.
- Implement `resize(cols: number, rows: number)` for terminal dimension changes.
- Implement `kill(signal?: string)` for graceful or forced termination.
- **Critical:** Handle Windows-specific PTY behavior (winpty vs. conpty). Prefer conpty on Windows 10 1809+; fallback to winpty.

**IPC Bridge:**
- `pty:spawn` → Create PTY process.
- `pty:data`  → Stream output to renderer.
- `pty:input` → Send input from renderer.
- `pty:resize`→ Sync terminal dimensions.
- `pty:kill`  → Send SIGINT or terminate.

### 1.3 Secure Preload & IPC (`electron/preload.ts`)

Expose a minimal, typed API via `contextBridge`:

```ts
interface PTYAPI {
  spawn: (options: PTYOptions) => void;
  onData: (callback: (data: string) => void) => () => void;
  onExit: (callback: (code: number, signal?: string) => void) => () => void;
  write: (data: string) => void;
  resize: (cols: number, rows: number) => void;
  kill: (signal?: string) => void;
}
```

**Security Rules:**
- No direct `require('node-pty')` in renderer.
- Validate all IPC arguments in the main process.
- Disable `nodeIntegration`; enable `contextIsolation`.

---

## Phase 2: Core AI Interaction

### 2.1 Claude Output Parser (`src/hooks/useClaudeParser.ts`)

**Objective:** Parse the raw ANSI stream from the PTY to extract structured content.

**Parsing Rules:**
1. **Thinking Blocks:** Detect Claude's reasoning output (often wrapped in `<thinking>...</thinking>` or displayed as indented blocks before the final answer). Extract and separate from the main response.
2. **Command Suggestions:** Detect `/` commands (e.g., `/edit`, `/clear`, `/compact`) for autocomplete.
3. **File Proposals:** Detect proposed file changes (diff-like output, `--- a/file` / `+++ b/file` markers).
4. **Status Messages:** Parse progress indicators ("Thinking...", "Reading file...", etc.).

**Implementation:**
- Maintain a ring buffer of recent output for context.
- Use regex and state-machine parsing (ANSI escape sequences via `ansi-regex`, `strip-ansi`).
- Emit structured events: `thinking:start`, `thinking:end`, `message:chunk`, `command:suggest`, `file:proposal`.

### 2.2 Chat View (`src/components/ChatView.tsx`)

**Layout:**
- Scrollable message list (user messages right-aligned, Claude left-aligned).
- Input bar at bottom with multiline support (Shift+Enter for newline).
- Typing indicator when parser detects active generation.

**Features:**
- Render markdown for Claude's responses (`react-markdown` + `remark-gfm`).
- Syntax highlighting for code blocks (`prismjs` or `shiki`).
- **Thinking Blocks:** Collapsible accordion above the final answer. Style with subtle background (e.g., `bg-slate-100`).
- **Stop/Interrupt Button:** Floating action button (FAB) or inline button that sends `Ctrl+C` (`\x03`) via PTY when Claude is generating. Hide when idle.

### 2.3 Command Palette (`src/components/CommandPalette.tsx`)

**Trigger:** User types `/` in the input bar.

**Behavior:**
- Popup anchored to the input bar.
- Filterable list of Claude Code commands (`/edit`, `/clear`, `/compact`, `/cost`, `/help`, etc.).
- Show command description and usage.
- Arrow keys to navigate, Enter to insert, Escape to close.
- Update dynamically based on partial input (e.g., `/e` filters to `/edit`).

### 2.4 Thinking Budget Slider

**Location:** Settings panel or inline near the thinking block.

**Function:**
- Slider control (0–100%) to adjust how much of Claude's reasoning is displayed vs. collapsed.
- Persist preference in `settingsStore` (SQLite).
- At 0%, thinking blocks are fully hidden (but still logged internally).

---

## Phase 3: Conversation Management

### 3.1 Database Schema (`src/lib/db.ts`)

Use SQLite via `better-sqlite3` (main process) with IPC wrappers.

```sql
CREATE TABLE conversations (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  created_at INTEGER DEFAULT (unixepoch()),
  updated_at INTEGER DEFAULT (unixepoch()),
  archived INTEGER DEFAULT 0,
  group_id TEXT,
  metadata TEXT -- JSON
);

CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  conversation_id TEXT REFERENCES conversations(id) ON DELETE CASCADE,
  role TEXT CHECK(role IN ('user', 'assistant', 'system')),
  content TEXT NOT NULL,
  thinking TEXT,
  tokens_used INTEGER,
  cost_estimate REAL,
  timestamp INTEGER DEFAULT (unixepoch())
);

CREATE TABLE conversation_groups (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  color TEXT,
  sort_order INTEGER
);

CREATE INDEX idx_messages_conversation ON messages(conversation_id);
CREATE INDEX idx_conversations_updated ON conversations(updated_at DESC);
```

### 3.2 Sidebar (`src/components/Sidebar.tsx`)

**Layout:**
- Resizable collapsible panel (default 280px).
- Header with "New Chat" button and global search.
- Grouped list of conversations.

**Features:**
- **History Navigation:** Click to load conversation into ChatView.
- **Rename:** Inline edit or modal prompt.
- **Delete:** Confirmation dialog, then remove from DB + UI.
- **Archive:** Move to "Archived" group (soft delete).
- **Grouping:** Drag-and-drop or context menu to assign to custom groups.
- **Global Search:** Debounced text search across conversation titles and message content. Highlight matches.

**State:**
- Load conversations on mount (paginated, last 50).
- Subscribe to `conversationStore` for real-time updates.

---

## Phase 4: Workspace & Files

### 4.1 File Navigator (`src/components/FileNavigator.tsx`)

**Layout:**
- Tree view of the current working directory (CWD of the PTY).
- Collapsible folders, file icons by extension.
- Context menu: Open in editor (external), Copy path, Refresh.

**Implementation:**
- Use Node.js `fs` APIs via IPC (`file:readDir`, `file:readFile`).
- Watch for changes using `fs.watch` or `chokidar` in the main process; push updates via IPC.
- Sync CWD with the PTY process (track `cd` commands via parser or query PTY state).

### 4.2 Diff Viewer (`src/components/DiffViewer.tsx`)

**Objective:** Visualize file changes proposed by Claude Code.

**Trigger:** Parser detects a diff block in the PTY output.

**Layout:**
- Side-by-side or unified diff view.
- Syntax-highlighted old (red) and new (green) code.
- **Accept Button:** Apply the change to disk (write file via IPC).
- **Reject Button:** Dismiss the proposal; optionally send feedback to Claude.
- **Partial Accept:** (Advanced) Allow accepting individual hunks.

**Implementation:**
- Parse unified diff format (`diff-match-patch` or custom parser).
- Map file paths relative to workspace root.
- On Accept: `fs.writeFile` the new content; trigger file watcher update.
- On Reject: Send a message back to Claude (e.g., "I rejected the changes to `file.ts`.").

---

## Phase 5: System Features

### 5.1 Task Tracker (`src/components/TaskTracker.tsx`)

**Objective:** Display active and completed tasks Claude is working on.

**Behavior:**
- Parse status messages from Claude ("Reading...", "Editing...", "Running command...").
- Maintain a list of active tasks with spinners.
- Mark tasks complete when parser detects completion or new prompt.
- Persist task history per conversation.

### 5.2 Token/Cost Estimation (`src/components/TokenCostHUD.tsx`)

**Objective:** Real-time display of API usage.

**Layout:**
- Fixed HUD overlay (bottom-right or status bar).
- Show: Input tokens, Output tokens, Estimated cost (USD).

**Implementation:**
- Heuristic token counting (1 token ≈ 4 chars for English) or use `tiktoken` (wasm/lite) if feasible.
- Cost formula: `(input_tokens * $3 / 1M) + (output_tokens * $15 / 1M)` (adjust for model).
- Update on every message chunk received.
- Persist final counts in `messages` table.

### 5.3 Terminal Fallback (`src/components/TerminalFallback.tsx`)

**Objective:** Raw PTY view for debugging or manual CLI usage.

**Implementation:**
- Integrate `xterm.js` in a tab/panel.
- Connect directly to the PTY data stream (bypass the parser).
- Allow full terminal interaction when ChatView is insufficient.
- Toggle visibility via menu or keyboard shortcut (`Ctrl+~`).

---

## Phase 6: Polish & Packaging

### 6.1 UI/UX Polish

- **Theme:** Dark mode default; respect system preference.
- **Fonts:** JetBrains Mono for code, Inter for UI.
- **Animations:** Framer Motion for message entry, thinking block expand/collapse.
- **Keyboard Shortcuts:**
  - `Ctrl+N`: New chat
  - `Ctrl+K`: Focus search
  - `Ctrl+Shift+C`: Copy last message
  - `Escape`: Close modals/palette
  - `Ctrl+C` (when generating): Stop generation

### 6.2 Error Handling

- PTY spawn failure → Show error toast; offer to check `claude` installation.
- IPC timeout → Retry once, then show fallback message.
- SQLite locked → Queue writes, show loading state.

### 6.3 Build & Package

1. Configure `electron-builder.json`:
   - Target: `nsis` (installer) and `portable`.
   - Icon: `assets/icon.ico`.
   - Sign: Optional (Windows code signing).
2. Ensure native modules (`node-pty`, `better-sqlite3`) are rebuilt for Electron.
3. Test installer on a clean Windows VM.

---

## Execution Checklist

Use this checklist to track progress. Each item must be verified before proceeding.

- [ ] **Phase 1.1** Project scaffolded; `npm run dev` launches Electron window.
- [ ] **Phase 1.2** `node-pty` spawns `claude` CLI; raw output streams to renderer.
- [ ] **Phase 1.3** IPC bridge secured; no Node APIs exposed to renderer.
- [ ] **Phase 2.1** Parser extracts thinking blocks, commands, and file proposals reliably.
- [ ] **Phase 2.2** ChatView renders messages with markdown and thinking blocks.
- [ ] **Phase 2.3** Command palette triggers on `/` and inserts selected command.
- [ ] **Phase 2.4** Thinking budget slider controls block visibility.
- [ ] **Phase 3.1** SQLite schema created; CRUD operations tested.
- [ ] **Phase 3.2** Sidebar lists, searches, renames, deletes, archives conversations.
- [ ] **Phase 4.1** File navigator shows CWD tree; updates on file changes.
- [ ] **Phase 4.2** Diff viewer renders proposals; Accept/Reject writes to disk.
- [ ] **Phase 5.1** Task tracker shows active Claude tasks with status.
- [ ] **Phase 5.2** Token/Cost HUD updates in real time per message.
- [ ] **Phase 5.3** Terminal fallback (xterm.js) shows raw PTY.
- [ ] **Phase 6.1** Dark mode, fonts, animations, shortcuts implemented.
- [ ] **Phase 6.3** `electron-builder` produces working Windows installer.

---

## Critical Implementation Notes

1. **PTY Synchronization:** The PTY is a shared resource. Only one component (ChatView or TerminalFallback) should receive parsed data at a time. Use a mode switch.
2. **Windows Paths:** Always normalize paths (`path.win32.normalize`) when displaying or writing files.
3. **Claude CLI Versioning:** The output format of `claude` may change. Make the parser resilient to minor format changes; log unknown patterns for debugging.
4. **Performance:** For long conversations, virtualize the message list (`react-window`) to prevent DOM bloat.
5. **Security:** Never execute arbitrary code from Claude's output. The Accept button in Diff Viewer should only write to explicitly proposed file paths.

---

## Appendix: Example IPC API

```ts
// Renderer → Main
interface MainChannels {
  'pty:spawn': (options: { shell?: string; cwd?: string; env?: Record<string, string> }) => void;
  'pty:input': (data: string) => void;
  'pty:resize': (cols: number, rows: number) => void;
  'pty:kill': (signal?: string) => void;
  'db:query': (sql: string, params?: any[]) => any;
  'file:readDir': (dir: string) => { name: string; isDirectory: boolean }[];
  'file:readFile': (path: string) => string;
  'file:writeFile': (path: string, content: string) => void;
}

// Main → Renderer
interface RendererChannels {
  'pty:data': (data: string) => void;
  'pty:exit': (code: number, signal?: string) => void;
  'file:change': (path: string, type: 'add' | 'change' | 'unlink') => void;
}
```

---

End of Skill Definition.
```