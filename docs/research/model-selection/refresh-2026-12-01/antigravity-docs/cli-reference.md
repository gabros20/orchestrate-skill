<!-- source: https://antigravity.google/docs/cli/reference.md · scraped 2026-12-01 -->
# CLI commands

Available on: Antigravity CLI

Review tables listing all TUI slash commands, default keyboard shortcuts, command-line flags, command-line subcommands, and JSON configuration parameters.

## Core slash commands

Type `/` inside the prompt box to open the typeahead command selection menu.

| Command | Category | Alias | Execution Purpose |
| --- | --- | --- | --- |
| **`/add-dir <path>`** | Utilities | — | Add a directory path to the active workspace. |
| **[`/agents`](/docs/cli/commands/agents)** | Tools & Tasks | — | Open the [Agent Manager panel](/docs/cli/commands/agents) to switch custom agents and monitor background subagents. |
| **[`/agy-customizations`](/docs/commands/agy-customizations)** `[request]` | Tools & Tasks | — | Load the [customization reference](/docs/commands/agy-customizations) so the agent can create, fix, or explain rules, skills, plugins, hooks, and MCP servers. |
| **[`/antigravity-guide`](/docs/commands/antigravity-guide)** `[question]` | Utilities | — | Ask how to use or configure Antigravity and get an answer from the [official documentation](/docs). |
| **`/artifact`** | Tools & Tasks | — | Open the Artifact Review panel. |
| **[`/boost`](/docs/boost)** `<task>` | Reasoning | — | Run on-demand multi-agent deep reasoning loops. |
| **[`/browser`](/docs/commands/browser)** `<task>` | Tools & Tasks | — | Delegate web browsing, UI verification, and in-browser debugging to the [browser subagent](/docs/commands/browser). |
| **[`/btw`](/docs/commands/btw) `<query>`** | Utilities | — | Ask a [side question in the background](/docs/commands/btw) without interrupting the main conversation. |
| **[`/changelog`](/docs/cli/commands/changelog)** | Utilities | — | Open the [interactive release notes viewer](/docs/cli/commands/changelog) or print CLI changes in headless mode. |
| **`/clear`** | Utilities | `/new` | Clear the terminal and reset active conversation contexts. |
| **[`/codesearch`](/docs/cli/commands/codesearch) `<query>`** | Utilities | `/cs`, `/search` | Open the [interactive Code Search panel](/docs/cli/commands/codesearch) to search code across the workspace. |
| **[`/compact`](/docs/commands/compact) `[message]`** | Conversations | — | Summarize the conversation so far into a [compaction checkpoint](/docs/commands/compact) to free up context, and optionally continue with `<message>`. |
| **`/config`** | Configurations | `/settings` | Open the interactive Settings Editor overlay. |
| **[`/context`](/docs/cli/commands/context)** | Utilities | — | Open the [context usage visualization panel](/docs/cli/commands/context). |
| **`/copy [n|btw]`** | Utilities | — | Copy the last agent response, the n-th most recent response, or the latest [`/btw`](/docs/commands/btw) answer. |
| **[`/credits`](/docs/cli/commands/credits)** | Account | — | View remaining AI credits and purchase links. |
| **[`/diff`](/docs/cli/commands/diff)** | Utilities | — | Open the [interactive diff viewer](/docs/cli/commands/diff) to view changes, turns, and commits. |
| **[`/effort`](/docs/cli/commands/effort) `[level]`** | Configurations | — | Set or inspect the active model’s [reasoning effort level](/docs/cli/commands/effort) (`low` through `max`, depending on the model). |
| **`/exit`** | Core | `/quit` | Close the TUI session and restore your host shell. |
| **`/feedback`** | Utilities | — | Open the feedback submission panel. |
| **`/fork`** | Conversations | `/branch` | Clone the current conversation thread into a new parallel session. |
| **[`/goal`](/docs/commands/goal)** `<objective>` | Reasoning | — | Run autonomously until the [goal is verified complete](/docs/commands/goal), without intermediate pauses. |
| **[`/grill-me`](/docs/commands/grill-me)** `[task]` | Planning | — | Have the agent [interview you](/docs/commands/grill-me) one question at a time, with a recommended answer for each, before it starts work. |
| **`/help`** | Utilities | — | Open the help panel showing commands and shortcuts. |
| **`/hooks`** | Tools & Tasks | — | Browse active pre-flight/post-format script hooks. |
| **`/keybindings`** | Configurations | — | Open the interactive Keyboard Shortcut Editor. |
| **[`/learn`](/docs/commands/learn)** `[instruction]` | Tools & Tasks | — | Capture session corrections as persistent [rules or skills](/docs/commands/learn) through a reviewable proposal. |
| **`/logout`** | Account | — | Disconnect your profile and purge authentication tokens from the secure keyring. |
| **`/mcp`** | Tools & Tasks | — | Open the Model Context Protocol (MCP) server manager. |
| **`/model`** | Configurations | — | Choose your preferred reasoning model (persists across sessions). To run a single prompt on another model without changing your default, use `/model <model> <prompt>`. |
| **`/open <path>`** | Utilities | — | Force the path to open inside your default system editor. |
| **[`/permissions`](/docs/cli/commands/permissions)** | Configurations | — | Open the interactive tool permissions manager panel. |
| **[`/plan`](/docs/plan)** `[task]` | Planning | — | Explore the codebase, clarify requirements, and draft a reviewable [Implementation Plan](/docs/implementation-plan). |
| **[`/plugin`](/docs/plugins?tab=cli)** | Tools & Tasks | `/plugins` | Open the interactive [Plugins Manager](/docs/marketplace?tab=cli) or run inline `install`, `uninstall`, `enable`, `disable`, and `list` commands. |
| **`/rename <name>`** | Conversations | — | Rename the current session thread. |
| **[`/remote-control`](/docs/remote-control?tab=cli#interactive-mode) \[on/off\]** | Utilities | — | Toggle Remote Control for the active terminal session. |
| **[`/resume`](/docs/cli/commands/resume)** | Conversations | `/switch`, `/conversation` | Open the [conversation picker overlay](/docs/cli/commands/resume) to select and load previous threads. |
| **`/rewind`** | Conversations | `/undo` | Roll back your conversation history to a previous message. |
| **[`/schedule`](/docs/commands/schedule)** `<when> <task>` | Tools & Tasks | — | Set a [one-shot timer or recurring cron schedule](/docs/commands/schedule) that wakes the agent with an instruction. |
| **`/skills`** | Tools & Tasks | — | Browse loaded local and global Agent Skills. Run `/skills reload` to reload skills from disk. |
| **[`/statusline`](/docs/cli/commands/statusline)** | Configurations | — | Open the Status Bar customization overlay. |
| **`/tasks`** | Tools & Tasks | — | Open the Task Manager panel to monitor background shell execution logs. |
| **[`/swarm`](/docs/swarm)** `<task>` | Reasoning | — | Run a [swarm](/docs/swarm) of named workers and a verifier that coordinate on a shared message board. |
| **[`/swarm board`](/docs/swarm#live-board)** | Reasoning | — | Open the [live swarm board](/docs/swarm#live-board) full screen (Alt+S). |
| **[`/teamwork`](/docs/teamwork)** `<task>` | Reasoning | — | Launch [collaborative multi-agent teams](/docs/teamwork) for long-horizon projects (paid plans). |
| **[`/title`](/docs/cli/commands/title) \[on/off\]** | Configurations | — | Toggle or set terminal window title updates. |
| **[`/usage`](/docs/cli/commands/usage)** | Utilities | `/quota` | Display model quota usage. |
| **[`/voice`](/docs/cli/commands/voice)** | Utilities | — | Talk with the agent by voice (`/voice live`) or dictate a prompt (`/voice dictate`). `/record` always dictates. |

## Default keybindings

The following tables list the keyboard shortcut commands mapping global, prompt, navigation, and approval operations.

### Global controls

These hotkeys are always active regardless of which panel, overlay, or prompt is currently focused.

| Key | TUI Command | Action Behavior |
| --- | --- | --- |
| Esc | `cli.escape` | Closes active panels, halts active streams, or clears empty prompts. |
| Ctrl + C | `cli.escape` | Interrupts the agent’s current turn. When nothing is running, press it twice to exit the CLI. |
| Ctrl + D | `cli.exit` | Exits the CLI session (only when the prompt box is empty). |
| Ctrl + L | `cli.clear_screen` | Refreshes and clears the visual terminal buffer. |

### Prompt focus keys

These keys are active when writing instructions inside the prompt box.

| Key | TUI Command | Action Behavior |
| --- | --- | --- |
| Enter | `cli.enter` | Submits your prompt or active menu selection to the agent. |
| Shift + Enter / Ctrl + J | `prompt.insert_newline` | Inserts a clean newline without submitting. |
| Shift + Tab | `cli.cycle_mode` | Cycles between execution modes (`default` > `accept-edits` > `auto` > `plan`; `auto` only where available). |
| Ctrl + V | `edit.paste` | Pastes graphic media files or clipboard blocks into the prompt. |
| Ctrl + O | `view.toggle_trajectory` | Expands or collapses detailed tool reasoning outputs. |
| Ctrl + R | `view.review_artifact` | Opens the Artifact Review panel. |
| Ctrl + G | `edit.open_editor` | Opens your prompt in your external editor (the `editor` setting; defaults to `$EDITOR`). |
| Alt + J | `subagent.jump_to_waiting` | Instantly switches focus to the next subagent awaiting confirmation. |
| Ctrl + K | `subagent.approve_fast` | Instantly approves the pending subagent action listed in the status alert. |
| Alt + S | `swarm.board` | Opens the [live swarm board](/docs/swarm#live-board) full screen. |
| Alt + X | `swarm.dismiss` | Dismisses a finished swarm’s [status row](/docs/swarm#live-status-line). |
| Ctrl + A | `—` | Moves the prompt insertion cursor to the beginning of the line. |
| Ctrl + E | `—` | Moves the prompt insertion cursor to the end of the line. |
| Ctrl + \_ / Ctrl + Shift + \- | `edit.undo` | Reverts the last edit. |
| Ctrl + Shift + Z | `edit.redo` | Redoes the last undone text operation. |
| Ctrl + D | `—` | Forward delete (only when the prompt box is non-empty). |
| F5 | `voice.start_dictation` | Starts or stops [voice dictation](/docs/cli/commands/voice). |

### Navigation and scrolling

These keys are active inside select panels, menus, and scrollable text boxes.

| Key | TUI Command | Action Behavior |
| --- | --- | --- |
| ↑ / ↓ | `navigation.up` / `navigation.down` | Scrolls highlighted selections up or down by one item. |
| PgUp / Shift + ↑ | `navigation.page_up` / `navigation.half_page_up` | PgUp scrolls the active text viewport up one page; Shift + ↑ scrolls up half a page. |
| PgDn / Shift + ↓ | `navigation.page_down` / `navigation.half_page_down` | PgDn scrolls the active text viewport down one page; Shift + ↓ scrolls down half a page. |
| ← / → | `navigation.left` / `navigation.right` | Swaps pages inside multipage structures (like the Session Picker). |
| Tab | `navigation.tab` | Confirms the highlighted slash-command autofill option. |

### Tool confirmations

These keys are active during confirmation prompts.

| Key | TUI Command | Action Behavior |
| --- | --- | --- |
| y | `confirm.yes` | Authorizes the proposed tool, command, or active artifact. |
| n | `confirm.no` | Rejects the proposed tool, command, or active artifact. |
| Shift + A | `—` | (Inside Review panel) Approves all generated artifacts in one action (built-in shortcut). |

## Command-line flags

Pass startup flags when launching `agy` to configure the session or run non-interactively:

| Flag | Default | Description |
| --- | --- | --- |
| **`--mode`** | `""` | Set the agent [execution mode](/docs/cli/modes) for this session: `accept-edits`, `auto` (`v1.3.5+` on macOS and Linux, `v1.4.4+` on Windows; requires the terminal sandbox; not available for business or enterprise accounts; if it isn’t available, the CLI runs in `default` mode and `auto` is hidden from Shift+Tab and `/config`), or `plan`. |
| **`--model`** | — | Select the model for the current CLI session (refer to `agy models`). |
| **`--effort`** | — | Set the [reasoning effort](/docs/cli/commands/effort) for the current CLI session (`low` through `max`, depending on the model). |
| **`--agent`** | — | Select the agent for the current CLI session (refer to `agy agents`). |
| **`--add-dir`** | `[]` | Add a directory to the workspace (repeatable). |
| **`-c`**, **`--continue`** | `false` | Continue the most recent conversation. |
| **`--conversation`** | — | Resume a previous conversation by ID. |
| **`-i`**, **`--prompt-interactive`** | — | Run an initial prompt interactively and continue the session. |
| **`-p`**, **`--print`**, **`--prompt`** | — | Run a single prompt non-interactively in [headless mode](/docs/cli/headless) and print the response. |
| **`--output-format`** | `text` | Output format for print mode (`text`, `json`, `stream-json`). |
| **`--input-format`** | `text` | Input format for print mode (`text`, `stream-json`). |
| **`--json-schema`** | — | JSON schema string or path to a schema file to enforce structured output in print mode. |
| **`--print-timeout`** | `0s` | Optional time limit for print mode (`0` waits until the turn completes). |
| **`--disable-slash-commands`** | `false` | Disable slash command and skill expansion in print mode. |
| **`--sandbox`** | `false` | Run in a terminal sandbox with OS containment restrictions enabled (in `v1.4.4+`, no effect if the sandbox isn’t available on your machine). |
| **`--dangerously-skip-permissions`** | `false` | Auto-approve all tool permission requests without prompting. |
| **`--remote-control`** | `false` | Create a [Remote Control](/docs/remote-control?tab=cli) connection for the CLI session on startup. |
| **`--remote-agent`** | `false` | Run the session’s conversations on [Remote Agents](/docs/remote-agents?tab=cli). With `--project`, they open in the remote project with that name or ID; otherwise, they open in this machine’s default remote project. |
| **`--project`** | — | Project ID or project name for the current CLI session. |
| **`--new-project`** | `false` | Create a new project for this session. |
| **`--log-file`** | — | Override the CLI log file path. |

## Command-line subcommands

Run standalone `agy <subcommand>` commands directly from your shell without starting the interactive TUI:

| Subcommand | Description |
| --- | --- |
| **`agy acp`** | Start the [Agent Client Protocol (ACP)](/docs/cli/acp) stdio server. |
| **`agy agents`** (`agent`) | List available custom agents. |
| **`agy changelog`** | Show [changelog and release notes](/docs/cli/commands/changelog). |
| **`agy conversations`** | [List, clean, and compact saved conversations](/docs/cli/conversations#listing-cleaning-and-compacting-saved-conversations) (`list`, `clean`, `compact`). |
| **`agy help`** | Show help for subcommands. |
| **`agy install`** | Configure environment paths and shell settings ([Installation](/docs/install?tab=cli)). |
| **`agy mcp`** | Manage [MCP servers](/docs/mcp?tab=cli) (`add`, `remove`, `list`, `enable`, `disable`). |
| **`agy mic-serve`** | Serve this machine’s microphone to an Antigravity CLI session on another host. |
| **`agy models`** | List available [models](/docs/models). |
| **`agy plugin`** (`plugins`) | Manage [plugins](/docs/plugins?tab=cli) (`install`, `uninstall`, `list`, `enable`, `disable`). |
| **`agy remote-control`** | Manage the [Remote Control](/docs/remote-control?tab=cli) background daemon (`start`, `status`, `stop`). |
| **`agy update`** | Update Antigravity CLI to the latest version. |

## Configuration keys (`settings.json`)

This section lists every key you can set in `~/.gemini/antigravity-cli/settings.json`, with its type and default. A key you leave out uses its default. For how the CLI reads and saves the file, and for the keys that take an object, refer to [CLI settings](/docs/settings?tab=cli).

### Example `settings.json`

```json
{
    "agentMode": "auto",
    "colorScheme": "tokyo night",
    "altScreenMode": "always",
    "toolPermission": "proceed-in-sandbox",
    "notifications": true,
    "enableTerminalSandbox": true
}
```

To get autocomplete and validation in editors such as VS Code, add `"$schema": "https://antigravity.google/schemas/v1/settings.json"` at the top of the file. For details, refer to [Editor autocomplete and validation](/docs/settings?tab=cli#editor-autocomplete-and-validation).

| Option Key Name | Value Type | System Default | Parameter Characteristics & Options |
| --- | --- | --- | --- |
| **`agentMode`** | string | `"auto"` where available (`v1.5.7+`), otherwise `""` (default mode) | Default startup [execution mode](/docs/cli/modes): `""` (standard `default` mode), `"accept-edits"` (auto-approve workspace file edits), `"auto"` (`v1.3.5+` on macOS and Linux, `v1.4.4+` on Windows; requires the terminal sandbox; auto-approves workspace edits, allows reading files outside the workspace without prompting in `v1.5.14+` while outside-workspace writes still prompt, runs commands in the terminal sandbox by default, and automatically checks any command that needs to run outside the sandbox so safe, reversible commands run without prompting while irreversible actions still prompt; not available for business or enterprise accounts; if it isn’t available, the CLI runs in `default` mode and `auto` is hidden from Shift + Tab and `/config`), or `"plan"` (research and outline steps before writing code). Can be overridden per session with `--mode`. |
| **`colorScheme`** | string | `"terminal"` | Color theme: `"light"`, `"solarized light"`, `"colorblind-friendly light"`, `"dark"`, `"solarized dark"`, `"colorblind-friendly dark"`, `"tokyo night"`, or `"terminal"` (inherits native shell colors). |
| **`altScreenMode`** | string | `"default"` | Screen buffer usage: `"default"` (renders the conversation inline and opens full-screen views in the alternate screen), `"always"` (runs the whole TUI in the alternate screen), or `"never"` (never uses the alternate screen; available only in `settings.json`). |
| **`toolPermission`** | string | `"request-review"` | Global safety presets: `"request-review"` (prompts for write, bash, web, and MCP tools unless an allow rule covers them), `"proceed-in-sandbox"` (runs terminal commands without prompting when the sandbox is on and the command runs inside it; in `v1.4.4+`, behaves like `"request-review"` if the sandbox isn’t available), `"always-proceed"` (runs commands, web requests, and MCP tools without prompting unless an ask or deny rule matches), or `"strict"` (prompts before every tool action, including file reads, even if an allow rule matches). Deny rules apply in every mode. |
| **`artifactReviewPolicy`** | string | `"asks-for-review"` | Whether the agent waits for your review when it asks for feedback on an artifact, such as an implementation plan: `"asks-for-review"` (always waits), `"agent-decides"` (currently the same as `"asks-for-review"`), or `"always-proceed"` (never waits). Doesn’t affect file edits. |
| **`notifications`** | boolean | `false` | Rings the terminal bell and shows a desktop notification when the agent needs your approval or an answer, or finishes its turn. |
| **`showTips`** | boolean | `true` | Displays helpful usage tips while the agent is generating responses. |
| **`showFeedbackSurvey`** | boolean | `true` | Displays periodic quality feedback surveys upon active task completions. |
| **`editor`** | string | `"auto"` | External editor for opening artifacts and files and for composing prompts (Ctrl + G): `"auto"` (uses `$EDITOR`, then falls back to `vim`, or to `edit` and `notepad` on Windows), `"vim"`, `"emacs"`, or any other editor command. |
| **`editorMode`** | string | `"default"` | Prompt editing model: `"default"` (flat text editing) or `"vim"` (modal editing). Distinct from `editor`, which selects an external program. Refer to [Vim editor mode](/docs/cli/vim-editor-mode). |
| **`vimInsertFirst`** | boolean | `false` | Starts Vim editing in Insert mode and makes a bare Enter submit. Requires `editorMode` set to `"vim"`. |
| **`allowNonWorkspaceAccess`** | boolean | `false` | Lets the agent read and edit files outside your workspace folders, subject to `toolPermission`, `agentMode`, and your permission rules (in `auto` mode in `v1.5.14+`, reading outside-workspace files is already allowed by default, while creating or editing them still asks unless this setting is `true` or a `write_file` allow rule matches). |
| **`enableTerminalSandbox`** | boolean | `false` | Restricts all local execution commands launched by agents to OS containment rings (in `v1.4.4+`, no effect if the sandbox isn’t available on your machine). |
| **`useG1Credits`** | boolean | `false` | Uses your AI credits for model requests after your plan’s quota runs out. Not available for business accounts. |
| **`verbosity`** | string | `"medium"` | Visual verbosity level: `"high"` (renders every tool call, command, and thought in full), `"medium"` (groups related tool calls and thoughts into summaries while keeping commands and responses visible), or `"low"` (renders only responses and collapses tool activity into a token usage summary). |
| **`runningLightSpeed`** | string | `"medium"` | Visual running light progress animation speed: `"fast"`, `"medium"`, `"slow"`, or `"off"`. |
| **`copyOnSelect`** | boolean | `true` | In alt-screen mode, copies text to the clipboard when you release a mouse selection. When `false`, the artifact viewer uses your terminal’s own text selection. |
| **`hideActiveItems`** | boolean | `false` | Hides the list of active subagents and background tasks below the prompt box (**Show Active Tasks** in `/config`). |
| **`pickerGrouping`** | string | `"none"` | How the [`/resume`](/docs/cli/commands/resume) picker lists conversations: `"none"` (one list, most recent first) or `"grouped"` (grouped by workspace). |
| **`queuedMessages`** | string | `"queue"` | What happens to a message you send while the agent is working: `"queue"` (held until the current turn ends) or `"send-immediately"` (sent into the current turn; the agent reads it after its current step). |
| **`clearScrollbackOnResize`** | boolean | `true` | In inline rendering, clears your terminal’s scrollback when the CLI redraws the conversation, such as after you resize the window. |
| **`disableSlashCommands`** | boolean | `false` | In [headless mode](/docs/cli/headless) (`-p`), sends prompts that start with `/` as typed instead of running slash commands or skills. Same as `--disable-slash-commands`. |
| **`historySize`** | integer | `2000` | Prompt history entries kept on disk, trimmed when the CLI exits: `-1` keeps every entry, and `0` clears the history. |
| **`model`** | string | `""` | The model you chose with `/model`, saved by its label. |
| **`modelProvider`** | string | `""` | `"gemini"` sends model requests directly to the Gemini API with the key in `GEMINI_API_KEY` ([Using a Gemini API key](/docs/install#using-a-gemini-api-key)). |
| **`trustedWorkspaces`** | string\[\] | `[]` | Folders you chose to trust when the CLI asked. The CLI adds entries for you. |
| **`useTerminalCursor`** | boolean | `false` | Uses your terminal’s own cursor shape instead of a block cursor. |
| **`permissions`** | object | — | Allow, ask, and deny rules for the agent’s tools. Refer to [`permissions`](/docs/settings?tab=cli#permissions). |
| **`statusLine`** | object | — | Custom status line script. Refer to [`statusLine` and `title`](/docs/settings?tab=cli#statusline-and-title). |
| **`title`** | object | — | Custom terminal title script. Refer to [`statusLine` and `title`](/docs/settings?tab=cli#statusline-and-title). |
| **`sandboxProxy`** | object | — | HTTP proxy for sandboxed terminal commands. Refer to [`sandboxProxy`](/docs/settings?tab=cli#sandboxproxy). |
| **`customModelsConfig`** | object | — | Extra models for the Gemini API key setup. Refer to [`customModelsConfig` and `gcp`](/docs/settings?tab=cli#custommodelsconfig-and-gcp). |
| **`gcp`** | object | — | Saved by the **Use a Google Cloud project** sign-in. Refer to [`customModelsConfig` and `gcp`](/docs/settings?tab=cli#custommodelsconfig-and-gcp). |

**Enable Telemetry** in `/config` has no `settings.json` key: the CLI saves that choice with your account.

## Next steps

Learn how to safely deploy permission policies, sandboxes, and customize plugins:

*   **[CLI settings](/docs/settings?tab=cli)**: Use the interactive `/config` panel, choose a rendering mode, and see how the CLI reads and saves `settings.json`.
*   **[Permissions and sandbox](/docs/sandbox?tab=cli)**: Enforce command-line containment rules.
*   **[Plugins and skills](/docs/plugins?tab=cli)**: Create your own custom skills slash commands.
*   **[Installation and auth](/docs/install)**: Update your CLI installation.
