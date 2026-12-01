<!-- source: https://antigravity.google/docs/settings.md · scraped 2026-12-01 -->
# Settings

Available on: Antigravity App, Antigravity CLI, IDE extensions (VS Code, Visual Studio, Eclipse), Antigravity IDE

Configure preferences, execution boundaries, command permissions, and tool telemetry across Antigravity surfaces.

## Antigravity App

### Settings architecture

Antigravity features a hierarchical settings architecture designed to give you granular control over your development environment. Settings are split between global application preferences and isolated project-level boundaries to ensure robust security and flexible workspace configurations.

#### Accessing settings

You can open the Settings panel using any of the following methods:

*   **Keyboard shortcut**: Press Cmd + , on any active surface inside the application.
*   **Sidebar navigation**: Click **Settings** at the bottom of the left sidebar.
*   **Project settings**: Click the gear icon located next to a specific project.

Note

By default, if you have an active project open, clicking **Settings** automatically opens configurations for that specific project. Otherwise, it opens the global settings.

#### The four settings categories

Settings are organized into four distinct scopes to keep configurations clean and isolated:

##### Global settings

Global settings apply across all workspaces:

*   **Interface layout** (`v2.30.0+`, personal Google Accounts): Switch between the **Knowledge Work** and **Software Engineering** [interface layouts](#interface-layout) under **General** > **Interface Layout**.
*   **Account settings**: Manage authentication sessions and toggle telemetry (enable or disable sharing interaction logs to improve models).
*   **Global permissions**: Centralized default tool boundaries that apply to all conversations:
    *   **Permission Preset**: Choose **Request Review**, **Default** (_default_), **Auto** (`v2.23.0+` on macOS and Linux, `v2.26.0+` on Windows), or **Turbo**. You can also choose a preset from the permissions picker in the message box composer (`v2.23.0+`), which changes your global preset, or the project’s preset if the project overrides it. To remove a project override, choose **Use Global Settings**.
    *   Fine-grained allow, ask, and deny rules (refer to **[Agent permissions](/docs/permissions)**).
*   **Appearance**: Customize visual themes and panel layouts.
*   **Browser** (`v2.30.0+`): Configure **Open Links In**, **Download Location**, **Browsing History**, and **Browser Actuation Rules** under **Settings** > **Browser** (refer to **[Browser use](/docs/browser#configure-browser-settings)**).
*   **Models**: View model quota, toggle AI credit overages, and (on Google AI Pro and Ultra) configure default **Orchestrator Model** and **Executor Model** choices, including their thinking levels, under **Settings** > **Models** > **Orchestrator Settings** (refer to **[Choose a model](/docs/models#orchestrator)**).

To install or manage plugins, MCP servers, skills, rules, and custom agents across workspaces, open **Customizations** in the left sidebar instead of **Settings**.

Note

Business and enterprise accounts, including [Antigravity in Gemini Enterprise](/docs/enterprise), use the [previous permission settings](/docs/agent-settings#previous-permission-settings) instead of the **Permission Preset**.

##### Project settings

Project settings apply exclusively within the scope of a specific project:

*   **Folders**: Define the list of local folders associated with the project. Antigravity automatically detects Git configurations for these folders to handle conversation targets:
    *   **Local**: Select this in the new conversation view to work directly in the existing folders.
    *   **Worktree**: Select this to start a new worktree in the folders. If a folder does not have Git, the existing local folder is used instead.
*   **Agent settings**: Configure project-specific agent behaviors:
    *   **Permission settings** (updated permission system): Choose the project’s **Permission Preset**—**Inherit Global**, **Request Review**, **Default**, **Auto** (`v2.23.0+` on macOS and Linux, `v2.26.0+` on Windows), or **Turbo**—controlling how the agent runs shell commands, accesses files, and uses the [terminal sandbox](/docs/sandbox) (refer to **[Agent permissions](/docs/permissions)** and **[Agent settings](/docs/agent-settings)**).
    *   **Terminal execution policy** ([previous permission settings](/docs/agent-settings#previous-permission-settings)): Control how the agent runs shell commands.
    *   **Outside of folder file access policy** (previous permission settings): Define how the agent accesses files outside the project boundary (Always Allow, Always Ask, or Always Deny).
    *   **Sandbox mode** (previous permission settings): Toggle the terminal sandbox container on or off within the custom security preset (refer to **[Terminal sandbox](/docs/sandbox)**).
*   **Project-level permissions**: Configure permissions at the project level. As you interact with an agent, you accumulate permission requests that can be automatically added to project permissions.
*   **Customizations**: Derived from both global and project-specific customizations. You can view all skills originating from each folder added to the project.

##### Standalone conversations

You can also start conversations outside of a project:

*   **Behavior**: Standalone conversations do not have a configurable folder and instead run in a local scratch directory.
*   **Settings**: Standalone conversations can have their own settings (such as terminal execution, file access policies, and permissions) similar to projects, but operate independently of any project structure.

##### Miscellaneous

Access shortcuts and feedback tools:

*   **Shortcuts**: View and customize keyboard shortcut configurations.
*   **Feedback**: Access the feedback form to send reports directly to the team.

### Interface layout

When signed in with a personal Google Account, **Settings** > **General** > **Interface Layout** (`v2.30.0+`) lets you choose between two interface configurations for the Antigravity App:

*   **Knowledge Work**: _Simplified interface for research, writing, and everyday tasks._ Keeps focus on conversation, documents, artifacts, and folder outputs while hiding Git, terminal, and code-diff controls.
*   **Software Engineering**: _Full interface for coding, developer tools, and managing agents._ Exposes Git worktrees and branch controls, inline diffs and change review, integrated terminals, subagent cards, and full customization lists.

![The General page in Antigravity App Settings showing Interface Layout with Knowledge Work selected next to Software Engineering, followed by Global Permissions and Execution](/assets/image/docs/settings-interface-layout.png)

During [first-launch setup](/docs/getting-started) with a personal Google Account, Antigravity picks an initial layout based on the role you select (**Knowledge Work** for _Knowledge Work_, _Science_, _Design_, and _Other_; **Software Engineering** for _Software Engineering_ and _Data & Analytics_), or starts in **Software Engineering** if you click **Skip**. Business and [Gemini Enterprise](/docs/enterprise) accounts always use the **Software Engineering** layout, and **Interface Layout** is not shown in settings.

Switching layouts updates open and new conversations immediately without restarting the app. Both layouts run the exact same agent and support the same [models](/docs/models), [permission presets](/docs/permissions), [skills](/docs/skills), [rules](/docs/rules), [MCP servers](/docs/mcp), and [plugins](/docs/plugins)—switching only changes which controls are shown in the interface:

| Area | Software Engineering | Knowledge Work |
| --- | --- | --- |
| **Projects and folders** | Prompts for **Local** or **New worktree** mode on Git repos; shows Git branch pickers, GitHub controls, and **Open in IDE**; forks can target a new worktree. | Runs directly in your project’s folders without worktree or Git branch prompts; hides GitHub and **Open in IDE** controls; forks stay in the current folder (_Fork conversation in this folder_). |
| **Conversation and approvals** | Keeps expandable `Worked for` tool groups, inline code diffs, line counts, and subagent cards in the thread; permission prompts include raw command-rule editors. | Shows a live progress line while the agent works that clears once the response finishes, keeping focus on replies and artifacts; permission prompts present plain-language summaries. |
| **Side panel and Overview panel** | **Overview** includes **Review**, **Files**, **Terminal**, and **Plugins** rows, a **Customize Sections** menu, and sections for **Subagents**, **Background Tasks**, **Goals**, **Documents**, **Artifacts**, **Links**, **Modified Files**, and **Uploads**. | **Overview** stays hidden until the conversation produces output, omits **Review**, **Terminal**, and **Customize Sections**, labels the **Files** sidebar tree **Folders**, and focuses on **Documents**, **Artifacts**, **Links**, **Uploads**, and **Background Tasks**. |
| **Customizations (`Installed` tab)** | Lists installed **Plugins**, **Skills & Rules**, **Custom Agents**, and **MCP Servers**. | Lists installed **Plugins** only (installed skills, rules, custom agents, and MCP tools remain active in the background). |
| **Settings** | Displays developer subsections (**Terminal**, **Workspaces**, and **Labs**) and detailed permission rules directly. | Tucks advanced permission rules and developer subsections behind **Advanced Settings** in **Settings** > **General** and project settings, and hides the **Appearance** > **Conversation Steps** toggle and code syntax preview. |

### Data collection settings

The **Enable Telemetry** setting is located in the Settings panel under the **Account** section. When toggled on, Antigravity collects interactions for use in evaluating, developing, and improving Antigravity and models that support Antigravity.

## Antigravity CLI

Configure persistent preferences, customize keyboard shortcuts, toggle terminal display buffers, and manage runtime CLI parameter overrides.

### Setting up preferences

Antigravity CLI stores user preferences in a minimal, forward-compatible JSON configuration profile.

#### Configuration file location

The persistent settings are saved in a plain JSON format:

```text
~/.gemini/antigravity-cli/settings.json
```

The CLI leverages **sparse persistence** by writing only values to disk that differ from their system defaults. This keeps your configuration file clean, minimal, and fully forward-compatible with future updates.

#### Editor autocomplete and validation

Antigravity publishes a [JSON Schema](/schemas/v1/settings.json) for `settings.json`. Editors that support JSON Schema, such as VS Code and JetBrains IDEs, use it for autocomplete, hover descriptions, and validation. To turn it on, add a `$schema` key at the top of the file:

```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "agentMode": "accept-edits",
  "colorScheme": "tokyo night",
  "notifications": true
}
```

The CLI ignores `$schema` and keeps it when it saves the file.

#### Other configuration files

Keyboard shortcuts, hooks, MCP servers, and plugins are configured in their own files:

*   **Keyboard shortcuts**: `~/.gemini/antigravity-cli/keybindings.json`. `/keybindings` opens the file in your editor. Refer to [Keybindings configuration](#keybindings-configuration).
*   **Hooks**: `~/.gemini/config/hooks.json` for all workspaces, or `<workspace>/.agents/hooks.json` for one workspace. `/hooks` adds, edits, and turns hooks on or off, and saves new hooks to the global file. Hooks don’t go in `settings.json`: the CLI keeps a `hooks` key there but never loads it. Refer to [Hooks](/docs/hooks?tab=cli).
*   **MCP servers**: `~/.gemini/config/mcp_config.json` for all workspaces, which you can manage with `/mcp`, or `<workspace>/.agents/mcp_config.json` for one workspace. Use names that differ from your global servers: when two files use the same name, the server that is already running keeps it. Refer to [MCP](/docs/mcp?tab=cli).
*   **Plugins**: Installed in `~/.gemini/config/plugins/<plugin>/`, or in `<workspace>/.agents/plugins/<plugin>/` for one workspace. Each plugin can have a `plugin.json` manifest, described by the [plugin manifest schema](/schemas/v1/plugin.json). Refer to [Plugins](/docs/plugins?tab=cli).

#### How the CLI reads and saves settings.json

*   **Only non-default values are saved.** When you change a setting with `/config`, `/model`, `/effort`, `/statusline`, `/title`, or `/permissions`, or choose to always allow or deny an action at a permission prompt, the CLI saves only the keys whose values differ from the defaults. Setting an option back to its default removes its key. The CLI replaces the file in one step and makes it readable only by your user (`0600`).
*   **The file is normalized at startup.** When the CLI starts with a valid file, it rewrites the file in its own format, which also removes keys that are set to their default values.
*   **Unknown keys are kept.** The CLI ignores keys it doesn’t recognize, such as `$schema` or a setting from a newer version, and keeps them when it saves the file.
*   **Problems are reported before your session starts.** If a key has the wrong type or an unrecognized value, or the file isn’t valid JSON, the CLI opens a **Settings Error** screen that names the file and the problem. The file isn’t changed until you choose what to do.

For example, an unrecognized `colorScheme` value opens this screen:

![The Settings Error screen for an unrecognized colorScheme value, with options to exit, continue with defaults, or overwrite the file](/assets/image/docs/cli/settings-error-invalid-value.png)

The screen offers three choices:

*   **Exit and fix manually**: Quits the CLI so you can edit the file.
*   **Continue with defaults this session**: Starts the session without changing the file. For an invalid value, the CLI uses the default for that key and applies the rest of your settings, and the next time it saves a setting, it drops the invalid value. If the file isn’t valid JSON, the CLI uses all defaults and doesn’t save any setting changes until you fix the file.
*   **Overwrite the file with defaults**: After you confirm, saves a copy of the file next to it as `settings.json.corrupted.<timestamp>` and resets every setting to its default, including the permission rules in the file.

#### The interactive settings panel

To edit settings directly inside your active terminal session without opening raw JSON files:

1.  Type `/config` (or its alias `/settings`) inside the prompt panel and press Enter. The **Settings** panel opens below the prompt and lists each setting with its current value:
    
    ![The interactive settings panel](/assets/image/docs/cli/settings-interactive-panel.png)
    
2.  Navigate between available options using ↑/↓, or start typing to filter the list in **Search**.
    
3.  Press ←/→ to change the highlighted setting, or press Enter to open its options, highlight a value, and press Enter to save. Changes are saved right away.
    
4.  Press Esc to close the panel. If you’ve typed in **Search**, the first Esc clears it. In an open option list, Esc cancels.
    

### Command-line overrides

You can temporarily override persistent preferences for individual terminal sessions using CLI command flags:

```bash
agy --sandbox --model="Gemini 4 Hydrogen"
```

When a flag overrides a setting, `/config` names the flag after that setting’s value. For example, with `--sandbox`:

```text
Sandbox Mode                 on (overridden by --sandbox)
```

Flag overrides apply only to the current session and aren’t saved to `settings.json`.

### Visual rendering modes

The TUI renders in one of two visual modes, set by the **Rendering Mode** (`altScreenMode`) option in `/config`.

#### Alt-screen mode (`always`)

This mode opens a dedicated display screen using the terminal’s alternate buffer, creating an immersive, standalone app interface:

*   **Key features**: Integrated scrollback, mouse-wheel scrolling support, custom rendered scrollbar, and clean terminal state restoration on exit.
*   **Best used for**: Standard local development sessions in advanced terminal emulators (such as iTerm2, Ghostty, or WezTerm).

#### Inline mode (`never`)

This mode renders output sequentially directly within your terminal’s standard stdout pipeline:

*   **Key features**: Preserves entire session history inside your emulator’s native scrollback buffer, does not capture mouse inputs, and works seamlessly alongside standard command outputs.
*   **Best used for**: Remote SSH terminals, terminal multiplexers such as `tmux` or `screen`, and low-bandwidth remote sessions.

Note

**Default rendering**: With Rendering Mode set to `default` (**native terminal (inline)** in `/config`), the conversation renders inline, and full-screen views such as the diff viewer, the artifact viewer, and `/help` open in the alternate screen. Setting `altScreenMode` to `never` in `settings.json` keeps those views inline too. If your terminal doesn’t support the alternate screen, the CLI always renders inline.

### Configuration options reference

The interactive settings panel (`/config`) and `settings.json` allow you to customize the CLI’s behavior across several categories. Each option lists its `settings.json` key in parentheses. For one table of every key with its type and default, refer to the [CLI reference](/docs/cli/reference#configuration-keys-settingsjson).

#### Safety and permissions

Manage how the agent interacts with your system and codebase:

*   **Agent Mode (`agentMode`)**: Controls the session execution mode for file edits, command evaluation, and planning (can also be set per session with `--mode` or cycled with Shift + Tab; refer to [Choose an execution mode](/docs/cli/modes)):
    *   `auto` (the default since `v1.5.7` where `auto` mode is available): Automatically approves workspace file edits, allows reading files outside your workspace without prompting in `v1.5.14+` (creating or editing outside-workspace files still asks for approval), runs terminal commands inside the [terminal sandbox](/docs/sandbox) by default, and automatically evaluates commands that need to run outside the sandbox so safe, reversible commands run without prompting while risky or irreversible commands pause for approval (shown as `auto` in the bottom-right status bar and `Auto mode: edits & safe commands auto-approved (shift+tab to cycle)` in the prompt input box).
    *   `default` (select `default` in `/config`, or set `agentMode` to `""`): Prompts for interactive diff review before modifying or creating files, and follows `toolPermission` for commands.
    *   `accept-edits`: Automatically approves workspace file edits and creations while continuing to follow `toolPermission` for commands.
    *   `plan`: Prepends `/plan` so the agent analyzes the codebase and outlines a plan before making edits.
*   **Tool Permission (`toolPermission`)**: Controls when the agent asks for your approval before it uses a tool outside `auto` mode (and for `strict` and `always-proceed` overrides). Deny rules in your [permissions](#permissions) block an action in every mode:
    *   `request-review` (default `toolPermission` value): Prompts for your approval before running write, bash, web, or MCP tools, unless an allow rule covers the action.
    *   `proceed-in-sandbox`: Runs terminal commands without prompting when Sandbox Mode is on and the command runs inside the terminal sandbox; otherwise prompts for review.
    *   `strict`: Prompts before every tool action, including file reads, even when an allow rule matches (overrides `auto` mode).
    *   `always-proceed`: Runs terminal commands, web requests, and MCP tools without prompting, except actions that match an ask or deny rule (highest risk, use with caution; overrides `auto` mode).
*   **Artifact Review (`artifactReviewPolicy`)**: Controls whether the agent stops for your review when it asks for feedback on an artifact, such as an implementation plan, before it continues. It doesn’t affect file edits, which Agent Mode controls:
    *   `asks-for-review` (default; **asks for review** in `/config`): The agent always waits for your review.
    *   `agent-decides` (**agent decides**): Currently works the same as `asks-for-review`.
    *   `always-proceed` (**always proceeds**): The agent continues without waiting for your review.
*   **Sandbox Mode (`enableTerminalSandbox`)**: When enabled (`on`), restricts all agent-initiated terminal commands to a secure OS container. When `auto` mode is active, the terminal sandbox is enabled automatically and only commands that need to run outside the sandbox are evaluated for automatic approval.
*   **Non-Workspace Access (`allowNonWorkspaceAccess`)**: When enabled (`on`), lets the agent read and edit files outside your workspace folders, subject to your Tool Permission, Agent Mode, and permission rules (in `auto` mode in `v1.5.14+`, reading outside-workspace files is already allowed by default, while creating or editing them still asks unless this setting is enabled or a `write_file` allow rule matches). Set to `off` by default for safety.

Note

`auto` mode is available in `v1.3.5+` on **macOS and Linux** and `v1.4.4+` on **Windows**, except for business and enterprise accounts. If `agentMode` is set to `auto` where `auto` isn’t available, the CLI starts in `default` mode. Starting in `v1.4.4`, if the sandbox isn’t available on your machine (for example, on Windows 10, earlier Windows 11 builds, or Linux hosts and some containers that block unprivileged user namespaces), Sandbox Mode has no effect, `/config` hides it along with `proceed-in-sandbox` and `auto`, and a saved `proceed-in-sandbox` behaves like `request-review`.

#### Display and rendering

Customize the visual experience of the TUI:

*   **Rendering Mode (`altScreenMode`)**: Controls how the TUI uses your terminal:
    *   `default` (**native terminal (inline)**): Renders the conversation inline in your terminal’s scrollback and opens full-screen views, such as the diff viewer, in the alternate screen.
    *   `always` (**no flickering (altscreen)**): Runs the whole TUI in the alternate screen, with its own scrollback, mouse-wheel scrolling, and scrollbar.
    *   `never` (`settings.json` only): Never uses the alternate screen, even for full-screen views.
*   **Color Scheme (`colorScheme`)**: Selects the visual theme: `terminal` (default; uses your terminal’s colors), `light`, `solarized light`, `colorblind-friendly light`, `dark`, `solarized dark`, `colorblind-friendly dark`, or `tokyo night`.
*   **Animation Speed (`runningLightSpeed`)**: Adjusts the speed of the progress indicator animation (`fast`, `medium` (default), `slow`, or `off`).
*   **Verbosity (`verbosity`)**: Controls how much of the agent’s work the conversation shows:
    *   `high`: Shows every tool call, command, and thought in full.
    *   `medium` (default): Groups related tool calls and thoughts into short summaries while keeping commands and responses visible.
    *   `low`: Shows only the agent’s responses and collapses tool activity into a token usage summary.
*   **Show Active Tasks (`hideActiveItems`)**: Shows active subagents and background tasks below the prompt box. On by default; turning it off saves `"hideActiveItems": true`.
*   **Copy on Select (`copyOnSelect`)**: In alt-screen mode, copies text to the clipboard when you release a mouse selection. On by default. When it’s off, the artifact viewer uses your terminal’s own text selection.

#### Editor and notifications

Configure integrations with your host environment:

*   **Editor (`editor`)**: The external editor the CLI opens for artifacts and files, and for composing prompts (Ctrl + G). Defaults to `auto`, which uses `$EDITOR` and, if it isn’t set, falls back to `vim` on macOS and Linux or to `edit` and then `notepad` on Windows. You can also choose `vim` or `emacs`, or enter another command with **other…**.
*   **Editor Mode (`editorMode`)**: The editing model used inside the CLI prompt itself. Defaults to `default` (flat text editing); set it to `vim` for modal editing. Refer to [Vim editor mode](/docs/cli/vim-editor-mode). This is independent of the `editor` setting above, which only selects an external program.
*   **Editor Mode › Insert First (`vimInsertFirst`)**: Appears when Editor Mode is `vim`. When enabled, the prompt starts in Insert mode and a bare Enter submits. Off by default.
*   **Notifications (`notifications`)**: When enabled (`on`), rings the terminal bell and shows a desktop notification when the agent needs your approval or an answer, or finishes its turn. Off by default.

#### Conversations

Control how follow-up messages are sent and how past conversations are listed:

*   **Queued Messages (`queuedMessages`)**: Controls what happens to a message you send while the agent is working. `queue` (default, **Queue**) holds it until the current turn ends, and `send-immediately` (**Send Immediately**) sends it into the current turn so the agent reads it after its current step finishes. Press Alt + M to send one message the other way.
*   **Conversation Picker Grouping (`pickerGrouping`)**: Controls how the [`/resume`](/docs/cli/commands/resume) picker lists conversations. `none` (default) shows one list, most recent first, and `grouped` groups conversations by workspace. Press Ctrl + F in the picker to switch views for that session only.

#### AI credits and feedback

Manage usage, tips, and telemetry:

*   **Use AI Credits (`useG1Credits`)**: When enabled (`on`), allows the CLI to use your AI credits for model requests after your plan’s quota runs out. Off by default. This option isn’t shown for business accounts.
*   **Enable Telemetry**: When enabled (`on`), the CLI collects usage data to help Google improve Antigravity. This choice is saved with your account instead of in `settings.json`, and it’s always off for business accounts.
*   **Show Tips (`showTips`)**: Toggles the display of helpful usage tips while the agent is generating responses. On by default.
*   **Show Feedback Survey (`showFeedbackSurvey`)**: Enables periodic brief surveys after task completions to help improve the experience. On by default.

### Settings available only in settings.json

The following keys don’t have a `/config` option. Add them to `settings.json` to change them:

*   **`clearScrollbackOnResize`** (boolean, default `true`): In inline rendering, clears your terminal’s scrollback when the CLI redraws the conversation, such as after you resize the window. Set to `false` to keep earlier terminal output.
*   **`disableSlashCommands`** (boolean, default `false`): In [headless mode](/docs/cli/headless) (`-p`), sends prompts that start with `/` to the model as typed instead of running them as slash commands or skills. Same as the `--disable-slash-commands` flag.
*   **`historySize`** (integer, default `2000`): Number of prompt history entries kept on disk. The CLI trims the history when it exits: `-1` keeps every entry, and `0` clears the history.
*   **`model`** (string, default `""`): The model you chose with `/model`, saved by its label. If that model is no longer available, the CLI uses the default model and shows a warning.
*   **`modelProvider`** (string, default `""`): Set to `"gemini"` to send model requests directly to the Gemini API with the key in `GEMINI_API_KEY`. Refer to [Using a Gemini API key](/docs/install#using-a-gemini-api-key).
*   **`trustedWorkspaces`** (string\[\], default `[]`): Folders you chose to trust when the CLI asked. The CLI adds entries for you.
*   **`useTerminalCursor`** (boolean, default `false`): Uses your terminal’s own cursor shape instead of a block cursor.

For the keys that take an object, such as `permissions`, refer to [Object settings](#object-settings).

### Object settings

These keys take a JSON object as their value.

#### `permissions`

Allow, ask, and deny rules for the agent’s tools. Each rule is an `action(target)` string, such as `command(git status)` or `read_url(github.com)`, with no space before the opening parenthesis. A deny rule takes precedence over an ask rule, and an ask rule takes precedence over an allow rule. The CLI ignores rules it can’t parse. For the supported actions and how targets match, refer to [Agent permissions](/docs/permissions?tab=cli).

```json
{
  "permissions": {
    "allow": ["command(git status)", "read_url(github.com)"],
    "ask": ["command(git push)"],
    "deny": ["write_file(.env)"]
  }
}
```

These are the rules in the **Global** scope of [`/permissions`](/docs/cli/commands/permissions). The CLI combines them with the rules in the **Project** and **Shared** scopes.

#### `statusLine` and `title`

Run your own script to draw the status line below the prompt box, or to set the terminal window title. Both keys take an object with these properties:

*   **`command`** (string): Shell command to run, through `sh -c` (`cmd /c` on Windows). It receives the session state as JSON on `stdin`. A leading `~` expands to your home directory.
*   **`type`** (string, default `"command"`): Optional. `"command"` is the only supported type.
*   **`enabled`** (boolean, default `true`): `false` stops running `command` but keeps it in `settings.json`. For `statusLine`, the built-in status line shows instead.
*   **`padding`** (integer, default `0`): `statusLine` only. Blank lines above the status line.
*   **`stack_with_default`** (boolean, default `false`): `statusLine` only. When `true`, shows your status line below the built-in one instead of replacing it.

Don’t set these keys to `true` or `false`. The CLI reads a boolean as `{"enabled": true}` or `{"enabled": false}` without a `command`, so no script runs. To turn a script off and keep it, set `"enabled": false` inside the object. For script examples and the JSON that scripts receive, refer to [Status line customization](/docs/cli/statusline) and [Terminal title customization](/docs/cli/title).

#### `sandboxProxy`

Sends network traffic from sandboxed terminal commands through your own HTTP proxy instead of the CLI’s built-in proxy. It applies only while the [terminal sandbox](/docs/sandbox?tab=cli) is on, and your proxy then has to enforce any `read_url` rules.

```json
{
  "sandboxProxy": {
    "http": {
      "address": "proxy.example.com:3128",
      "certFile": "/etc/ssl/certs/proxy-ca.pem"
    }
  }
}
```

Set `address` (the proxy’s `host:port`) together with `certFile` (the proxy’s CA certificate), and `username` together with `password` if your proxy needs them. If either pair is incomplete, the CLI ignores `sandboxProxy`.

#### `customModelsConfig` and `gcp`

*   **`customModelsConfig`**: Adds models to `/model` when you use a [Gemini API key](/docs/install#using-a-gemini-api-key). The CLI reads it only when `modelProvider` is `"gemini"` and `GEMINI_API_KEY` is set, and ignores it when you sign in with a Google Account. Each entry under `customModels` needs a `modelName` in the form `gemini-api://<base_url>/models/<model>`, and can set a `label` for `/model`.
*   **`gcp`**: Saved by the **Use a Google Cloud project** sign-in option: `project` is the project ID, and `location` is `global`, `us`, or `eu`. The CLI uses them to fill in the next sign-in, so you don’t need to edit them.

### Custom status lines and terminal titles

For advanced TUI environment integrations, you can toggle active metrics or deploy custom scripts to generate dynamic status bars and modify your terminal window titles:

*   **[Status line customization](/docs/cli/statusline)**: Learn how to manage the status indicator panel and construct custom formatted status line shell scripts.
*   **[Terminal title customization](/docs/cli/title)**: Learn how to toggle window title outputs and pipe live agent states into your window headers.

### Keybindings configuration

You can customize almost all keyboard shortcuts in the TUI by mapping keys to specific workspace commands.

#### Keybindings file location

Custom maps are stored alongside your primary settings profile:

```text
~/.gemini/antigravity-cli/keybindings.json
```

#### Format and customization

The JSON structure maps a single TUI command action to an array of hotkey sequences:

```json
{
  "cli.clear_screen": ["ctrl+l"],
  "prompt.insert_newline": ["shift+enter", "ctrl+j"],
  "edit.open_editor": ["ctrl+g"]
}
```

To completely disable a default hotkey, map its action to an empty array `[]`. If your JSON schema is malformed or invalid, the CLI falls back to system defaults for those specific actions and loads the remaining valid mappings.

Note

**Protected keys**: The system protects three navigation actions, which you can’t disable: `cli.exit` (Ctrl + D), `cli.escape` (Esc / Ctrl + C), and `cli.enter` (Enter).

#### Restoring defaults

To revert all keys back to system defaults, delete the keybindings profile:

```bash
rm ~/.gemini/antigravity-cli/keybindings.json
```

### Next steps

Now that you configured your environment, review security controls and extensibility options:

*   **[Permissions and sandbox](/docs/sandbox)**: Manage secure execution containment boundaries.
*   **[Plugins and skills](/docs/plugins)**: Create your own custom skills and import legacy plugins.
*   **[CLI reference](/docs/cli/reference)**: Access quick reference sheets listing all configuration options, commands, and default key maps.

## Antigravity IDE

Configure how the Antigravity agent interacts with your environment, executes commands, and secures your workspace.

### Command execution and file access

#### Terminal command auto execution

Controls how the agent executes generated shell commands:

*   **Request Review**: The agent always prompts for confirmation before executing any terminal command (except those explicitly added to your configurable allowlist).
*   **Always Proceed**: The agent executes commands automatically without prompting (except those explicitly added to your configurable denylist). High autonomy, high risk.

#### Agent non-workspace file access

Allows the agent to view and edit files outside active project folders:

*   By default, the agent only has access to the folders inside your project and the local app data directory `~/.gemini/antigravity-ide/` (which contains artifacts, knowledge items, and configuration files).
*   Enforcing this boundary protects your local sensitive data. Enable non-workspace access with caution.

### Strict mode

Strict mode provides enhanced security controls for the agent, allowing you to restrict its access to external resources and sensitive operations. When strict mode is enabled, several security measures are enforced to protect your environment.

#### Browser URL allowlist and denylist

In strict mode, the agent’s ability to interact with external websites is governed by the browser’s allowlist and denylist. This applies to:

*   **External Markdown images**: The agent only renders images from URLs that are allowed.
*   **Read URL tool**: The Read URL tool only auto-executes for allowed URLs.

#### Terminal, browser, and artifact review policies

Strict mode enforces the following behavior for terminal, browser, and artifact interactions:

*   **Terminal auto execution**: Set to “Request Review”. The agent always prompts for permission before executing any terminal command. The terminal allowlist is ignored when strict mode is enabled.
*   **Browser JavaScript execution**: Set to “Request Review”. The agent always prompts for permission before executing JavaScript in the browser.
*   **Artifact review**: Set to “Request Review”. The agent always prompts for confirmation before acting on plans laid out in artifacts.

#### File system access

Strict mode restricts the agent’s access to the file system to ensure it only interacts with authorized files:

*   **Respect .gitignore**: The agent respects `.gitignore` rules, preventing it from accessing ignored files.
*   **Workspace isolation**: Access to files outside the workspace is disabled. The agent can only view and edit files within the designated workspace.

### Terminal sandboxing

Sandboxing provides kernel-level isolation for terminal commands executed by the agent. When enabled, commands run in a restricted environment with limited file system and network access, protecting your system from unintended modifications.

Sandboxing is currently disabled by default, but this may change in future releases. It is supported on macOS and Linux. On macOS, it leverages Seatbelt (`sandbox-exec`), Apple’s kernel-level sandboxing mechanism. On Linux, it uses kernel namespaces for process isolation.

#### Enabling sandboxing

You can enable or disable sandboxing in Antigravity user settings. Toggle “Enable Terminal Sandbox” to turn sandboxing on or off. When enabled, you can also control network access separately using the “Sandbox Allow Network” toggle.

![Sandbox settings toggles](/assets/image/docs/sandbox-settings-toggle.png)

#### Restrictions

When sandboxing is enabled, the agent’s terminal commands are subject to the following restrictions:

*   **File system**: Commands can only write to your designated workspace directory and essential system locations. This prevents the agent from accidentally deleting or modifying files outside your project.
    
    ![File system operation blocked by sandbox](/assets/image/docs/sandbox-filesystem-denied.png)
    
*   **Network access**: Network connectivity can be independently controlled. Use the “Sandbox Allow Network” toggle in Antigravity user settings to allow or deny network access while maintaining file system restrictions.
    

Here’s an example of a command being blocked due to network restrictions:

![Sandbox network denial example](/assets/image/docs/sandbox-network-denied.png)

#### Interaction with strict mode

When strict mode is enabled, sandboxing is automatically activated with network access denied. This ensures maximum protection when operating in a strict environment.

![Sandbox settings in strict mode](/assets/image/docs/sandbox-secure-mode-settings.png)
