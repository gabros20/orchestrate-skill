<!-- source: https://antigravity.google/docs/changelog.md · scraped 2026-12-01 -->
# Changelog

Track new features, improvements, and bug fixes across Google Antigravity surfaces, including the Antigravity App, Antigravity CLI, the Antigravity SDK, and Antigravity IDE.

New versions roll out gradually and may take a few days to reach all users.

## Antigravity App

### [v2.37.0](/releases?tab=hub&version=2.37.0 "View release 2.37.0")

Latest

November 30, 2026

### Model selector upgrade prompts and drag-in links and conversations

This release adds plan upgrade prompts to the model selector and resolves links and conversations you drag into the message box. It includes 4 improvements and 7 fixes.

**Improvements:**

*   Updated the model selector to group models that are not included in your current plan under an upgrade prompt and show your current plan with an upgrade button in its footer. This appears only on plans that have an upgrade available.
*   Updated the View Usage panel in the model selector to highlight any quota with 20% or less remaining, and to show an upgrade option when a quota is running low on plans that have an upgrade available.
*   Updated dragged links in the message box to show their titles the same way pasted links do, and added support for dragging a conversation from the sidebar into the message box to mention it.
*   Stopped suggesting plugins on the home screen or offering to add them from chat when an organization administrator disables the Marketplace, and updated plugin suggestions in chat to explain why they are unavailable.

**Fixes:**

*   Fixed an issue where conversations with a very large number of artifact files could stall for several seconds before every turn.
*   Fixed an issue where pressing Send or Stop right after speaking quickly could cut the last word or two from your dictated prompt.
*   Fixed an issue where the agent's reply could stay hidden inside the collapsed Worked for section when an MCP App appeared at the end of the same turn.
*   Fixed an issue where some emoji and words in Persian, Urdu, Hindi, and Malayalam in your prompts were altered before they reached the agent.
*   Fixed an issue where an Always allow rule that your organization's administrator had blocked could be restored during a turn and approve an action without asking.
*   Fixed an issue where a plugin that needs sign-in showed no sign-in button and no explanation when its authorization link was missing. The plugin page now shows a notice with a Try again button.
*   Fixed an issue where the Swarm panel could get stuck on Reconnecting in long-running swarms with hundreds of members.

---

### [v2.36.0](/releases?tab=hub&version=2.36.0 "View release 2.36.0")

November 27, 2026

### Floating composer in maximized panels, Auto mode edits, and voice context

This release adds a floating composer with live status inside maximized side panels, expands Auto mode to approve safe file edits outside your current project, and carries spoken context from ended voice calls into local conversations. It includes 13 improvements and 26 fixes.

**Improvements:**

*   Added a floating composer pill at the bottom of maximized side panels with a live status bar showing agent progress, unread replies, and saved drafts; expand it to send follow-ups or start dictation without leaving the maximized view.
*   Expanded Auto mode to automatically approve safe file edits in other version-controlled repositories and non-replacing file additions outside your current project without prompting for confirmation.
*   Carried spoken context from live voice calls that end before handoff into the local conversation so the agent remembers what you discussed.
*   Added discovery for custom skills stored in `~/.agents/skills`, with skills in `~/.gemini` taking precedence if two skills share the same name.
*   Kept disabled plugin and Marketplace controls visible in Customizations as grayed-out options with an explanation tooltip when an organization administrator turns them off, while built-in plugins continue to work.
*   Enabled authorizing cloud automations for remote agents directly from the desktop app using a Google sign-in prompt that opens in your system browser.
*   Organized app logo menu actions on Windows and Linux into dedicated File and Zoom submenus.
*   Updated the Installed tab in Customizations to display up to 16 plugins initially and reveal all remaining installed plugins at once when you select See more.
*   Rendered LaTeX mathematical equations in subagent replies inside the main conversation thread instead of displaying raw TeX markup.
*   Requested offline access during OAuth sign-in for MCP servers that support it, allowing refresh tokens to be issued automatically and reducing repeated sign-in prompts.
*   Added a dashed circle icon alongside strikethrough text for skipped steps in task checklists so they stand out clearly from pending steps.
*   Displayed a standalone info icon with a hover tooltip for models with descriptions in the model selector even when they do not have a status badge.
*   Reduced disk reads and memory usage when updating conversation summaries during active turns.

**Fixes:**

*   Fixed an issue where typing `localhost` or a local port into the built-in browser address bar defaulted to HTTPS and failed to load local HTTP development servers.
*   Fixed an issue where the default Open Keyboard Shortcuts binding did not work on macOS by changing it to `Option+Cmd+/` and removing the unreachable `?` shortcut.
*   Fixed an issue where selecting the same model for both Orchestrator planner and executor fell back to a different default model instead of running as a single agent on the chosen model.
*   Fixed an issue where selecting System default as your microphone could open a previously used physical microphone instead of following your operating system's default input device.
*   Fixed an issue where LaTeX equations containing `\label` commands failed to render and displayed an error banner.
*   Fixed an issue where unformatted shell variables in chat messages were mistakenly rendered as LaTeX math.
*   Fixed an issue where copying text from raw markdown and code viewers collapsed blank lines.
*   Fixed an issue where an empty organization prepaid wallet was misreported as a temporary model quota limit with retry prompts instead of showing a clear notice.
*   Fixed an issue where attaching a truncated or corrupt image could cause subsequent turns in the conversation to fail repeatedly.
*   Fixed an issue where long-running turns could fail with an authentication error when an OAuth token expired mid-session by preserving early token refresh and retrying once on expired credentials.
*   Fixed an issue where, on Windows, installed plugins were not found when the active project lived on a different drive than your `.gemini` directory.
*   Fixed an issue where failed plugin or skill actions showed error messages across other Customizations pages without a dismiss button and rendered in plain gray text.
*   Fixed an issue where hovering over a running conversation in the sidebar showed a Stop button instead of the Archive action, and restored hover Archive on sidebar conversations outside Inbox Mode.
*   Fixed an issue where an unsent message draft deleted in one tab or window could reappear when switching or closing another open tab.
*   Fixed an issue where sending an immediate follow-up or using Send Now behind an in-flight message could fail to cancel the active generation.
*   Fixed an issue where closing a maximized side panel or resizing the window could leave the conversation area blank.
*   Fixed an issue where Enterprise accounts saw an empty agent selector and could not open the in-app Give Feedback screen from the command palette.
*   Fixed an issue where allowing non-project file access under legacy permissions could bypass protections on sensitive configuration files.
*   Fixed an issue where typing quickly in the Add MCP Server search box could display stale results from an earlier query or clear the loading spinner early.
*   Fixed an issue where interrupted remote agent turns did not display an error card with a retry button.
*   Fixed an issue where Markdown tables repeatedly re-measured their columns during sidebar resize animations.
*   Fixed an issue where the collapsed Update Available icon in narrow windows had no tooltip on hover or keyboard focus.
*   Fixed an issue where the empty middle area of the New Conversation title bar could not be dragged to move the window.
*   Fixed an issue where opening a deep link to a specific setting failed to scroll to and highlight that row.
*   Fixed an issue where switching between conversations caused the conversation navigator rail to briefly flash.
*   Fixed an issue where dismissed onboarding suggestions containing commas could reappear after reloading the app.

---

### [v2.35.2](/releases?tab=hub&version=2.35.2 "View release 2.35.2")

November 25, 2026

### Switch models while a turn is running

This release lets you change the selected model while a conversation turn is running, with a tooltip clarifying when the change takes effect. It includes 1 fix.

**Fixes:**

*   Fixed an issue where the model selector was locked while a turn was running, preventing you from switching models before sending a /btw side question or follow-up message. The selector now stays interactive with a tooltip noting when the change takes effect.

---

### [v2.35.1](/releases?tab=hub&version=2.35.1 "View release 2.35.1")

November 24, 2026

### Resume conversations after restart, auto-opening plugin panels, and compressed diagnostic uploads

This release automatically resumes active conversations after an app restart or update, opens plugin panel links directly in the side panel, and compresses background diagnostic uploads to reduce upload bandwidth while capping upload batch sizes. It includes 2 improvements and 1 fix.

**Improvements:**

*   Added automatic resumption on startup for active conversations interrupted by an app restart or update.
*   Updated plugin panel links in live agent replies to open their view automatically in the side panel.

**Fixes:**

*   Fixed an issue where background diagnostic uploads were sent uncompressed and without a batch size limit, using more upload bandwidth than necessary and causing oversized batches to fail.

---

### [v2.35.0](/releases?tab=hub&version=2.35.0 "View release 2.35.0")

November 23, 2026

### Unlimited conversation history, Conversation Management API, and HTML artifact search

This release keeps your local conversation history unlimited by default, offers a conversation management API for agents to create and manage Antigravity conversations, and adds Cmd+F search inside full-page HTML artifacts. It includes 20 improvements and 19 fixes.

**Improvements:**

*   Antigravity now keeps your local conversation history unlimited by default instead of pruning older conversations after 500.
*   Agents, scripts, plugins, and automations can now use the built-in Conversation Management API and conversations skill to create, list, inspect, rename, pin, star, archive, tag, group, and delete local Antigravity conversations.
*   The message box now places the Environment selector ahead of Project and Branch, putting SSH Host directly in the environment menu and scoping project lists with cloning submenus when remote agents are enabled.
*   Auto permission mode now approves file reads outside your current project automatically while keeping sensitive configuration directories protected.
*   Permission prompts for writing files outside your project now suggest directory scopes instead of single files, and bold target paths and patterns for faster scanning.
*   You can now search inside full-page HTML artifacts with Cmd+F (Ctrl+F on Windows and Linux), complete with match highlighting and navigation.
*   Markdown and plain-text file tabs now include a per-tab RTL text direction toggle in the header for reading RTL prose without flipping code blocks or other open tabs.
*   Opening large swarms in the Swarm board is now much faster with on-demand message paging, incremental board updates, and reduced background polling while hidden.
*   ClickUp, Midpage Legal Research, and Descrybe Legal Engine partner plugins are now available in the Marketplace.
*   Updated the official Gemini API Marketplace plugin to v2.8.0 with Gemini 4 Neon usage and migration guidance.
*   The queued messages card now names any active background tasks or subagents holding delivery after a turn ends, so you can see why a message is waiting or choose Send Now.
*   Consecutive parallel subagent launches now collapse into a single expandable row, and adjacent Worked for sections with no intervening output merge automatically.
*   The model and permissions selectors in the message box now lock with explanatory tooltips while a turn is running so changes are not mistaken as taking effect mid-turn.
*   Default Orchestrator and Executor models in Settings > Models now start at High thinking effort when available instead of the highest available effort level.
*   Selecting a side-question match in conversation search now opens both the parent conversation and its side-question tab directly.
*   The Installed tab in Customizations now starts non-plugin sections collapsed until you search, plugin detail pages show an Added badge once installed, and chat plugin cards display install errors inline.
*   Running conversations now include Archive right below Stop in sidebar and history menus.
*   The Open IDE header button is now borderless to match adjacent controls, and on Windows and Linux the menu bar uses a slimmer layout with muted labels and a muted app icon.
*   The Other License auto-assign screen now suggests your discoverable Google Cloud projects in a searchable dropdown during onboarding and in Settings.
*   Unbound the default Cmd+U (Ctrl+U on Windows and Linux) shortcut for Automations; you can still assign a custom shortcut in Settings > Shortcuts.

**Fixes:**

*   Fixed an issue where comments added on code artifacts did not appear in the Review button counter, sidebar badges, or combined review submissions.
*   Fixed an issue where pressing Stop right after sending a follow-up could drop the message instead of returning it to the message box.
*   Fixed an issue where using Send Now on a queued message could overwrite draft text in the message box or lose keyboard focus, and kept queue collapse state scoped per conversation.
*   Fixed an issue where sending a follow-up to an idle conversation could briefly flash a pending send card, and where a message waiting to send during a running turn could appear below the working indicator.
*   Fixed an issue where splitting a terminal in the side panel reloaded the pane and lost its scroll position and keyboard focus.
*   Fixed an issue where selecting a quote pill inside a side-question tab did not scroll the parent conversation to the quoted passage, and where closed side-question tabs were not restored when navigating back to them.
*   Fixed an issue where reconnecting to a conversation wiped edits made inside an open permission prompt.
*   Fixed an issue where approving a permission or question prompt could cause the conversation to jump.
*   Fixed an issue where shell commands containing dollar signs inside agent question cards rendered as math formulas.
*   Fixed an issue where single-line command and file pills could misalign their first letter by one pixel at fractional display zoom levels.
*   Fixed an issue where Fill conversation width left extra left padding in single-turn conversations and narrow views where the navigator rail is hidden.
*   Fixed an issue where focus rings around the Google Cloud project field and license cards were cut off during license selection.
*   Fixed an issue where closing media previews or the voice picker could move keyboard focus to the wrong control instead of returning to the button that opened it.
*   Fixed an issue where installed plugins disappeared from Customizations when disabled by an organization policy instead of showing as blocked and removable.
*   Fixed an issue where failed skill, rule, or agent loads in Project Customizations appeared as an empty list instead of displaying an error.
*   Fixed an issue where a Marketplace plugin card could briefly revert from a spinner back to the Add button after installation before showing the installed menu.
*   Fixed an issue where file tools or sandboxed commands could access internal session connection files, and where Auto mode safety checks inspected commands from the wrong working directory.
*   Fixed an issue where enterprise sign-in could save a token with stale project or license metadata, and where cached account status did not refresh right away after access was revoked.
*   Fixed an issue where the desktop app repeatedly polled unavailable remote Git status and retried permanent permission or request errors instead of stopping or backing off.

---

### [v2.34.0](/releases?tab=hub&version=2.34.0 "View release 2.34.0")

November 20, 2026

### Gemini 4 Neon, MCP Apps, and more

This release brings MCP App support and Gemini 4 Neon to eligible paid consumer plans. It includes 15 improvements and 24 fixes.

**Improvements:**

*   Gemini 4 Neon and Orchestrator (Neon) are now available for eligible paid consumer plans, and Gemini 4 Neon is available with Gemini API keys and Application Default Credentials. Enterprise and Application Default Credentials accounts also now support the Orchestrator.
*   You can now choose whether Enter or Ctrl+Enter (Cmd+Enter on macOS) sends messages under Settings > General > Input Box.
*   You can now start a side question directly from selected output in the integrated terminal using Cmd+E (Ctrl+E on Windows and Linux) or the selection popup.
*   Diff views now use a single-column line-number gutter with color-coded change strips, giving code more horizontal room before wrapping.
*   You can now drag conversation tabs from the side panel directly into the message box to reference them in a prompt.
*   URLs typed or pasted into the message box are now automatically formatted as interactive links.
*   Selecting a skill pill in a conversation now opens its skill definition file in the side panel.
*   The Antigravity Dock icon now adapts to Dark Mode and tinted icon styles on macOS 26 and later.
*   Added Clerk, Docusign, and TestMu AI partner plugins to the Marketplace.
*   The Installed tab in Customizations now shows the first two bundles above a See more toggle so your plugins stay near the top.
*   Sign out buttons for plugin accounts and plugin MCP servers now show a loading indicator while sign-out finishes.
*   The model selector effort submenu now includes a Thinking effort header with a tooltip explaining latency and quota tradeoffs.
*   Improved Git status refresh speed in large repositories by reusing recent status checks and limiting diffs to changed files.
*   Notifications now skip the banner and sound when you are already viewing the conversation that finished or asked for input.
*   Your reading position now stays anchored after approving a command prompt instead of jumping when the approval card collapses.

**Fixes:**

*   Fixed an issue where closing Antigravity on Windows while an update was staged could corrupt the installation, and ensured background processes shut down before installing updates.
*   Fixed an issue where maximizing, restoring, or entering full screen on Linux could leave window content sized incorrectly and cut off the bottom of the sidebar.
*   Fixed an issue where overflowing tabs in the side panel on macOS could make the window title bar undraggable.
*   Fixed an issue where desktop Antigravity sessions missing a required authentication scope were not signed out when idle so you could sign back in with the required permissions.
*   Fixed an issue where a transient background status poll error could clear your loaded account state and display No Model Selected.
*   Fixed an issue where scrolling up past the top of a long agent response could bounce the view back down.
*   Fixed an issue where a failed step update or subagent wakeup could cause the turn step checklist to flash or disappear.
*   Fixed an issue where canceled agent responses kept animating indefinitely and retried stream errors could show discarded partial text.
*   Fixed an issue where streamed Chinese, Japanese, and other spaceless-script text appeared in abrupt chunks instead of fading in word by word.
*   Fixed an issue where plugins whose manifest file started with a UTF-8 byte order mark installed without error but failed to load.
*   Fixed an issue where skills without a name field in their frontmatter could collide with each other instead of taking their folder name.
*   Fixed an issue where number or arrow keys could select disabled options in permission and question prompts.
*   Fixed an issue where exiting an IME composition without a standard end event could cause follow-up keystrokes in the message box to be ignored.
*   Fixed an issue where selecting a quote chip did not scroll to the quoted message in longer paginated conversations.
*   Fixed an issue where a fade gradient in the title bar painted over the overview button even when the side panel was closed.
*   Fixed an issue where the focus outline around the search bar in Settings > Shortcuts was cut off on the sides.
*   Fixed an issue where the Learn more link in the Google Cloud project picker pointed to a broken page.
*   Fixed an issue where newly opened file and artifact tabs showed their inner sidebar expanded by default.
*   Fixed an issue where Settings > General could show an empty Advanced Settings toggle when no nested options were visible.
*   Fixed an issue where stopping voice dictation immediately after starting it could leave the microphone active.
*   Fixed an issue where network paths in project customization files on Windows could be probed instead of rejected immediately.
*   Fixed an issue where loading older messages in long conversations showed no loading indicator or error feedback.
*   Fixed an issue where Trello and Zoho Books plugin icons appeared tiny or low-contrast in dark themes.
*   Fixed an issue where window minimize, maximize, and close icons on Windows and Linux rendered brighter than adjacent header icons.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

### [v2.33.0](/releases?tab=hub&version=2.33.0 "View release 2.33.0")

November 17, 2026

### Connect over SSH and GitHub pull request integration

This release adds SSH host connections for running projects and agents on remote Linux machines, along with live GitHub pull request status pills, hover cards, and an Overview Pull Requests section. It also brings in-page Cmd/Ctrl+F search to the built-in browser and opens /swarm and UI plugin panels to business and enterprise accounts. It includes 16 improvements and 21 fixes.

**Improvements:**

*   You can now connect the Antigravity App to a remote 64-bit Linux machine over SSH from the sidebar, the project menu (SSH Host...), or the command palette (Connect to SSH Host...). Antigravity installs its remote server automatically over OpenSSH using your ~/.ssh/config so projects, Git worktrees, agents, and terminals run on the host and keep working even after you close the window.
*   GitHub pull request links in chat and URL artifact cards now render as live status pills with hover cards, alongside a new Pull Requests section in the Overview panel and an optional conversation sidebar indicator.
*   Finished /btw side-question answers now include an Insert into main conversation action, and you can start a side question from selected subagent text or promote a subagent tab to Full View when running /btw.
*   You can now search within pages in the built-in browser with Cmd/Ctrl+F from either the browser toolbar or the page itself, while web apps with their own search keep handling the shortcut.
*   You can now choose the Nord dark theme and matching syntax palette in Settings > Appearance.
*   Added syntax highlighting for R and R Markdown (.R, .Rmd, .Rprofile, .Renviron, and NAMESPACE), including YAML frontmatter and inline or fenced R code chunks.
*   Business and enterprise accounts can now use /swarm and open UI plugin panels from the side panel, Overview, New Tab, and title bar when allowed by organization admin settings.
*   Added Cloudflare, Grafana Cloud, SonarQube, incident.io, Better Stack, Tavily, and Levels.fyi to the partner plugin marketplace, and updated the Gemini API plugin and 15 partner plugins.
*   You can now open and play audio and video files up to 200 MB in the side panel instead of hitting a 20 MB limit, and attach .amr voice recordings in Gemini conversations.
*   Text-heavy and dense PDFs now open and scroll faster in the side panel by deferring text-layer rendering, with a toolbar toggle to turn text selection on for very large documents.
*   Settings > Shortcuts now lists additional navigation, conversation, and layout shortcuts for customization and stops showing false conflict warnings for inactive bindings.
*   Messages sent immediately while the agent is working now appear as sent without pulsing and keep the turn above them steady on delivery. Agent response actions are now left-aligned below the status line, and a single running subagent opens from the status line in one step.
*   Improved performance when switching conversations, typing in long chats, scrolling large file diffs in Review, reverting turns, and playing the welcome intro.
*   Selected conversations now have stronger contrast in light themes, disabled Download and Export actions stay visible with a reason when a file cannot load, and shell commands run in the first listed project folder.
*   Device management policies in admin\_settings.json can now lock sign-in and project settings, enforce permission ceilings, disable remote control, and restrict plugins or marketplace access.
*   If you use remote agents, editing env-setup.sh now shows Saved setup routine with an Open in settings link, project setup scripts are labeled Environment, and multiple open windows share a single cloud polling loop.

**Fixes:**

*   Fixed an issue where the Continue button on the Terms of Service dialog could be pushed off screen in shorter windows and where the Creating a Project tip overlapped the welcome dialog on first launch.
*   Fixed an issue where opening Antigravity offline or hitting a temporary network failure signed you out instead of keeping your saved session.
*   Fixed an issue where macOS could repeatedly show Keychain Not Found dialogs every hour after a keychain write failed.
*   Fixed an issue where Workforce Identity Federation (SSO) accounts had to re-enter their sign-in configuration after token expiry or an app restart.
*   Fixed an issue where refreshing models or restarting after an enterprise license was revoked left the model selector empty instead of reopening subscription selection, and where top-tier Google AI plans still showed Upgrade links.
*   Fixed an issue where, on Windows, timed-out Git status checks could leave background git.exe processes running and consuming gigabytes of memory.
*   Fixed an issue where, on Windows, custom agent, rule, and hooks.json files saved with a UTF-8 byte order mark were ignored, command hooks with quoted paths failed, and multi-line scheduled automation prompts were truncated to the first line.
*   Fixed an issue where attaching an empty text, Markdown, JSON, or HTML file caused that turn and every later message in the conversation to fail.
*   Fixed an issue where sent voice memos and audio attachments showed 0:00 without playing, and where removing an audio attachment in the composer transferred its playback state to the next recording.
*   Fixed an issue where dragging a file onto the edge padding of the message box failed with an editor error, and where moving up to another choice in a single-select question card erased your custom Other answer.
*   Fixed an issue where @ and / menus in a split-view new-conversation pane were cut off at the top edge, and where pressing Ctrl+D on Windows or Linux split the pane instead of canceling an active turn or prompt.
*   Fixed an issue where switching between View File and View Diff could leave the diff pane blank, where files over 500 KB showed a false trailing change, and where resizing the side panel briefly shifted Markdown scroll position.
*   Fixed an issue where custom file viewers from plugins and MCP apps still showed non-working Preview, Raw, Word Wrap, and Export as PDF controls in the side panel.
*   Fixed an issue where built-in browser approval prompts from the browser agent timed out after 60 seconds while you were away, where Comment and Quote missed text in same-origin iframes, and where the desktop app opened a local debug port on startup.
*   Fixed an issue where remote MCP servers using OAuth signed you out after an hour when tokens refreshed, where configured MCP headers were sent across cross-origin redirects, and where OAuth sign-in callbacks failed on IPv6-only machines.
*   Fixed an issue where empty internal plugin projects appeared in project pickers, where Create with Prompt on the Automations page could target a remote project instead of This Computer, and where /learn appended past rule file size limits.
*   Fixed an issue where Mark all as read failed if an older conversation file was missing on disk, where files opened in the side panel were missing from Recent Files, and where renaming a conversation in the sidebar lost keyboard focus.
*   Fixed an issue where long reasoning turns timed out after five minutes of thinking, where stale pooled network connections failed retries, and where a corrupt queued message file could block later messages in a conversation.
*   Fixed an issue where unanswered microphone permission prompts in Voice mode waited indefinitely instead of timing out with a retryable error.
*   Fixed an issue where organization file-access policies reset Always Proceed terminal settings on admin-managed accounts, and where hooks or wildcard rules could bypass enforced command or outside-project file review.
*   Fixed an issue where, in remote conversations, post-clone setup scripts left the status stuck on Cloning repositories or Copying files instead of showing Setting up environment.

---

### [v2.32.2](/releases?tab=hub&version=2.32.2 "View release 2.32.2")

November 16, 2026

### Multi-turn /btw side-question tabs and diagnostic logging fix

This release brings multi-turn /btw side-question tabs with read-only tool access to the Antigravity App and fixes an issue that could truncate diagnostic logs. It includes 1 improvement and 1 fix.

**Improvements:**

*   Side questions (/btw) now open in a dedicated Side Question tab in the side panel where you can ask multi-turn follow-up questions and let the agent read files, search your workspace, and run read-only commands without interrupting the main conversation.

**Fixes:**

*   Fixed an issue that could truncate diagnostic logs.

---

### [v2.32.1](/releases?tab=hub&version=2.32.1 "View release 2.32.1")

November 13, 2026

### Gemini 4 Hydrogen when you sign in with Google Cloud credentials

This release adds Gemini 4 Hydrogen to the model selector when you sign in with Google Cloud application default credentials.

**Improvements:**

*   When you sign in with Google Cloud application default credentials, you can now choose Gemini 4 Hydrogen at low, medium, or high thinking levels in the model selector.

---

### [v2.32.0](/releases?tab=hub&version=2.32.0 "View release 2.32.0")

November 13, 2026

### Dynamic Workflows and new themes

This release adds Dynamic Workflows, letting agents orchestrate parallel subagents and multi-step tasks in Python using the runtime bundled with the app. It also introduces Everforest Light and Dark themes, prompt navigation shortcuts, and stronger protections for agent-controlled browser tabs. It includes 11 improvements and 13 fixes.

**Improvements:**

*   You can now use Dynamic Workflows to orchestrate parallel subagents and multi-step tasks in Python using the Python runtime bundled with the app.
*   You can now choose Everforest Light and Everforest Dark in theme settings for warm, lower-contrast reading and editing.
*   You can now jump between previous and next prompts in a conversation using keyboard shortcuts from the composer or reading view, or customize them in Settings.
*   You can now bind an optional Submit Prompt shortcut in Settings > Shortcuts to send dictated or drafted prompts without pressing Enter.
*   You can now copy a sign-in link or paste a one-time authorization code during sign-in when an automatic browser redirect does not complete.
*   The model selector menu now expands to fit available screen height and displays a Refresh button whenever models fail to load.
*   Agent-controlled browser tabs now notify the agent and show a blocked status in the download drawer when a download is rejected for its file type.
*   Cross-site frames inside agent-controlled browser tabs now load signed out, and stay hidden from the agent's screenshots and page snapshots unless explicitly allowed and targeted.
*   Installed plugin cards and detail headers now display MCP server startup errors when a connection fails to start.
*   Permission menus now explain when Default and Auto modes are hidden because terminal sandboxing is unavailable on the host.
*   If you use remote agents, you can now clone Cloud GitHub repositories locally from the workspace picker and sign in to pull request links directly from the app.

**Fixes:**

*   Fixed an issue where some websites blocked the built-in browser because its user agent exposed an Electron token.
*   Fixed an issue where quitting the desktop app could leave background processes running and where temporary file locks could prevent settings from saving.
*   Fixed an issue where full-page plugin views turned blank or broke open tabs after restarting or updating a plugin.
*   Fixed an issue where selecting the Sign in to Google Drive mention suggestion did not start sign-in.
*   Fixed an issue where the Pin Conversation keyboard shortcut conflicted with Chrome tab groups on Linux and could not be rebound in Settings.
*   Fixed an issue where filtering by Automations in the sidebar could hide plugin conversations.
*   Fixed an issue where editing a queued message, reverting a conversation step, or restoring a draft flattened lists and dropped link pills.
*   Fixed an issue where scrolling up through long conversations could stall or lose your place by loading smaller history pages earlier.
*   Fixed an issue where bold Chinese, Japanese, and Korean text rendered at regular weight under the default font.
*   Fixed an issue where opening a file from the Open File menu opened as a temporary preview tab that got replaced by the next file.
*   Fixed an issue where reverting a conversation caused the last response toolbar and cards to briefly flicker away.
*   Fixed an issue where long lines of hyphens in text could freeze accessibility announcements.
*   Fixed an issue where the Saved confirmation for project shell setup scripts disappeared immediately after saving.

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

### [v2.31.2](/releases?tab=hub&version=2.31.2 "View release 2.31.2")

November 11, 2026

### Gemini 4 Carbon when you sign in with Google Cloud credentials

This release adds Gemini 4 Carbon to the model selector when you sign in with Google Cloud application default credentials.

**Improvements:**

*   When you sign in with Google Cloud application default credentials, you can now choose Gemini 4 Carbon at low, medium, or high thinking levels in the model selector.

---

### [v2.31.1](/releases?tab=hub&version=2.31.1 "View release 2.31.1")

November 11, 2026

### Gemini Enterprise sign-in fix on Windows

This release fixes Gemini Enterprise sign-in on Windows for Workforce Identity Federation accounts, which could lose the selected license and fail requests.

**Fixes:**

*   Fixed an issue where, on Windows, signing in to Gemini Enterprise with a Workforce Identity Federation account could drop the license you selected, switch your plan to Agent Platform, and make requests fail with permission errors.

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v2.31.0](/releases?tab=hub&version=2.31.0 "View release 2.31.0")

November 9, 2026

### /swarm, Font size setting, split-view plugins, and browser download approvals

This release adds a font size setting, lets you open plugin views next to a conversation in split view, and asks for your approval before the browser agent downloads a file. It also brings call summaries to voice mode and Google Cloud project autocomplete to Pay-As-You-Go setup. It includes 10 improvements and 18 fixes.

**Improvements:**

*   You can now use /swarm to coordinate multiple subagents over a message board to complete long-horizon tasks.
*   You can now change the interface font size to 12, 14, or 16 pixels in Settings > Appearance. The code preview in each theme card is now collapsible.
*   Full-page plugin views can now share a split view with a conversation, so opening a conversation from a plugin no longer navigates away from it. The window title bar, including the update button, now stays visible on full-page plugin views.
*   When the browser agent tries to download a file, the download now pauses until you approve it.
*   Pages controlled by the browser agent can no longer lock your mouse pointer or keyboard.
*   When a voice call ends, its transcript card now shows a short summary of the call. Answers you speak during a multi-question prompt now move the question card forward, and answering on the card tells voice mode to skip to the next question.
*   Pay-As-You-Go setup and license switching in Settings now suggest your Google Cloud projects as you type instead of requiring you to enter the project ID by hand.
*   Installing a plugin or skill from a plugin card in the agent's latest reply now resumes the conversation automatically.
*   If you use remote agents, creating a project now offers a This Computer or Remote choice in one wizard instead of a separate New Remote Project item.
*   You can now scroll the conversation and side panels line by line with the Up and Down arrow keys.

**Fixes:**

*   Fixed an issue where sign-in could get stuck on Signing in... for some personal accounts.
*   Fixed an issue where conversations from a project whose settings file was missing disappeared from the sidebar when it was grouped by project.
*   Fixed an issue where content loading above the visible area made your reading position jump while you were scrolled up in a conversation.
*   Fixed an issue where, with Always Proceed set for artifact reviews, an artifact that asked for feedback hid its Proceed button and left the agent waiting.
*   Fixed an issue where voice mode kept failing for up to two minutes after one failed connection attempt.
*   Fixed an issue where file and artifact previews in the side panel could show stale contents after the file changed.
*   Fixed an issue where switching tabs in the side panel lost each tab's scroll position.
*   Fixed an issue where plugin panels showed blank in pinned side panel tabs, covered the edges of the side panel, or stayed on screen over a maximized side panel.
*   Fixed an issue where a plugin's context providers were missing after you added it from its full-page details screen.
*   Fixed an issue where a plugin that declared extra fields in its manifest lost all of its context providers.
*   Fixed an issue where plugin panels could not play sound until you interacted with them.
*   Fixed an issue where conversation titles sometimes guessed what an abbreviation in your first message stood for instead of keeping it as written.
*   Fixed an issue where opening a PDF larger than the display limit showed a second, raw error under the message saying the file is too large.
*   Fixed an issue where network error messages showed an internal service address instead of a plain explanation.
*   Fixed an issue where requests failed when a thinking model took more than a minute to start responding.
*   Fixed an issue where a model your Google Cloud project cannot access returned a raw error instead of a message explaining the access problem.
*   Fixed an issue where a custom model gateway failed when its base URL ended in /v1beta, or reported an empty response when a thinking model returned only reasoning before its answer.
*   Fixed an issue where messages displayed as chat bubbles were cut off sharply at the top of the conversation instead of fading out.

---

### [v2.30.0](/releases?tab=hub&version=2.30.0 "View release 2.30.0")

November 9, 2026

### Knowledge Work interface and a setup tailored to your work

This release adds a Knowledge Work layout with a simpler interface for research, writing, and everyday tasks. When you first sign in, Antigravity now asks what kind of work you do and suggests ways to start. Voice mode and remote agents have also finished rolling out. It includes 27 improvements and 25 fixes.

**Improvements:**

*   You can now switch to a simpler Knowledge Work layout for research, writing, and everyday tasks in Settings > General > Interface Layout, except on business and enterprise accounts. It hides code changes and developer tools, folds the agent's progress updates into one line, and describes commands in plain language.
*   When you first sign in, Antigravity now asks what best describes your work, such as Software Engineering, Knowledge Work, Data & Analytics, Science, or Design, and sets up a matching layout. Home then suggests ways to start, and selecting one adds any plugin it needs and fills in the prompt.
*   Voice mode has finished rolling out and is now available to everyone except business and enterprise accounts.
*   Remote agents have finished rolling out to Google AI Ultra subscribers and to Google AI Pro subscribers on a paid plan. The GitHub repository picker for cloud projects also has a new Configure on GitHub link for giving Antigravity access to more of your repositories.
*   Antigravity can now bring over your MCP servers, skills, custom commands, subagents, and instruction files from coding agents such as Claude Code, Codex, and Cursor into a plugin you own. Ask the agent to import your setup to get started.
*   The sidebar and title bar now share one background, and your conversation and side panel sit on it as a card with rounded corners, including in split view.
*   Your messages now appear as chat bubbles on the right side of the conversation.
*   You can now write bulleted and numbered lists in the message box by starting a line with a dash or "1." and a space, using Shift+Enter for the next item and Tab to indent. Lists keep their formatting when you copy and paste them.
*   Tables in responses now fit the width of the conversation instead of scrolling sideways.
*   The permission preset you pick in the message box now applies only to that conversation, so changing it no longer affects your other conversations. This doesn't apply to business and enterprise accounts.
*   The Auto permission preset is no longer marked Preview, and business accounts without admin controls now get it too, along with the updated permissions system that other accounts already use and a notice that explains the change. Accounts with admin controls keep their current permissions.
*   When links open in the built-in browser, holding Cmd (Ctrl on Windows and Linux) while selecting a link, or using the middle mouse button, now opens it in a background tab. Hold Shift to open it in your default browser.
*   The built-in browser now warns you with a "Your connection is not private" page when a site's security certificate has a problem, and you can clear a site's cookies and data from the site information menu in the address bar.
*   Websites in the built-in browser can now connect to USB, serial, and other hardware devices. When a site asks, pick a device from the list under the address bar and select Connect.
*   Built-in browser settings now have their own Browser page in Settings.
*   Comment and Quote for text you select in the built-in browser are now in the page's right-click menu, so a button no longer pops up over the page each time you select text. They also work on more websites.
*   When Voice mode can't use your microphone, it now tells you why, such as no microphone found or access turned off in your system settings, and on macOS and Windows it links to the privacy settings. If your microphone goes silent during a call, it tries to reconnect and offers a Reconnect button.
*   Notices that a background task finished or that a subagent sent a message now appear inside the turn's Worked for section, so conversations stay compact.
*   When two files open in the side panel share a name, their tabs now also show the folder, and background task tabs show a short summary instead of the raw command.
*   Files, artifacts, and folders open in the side panel now have a Refresh button that reloads their latest contents.
*   Added and removed lines in code changes use new colors that keep syntax highlighting readable, and fully added or removed lines now stand out from lines that changed only in part.
*   Plugins you mention with @ in a message now show their logo, and you can hover over one to see its description.
*   A plugin's Accounts tab now appears sooner and shows why signing in failed, for example when you denied access in your browser. Plugin accounts aren't available for business and enterprise accounts.
*   If an MCP server can't start because its command isn't installed, Antigravity now tells you which command is missing and how to fix it.
*   When you type or paste the exact path of a file or folder in your project after @, it now appears first in the Files list.
*   The terms you see when you first sign in have new wording and now let you sign up for news and tips by email. Business and enterprise accounts see the same terms as before.
*   Improved performance of the conversation sidebar and of the app when you have many conversations. Switching to a conversation with many artifacts is faster, and Antigravity finishes starting up sooner.

**Fixes:**

*   Fixed an issue where signing in to a Google account in the built-in browser with a passkey on your phone, by scanning a QR code, failed with a message about Bluetooth.
*   Fixed an issue where a built-in browser tab that failed to load while in the background showed a blank page instead of an error page when you switched back to it.
*   Fixed an issue where the built-in browser's Download Location setting didn't show your computer's actual Downloads folder, for example on Windows, when you hadn't picked one.
*   Fixed an issue where built-in browser tabs showed a generic globe instead of the site's icon for some sites, such as python.org, and for pages on your local network.
*   Fixed an issue where Voice mode looked unresponsive while your microphone started, and replayed its start sound each time a call reconnected.
*   Fixed an issue where voice dictation could drop the last words you said when you stopped recording, and where Chinese and Japanese dictation briefly showed spaces between characters.
*   Fixed an issue where, in cloud conversations, scrolling up in a long conversation stopped before the first message, and the first message of a new conversation briefly disappeared.
*   Fixed an issue where the conversation navigator highlighted the wrong turn near the end of a conversation, or disappeared when Conversation Width was set to Fill.
*   Fixed an issue where zooming in or using a narrow window could push the side panel or its tabs past the edge of the window, and where the find bar slid under the Overview panel in wide windows.
*   Fixed an issue where the Review tab showed "Diff contents are no longer available" for changes made by subagents.
*   Fixed an issue where some SVG files showed up blank when opened in the file viewer, and where selected text in the file viewer was nearly invisible in dark mode.
*   Fixed an issue where the agent sometimes put a stray backslash before dollar amounts, and where code in a response could gain extra angle brackets when square brackets were followed by parentheses.
*   Fixed an issue where a queued follow-up message was sent right away, starting a new turn, while subagents or background tasks were still running.
*   Fixed an issue where Python and PowerShell commands that the agent ran on Windows could fail or show garbled text when their output contained emoji or non-English characters.
*   Fixed an issue where sign-in stayed on the account eligibility screen for several minutes after you verified your account in the browser.
*   Fixed an issue where a project in the sidebar said "No conversations yet" when all of its conversations were pinned.
*   Fixed an issue where View > Reset Zoom in the menu bar did nothing on Windows and Linux.
*   Fixed an issue where the Legacy Light and Legacy Dark themes didn't use their original colors.
*   Fixed an issue where asking a side question with /btw in a subagent's conversation could fail with an error.
*   Fixed an issue where signing in to an MCP server could fail if a new conversation turn started before you finished.
*   Fixed an issue where automatic updates sometimes left a Marketplace plugin on its old version, and where MCP servers on Windows left helper processes running that could make plugin updates fail.
*   Fixed an issue where selecting Sign in on a plugin's card in a conversation showed "No plugin found" for a plugin you added yourself.
*   Fixed an issue where business and enterprise accounts that reached a usage limit saw personal plan upgrade prompts, and where accounts with AI credits were told to upgrade instead of being offered AI credit overages.
*   Fixed an issue where screen readers didn't announce the names of some switches in Settings, such as Enable Sandbox Mode.
*   Fixed an issue where business and enterprise accounts with an invalid cloud project ID couldn't see or change it in Settings > Account.

---

### [v2.29.1](/releases?tab=hub&version=2.29.1 "View release 2.29.1")

November 7, 2026

### Voice mode fixes for sign-in, links, and transcripts

This release fixes several voice mode issues. Voice mode now asks you to sign in again when your sign-in needs an update, and it sees the links and @ mentions in messages you type.

**Fixes:**

*   Fixed an issue where voice mode showed "Couldn't connect" when your sign-in needed an update. It now asks you to sign in again.
*   Fixed an issue where voice mode couldn't see links and @ mentions in messages you typed, and skipped messages that contained only a link.
*   Fixed an issue where voice mode could attach something you said earlier in a call to your latest words, which sometimes kept it from answering.
*   Fixed an issue where, after a brief drop in a voice call, the transcript could show parts of a reply you never heard.

---

### [v2.29.0](/releases?tab=hub&version=2.29.0 "View release 2.29.0")

November 3, 2026

### Voice mode, remote agents, redesigned Automations, and Jupyter notebook viewer

Voice mode, enabled by Gemini Live, and remote agents, which run conversations in the cloud, are starting to roll out. This release also adds redesigned Home and Automations pages, a native Jupyter notebook viewer, and downloads and browsing history in the built-in browser.

**Improvements:**

*   Voice mode, enabled by Gemini Live, lets you talk to Antigravity and hand requests to the agent by voice. Start it from the button in an empty message box. Voice mode is rolling out gradually, so you may not see it yet.
*   Remote agents are starting to roll out to Google AI Ultra and Pro subscribers. Conversations in a cloud project run in the cloud instead of on your computer, and you can also open them at antigravity.google.com/remote.
*   The new-conversation page now greets you at the top and pins the message box to the bottom. Single-repo projects combine branch and Git worktree selection into one menu, and the agent picker now lives inside the model menu.
*   The Automations page now organizes automations into Scheduled, Always on, and Paused lists with Next run and Last run times, plain-menu schedule pickers, in-page details, and a full-page creation form.
*   Jupyter notebook .ipynb files now open natively in the file viewer, rendering code cells, Markdown, tables, images, and cell outputs without leaving Antigravity.
*   Long conversations in the conversation navigator now label each collapsed chapter card with a short AI-generated title instead of only a date.
*   The built-in browser now saves downloads directly to your downloads folder without blocking prompts, shows progress in a toolbar downloads drawer, and lets you choose a default download folder under Settings > General.
*   Typing in the built-in browser's address bar now suggests matching pages from your browsing history, and you can clear saved history under Settings > General.
*   The built-in browser has a redesigned address bar with clearer connection security indicators, a thin loading progress bar along the top of the page, and an in-page prompt dialog when a site asks for text input.
*   You can now open a web address or search Google from the side panel's New Tab page, drag links into the side panel to open them in the built-in browser, and close tabs to the left from a tab's menu.
*   Settings > Appearance now includes a Fill option that expands conversations to the full width of the center pane, a Font menu to switch between System UI, Inter, and Google Sans, and a Screen Reader Mode toggle under Accessibility.
*   If you haven't picked your own, Antigravity now uses the Onyx theme and the Google Sans font. You can change both under Settings > Appearance.
*   You can now customize keyboard shortcuts in Settings > Shortcuts, and reset any of them to the default.
*   Code blocks and diffs now load syntax highlighting on demand across 173 languages, and the file tree and tabs include file icons for more than 30 additional languages and config formats.
*   The Overview panel's Review row and the Review tab header now show total added and deleted line counts across changed files in your Git repository.
*   Opening antigravity:// links can now jump directly to a plugin or skill in the Marketplace, or open a new conversation with the prompt filled in for you to review and send.
*   The Git branch menu now adds a search box when a repository has more than 15 branches, refreshes automatically when you return to the window, and shows the checked-out commit hash when in detached HEAD state.
*   Agent question cards can now be collapsed while you read earlier messages and are automatically canceled if you send a new reply instead, and each permission preset in the message box now has its own icon.
*   In conversation search, you can now unarchive an archived conversation directly from its row, and the Automations filter includes archived automation runs.
*   Opening an image from a Markdown carousel now lets you step through every slide in the full-screen viewer, and Mermaid diagrams open in the same viewer with zoom, copy, and download controls.
*   Plugins that support optional API keys for higher rate limits now work right away without requiring an API key to be configured first.
*   Antigravity now launches faster on cold start, and opening or closing the sidebar and side panel animates smoothly without layout jumps.

**Fixes:**

*   Fixed an issue where Antigravity did not restore its window size, position, maximized state, or full-screen state after restarting.
*   Fixed an issue on macOS where dragging the window from gaps between buttons or static breadcrumbs in the title bar did not move the window.
*   Fixed an issue where Sign in with Google redirects and OAuth sign-in popups failed inside the built-in browser.
*   Fixed an issue where the built-in browser shifted its address bar layout when switching between tabs.
*   Fixed an issue where mailto: links and links that open external apps failed with a "File not found" error instead of opening your mail app or asking before opening the external app.
*   Fixed an issue where some file types such as .json were blocked from being attached, dragged in-app images inserted links instead of image attachments, and draft image previews failed to load on Windows.
*   Fixed an issue where sending a message while the agent was idle could place it in the queue instead of starting a turn right away, and where editing a queued message did not load its text into the message box immediately.
*   Fixed an issue where switching to a deleted Git branch could overwrite a file of the same name, and where Git worktrees created for subagents did not carry over uncommitted local changes.
*   Fixed an issue where subagent rows in a conversation and subagent tabs in the side panel stopped updating their live working or waiting status.
*   Fixed an issue where conversations from deleted local project folders disappeared from the sidebar when project grouping was off, and where selecting a sidebar conversation while holding Shift opened the external browser.
*   Fixed an issue where shell variables in command approval options and dollar prices in Markdown tables or sentences broke text and math formatting.
*   Fixed an issue where generated Hebrew conversation titles could contain stray Arabic characters, and where switching Marketplace tabs briefly flashed the full catalog while a search was active.
*   Fixed an issue where a background conversation database watcher could loop repeatedly and cause high CPU usage.

---

### [v2.28.2](/releases?tab=hub&version=2.28.2 "View release 2.28.2")

October 29, 2026

### Partner plugins in the Marketplace and plugin sign-in

This release brings plugins from partners such as Figma, Linear, Notion, and Stripe to the Marketplace, with a new Featured spotlight. You can also sign in to a plugin's account right after you add it.

**Improvements:**

*   The Marketplace now includes plugins from partners such as Canva, Figma, Linear, Notion, Stripe, Supabase, and Vercel, on new shelves including Developer Tools, Productivity & Project Management, and Cloud Hosting & Deployment.
*   The Marketplace has a new Featured spotlight that highlights plugins such as Firebase, Notion, Linear, and Stripe.
*   Plugins that connect to an account now have an Accounts tab on their page, where you can add, reconnect, or disconnect accounts. Adding one of these plugins from a shelf, the Featured spotlight, or its page takes you straight to its sign-in. This isn't available yet for business and enterprise accounts.
*   When a plugin would help with your task, the agent can now find it in the Marketplace and suggest it in the conversation with a card for adding it. This isn't available yet for business and enterprise accounts.
*   There's no longer a separate Conversation History page. Search your conversations with the search button at the top left, and find archived conversations in the filter menu in the sidebar.

---

### [v2.28.1](/releases?tab=hub&version=2.28.1 "View release 2.28.1")

October 28, 2026

### Conversation navigator and third party tools notice

This release adds a conversation navigator, so you can jump to any turn in a long conversation. The Marketplace now also shows a notice about third party developer tools.

**Improvements:**

*   The new conversation navigator puts a rail at the left edge of each conversation with one dot per turn. Hover over a dot to see that turn's prompt, a preview of the reply, and when it was sent, and select it to jump there. Long conversations are grouped into chapters by date.
*   The Marketplace tab and the pages of plugins from third party developers now show a notice about third party developer tools, with a link to the Google Privacy Policy.
*   A plugin's page now shows its developer and version, with links to its website and repository.

---

### [v2.28.0](/releases?tab=hub&version=2.28.0 "View release 2.28.0")

October 27, 2026

### Built-in browser and attachments of any file type

This release adds a built-in browser that opens web pages in the side panel, a built-in PDF viewer, attachments of any file type, and word and character highlighting in diffs. It also adds a shortcut to reopen closed side panel tabs. It includes 19 improvements and 14 fixes.

**Improvements:**

*   Antigravity now has a built-in browser. Web pages open in a browser tab in the side panel, and the panel widens when a page opens so sites are less likely to switch to their narrow mobile layout.
*   Links you open from a conversation open in the built-in browser by default. To use your external browser instead, change Open Links In under Settings > General, or right-click a link to pick either browser or copy the link.
*   The built-in browser's address bar shows whether your connection to a site is secure, with its certificate details, or a Not secure warning. Its tabs also keep each site's icon as you move between pages.
*   PDF files now open in a built-in PDF viewer, both in the file viewer and when an artifact is a PDF, so you can read them without leaving Antigravity.
*   You can now attach files of any type, such as videos, design files, or programs, up to 20 MB. Files that used to be rejected as an unsupported format are attached as files, and the agent reads them from where they are saved.
*   Diffs now highlight the exact words and characters that changed within a line, including in edits that span several lines, and added text is easier to see in dark mode.
*   New status icons show when the agent is working, running a background command, or waiting on your answer, and a conversation keeps showing as working while its subagents run. The conversation hover card also shows states such as Action required, Working, and Unread.
*   You can now reopen side panel tabs you closed, at their previous position and scroll point, with Cmd+Shift+T on macOS or Ctrl+Shift+T on Windows and Linux.
*   You can now move the open conversation up or down in the sidebar with Alt+Shift+Up and Alt+Shift+Down (Option+Shift on macOS), including into Pinned and other sections.
*   Selecting a quote in a message now scrolls the conversation to the quoted text and briefly highlights it.
*   Long commands in the background command view are now syntax highlighted and collapsed to three lines, with a toggle to expand them when they overflow and a Copy button.
*   Screen readers now announce what the agent is doing while it works, including how long it has been thinking, each response, and when a turn is canceled or fails.
*   In windows narrower than 1024 pixels, the sidebar and side panel no longer open side by side. Opening the side panel hides the sidebar, and the sidebar button closes the side panel, so the conversation keeps its room.
*   The Wide conversation width setting is now wider, at 960 pixels, so it makes better use of large screens.
*   Hooks you define now receive the current user message, so a hook can check a prompt before the agent acts on it.
*   Web addresses in notifications are now links you can open, such as the appeal form link in an account error message.
*   The sidebar and side panel buttons now appear filled while their panel is open, so you can tell at a glance which panels are showing.
*   Improved performance while responses stream in and when switching between conversations.
*   The project picker opens and responds much faster when you have hundreds of projects.

**Fixes:**

*   Fixed an issue where a conversation could switch to a different model after Antigravity restarted or reconnected.
*   Fixed an issue where some enterprise accounts on macOS and Windows were not kept signed in after a restart, because the saved sign-in was too large for the system keychain.
*   Fixed an issue where subagents asked again about a command or website you had already approved with Always allow or for the conversation, and where choosing to always allow something when not in a project was not saved.
*   Fixed an issue where the built-in browser showed an error screen instead of pages that returned an error code but still had content, such as security checks and custom 404 pages, or kept showing an old error after you switched tabs.
*   Fixed an issue where a failed plugin install, removal, or toggle on the Marketplace tab showed no error there, and the error appeared later on another plugin's page.
*   Fixed an issue where installing a plugin failed with no way forward when its folder held a broken copy, such as one left by a failed update. The install dialog now offers Replace.
*   Fixed an issue where some plugin MCP servers whose command starts with ./ failed to start when they set a working folder other than the plugin's own folder.
*   Fixed an issue where the conversation jumped to the bottom when you quoted an earlier passage or when a queued message was sent, so you lost your place.
*   Fixed an issue where mentions and quotes in a queued follow-up message showed as raw text instead of pills.
*   Fixed an issue where a turn that was still running could collapse its latest Worked for section and hide the Working indicator.
*   Fixed an issue where bold, italic, and strikethrough text next to punctuation in Chinese, Japanese, or Korean showed the raw markdown markers.
*   Fixed an issue where holding Backspace to clear a search in the command palette also removed its category, such as Files or Conversations.
*   Fixed an issue where the media viewer's copy, download, and close buttons and zoom control looked like dark gray blobs in light mode.
*   Fixed an issue where the send button changed size and shifted when the message box finished loading.

---

### [v2.27.0](/releases?tab=hub&version=2.27.0 "View release 2.27.0")

October 26, 2026

### Markdown previews and overview sections in new side panel tabs

This release shows Markdown code blocks as a rendered preview with a Raw toggle and fills a new side panel tab with the conversation's overview sections. It includes 5 improvements and 14 fixes.

**Improvements:**

*   Opening a new tab in the side panel now shows the conversation's overview sections, with documents and artifacts first, and the search bar stays pinned at the top while you scroll.
*   Markdown code blocks in responses now show a rendered preview by default, with a Raw toggle to switch back to the source.
*   Improved performance when opening and working in long conversations.
*   Disabled plugins now show an Enable button on their details page, so you can turn them back on without opening the more-actions menu.
*   The search boxes on the Marketplace and Installed tabs in Customizations now include a clear button that resets the search in one step.

**Fixes:**

*   Fixed an issue where subagents and custom agents in Auto mode asked you to approve every command that ran outside the sandbox, instead of only the risky ones.
*   Fixed an issue where the chat or sign-in screen briefly flashed at startup while Antigravity checked for a saved session.
*   Fixed an issue where an invalid saved session at startup kept later sign-in attempts from working, and where the license or project picker did not reappear when a selection was still needed.
*   Fixed an issue where images and videos embedded in responses showed "Preview unavailable" when they used relative file paths.
*   Fixed an issue where copying a Mermaid diagram or some SVG images produced a small, low-resolution image, and where Copy Image failed on SVG artifacts.
*   Fixed an issue where Mermaid diagrams were missing from documents exported as PDF.
*   Fixed an issue where a Markdown code block that contained its own code blocks ended early and broke the formatting of the rest of the response.
*   Fixed an issue where text between two shell variables, such as $HOME, was displayed as a math formula.
*   Fixed an issue where the list in the model selector's View Usage panel jumped while your quota refreshed.
*   Fixed an issue where changing the telemetry or marketing email settings could be undone by a slow server response.
*   Fixed an issue where long words in the header of a question prompt ran outside the card.
*   Fixed an issue where installing or updating a plugin could fail right after that plugin was updated in the Marketplace.
*   Fixed an issue where plugins that list their skills as a single folder path failed to load.
*   Fixed an issue where inline HTML previews in a conversation did not refresh when the agent changed the file.

---

### [v2.26.0](/releases?tab=hub&version=2.26.0 "View release 2.26.0")

October 22, 2026

### Notifications settings, docked question prompts, and conversation palette filters

This release adds a Notifications page in Settings with sound and volume controls, docks question and permission prompts above the message box so you can keep typing, and adds sort and filter options to the conversations palette. It includes 8 improvements and 15 fixes.

**Improvements:**

*   You can now manage notification preferences, toggle completion sounds, and adjust agent sound volume from the new Notifications page in Settings.
*   Question prompts and permission requests now dock above the message box instead of replacing it, so you can keep typing or queue a follow-up message while a prompt is open.
*   The Conversations palette (Cmd+P on macOS, Ctrl+P on Windows and Linux) now includes a filter and sort menu to sort by Last Updated or Last Prompt and filter by unread, automations, or archived conversations.
*   Installed MCP servers on a plugin's page now include a Configure button so you can fill in or update their declared variables without turning the plugin off and on again.
*   When installing a plugin that conflicts with an existing one, the conflict dialog now shows preview cards for both plugins and offers a single Replace action.
*   Suggested prompts on a plugin's page now display the plugin's logo and automatically install or enable the plugin when selected.
*   The more-actions menu on conversations in the sidebar now includes Pin and Archive alongside their keyboard shortcuts, matching the context menu.
*   When signed in with Application Default Credentials, the Account page in Settings now marks the plan with (ADC), hides license management, and explains how to switch accounts on the disabled Sign Out button.

**Fixes:**

*   Fixed an issue where signing out of an Application Default Credentials session and signing in with Google continued using the ADC credentials until the app restarted.
*   Fixed an issue where a failed undo on a conversation turn silently reset the transcript and overwrote your draft in the message box instead of showing an error notification.
*   Fixed an issue where returning to a conversation could reopen a file tab you had already closed in the side panel.
*   Fixed an issue where opening an artifact in the side panel showed an empty view instead of a loading spinner while its contents loaded.
*   Fixed an issue where long-running turns with multiple background wakeups rendered as several consecutive Worked for rows with nothing visible between them.
*   Fixed an issue where socket disconnect errors after waking from sleep or changing Wi-Fi networks stopped the agent instead of retrying automatically.
*   Fixed an issue where user-configured variables were not substituted into HTTP request headers for plugin MCP servers.
*   Fixed an issue where selecting See more on a Marketplace plugin shelf revealed only six items at a time and displayed fluctuating remaining counts.
*   Fixed an issue where action buttons in the plugin and skill detail dialog sat on a separate row under the description and shifted layout after installation.
*   Fixed an issue where the scrollbar overlapped the search icon in the Add MCP Server dialog on macOS.
*   Fixed an issue where single-line and multi-line LaTeX display math blocks inside list items and paragraphs failed to render as block equations or broke list numbering.
*   Fixed an issue where menu tooltips and submenus could cover the rows directly below them when horizontal space was tight.
*   Fixed an issue where you could send a message from the new-conversation screen into a project that had been deleted.
*   Fixed an issue where viewing Git diffs for files in subdirectories failed on Windows because of backslash path separators.
*   Fixed an issue where the side panel Overview labelled plugin views as Plugins instead of Extensions.

---

### [v2.25.0](/releases?tab=hub&version=2.25.0 "View release 2.25.0")

October 20, 2026

### Plugin sidebar badges, window shortcuts, and reliability fixes

This release shows plugin badges on managed projects in the sidebar, hides empty plugin projects, and improves window shortcuts. It includes 3 improvements and 8 fixes.

**Improvements:**

*   Project folders managed by UI plugins now display a dedicated plugin badge in the sidebar.
*   Empty sidecar-managed projects are now automatically hidden from the sidebar to reduce clutter.
*   Onboarding now displays the Google Cloud project auto-assignment panel directly when no pre-assigned licenses are found.

**Fixes:**

*   Fixed an issue where single-line unquoted description fields containing colons caused YAML frontmatter parsing errors in skills and rules.
*   Fixed an issue where closing the last window on macOS could cause the application dock presence to disappear.
*   Fixed an issue where pressing Cmd+W with no open tabs or panels did not pass the shortcut through to close the window.
*   Fixed an issue where a corrupted summaries database caused conversation search to fail instead of recovering automatically.
*   Fixed an issue where selecting files in the composer did not reset the file input, preventing re-selection of the same file.
*   Fixed an issue where the Settings dialog scrollbar could render beneath modal content.
*   Fixed an issue where caret placement and line navigation with Home, End, or arrow keys behaved erratically around prompt chips.
*   Fixed an issue where the copy button on terminal and command steps was missing an accessible label for screen readers.

---

### [v2.24.0](/releases?tab=hub&version=2.24.0 "View release 2.24.0")

October 15, 2026

### Redesigned side panel, /compact, and model choice for automations

Launch the updated side panel from the overview button during an active conversation, use /compact command for long conversations, and you can now choose a specific model for your automations.

**Improvements:**

*   The side panel has a new design, with an overview panel that gathers the artifacts, changed files, links, and uploads from the current conversation in one place.
*   You can now type /compact to summarize a long conversation so far and free up room for the agent to keep working.
*   You can now pick Flash Lite, Flash, or Pro for an automation when you create or edit it. New automations still start on Flash.
*   Press Cmd+Shift+M on macOS or Ctrl+Shift+M on Windows and Linux to maximize the side panel. A maximized panel now slides over the conversation instead of squeezing it.
*   Display Options now has separate Sort Conversations and Sort Projects menus when you group by project. Projects and the Pinned section can each be sorted by Last Updated, Last Prompt, or Custom Order.
*   A new Auto Pin option in Display Options pins a conversation whenever you send it a message. It is off by default.
*   If you use Antigravity with your own Google Cloud project through Vertex AI, the model picker now hides third-party models your project cannot use. With Application Default Credentials sign-in, the picker also offers Claude Opus 5.5 and Claude Sonnet 5.5 when your project has access to them.
*   When your sign-in expires during a session, Antigravity now shows an Authentication expired notice with a Log back in button.
*   The Review permissions dialog now wraps long commands and paths, so you can read every permission in full before you turn on a plugin or automation.
*   In the full-screen viewer, the comma and period keys now step a video back or forward one frame, and double-clicking an image zooms in on the spot under the pointer.
*   Press Cmd+Shift+V on macOS or Ctrl+Shift+V on Windows and Linux to paste plain text into the message box.
*   Mark All as Read is now available from the command palette whenever you have unread conversations.
*   In split view, narrow panes now show their toolbar only when focused, so conversation titles have more room. Hover over a pane to see its toolbar.

**Fixes:**

*   Fixed an issue where @-mention file search in a project with more than one folder missed matches from some of the folders.
*   Fixed an issue where the model list was empty after you signed out and signed back in.
*   Fixed an issue where an incomplete WebM video could make every later message in the conversation fail.
*   Fixed an issue where every sandboxed command failed with "Access is denied" on Windows when PowerShell was installed from the Microsoft Store.
*   Fixed an issue where renamed conversations did not show up when you searched for their new name.
*   Fixed an issue where your answers to the agent's questions briefly showed as "No answer provided" while the agent continued.
*   Fixed an issue where links and code in the agent's question options showed as raw markdown.
*   Fixed an issue where the Add Comment button moved out of reach when you commented on the last lines of an artifact.
*   Fixed an issue where stray characters appeared at the terminal prompt after you reopened the terminal or reloaded the app.
*   Fixed an issue where full-page HTML artifacts showed as a short strip at the top of the side panel.
*   Fixed an issue where conversations briefly appeared in the Conversations section at startup before moving into their projects.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v2.23.1](/releases?tab=hub&version=2.23.1 "View release 2.23.1")

October 13, 2026

### Fix for the license picker during sign-in

This release fixes the license picker shown during onboarding, which could grow taller than the window and hide the buttons below it.

**Fixes:**

*   Fixed an issue where the license picker during onboarding could grow taller than the window and cover the buttons below it. Long license lists now scroll inside the card, with a fade at the top or bottom edge when there is more to see.

---

### [v2.23.0](/releases?tab=hub&version=2.23.0 "View release 2.23.0")

October 12, 2026

### Permissions picker, full-screen media viewer, and .zip attachments

This release adds a permissions picker to the message box, opens images and videos in a full-screen viewer, and lets you attach .zip archives and folders. Onboarding now shows what Antigravity can do instead of asking you to pick a theme.

**Improvements:**

*   You can now choose the agent's permissions preset from a picker in the message box. In a project with its own permissions, choose Use Global Settings to go back to your global preset.
*   Images and videos in a conversation now open in a full-screen viewer. You can zoom and pan images, and videos play with skip, volume, playback speed, and keyboard controls, including holding Space for 2x speed.
*   Onboarding now shows what Antigravity can do between signing in and accepting the terms, in place of the theme step. The sign-in screens also keep one layout, so nothing shifts while you sign in.
*   You can now attach .zip archives to a prompt, and the agent unpacks them with its tools. You can also add a folder to a prompt from the + menu in the message box.
*   When an MCP server fails to start, the Customizations page now offers Fix with Agent so the agent can find and install what is missing. MCP server menus also have a Restart option.
*   Subagent launches now show as a one-line row with a live status icon, like other agent steps. Select the row to open the subagent.
*   The sidebar now shows a needs-attention icon on a conversation when one of its subagents is waiting for your approval, instead of a spinner.
*   The Pinned section now has a sort menu, so you can order pinned conversations by last updated or keep your own order. You can also pin or unpin a conversation from its context menu in the sidebar.
*   The shortcut to archive the current conversation is now Cmd+Option+A on macOS and Ctrl+Alt+A on Windows and Linux.
*   Switching conversations now puts the cursor back in the message box, so you can start typing right away.
*   Scrollbars are now thin overlays that appear while you scroll, so they no longer take space from the content beside them.
*   Permission prompts for commands that run a program from an installed plugin now show the plugin's name and icon.
*   Plugin pages now list a plugin's suggested prompts. On an installed, enabled plugin, selecting one opens a new conversation with the prompt ready to send.
*   If a search of your installed plugins finds nothing, you can now repeat the same search in the Marketplace with one button.
*   When Antigravity gets a specific reason for an error, such as a model your administrator has not allowed, the error notification now shows it instead of a generic message asking you to try again.
*   The macOS installer window has new artwork, with the Antigravity and Applications icons on either side of an arrow.

**Fixes:**

*   Fixed an issue where opening the terminal on Windows did nothing until the app lost and regained focus.
*   Fixed an issue where Antigravity sent a notification that the agent had finished after you stopped the agent yourself.
*   Fixed an issue where the message box was replaced by an error when all of a conversation's folders were missing. You can now keep typing while a banner warns you about the missing folders.
*   Fixed an issue where the conversation stopped following new output after the window resized or an approval request closed.
*   Fixed an issue where the AI credit overages setting appeared off after a reload, hiding the credits row until you turned it on again.
*   Fixed an issue where restarting an MCP server could leave it stopped.
*   Fixed an issue where a custom agent ignored the skills, rules, plugins, and hooks it listed with paths relative to its own folder.
*   Fixed an issue where a plugin with a top-level skill did not load the other skills in its skills folder.

---

### [v2.22.0](/releases?tab=hub&version=2.22.0 "View release 2.22.0")

October 8, 2026

### Sidebar drag-and-drop, UI Extensions, and localized conversation timestamps

Now you can drag-and-drop conversations to organize threads across the sidebar and conversation timestamps now use localized month names. This release also supports UI extensions that Antigravity shows in the side pane next to a conversation.

**Improvements:**

*   Construct and display custom user interfaces inside the side panel as part of installed Antigravity plugins.
*   You can now drag and drop conversations between sections in the sidebar to organize your projects.
*   Conversation timestamps in message headers and turn tooltips now display with month names rather than numeric dates.

---

### [v2.21.1](/releases?tab=hub&version=2.21.1 "View release 2.21.1")

October 7, 2026

### Advanced Search, Automations, and grouped agent actions

Use ⌘+K (or CTRL+K on Windows) to search conversations based on their contents. The Scheduled Tasks tab is now called Automations, where you can run on-demand or scheduled automations or set up with the agent's help. Antigravity now also groups the agent's file edits, terminal commands, and file reads into one collapsible row.

**Improvements:**

*   Scheduled Tasks are now called Automations. You can run a scheduled automation right away with Run Now, or select Create with Prompt to have the agent walk you through setting up a new one.
*   File edits, terminal commands, and file reads between agent replies now group into a single collapsible row with a short summary of what the agent did.
*   Added the Gruvbox Material theme preset for light and dark modes, with matching syntax highlighting colors.
*   The time under each agent reply is now always shown as a relative time, such as 5m ago. Hover over it to see the full date and time.
*   Grouped agent actions no longer show as still running after a command moves to the background, and they now collapse as soon as the agent starts its reply.
*   Auto-generated conversation titles now take images attached to your first message into account, and messages sent with only attachments can now get a title.
*   On Windows and Linux, selecting the Antigravity icon in the top-left corner of the window now starts a new conversation.
*   Archived conversations in the sidebar now keep their status and last-updated time, and the sidebar heading shows (Archived) while you're viewing archived conversations.
*   On macOS, if privacy settings block Antigravity from reading a file or folder you drop into a conversation, the message box now explains how to allow access in System Settings > Privacy & Security > Files and Folders. The agent also no longer reports a blocked file as missing.

**Fixes:**

*   Fixed an issue where the agent reading an incomplete or truncated MP4 or MOV video could make every later message in the conversation fail.
*   Fixed an issue where your settings stopped working after the settings file was saved in Windows Notepad or with PowerShell, which add an invisible character to the start of the file.
*   Fixed an issue where, after you changed the model in one conversation, switching to another conversation could show the wrong model.
*   Fixed an issue where opening a PDF, Word, Excel, or PowerPoint artifact showed the file's raw contents as unreadable text. These files now show a message with a download link instead.
*   Fixed an issue where the file tree sidebar didn't appear in the File Viewer, including when viewing files from conversations that aren't part of a project.
*   Fixed an issue where, on Windows, removing or updating a Build With Google plugin such as Dart and Flutter could fail because the plugin was still running.
*   Fixed an issue where attachments you sent from the home screen came back in the message box the next time you started a new conversation.
*   Fixed an issue where returning focus to a Markdown preview, artifact, or review diff in the side pane scrolled it back to the top.
*   Fixed an issue where reverting a conversation could make the message toolbar briefly disappear, or leave an outdated message on screen after you sent new messages.
*   Fixed an issue where holding down a keyboard shortcut such as Cmd+B or Ctrl+B repeatedly toggled the sidebar or side pane open and closed.
*   Fixed an issue where sending review comments without any message text while the agent was working showed "Empty message" in the queued messages card instead of the number of comments.
*   Fixed an issue where pressing Cmd+L or Ctrl+L sometimes didn't move the cursor to the message box after you selected text in the conversation.
*   Fixed an issue where the agent's temporary working files opened as artifacts instead of in the File Viewer.
*   Fixed an issue where Rust files and code blocks marked rs appeared without syntax highlighting.

---

### [v2.19.1](/releases?tab=hub&version=2.19.1 "View release 2.19.1")

September 30, 2026

### Message subagents directly, export Markdown as PDF, and conversation-only undo

You can now send messages straight to a subagent from the message box, export rendered Markdown as a PDF, and revert only the conversation when you undo. You can also reopen the window from the tray icon on Windows and Linux. This release includes 5 improvements and 5 fixes.

**Improvements:**

*   You can now send a message directly to a subagent from the message box, without going through the main agent.
*   Rendered Markdown in artifacts and in files opened in the side pane can now be exported as a PDF from the overflow menu, including tables, code blocks, and diagrams.
*   The Confirm Undo dialog now offers an option to revert only the conversation.
*   On Windows and Linux, a left-click on the tray icon now reopens or focuses the Antigravity window.
*   Pressing Cmd+A or Ctrl+A now selects only the content pane or terminal you are focused on instead of the whole page.

**Fixes:**

*   Fixed an issue where a terminal command step you had expanded collapsed again when the command finished.
*   Fixed an issue where custom agents ignored your global and project rules.
*   Fixed an issue where selecting the image pill on a file step opened the image in the side pane and also expanded the step to show a second copy.
*   Fixed an issue where double-clicking or triple-clicking text in the file viewer and then dragging did not extend the selection by word or line.
*   Fixed an issue where the title bar Forward button could stay disabled, and where the Back and Forward tooltips on Windows and Linux showed shortcuts that did nothing.

---

### [v2.18.1](/releases?tab=hub&version=2.18.1 "View release 2.18.1")

September 28, 2026

### Manage & Install plugins in AGY

This release introduces a Customizations tab and marketplace for discovering and installing plugins and includes overall improvements to the sidebar and chat experience.

**Improvements:**

*   You can now discover, install and manage plugins within the Customizations tab, with curated shelves for development tools and workspace integrations.
*   You can now switch the sidebar to show only archived conversations from the Display Options menu and filter by archived conversations on the Conversation History page, with archive folder icons marking archived projects.
*   Terminal commands in permission requests are now syntax highlighted, making it easier to read what the agent wants to run before approving it.
*   Terminal command steps in the conversation now stay collapsed by default while running and after completing, expanding automatically only when waiting for your approval.
*   Slash commands provided by plugins now show their plugin name in the / menu, can be filtered by typing the plugin name, and display a hover card with the plugin name and full description.
*   Images generated by the agent now stay visible at the bottom of the turn alongside the response text instead of collapsing into the completed steps section.
*   The token usage breakdown now shows rules and other customizations as separate bars against their own budgets, and flags any rules or customizations that were left out or included by path only after going over budget.
*   You can now delete any project directly from the overflow menu in its sidebar header.
*   Press Option+Command+P on macOS or Alt+Shift+P on Windows and Linux to pin or unpin the active conversation.
*   The startup loading screen now shows a pulsing Antigravity logo in place of the loading dots and text.
*   Arrow-key navigation in the command palette now wraps around between the first and last rows.
*   When the agent asks you a question and an answer choice is truncated, hovering over it now shows the full text.
*   Starting a conversation in a new workspace renders the workspace in the sidebar immediately.
*   Grouping conversations by workspace in the sidebar now groups by folder path, labels each group with its folder name, and hides empty headers.

**Fixes:**

*   Fixed an issue where Google Sign-In could fail with a browser security error when signing in from the app or the built-in browser.
*   Fixed an issue where scrolling up in long conversations could stall after collapsed tool steps, unloading earlier turns could jump the scroll position, and page bounds could collapse to zero.
*   Fixed an issue where copying text from dark mode and pasting it into rich-text editors such as Google Docs or Gmail carried over dark background colors and light text.
*   Fixed an issue where closing the app during enterprise sign-in before choosing a license or project left an incomplete sign-in saved the next time you opened it.
*   Fixed an issue where cancelling a new conversation while it was still being created showed a Conversation unavailable notification a few seconds later.
*   Fixed an issue where pressing Ctrl+Left or Ctrl+Right on Windows and Linux jumped across the entire prompt when the message box started with an @ mention or slash command chip.
*   Fixed an issue where pressing Up or Down inside a multiline prompt navigated prompt history instead of moving the cursor between lines unless already at the start or end.
*   Fixed an issue where pasting a message that contained a slash command sent only the command name to the agent instead of its full instructions.
*   Fixed an issue where keyboard shortcuts such as Ctrl+/ and Ctrl+M were not routed to the focused pane in split-pane layouts.
*   Fixed an issue where choosing a sort order in Display Options did not apply if conversations had previously been reordered by dragging.
*   Fixed an issue where open files were duplicated in @ mention search results and folder paths with special characters were displayed with percent encoding.
*   Fixed an issue where files in .git, .env, and .vscode directories could be modified without a permission prompt under Default and Request Review permission presets.
*   Fixed an issue where Git worktrees created by subagents were saved in conversation directories and misclassified as artifacts.
*   Fixed an issue where background file viewer updates and menus could steal focus while the application window was in the background.
*   Fixed an issue where copying text containing entity pills dropped the pill labels from the copied text.

---

### [v2.17.0](/releases?tab=hub&version=2.17.0 "View release 2.17.0")

September 22, 2026

### Plan before you build

Type `/plan` and the agent drafts a plan you can read and edit before it writes any code. The Agent setting that governs this is now called Plan Review Policy, and you can set it to review every plan, review only when the agent judges it worthwhile, or skip review entirely.

**Improvements:**

*   **Reveal in Finder for projects.** Projects in the sidebar have a new Reveal in Finder entry (Show in File Explorer on Windows) in their overflow menu, opening the project folder in your system file manager. Multi-folder projects open one window per folder.
*   **Toggle theme from the command palette.** A new "Toggle Between Light/Dark Themes" command flips the theme without a trip to Settings. On System, the first toggle pins the opposite of whatever your OS resolved to.
*   **Custom agents can declare their own hooks.** A Markdown agent can list hook files in its front matter with a `hooks:` entry. Paths may be relative to the agent, relative to the project, or absolute.
*   **Save Video.** Right-click a video anywhere it appears — in the chat, the file viewer, a browser recording, or the full-screen preview — and choose Save Video.
*   **Rules no longer crowd out everything else.** Rules get their own 20,000-token budget, so a large rules file stops pushing your skills, subagents and MCP tools out of the agent's context. A rule over budget is listed by file path and description for the agent to open when relevant, instead of being cut short.
*   **Per-project configuration moved.** Repository customization settings now load from `<project>/.gemini/config.json`. The older `.agents/settings.json` is no longer read — move any `personal_customization_dir` entry into the new file.
*   **Paste properly into the chat box.** Right-clicking the chat input and choosing Paste handles images and rich text, keeping links as markdown, instead of only plain text. Pasting over a selected attachment no longer drops the pasted text.
*   **Slash commands and plugins read like products.** The pill inserted when you pick a slash command shows the skill's proper name and logo instead of its raw command name, and the built-in Google plugins show readable names — Chrome DevTools, Google Maps Platform, Gemini API, Android CLI, Data Agent Kit, Modern Web Guidance, Google Antigravity SDK.
*   **Fewer link cards you did not ask for.** The agent surfaces a link card in the conversation only when there is something to open or act on, such as a review it created, a document it edited, or a local server it started. Links it merely consulted are bookmarked to the sidebar quietly.
*   **Sidebar polish.** Hovering a conversation highlights the whole row rather than just the text, and a sidebar that closed itself because you narrowed the window reopens when you widen it again. A sidebar you closed yourself stays closed.
*   `.cppm` files are syntax-highlighted as C++ and get the code file icon.

**Fixes:**

*   **Rewinding a conversation no longer restores out-of-date files.** The snapshot search used to sweep backward from the point you rewound to, so it could hand back a state from earlier in the conversation. It now takes the first snapshot at or after that point and never an earlier one, and replays the steps when no such snapshot exists.
*   **Large files and diffs no longer freeze the app.** Syntax highlighting and line diffing run off the main thread, and files over 100 KB fall back to plain text.
*   **Custom rules, workflows and agents load on large projects.** They no longer report a load failure when scanning your project folders takes more than three seconds; the timeout is now fifteen seconds, matching what skills already had.
*   **`/btw` keeps your agent.** A side question runs with the same agent and settings as the conversation you asked it in, instead of falling back to the default agent.
*   **Saving media works for more formats.** Saving an image or video from the media menu now works for SVG files and for videos whose type carries codec details; those saves used to fail silently. Files saved from inline data get the right extension.
*   **Maths renders in more cases.** Display maths written with the `$$` fence attached to the formula on the same line now renders, and no longer swallows the markdown that follows it. Row spacing like `\\[12pt]` inside a cases block no longer turns into a stray dollar sign, inline maths followed immediately by a digit stays maths, and comma-separated numeric spans no longer swallow the prose after them.
*   Cut and Copy in the message box are available only when the selected text is inside the message box, and act on the message box itself.
*   Right-clicking an image caption or an enlarged image no longer pops open the thumbnail's own menu. Images, video and audio whose address carries a query string display inline instead of falling back to a plain link.
*   The service announcement banner no longer sits on top of the window controls or pushes the breadcrumbs down, and the main title bar stays visible whenever a single conversation pane is open.
*   Renaming a conversation no longer has the pin, archive and overflow buttons covering the end of a long title.

---

### [v2.16.0](/releases?tab=hub&version=2.16.0 "View release 2.16.0")

September 22, 2026

### Windows Subsystem for Linux, Office attachments, and live subagent cards

Connect to a Windows Subsystem for Linux distribution from Application Settings, and drop Word, Excel, and PowerPoint files straight into a prompt. Subagents now appear as live cards you can follow and stop while they work. This release also adds right-click copy and save for images.

**Improvements:**

*   Added a Windows Subsystem for Linux (WSL) section to Application Settings on Windows, so you can connect to an installed WSL distribution or switch back to your local Windows environment. When connected, the title bar shows the active distribution name.
*   You can now attach Microsoft Office documents (Word, Excel, and PowerPoint) to a prompt by dragging and dropping them into the message box, and Gemini models read them natively instead of falling back to opening the stored file.
*   Subagent invocations now appear as dedicated cards in the conversation stream with live running, waiting, and completed status, a hover control to stop a running subagent, and one-click navigation to its conversation in the side pane.
*   Prompt actions in interactive widgets and HTML artifacts now fill in and focus the message box instead of sending automatically, so you can review or edit the prompt before submitting it.
*   Right-click an image in an attachment, a preview modal, or an earlier message to Copy Image or Save Image.
*   SVG images can now be copied to the clipboard and pasted into other applications.
*   The loading indicator now shows what the agent is doing while it prepares a response, including tool initialization progress and a live countdown with attempt count when a model request is retried.
*   The timestamp in the agent's message footer now shows when the response finished rather than when it started, matching the duration shown on long-running turns.
*   Application keyboard shortcuts now take priority over web previews, so shortcuts keep working while a preview has focus.
*   The Confirm Undo dialog now keeps the file list at a fixed size and scrolls it in place, so Confirm and Cancel stay visible when reverting many files.
*   Inline pills and icons inside markdown headings now scale with the heading's size and weight instead of rendering small.
*   Discovering skills and other customizations is now dramatically faster on large projects and network-mounted folders, cutting a startup scan that previously took over a minute to under a second.

**Fixes:**

*   Fixed an issue where browser sign-in could fail permanently if the app disconnected, reloaded, or the computer went to sleep while you were completing sign-in in your browser.
*   Fixed an issue where expired or rejected enterprise sign-in credentials stayed cached, leaving the app in a state you could not sign back in from.
*   Fixed an issue where web search returned no summary when the search summarizer used a reasoning model.
*   Fixed an issue where reopening an older conversation could re-apply that conversation's earlier file edits to your project and overwrite newer work.
*   Fixed an issue where a custom icon set on a skill did not appear in the slash command menu, context pills, or step renderers.
*   Fixed an issue where wide markdown tables could bleed outside a pinned message or show through behind it while scrolling.
*   Fixed an issue where enlarging an image attached to a restored draft showed a broken image.
*   Fixed an issue where the Narrow conversation width setting silently fell back to the default width.
*   Fixed an issue where saving images and other media from a conversation could fail.
*   Fixed an issue where a "No Models Available" error could flash briefly right after sign-in while models were still loading.
*   Fixed an issue where screen readers did not announce the name, selected value, or options of dropdown menus in Settings.
*   Fixed an issue where icons and logos across menus, toolbars, and the sidebar could render blank or lose their color gradients.
*   Fixed an issue where the conversation history truncation notice appeared at the bottom of the chat instead of at the point where earlier messages were cleared.
*   Fixed an issue where typing @file: did not show project file suggestions until you typed another character.
*   Fixed an issue where choosing Paste from the message box's right-click menu did not paste.

---

### [v2.15.1](/releases?tab=hub&version=2.15.1 "View release 2.15.1")

September 19, 2026

### Windows sandbox support

This release introduces file and network sandboxing on Windows.

**Improvements:**

*   File and network sandboxing on Windows are now supported.

---

### [v2.15.0](/releases?tab=hub&version=2.15.0 "View release 2.15.0")

September 18, 2026

### Custom agent controls and keyboard navigation

Custom agents can now switch off the default prompts and tools, and the agent you pick sticks with you after a reload. This release also adds Page Up, Page Down, Home, End, and Escape for moving around a conversation, speeds up switching conversations in the sidebar, and fixes a batch of settings and conversation state issues.

**Improvements:**

*   Custom agents can now switch off the default prompt sections and default tools and add back only the tools they need.
*   Page Up, Page Down, Home, and End now scroll through a conversation, and Escape steps out of the prompt box.
*   The custom agent you pick in the message box is remembered after a reload, and resets to the main agent if that agent is deleted or turned off.
*   Dragging a file over the chat now highlights the message box itself, so it is clearer where the file will land.
*   The project picker above the message box now reads "No Project" when you are working outside of a project, instead of "New Conversation".
*   Improved performance when switching between conversations in the sidebar.
*   Bold text in chat now renders at a slightly lighter weight so it sits better with the text around it.

**Fixes:**

*   Fixed an issue where your saved settings and project list could be overwritten when the app failed to read its state file.
*   Fixed an issue where permission settings accumulated duplicate entries, which made conversation files grow very large and slowed the app down.
*   Fixed an issue where starting a new conversation could show a false crash recovery notice.
*   Fixed an issue where a conversation started without a folder pulled in files and settings from unrelated projects you had open.
*   A command that is killed when the app restarts is now reported as canceled instead of appearing to finish successfully.
*   The agent now reports a clear error when it tries to read a binary file it cannot display, instead of returning unreadable content.
*   A malformed tool call from the model now appears as a short "Invalid tool call" note rather than a failure.
*   Fixed an issue where an error that arrived without any tool activity in the turn was dropped instead of shown in the conversation.
*   Fixed an issue where a system message could appear twice, or out of order, in the chat transcript.
*   Fixed an issue where a turn ending in an error or a scheduled task showed an empty expandable section.
*   Chat messages now fade out smoothly at the bottom of the conversation instead of being cut off sharply.
*   The close-window shortcut now closes the dialog on top, such as settings, instead of the conversation behind it, and Escape inside an open menu now closes just the menu rather than the whole dialog.
*   Fixed an issue where the projects list in settings could not be collapsed again after you expanded it.
*   Fixed an issue where the side pane's tabs ran underneath the controls in the top-left corner of the window when the pane was maximized and the sidebar was collapsed.
*   Fixed an issue where selected rows in the file tree and file path menus rendered with a heavy blue fill.
*   Fixed an issue where sending feedback with large diagnostic logs attached failed, and removed an empty gap in the feedback form.

---

### [v2.14.0](/releases?tab=hub&version=2.14.0 "View release 2.14.0")

September 15, 2026

### New Permissions System & Terminal and Git version control for Enterprise

Enterprise and Business accounts can now use the integrated terminal and Git version control in the sidebar. This release also cuts memory use in long conversations and fixes a range of stability and accessibility issues.

**Improvements:**

*   Enterprise and Business accounts can now use the integrated terminal and Git version control in the sidebar.
*   Conversations with very long histories now load faster and use less memory.
*   Removed a redundant scan of your skills, rules, and other customization files that ran on every message, so messages are acknowledged faster.
*   Settings, artifacts, and terminals opened in their own tab now load faster and no longer flash an empty container first.
*   The agent's temporary scratch files are no longer watched, synced, or shown in the Artifacts panel and Review pane, so they no longer add noise to either.
*   Reorganized the conversation menu so Archive and Delete sit together at the bottom behind their own divider, and added Share and Move to Group to the right-click menu.
*   The command palette now opens over a dimmed backdrop with enter and exit animations, matching the other dialogs in the app.
*   Renamed the global permissions section on the General settings screen to "Global Permissions" and the inherit option in project settings to "Inherit Global", so the names match the screen they point at.
*   Pressing the new conversation shortcut on the home screen now toggles between your last-selected project and a standalone conversation instead of staying in standalone mode.
*   Updated the Vesper dark theme with lilac and pink accents for keywords and operators, and dimmer comments.

**Fixes:**

*   Fixed an issue where opening Settings, an artifact, or a terminal in its own tab could show a blank screen.
*   Fixed a crash that could occur when the app failed to read your rule files.
*   Fixed a memory leak where finished terminal commands held on to their full output for the rest of the session.
*   Fixed an issue where the app could freeze for several seconds after reconnecting following a period of inactivity, which was most noticeable with a large number of conversations.
*   Fixed an issue where subagents that had already finished could keep showing as running, which also left follow-up messages queued until restart.
*   Fixed an issue where a single transient service error could end a session. Transient errors are now retried with backoff for about twelve minutes.
*   Fixed two issues in the @-mention menu: categories now narrow as you type instead of waiting for search results to return, and pressing Tab no longer overwrites text you already typed.
*   Fixed an issue where a markdown link pointing at a heading in the same document opened the file viewer at the project root instead of scrolling to that heading.
*   Fixed an issue where an escaped dollar sign inside a block math expression prevented the formula from rendering.
*   Fixed an issue where URL artifacts pointing at a Google Drive folder offered "Open Preview" as their primary action, even though Drive folders cannot be displayed in the preview pane.
*   Fixed an issue where the quota reset time in the model selector was cut off mid-sentence. It now shows a compact duration, with the full text in the tooltip.
*   Fixed the minimized side question button in the composer toolbar so it shows how many side questions are minimized instead of reading like a mode selector.
*   Fixed duplicate titles and cramped spacing on the license selection screen.
*   Fixed an issue where signing in with a personal account after using a business account failed with a project access error.
*   Fixed an issue where git hooks or global git configuration on your machine could stop the app from saving its internal checkpoints.
*   Fixed screen reader support for queued messages: queueing a message is now announced along with the queue length and the available actions, and the Send now, Edit, and Delete buttons are labelled.
*   Fixed screen reader announcements for side questions, which could be repeated or dropped when browsing question history or when an answer arrived in the background.
*   Fixed an issue where the agent produced Mermaid diagram types the app cannot render, such as Gantt charts and timelines.

---

### [v2.13.0](/releases?tab=hub&version=2.13.0 "View release 2.13.0")

September 9, 2026

### Introducing new Documents section and several UX enhancements for organization and control

External files such as Google Drive links, PDFs, and Office documents now have their own Documents section in the sidebar. This release also adds a virtualized viewer for large code and data artifacts, an option to hide whitespace-only changes in diffs, and clearer warnings when a configuration file fails to parse.

**Improvements:**

*   External files such as Google Drive links, PDFs, and Office documents now appear in their own Documents section in the sidebar above Artifacts.
*   Added a "Hide Whitespace Changes" option to the Review Changes overflow menu and file diff viewers to filter out whitespace-only edits.
*   Code and data artifacts like SQL and JSONL files now open in a virtualized viewer with syntax highlighting and line numbers, keeping the app responsive when viewing large files and supporting inline comments.
*   Commands executed in the sandbox now display a shield badge in the command header that links to sandbox documentation.
*   Settings displays clear warnings with file paths and a copy button when configuration or project files fail to parse.
*   Closing a side question now minimizes it to a button in the composer toolbar instead of clearing it. Clicking the button restores the panel so you can review previous side questions without retyping /btw, and a new delete button lets you remove questions you no longer need.
*   Added a Cancel button and keyboard shortcuts (Ctrl+C on macOS, Ctrl+D on Linux and Windows) to interactive question prompts, letting you stop the agent and return to the chat input without submitting blank answers.
*   Quote or add selected text to chat using Cmd+L or Cmd+I on macOS, or Ctrl+L and Ctrl+I on Windows and Linux. The text selection popup also adjusts button widths to fit shortcut labels.
*   Agent scratch files now appear in a dedicated, collapsible Scratch Files section in the side panel rather than mixing into the primary Artifacts list. Turn cards also hide scratch files unless explicitly marked as user-facing.
*   Unified sidebar section headers and spacing so row heights, collapse controls, and section gaps are consistent between pinned items and projects.
*   Pin, unpin, and rename conversations directly from the command palette when a conversation is open.
*   Added an option to archive the active conversation directly from the command palette, and updated archiving to navigate back to the home screen.
*   Attached review comments now clear immediately from the input box and diff panes when you send a message, and restore if the message fails to send.
*   Toast notifications stay on screen for 8 seconds instead of 5 seconds by default, giving you more time to read multi-line messages and error details.
*   Adjusted spacing in the model quota panel and increased its maximum height to eliminate unnecessary scrollbars when viewing quota across multiple models.
*   Lowered the volume of the task completion sound to match the action-required notification chime.

**Fixes:**

*   Fixed an issue that could cause the conversation view to crash when rendering messages with repetitive unclosed HTML tags.
*   Fixed an issue where the model selector could crash if available models failed to load or returned empty groups.
*   Fixed an issue where screen readers dropped rapid status updates or missed repeated notifications like clipboard confirmations. Very long announcements are now shortened at a sentence boundary with a spoken notice.
*   Fixed an issue where denying a tool permission request (for example an MCP tool call) removed the step from the conversation. Denied steps now stay visible with a Rejected label.
*   Fixed an issue where the agent still prompted for permission to read or write artifact files from other projects when file access outside the current project was already allowed.
*   Removed the usage panel from the model selector for Enterprise and Business accounts, which do not have per-model quotas.
*   Fixed cramped vertical spacing on cards above the chat input, such as queued messages and input notifications.
*   Turned off browser and operating system autocorrect, spellcheck, and capitalization in folder path and quick picker inputs so path segments are not changed while typing.
*   Fixed an issue where hover cards stayed open after switching windows, moving the cursor outside the window, or dragging items.
*   Fixed an issue where chat autoscroll failed to resume when scrolling near the bottom of a response.
*   Fixed an issue where quoting chat text containing file links or mentions inserted unwanted line breaks into the quoted text.
*   Fixed an issue where the scroll-to-bottom button remained visible when viewing trailing whitespace past the latest message, and resolved tooltip flickering during streaming responses.
*   Custom sidebar widths in the auxiliary pane are now remembered instead of resetting when switching conversations.
*   Fixed an issue where clicking the copy button on a failed chat turn did nothing instead of copying the error details to the clipboard.
*   Fixed an issue where .ico files displayed as raw binary text in the diff viewer instead of rendering as visual image previews.
*   Fixed layout alignment and spacing in the auxiliary pane so the top-right controls line up with the file header icons below.

---

### [v2.12.2](/releases?tab=hub&version=2.12.2 "View release 2.12.2")

September 3, 2026

### Gemini 3.8 Flash using ADC in AGY Enterprise

Enterprise users can now access Google's flagship Gemini 3.8 Flash reasoning models using ADC.

**Improvements:**

*   Enterprise users can now select and use Gemini 3.8 Flash using ADC for agentic tasks.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v2.12.0](/releases?tab=hub&version=2.12.0 "View release 2.12.0")

September 2, 2026

### Quoting, /boost, and improved Settings

You can now highlight part of a response and quote it as context for a follow-up prompt, and paid users get the new `/boost` command for a deeper multi-agent reasoning pass. This release also brings UX improvements across settings, the chat panel, and sidebar navigation.

**Improvements:**

*   You can now highlight portions of Antigravity responses to quote as context for follow-up prompts.
*   Introduced the `/boost` slash command to enhance thinking effort by using a multi-agent reasoning pipeline.
*   General Settings now shows which of your projects override a setting, with a link to jump straight to that project's settings, and opening Settings opens the active project's settings when overrides are present.
*   Terminal split layouts are now preserved across window reloads.
*   The side question panel now has back and forward controls for stepping through the questions you have asked in a session.
*   You can now send a message with the send button while dictation is still running, instead of having to stop recording first.
*   Dragging to select a region of an image for a comment now updates the selection immediately upon release.

**Fixes:**

*   Added drag-and-drop and improved support for attaching audio files to conversations, and fixed an issue where WebM files were treated as audio.
*   Fixed an issue that could cause authentication errors part way through a turn on slower network connections.
*   Permission prompts again describe the specific action being requested instead of showing a generic title.
*   Fixed an issue where subagents running side by side disappeared from the conversation when one of them reported progress.
*   Fixed an issue where an extension or automation could briefly show an unavailable error after being restarted.
*   A failing custom hook no longer ends the session; it is now reported as an error and the conversation continues.
*   Fixed the connected tool server configuration dialog overflowing its window.
*   Fixed the built-in workflow migration helper reporting wrong paths and moving the wrong files on Windows.
*   Fixed keyboard focus rings on sidebar items being clipped or rendering with square corners.

---

### [v2.11.0](/releases?tab=hub&version=2.11.0 "View release 2.11.0")

August 26, 2026

### Generative UI and UI improvements

Generative UI renders HTML artifacts inline in chat, with support for KaTeX math and Chart.js and Plotly charts. This release also adds side-by-side terminal splits, the Darcula theme, and `@path/to/file` references inside AGENTS.md and custom rule files.

**Improvements:**

*   Added support for referencing and inlining external files directly using `@path/to/file` syntax within `AGENTS.md` and custom rule files.
*   Added support for rendering YAML frontmatter as a formatted metadata card in markdown files and artifacts.
*   Added support for KaTeX math formatting, Chart.js, and Plotly charts in generative UI widgets and artifact previews.
*   Added the ability to split terminals side-by-side in the terminal panel using a dedicated split button or keyboard shortcut (`Ctrl+Shift+5` on Linux/Windows, `Cmd+\` on Mac), complete with draggable divider resizing and tree indicators in the terminal list.
*   Added the Darcula theme preset and syntax highlighting color palette.
*   Added support for viewing specific page ranges (StartPage and EndPage) in multi-page documents (like PDFs) and specifying image resolution (MediaResolution) in the `view_file` tool.
*   Added support for hover preview card on skills chip in chat.
*   Added support for defining a `rules:` key in custom markdown agent frontmatter to bind specific rule files directly to an agent.
*   Added support for discovering custom skills, agents, and rules defined in `skills.json`, `agents.json`, and `rules.json` configuration files located within project subdirectories.
*   Several overall UX improvements for performance, accessibility, and project configurations.

**Fixes:**

*   Fixed an issue where slash commands unavailable to a selected custom agent were incorrectly shown in the command menu.
*   Fixed an issue where image attachments in the message composer were lost when switching between conversations.
*   Fixed an issue where Ogg audio and video files were assigned generic MIME types that could cause model errors.
*   Fixed an issue where custom color themes with transparency or alpha channels caused UI text to render in red.
*   Fixed an icon mismatch where the title bar overflow menu displayed a generic terminal icon instead of matching the tab icon in the side panel.
*   Fixed a memory leak where uncommitted conversation renders could leave agent state updates running in the background.
*   Fixed a memory leak where rapidly switching between conversations could leave background streaming connections open indefinitely.
*   Fixed an issue where clicking a comment link would not scroll to the comment if it was located below the visible fold in virtualized file and diff viewers.
*   Fixed an issue where project folder names with special characters or spaces were improperly decoded twice.
*   Fixed an issue where newly added files in the review pane displayed an inaccurate added line count due to trailing newlines.
*   Fixed an issue where users authenticated using Workforce Identity Federation (WIF / Enterprise sign-in) were logged out prematurely after one hour due to token refresh endpoint routing.
*   Fixed a z-index stacking conflict where inline file change panels overlapped the @-mention dropdown menu.
*   Fixed an issue where the side panel overflow menu incorrectly marked the last-clicked action with a checkmark.
*   Fixed an issue where form controls and scrollbars inside generative UI widgets did not adapt to the dark or light theme.
*   Fixed an issue where Enterprise users authenticating using Application Default Credentials could erroneously see an "Out of credits" error message.
*   Fixed cold-start token endpoint routing to prevent HTTP 429 resource exhaustion errors on launch, and cached account authentication status to eliminate redundant backend checks on user interactions.
*   Fixed an issue where long terminal commands in permission prompts caused the popup layout to overflow.
*   Fixed an issue where rapid consecutive agent status updates caused repeated notification chime sounds.
*   Fixed an issue where expanded tool steps and collapsible sections could collapse or remount when earlier steps updated during long conversations.
*   Fixed an issue where disabled menu items displayed an active pointer cursor instead of a disabled cursor.
*   Fixed an issue where previously configured command permission allow and deny rules were ignored after migrating to the updated permissions system.
*   Disabled the Git Push action in repositories without a configured remote, and added clear tooltips explaining why VCS actions are disabled.
*   Fixed an issue where pasting text into the integrated terminal using Ctrl+V failed unless clipboard read permissions were explicitly granted.
*   Fixed an issue where artifacts created in nested subdirectories could fail to appear in the artifacts panel.
*   Fixed an issue where signed-in users clicking "Manage" in Settings briefly saw an unauthenticated account overlay.
*   Fixed an issue where selecting text in an assistant response failed to show the "Quote" button if the mouse drag released below the message bubble.
*   Fixed authentication race conditions that could cause error loops when signing in again or leave stale account state after signing out.
*   Fixed an issue where a single corrupted or empty project file could cause the entire projects sidebar to appear empty.
*   Fixed an issue in the file viewer where selecting a single code token or word failed to display the comment button.
*   Fixed an issue where temporary network disruptions or DNS lookup timeouts during startup caused permanent account failure screens instead of automatically retrying.

---

### [v2.10.0](/releases?tab=hub&version=2.10.0 "View release 2.10.0")

August 24, 2026

### Embedded Terminals, Git Version Control, and Audio Attachments

An embedded terminal and Git-native version control now live directly in the sidebar. This release also adds audio file attachments, interactive image commenting, richer previews for MCP tool execution, and core performance work.

**Improvements:**

*   Added an embedded terminal directly in the sidebar (Ctrl/Cmd + \`), allowing you to run build commands, test suites, and scripts without switching applications.
*   Introduced Git version control in the Review pane to inspect working tree diffs, stage and unstage files, and commit changes directly within the app.
*   Improved Git responsiveness and reduced background CPU usage on large repositories and projects with submodules.
*   Added support for attaching audio files (MP3, WAV, M4A, AAC, OGG, FLAC, OPUS) up to 20MB using file picker or drag-and-drop.
*   You can now drag to select regions and leave comments directly on any image in the file viewer, with smooth scrolling for tall images.
*   Model Context Protocol (MCP) and custom tool execution steps now display structured headers, expandable argument blocks, and formatted result previews.
*   Redesigned pending review comments in the chat input with unified attachment badges, file-grouped hover previews, and quick modal access for queued messages.
*   Improved sidebar smoothness and message streaming responsiveness during active generation.
*   URL artifact cards now open supported links (such as local dev servers and Google Docs, Sheets, Slides, and Drive) directly in an in-app preview pane.
*   Improved folder picker navigation with live directory suggestions, Windows path support, and inline new folder creation.
*   File search in the @-mention menu is now typo-tolerant, making it easier to reference files with approximate names.
*   Markdown file previews and artifacts now cleanly format frontmatter metadata as a structured key-value summary.
*   Double-clicking an option in single-select questions and confirmation prompts now immediately selects and submits the answer.

**Fixes:**

*   Fixed an issue where the slash command menu and input suggestions displayed commands unsupported by the active custom agent.
*   Fixed an issue where goal progress and summary sections were missing from the chat interface during /goal execution.
*   Fixed an issue where unsaved edits to artifact comments could be lost when switching tabs or moving the cursor away.
*   Fixed an issue where comments on image files were missing their cropped preview and comment text in the comments modal.
*   Fixed an issue where image attachments in the chat composer were lost when switching between conversations.
*   Fixed an issue in project settings where selecting "Inherit General" for Sandbox Mode failed to save.
*   Fixed an issue where quoted text and context items in question headers appeared as raw markup instead of interactive pills.
*   Fixed an issue during business login where license lookup errors would leave users on an error screen instead of prompting for a Google Cloud project ID.

---

### [v2.9.1](/releases?tab=hub&version=2.9.1 "View release 2.9.1")

August 20, 2026

### Remote Control, faster project switching, and more

This update introduces Remote Control to drive and monitor agent sessions on your local device from any browser, alongside core performance gains, improved sidebar navigation, and cleaner error recovery.

**Improvements:**

*   Introduced Antigravity Remote Control, allowing you to securely connect to and drive agent sessions on your local device from any browser, with proactive push notifications when agents complete tasks or require input.
*   Improved performance across the app: faster startup and project switching, faster loading of conversations with long histories, less lag during active sessions, and smoother opening and collapsing of the sidebar and side panels.
*   Added the ability to collapse top-level sidebar sections. The ungrouped list now shows up to 30 conversations, and conversation actions appear instantly on hover.
*   Notification toasts now appear in the bottom-right corner and collapse into a compact stack that expands on hover, so they no longer cover the screen.
*   Hovering over a file's comment count pill now previews all comments on that file alongside their line numbers, and clicking a comment opens the referenced file, diff, or artifact with that comment focused.
*   Refreshed the Customizations settings screen with collapsible sections and item counts for skills, rules, plugins, and custom agents, consistent back navigation across sub-pages, and clearer card layouts and status indicators for MCP server configurations.
*   Clicking Retry on an agent error card now resumes the task directly, without adding an artificial "Continue" message to your conversation.
*   Custom agents can now reuse the skills, rules, and subagents you already have, using a single `inheritCustomizations` setting in the agent's frontmatter.
*   Added support for uploading and attaching WebP images in chat.
*   Added syntax highlighting for PowerShell (`.ps1`, `.psm1`, `.psd1`, and `pwsh`/`ps1` code fences) and Zsh (`.zsh`, `zsh`) in chat and the file viewer.
*   Refreshed the Google Docs, Sheets, Slides, and Drive icons to the 2026 Workspace logos, and URL artifact cards for those products now show the product icon instead of a generic link glyph.

**Fixes:**

*   Fixed an issue where Find (Ctrl+F / Cmd+F) in the Review pane missed matches that were outside the visible area or hidden inside collapsed files and folded line blocks. Search now scans all open files and automatically expands and scrolls to each match.
*   Fixed an error that could stop you from rewinding a long conversation.
*   Fixed an issue where a conversation could get stuck showing as still running and never return to idle, most often after pressing Stop.
*   Large binary attachments returned by connected MCP tools — images, PDFs, and audio — are now saved to a file and referenced in the conversation instead of being pasted inline, where they could previously overflow the conversation and break the turn.
*   Fixed an issue where one invalid or unsupported MCP server configuration would prevent all other configured MCP servers from loading.
*   Fixed an issue on Windows where the Proceed button failed to appear on artifact review cards and plan editor headers.
*   Fixed an issue where titles for long-running conversations could unexpectedly change to an older message.
*   Fixed an issue where pinning, archiving, or restoring a conversation that was no longer available on disk appeared to succeed. The action is now reverted and an explanatory notification is shown.
*   Fixed an issue where newly created conversations in the sidebar temporarily displayed raw link text instead of clean @-mention names.
*   Added visible error notifications when file attachments fail because of file size limits, attachment counts, or unsupported formats.
*   Fixed an issue where confirmation dialogs (such as reverting actions or deleting conversations) focused the close button by default, so pressing Enter dismissed the dialog instead of confirming it.
*   Fixed an issue where updated images in chat could keep showing stale, cached versions; they now refresh on reload.
*   Fixed an issue where comments added to markdown files or artifacts in preview mode attached to the first line instead of the selected text.
*   Fixed an issue where images uploaded or pasted into the chat composer alongside a comment on an artifact were left out of the message sent to the model.
*   Fixed an issue in the Review pane where dragging file header pills into the chat composer did not correctly reference files beyond the first.

---

Model launch·August 13, 2026

### Gemini 3.7 Flash

Gemini 3.7 Flash plans multi-step work and tool calls more carefully than 3.6 Flash, with gains in first-pass code accuracy and web development.

[ Read on the Antigravity blog](/blog/gemini-3-7-flash-in-google-antigravity)

---

### [v2.8.1](/releases?tab=hub&version=2.8.1 "View release 2.8.1")

August 13, 2026

### Chat Responsiveness Improvements

Bug fixes addressing message responsiveness when interacting with the agent.

**Fixes:**

*   Improved responsiveness and reduced hanging issues when sending messages to the agent.

---

### [v2.8.0](/releases?tab=hub&version=2.8.0 "View release 2.8.0")

August 12, 2026

### Persistent Sidebar Folders, Crash Fixes, and UI Enhancements

Antigravity improves workspace organization by persisting your sidebar folder states. This release also ensures reliable file and artifact previews.

**Improvements:**

*   The sidebar now remembers which folders you have collapsed or expanded, including when you use the 'Collapse All' action, keeping your Projects list organized across sessions.

**Fixes:**

*   Fixed an issue that prevented submitting or dismissing the feedback form on the welcome screen.
*   Fixed frequent application crashes when opening conversations that contain large command outputs. The file viewer now limits the size of files it will display, and large changes in the history are limited to ensure stability.
*   Fixed a styling issue where inline code in chat messages and the file viewer did not display in the correct colors.
*   Fixed a layout bug that caused multi-line commands to display without line breaks in the activity history.
*   Fixed an issue where the application header and top menu bar failed to display on Linux.
*   Fixed an issue where empty section headers (such as "Terminal") appeared in Settings when all contained settings were disabled.

---

### [v2.7.1](/releases?tab=hub&version=2.7.1 "View release 2.7.1")

August 11, 2026

### Reliability, Performance Gains, and User Experience Polish

Antigravity 2.7.1 introduces visual side-by-side previews for image diffs alongside comprehensive screen-reader and keyboard accessibility enhancements. This update also delivers key performance boosts, bug fixes, and UX refinements across chat interactions and project navigation.

**Improvements:**

*   Improved performance of the conversation sidebar, especially when managing a large number of projects and conversations.
*   Improved the performance of the conversation sidebar, reducing lag when switching between conversations.
*   Added the ability to delete projects from the Project Settings page. Deleting a project permanently removes it along with all associated active and archived conversations.
*   Added side-by-side previews for image files (including SVGs) when comparing file changes.
*   Added a 'Last Prompt' sorting option to the display options menu, allowing you to sort your conversation history by the time of your last message.
*   Improved the slash-command menu with smarter search ranking and highlighting, making it easier to find and select commands as you type.
*   Adjusted the appearance of the thumbs-up and thumbs-down feedback buttons on messages so they no longer look disabled.
*   The conversation hover card now displays the project name next to a folder icon, showing where the conversation is saved.
*   You can now use the keyboard to navigate to action buttons and menus that appear when hovering over list items (such as pinning or deleting conversations).
*   Improved sidebar organization with new conversation grouping options. You can now group conversations by project or status while keeping standalone conversations separate, or view all conversations in a single combined list.
*   Improved the design and organization of the display options menu in the projects sidebar and history pages. Additionally, menu checkboxes have been updated to display clearer selection states.

**Fixes:**

*   Ensured that local web servers started by the agent are reachable from your host machine.
*   Fixed a visual issue where submenu items (such as the 'Copy' options) were vertically misaligned when opened.
*   Fixed an issue where the chat input box lost focus after switching conversations using keyboard shortcuts.
*   Fixed an issue where scrolling inside the file path dropdown would also scroll the main file path bar in the background.
*   Fixed an issue where line numbers were incorrectly displayed on file pills for images, audio, and video files in the chat.
*   Fixed an issue on mobile devices where the keyboard remained open after sending a message.
*   Fixed an issue where selected checkbox options in menus changed text color, ensuring consistent styling across all menu items.
*   Fixed an issue where the Review tab would get stuck loading when trying to display binary files or files that failed to load, replacing the spinner with an informative message.
*   Fixed an issue where SVG images without specified dimensions would appear blank or collapsed when opened in the media viewer.
*   Fixed an issue where renaming a conversation from the header menu did not work on mobile web browsers.
*   Fixed an issue where SVG files failed to display and showed errors; they now render correctly as images in the file viewer.
*   Fixed an issue where folders added to the prompt displayed file icons instead of folder icons.
*   Fixed a bug where searching for text inside a file diff would fail to return matches that were scrolled off-screen.
*   Fixed an issue where searching for text within markdown previews returned no results.
*   Fixed a bug in the conversation display options menu where the subtitle setting could appear unselected. Conversation subtitles now display folder and branch icons next to project and branch names for improved visual clarity.
*   Fixed the project selector in the input box to ensure you can see and select all your projects when starting a new conversation.
*   Fixed an issue where search matches were not highlighted when searching within a file.
*   Fixed an issue where the highlighted option in the @-mention menu could scroll out of view when navigating with the arrow keys.
*   Fixed an issue where conversation titles in the sidebar would temporarily revert to "Untitled Conversation" while updates were loading.
*   Fixed an issue where project artifacts would fail to load if the conversation was not active in the sidebar.

---

### [v2.6.0](/releases?tab=hub&version=2.6.0 "View release 2.6.0")

August 7, 2026

### Faster long conversations, more reliable hooks and subagents

Conversations with long histories now open faster, improved custom hooks and subagents behavior, and administrator policies for connected tool servers are applied correctly — plus a broad set of fixes across chat, comments and the file viewer.

**Improvements:**

*   Improved the ask questions panel: clearer option selection, and continue now only activates once you've answered the current question.
*   Hover details on the small icon chips in chat now appear almost immediately instead of after a noticeable pause.
*   Images and videos in chat now open in a preview window when clicked, with the option to open them in a tab instead.
*   Hook configurations that could never run are now rejected at load time with a clear error instead of being silently ignored.
*   Projects in the command palette now use the same folder icon as the sidebar, instead of a mismatched briefcase.
*   Opening long conversations is now dramatically faster.
*   You can now copy an image to your clipboard from an artifact or the file viewer, using the menu or right-click.
*   The conversation list now loads far faster for users with a large conversation history.
*   Settings descriptions now use consistent wording throughout, and two typos in the shortcut and host address settings were fixed.

**Fixes:**

*   Slash commands now work when a newline or tab separates the command from its arguments.
*   Conversations started by background automations no longer disappear from the sidebar list; they now appear under the scheduled-tasks filter.
*   Steps waiting on your input now show the icon for the tool involved, including in the permission prompt, instead of a generic bell.
*   Fixed the comment popup following your cursor while dragging, and whole-file comments landing on the first line with no highlight.
*   Agents no longer hang forever when a stop hook keeps blocking the end of a turn; the turn now finishes after repeated blocks.
*   Conversations that had already finished no longer stay stuck showing as running after you quit and reopen the app.
*   Fixed hovering a message revealing the Stop button on every running subagent card; now only the card you hover shows it.
*   The Review Changes button's keyboard focus outline now wraps the entire button instead of only part of it.
*   Hooks that call a model now stop at their configured timeout with a clear error, instead of stalling the agent indefinitely.
*   Pasting plain multi-line text into the chat box no longer adds an extra blank line between each line.
*   Fixed pinning and unpinning a conversation often failing on the first click and snapping back, forcing you to click repeatedly.
*   Commands still running no longer display a nonsensical negative elapsed time when their start time is missing.
*   Fixed administrator policies for connected tool servers being skipped at startup, which could let restricted servers start without their required settings.
*   Fixed agents losing access to their built-in helpers, so research, browser and teamwork assistants work again.
*   Fixed the wrong keyboard shortcut being displayed for toggling the side panel.
*   Fixed the built-in browser inspection tool being wrongly blocked when your organization restricts which tool servers can run.
*   Stopping a subagent now also stops everything it spawned, including nested subagents and their background tasks, instead of leaving them running.
*   Fixed long answers and previews periodically jumping back to the top and losing your scroll position while you read.
*   Custom hooks you define now run at the end of a turn instead of being skipped before they could fire.
*   Fixed a crash that happened when you selected a region of an image and submitted a comment on it.
*   Fixed a stray outline around the pending-step badge in the conversation list under some themes.

---

### [v2.5.0](/releases?tab=hub&version=2.5.0 "View release 2.5.0")

July 31, 2026

### Enterprise sign-in: Gemini Enterprise accounts and Workforce Identity Federation

Added enterprise sign-in support for Gemini Enterprise user accounts (with admin controls) and Workforce Identity Federation using Advanced SSO.

**Improvements:**

*   Added support for signing in with your Gemini Enterprise user account, including support for organization admin controls.
*   Allocated and auto-assigned license seats against GE-Standard & GE-Plus organization subscription tiers.
*   Regionalized (US, EU, Global) model inferencing.
*   Operating under Google Cloud terms of service.
*   Added Workforce Identity Federation sign-in for enterprise users: select the Advanced SSO login option.
*   Added per-model reasoning effort levels (Low, Medium, High).
*   Added enterprise admin policies for browser features, MCP allowlists, and permission thresholds.
*   Approved permissions are now remembered for the rest of the conversation.
*   Sidecar links now render as pills that open the sidecar in the auxiliary pane.
*   Added "Reveal in Finder/Explorer/File Manager" to the file viewer.
*   Added "Collapse All Folders" and "Expand All Folders" to the command palette.
*   Added search and keyboard navigation to the project selector.
*   Added syntax highlighting for Objective-C, Swift, and Dart.
*   External markdown links now reveal the destination URL on hover.
*   The environment selector now remembers your last-used worktree.
*   Increased voice recording limits.
*   Improved @-mention file search speed and result stability.
*   Reduced typing lag while the agent streams responses.
*   Pinned conversations now show their workspace or project name.
*   Improved mobile UI with native pickers and no keyboard popup on load.

**Fixes:**

*   Fixed crashes in the file and artifact viewers, including SVG previews.
*   Fixed a deadlock that could hang the agent while waiting for subagents.
*   Fixed a hang when starting with an empty workspace.
*   Improved performance when switching between conversations.
*   MCP connections now refresh OAuth tokens instead of wiping credentials.
*   Updated auxiliary pane tab shortcuts to avoid text navigation conflicts.
*   Fixed OAuth issues with Salesforce and Atlassian MCP servers.
*   Fixed deleting, toggling, and opening custom agents.
*   Fixed queued messages sending automatically after reverting a step.
*   Fixed diffs and Review Changes opening unexpectedly during background syncs.
*   Fixed text selection drift and incorrect line numbers.
*   Fixed Markdown tables and code blocks wrapping incorrectly.
*   Fixed repeated notification permission prompts.

---

### [v2.4.3](/releases?tab=hub&version=2.4.3 "View release 2.4.3")

July 28, 2026

### Preview tabs, MCP timeouts, file attachments, and performance fixes

Added preview tabs, attachment support for .json, .md, and .csv files, MCP timeouts, keyboard shortcuts, and various bug fixes and improvements.

**Improvements:**

*   Added a keyboard shortcut (Cmd+L / Ctrl+L) to quickly quote selected text into the chat input.
*   Added support for attaching .json and .md files to the input box with distinct visual badges.
*   Added preview (temporary) tabs to the auxiliary pane, allowing files to open in a temporary slot that is reused until promoted to a permanent tab (for example, by double-clicking).
*   Added a timeout for MCP server connections and tool calls to prevent the agent from hanging indefinitely.
*   Added an 'Only Unread' filter option to the Conversation History dropdown.
*   Added support for uploading and attaching CSV (.csv) files in chat as plain text.
*   Added a 'Download Diagnostics' command to the command palette to download a diagnostics package (containing logs and agent state) for troubleshooting.
*   Added tooltips to file links in markdown views, showing their full path on hover.
*   Refined command approval rules to reduce redundant permission prompts for everyday tools.
*   Improved the speed of conversation switching by optimizing trajectory summary list selectors.
*   Improved authentication error messages to show the specific failure reason.
*   Draft comments are now automatically saved and preserved across sessions.
*   Improved interface responsiveness by preventing unnecessary re-renders when toggling sidebars or auxiliary panes.
*   Improved accessibility in the Settings modal with better heading hierarchy and keyboard focus management.
*   Updated the default settings screen name from 'Agent' to 'General' and updated copy for inherited settings ('Use Global' to 'Inherit General').
*   Restored the default 5-second auto-dismiss behavior for in-app notifications.
*   Optimized scroll performance in conversation lists and panels, especially during long chats.

**Fixes:**

*   Fixed an issue where configuring duplicate tool names in customizations (such as MCP servers) caused the agent to fail to initialize.
*   Fixed a potential crash in the image generation tool.
*   Fixed a bug where terminal commands with quoted arguments (for example, arguments containing pipes or special characters) were incorrectly parsed, which could cause permission checks to fail or behave unexpectedly.
*   Fixed an issue where queued agent messages could be delivered and displayed out of order on Windows clients.
*   Fixed an issue where live-streamed subagent steps would display as generic text instead of rich cards.
*   Fixed an issue where inline markdown diff blocks could occasionally render as empty boxes.
*   Fixed a bug where the Settings dialog would close unexpectedly when clicking outside an open dropdown.
*   Fixed an issue where the UI would show an infinite loading spinner instead of falling back to agent edits when version control features were unavailable.
*   Added view options (grouping, sorting, filtering) and fixed search filtering on the Conversation History page.
*   Fixed an issue where the app doesn't request microphone permission when enabling "Record Audio" for the first time.

---

Model launch·July 21, 2026

### Gemini 3.6 Flash

Gemini 3.6 Flash improves coding, knowledge work, and multimodal tasks over 3.5 Flash while using up to 17% fewer tokens at a lower cost per token.

[ Read on the Antigravity blog](/blog/gemini-3-6-flash-in-google-antigravity)

---

### [v2.3.1](/releases?tab=hub&version=2.3.1 "View release 2.3.1")

July 16, 2026

### Startup stability fix

Fixes a bug where an empty or malformed configuration file caused AGY to fail to load on startup.

**Patches:**

*   Fixed a bug where an empty or malformed `config.json` configuration file in the `~/.gemini/config/` directory prevented AGY from loading on startup.

---

### [v2.3.0](/releases?tab=hub&version=2.3.0 "View release 2.3.0")

July 13, 2026

### Queued messages, plain text files support, and stability improvements

Added support for queued messages, settings to configure message execution, a send now option, plain text file attachments, and various bug fixes and improvements.

**Improvements:**

*   Added support for queued messages, including settings to configure execution behavior, a "Send Now" option, and an improved input card layout.
*   Added support for attaching and rendering plain text (.txt) files in conversations and optimized comment button alignment in diff views.
*   Streamlined startup performance by optimizing file watching and the application initialization sequence.
*   Refined command permission prompting with strict literal matching, relaxed redirection rules, and sandbox configuration improvements.
*   Enhanced reliability with automatic retries on backend overload errors and resolved hangs in helper agents requesting feedback.
*   Updated the default UI theme to respect system preferences instead of defaulting to dark mode.

**Fixes:**

*   Fixed find-in-page (Cmd+F) search to correctly locate and highlight matches in virtualized file views.
*   Improved side questions (/btw) with persistence across conversation switches, display of the agent's thinking process, and a fix for background retries when closed.
*   Stopped background tasks from continuing to run after a conversation is archived.
*   Fixed an issue where diffs for files with more than 1000 lines rendered incorrectly.
*   Fixed an issue where the agent could hang indefinitely after subagents finished executing.

---

### [v2.2.1](/releases?tab=hub&version=2.2.1 "View release 2.2.1")

June 25, 2026

### Antigravity Guide, audio support, search improvements, and performance fixes

New built-in Antigravity Guide skill, audio file rendering, improved substring file search, performance optimizations, and critical bug fixes.

**Improvements:**

*   Added a new built-in Antigravity Guide skill to provide helpful guidance when users ask about Antigravity.
*   Added syntax highlighting for C++, Python, and Protobuf files in markdown code and diff blocks.
*   Added hover tooltips to file pills in the chat and workspace views to display absolute paths and clarify workspace locations.
*   Improved readability of context pills by truncating long labels and adding hover tooltips to view the full content.
*   Enabled automatic saving of refreshed OAuth tokens to the OS keyring to reduce authentication prompts.
*   Added support for rendering and playing audio files (.mp3, .wav, .ogg, .m4a) within the sidebar file viewer and artifact viewer.
*   Added a new 'Conversation Width' setting under Appearance settings, allowing you to configure the maximum width of the conversation panel (Default, Narrow, or Wide).
*   When creating a new project, Antigravity 2.0 will now notify you if a project with the same folders already exists, allowing you to quickly navigate to it.
*   Added a tooltip to show the full task summary when hovering over items in the Running Items panel.
*   Improved the model selector dropdown to dynamically resize and prevent truncation of long model names.
*   Updated the permissions request dialog to display a clear description of the action or command being run.
*   Improved response time and reliability of account status checks when Terms of Service violations are encountered.
*   Improved UI responsiveness and eliminated lag when resizing the sidebar layout.
*   Aligned theme colors, font sizes, text size, and line height in the chat input area to match surrounding UI density and ensure consistent rendering.
*   Improved usability for touch and stylus users by increasing the size of various UI hit targets, including buttons, pills, and toolbars.
*   Adjusted the diff viewer layout to provide more horizontal space for code contents.
*   Added a brief delay before displaying tooltips for long conversation titles in the sidebar.
*   Optimized file watching notifications to prevent visual flickering and improve performance during high-frequency file writes.
*   Updated icons for built-in slash commands and redesigned mentions/slash commands menu alignment in the chat input box.

**Fixes:**

*   Fixed an issue with broken text selection anchoring when adding comments to files or artifacts.
*   Fixed an issue where workspace context was lost when navigating to the history page or other views.
*   Fixed performance issues, rendering loops, and lag when navigating folders using the file path breadcrumbs or the file tree.
*   Fixed erratic behavior and lag in slash command autocomplete during network instability.
*   Improved file search in your workspace by matching substrings instead of requiring exact prefix matches.
*   Fixed an issue where file search within workspaces could fail with a 'No such file or directory' error.
*   Fixed an issue where allowing commands with special characters (like dots or environment variables) could trigger an infinite permission prompt loop.
*   Improved command execution permission matching to support prefix-matching for build/test commands and correct handling of quoted arguments.
*   Fixed issues where in-progress prompts and local history edits were discarded during navigation or permission checks.
*   Fixed an issue where custom theme settings and color modes were not correctly applied on startup, including rejecting hex codes with a leading '#' symbol.
*   Fixed startup issues and recurring User Account Control (UAC) prompts on Windows by registering a scheduled task and resolving access control errors on system PATH directories.
*   Fixed crashes and synchronization issues when deleting persistent state across tabs.
*   Improved accessibility and usability of the artifact review dialog, including contrast, tooltips, and error messaging.
*   Fixed an issue where the agent was blocked from reading builtin customizations and skills due to sandbox restrictions.
*   Fixed a startup race condition that could cause duplicate project folders to be created.
*   Fixed a deadlock issue that could cause subagents to hang during execution.
*   Fixed a potential crash when calculating token usage.

---

### [v2.1.4](/releases?tab=hub&version=2.1.4 "View release 2.1.4")

June 11, 2026

### Quota Screen Redesign and PDF Support

Quota screen redesign, PDF attachment support, new /btw slash command, and other bug fixes

**Improvements:**

*   Quota screen redesign: clearer, unambiguous view into “used” versus “remaining” credits in the Models tab of the Settings screen.
*   Ask side questions using `/btw`: While in a conversation, type ‘/btw’ in the input and select the ‘btw’ option in the menu to write a message to an ephemeral, single-response agent that has the context of your current conversation.
*   Simple conversation search functionality: cmd/ctrl+F to search for visible text in the conversation view.
*   Support for PDF attachments to messages to Gemini models: drag and drop PDFs from your filesystem or add PDFs using the media option in the Add Context menu button in the input box.
*   Breadcrumbs in file viewer pane header: quality-of-life UI to more easily see and navigate directories in your repo.
*   Nested subagents in the overview pane: see all nested subagents belonging to the main conversation instead of only the subagents that are one level deep.
*   Minor improvements to Projects UX: you can now specify a project name during the creation flow and sort conversations in the left sidebar by worktree.

**Fixes:**

*   Improved LaTeX support: the agent has a better understanding and awareness of its ability to output LaTeX-rendered math text.
*   Improved MCP server stability: increased resilience to unresponsive MCP servers and improved browser agent self-troubleshooting abilities when using the Chrome DevTools MCP server.
*   MCP server schema compatibility: the mcp\_config.json schema now accepts url in addition to serverUrl as a field.
*   New entries in the sensitive paths list: .vscode and .cache are now recognized as sensitive paths that require explicit user confirmation before the agent can access them.

---

### [v2.0.11](/releases?tab=hub&version=2.0.11 "View release 2.0.11")

June 3, 2026

### Antivirus and Open IDE fixes

Startup and Open IDE button fixes

**Fixes:**

*   Fixed an issue that occurs when certain antivirus products are installed that caused a dark blank screen on app startup.
*   Fixed some bugs related to the Open IDE button.

---

### [v2.0.10](/releases?tab=hub&version=2.0.10 "View release 2.0.10")

May 28, 2026

### AGY 2.0 Bug fixes

AGY 2.0 Bug fixes

**Improvements:**

*   Various reliability and usability improvements

**Fixes:**

*   G1 credit bug fix

---

### [v2.0.6](/releases?tab=hub&version=2.0.6 "View release 2.0.6")

May 22, 2026

### Antigravity IDE integration

Added integration with Antigravity IDE.

**Improvements:**

*   Add an install IDE button if Antigravity IDE is not installed.
*   Add an open IDE button if Antigravity IDE is installed which allows you to open the current project in Antigravity IDE.

---

Model launch·May 19, 2026

### Gemini 3.5 Flash

Gemini 3.5 Flash launched at Google I/O 2026 as the default Gemini Flash model in Antigravity, built for agentic coding and long-horizon tasks.

[ Read on the Antigravity blog](/blog/gemini-3-5-flash-in-google-antigravity)

---

### [v2.0.1](/releases?tab=hub&version=2.0.1 "View release 2.0.1")

May 19, 2026

### AGY 2.0 Bug Fixes

Antigravity 2.0 Launch bug fixes.

**Fixes:**

*   Fixed project migration issues for projects with CJK characters in their titles.
*   Fixed an issue that caused duplicate projects to be created when importing from Antigravity 1.0.
*   Resolved an issue where Google One credits were not being applied or utilized.

---

## Antigravity CLI

### [v1.5.16](/releases?tab=cli&version=1.5.16 "View release 1.5.16")

Latest

November 24, 2026

### Live step checklist, `-r` resume alias, `~/.agents/skills` discovery, and Auto mode updates.

Version 1.5.16 introduces a live step checklist during multi-step turns, `-r` and `--resume` CLI flags, discovery of user-global skills in `~/.agents/skills`, and refined Auto mode permissions, alongside several fixes for macOS SSH keychain sign-in, `agy acp` subagent prompts, and Remote Control voice dictation.

**Improvements:**

*   Added `-r` and `--resume` command-line flag aliases for `--conversation` so you can resume a specific conversation by ID with `agy -r <id>` or `agy --resume <id>`.
*   Added a live step checklist under the status line above the prompt during multi-step interactive turns: when the agent tracks its steps with `update_steps`, the status line shows `N/M steps` (plus any skipped or failed count) and an open checklist of up to seven steps (`⋮ N earlier` and `⋮ N more` on longer lists) that hides automatically once all steps finish.
*   Added discovery of user-global skills in `~/.agents/skills`, so cross-tool Agent Skills appear in `/skills`, `/` autocomplete, and agent turns, with skills in `~/.gemini` taking precedence on name collisions.
*   Improved elapsed timers while the agent is working: the status line above the prompt now times thinking (`Thinking... 12s`) and each running tool (`Running command... 18s`) separately, resetting between phases and tools, and `Thought for <duration>` headers in the transcript now count only thinking time instead of including tool runs and response streaming.
*   Improved model quota tracking during turns lasting a minute or longer by refreshing your quota periodically while the agent streams, so `/usage`, `/quota`, and custom `statusLine` commands stay current before the turn finishes.
*   Improved the `full screen (altscreen)` rendering mode to keep the prompt bar anchored at the bottom of the terminal on new, short, or `Ctrl+L`\-cleared conversations instead of starting near the top and sliding down as messages arrive.
*   Changed Auto mode (the default `Agent Mode`) to allow creating or editing files outside the workspace without asking when the file is inside a version-controlled repository (such as Git, Jujutsu, or Mercurial) or when the change only adds new content (creating a new file, appending, or inserting text without replacing existing lines); previously Auto mode asked before every outside-workspace file write or edit. Overwriting or replacing lines outside a repository, hidden paths, VCS and hook metadata such as `.git` and `hooks.json`, and system and startup folders still ask for approval, and your `ask` and `deny` permission rules and organization policies still apply.
*   Changed `pluginControls.pluginsDisabled` in managed admin settings and Gemini Enterprise plugin controls to keep built-in plugins enabled while still blocking installed, workspace, and marketplace plugins and plugin commands; previously it disabled built-in plugins as well.

**Fixes:**

*   Fixed failed and timed-out shell commands showing a green status dot instead of a red one in `low` and `high` verbosity, `/thinking`, and expanded (`Ctrl+O`) transcript views, while keeping canceled commands gray.
*   Fixed typing a custom write-in answer to an agent or subagent question hiding the terminal cursor at the bottom of the screen and misplacing IME composition text (such as Korean, Japanese, or Chinese); the hardware cursor now tracks your editing position.
*   Fixed running `agy` over SSH on macOS always bypassing your existing macOS Keychain sign-in and asking you to sign in again; when your login Keychain is unlocked, `agy` now reuses it and falls back to file-based token storage when locked.
*   Fixed `agy acp` stalling for 60 seconds when a subagent or workflow agent requested tool approval or asked a question in `default` or `accept-edits` mode; subagent permission requests, form prompts, and questions now forward to the editor and route your answers back to the subagent.
*   Fixed `/swarm` board wakeup notifications being attributed to whichever swarm member last opened the swarm instead of `"system"`, which could cancel member-scoped timers early and crowd out coordinator instructions when a worker's conversation compacted.
*   Fixed voice dictation in the Remote Control browser view recording an audio file attachment instead of transcribing speech into the message box (and hiding the microphone button in comment boxes), or failing to start microphone capture under the browser's content security policy.
*   Fixed voice dictation failing or timing out when starting in long conversations with large file reads or command outputs, and stalling when stopping a recording in the Remote Control browser view after out-of-order audio chunks.
*   Fixed opening, playing, or downloading audio and video files larger than 20 MB (up to 200 MB) in remote conversations in the Remote Control browser view failing with `File exceeds the 20MB display limit`.
*   Fixed navigating back from a conversation to the mobile home screen in the Remote Control browser view resetting the projects and conversations list to the top instead of restoring your scroll position.

---

### [v1.5.15](/releases?tab=cli&version=1.5.15 "View release 1.5.15")

November 23, 2026

### Auto-compaction threshold controls, Remote Control UI refinements, and ACP session fixes.

Antigravity CLI 1.5.15 adds customizable auto-compaction thresholds across eligible models, updates default Orchestrator thinking effort and conversation retention policies, refines the Remote Control browser view and Tokyo Night color scheme, and resolves multiple issues with ACP session handling, `/config` rendering warnings, and `/btw` side questions.

**Improvements:**

*   Added an auto-compaction threshold row under the capacity header in `/context`, and updated `AGY_CLI_AUTO_COMPACT_OVERRIDE` to support all eligible models: pass a token count (`700000`), a `K` or `M` shorthand (`800K`, `0.5M`), or a percentage (`80%`) up to the model's context window to set when conversations compact, and see the active override in `/context` and `/model`.
*   Improved text contrast in the `tokyo night` color scheme so expanded thoughts, tool output, and dimmed hints stand apart from agent responses while staying easy to read.
*   Improved the project picker on the home screen and new-conversation panes of the Remote Control browser view: it now shows a flat, scrollable list of projects sorted by recency instead of a three-item `Recent` group and nested submenus, and when remote environments are available, places the `This Computer` / `Remote` picker ahead of the project picker to filter projects by environment, remember your last-used project in each one, and open local GitHub projects remotely from `Clone from This Computer`.
*   Improved the queued-messages card in the Remote Control browser view when the agent's main turn has finished but background work is still holding the queue: instead of `Sends after agent finishes working`, the header now shows `Waiting on ...` with the active subagent count and up to two non-daemon background task or timer titles, while daemon tasks such as dev servers don't hold the queue and `Send Now` still sends right away.
*   Improved permission prompts in the Remote Control browser view by bolding the target folder path, command pattern, or domain in "always allow" option labels, updating live when you edit the target, so the scope a rule grants stands out at a glance.
*   Changed the default thinking `Effort` for the `Orchestrator` row's `Planner` and `Executor` roles in `/model` to `high` when available (falling back to the model family's highest offered level otherwise); previously unset roles and newly selected model families defaulted to the family's highest level, such as `xhigh` or `max`. Your saved `"orchestrator"` choices in `settings.json` are unchanged.
*   Changed local conversation storage to keep all saved conversations in `~/.gemini/antigravity-cli/conversations` by default; previously the CLI pruned older saved conversations beyond the `500` most recent at startup.

**Fixes:**

*   Fixed `/btw` side questions in conversations using `Orchestrator` dropping plan-and-execute instead of inheriting your configured `Planner` and `Executor` models and thinking `Effort`.
*   Fixed `/config` showing a false `⚠ terminal does not support alt screen` warning under `Rendering Mode` in Windows PowerShell and Command Prompt consoles when `TERM` is unset.
*   Fixed `/config` running `Rendering Mode` warnings (such as `⚠ alt screen unavailable - run ssh -t`) into the setting description in dim text, saying `terminal "unknown"` when the terminal name is unavailable, and cutting off multi-line setting descriptions past three lines.
*   Fixed `agy acp` replying to `session/load` before finishing history replay (or cutting off replay after 2 seconds on long conversations), dropping active permission or question prompts when attaching to a running session, and returning JSON-RPC error `-32603` instead of `-32002` when a session ID does not exist.
*   Fixed `agy acp` skipping leading slash commands or skills (such as `/plan` or `/compact`) when the editor attached files, selections, images, or links ahead of the prompt text, dropping empty (`0`\-byte) attached files, and treating web URLs or line-range resource links as local file paths.
*   Fixed `agy acp` ending a `session/prompt` turn as soon as the agent's initial reply finished while non-daemon background tasks or subagents were still running; the turn now stays open across background wake-ups until that work finishes and reports the combined token usage, while daemon tasks such as dev servers still let the turn end right away.
*   Fixed `agy acp` leaving in-progress tool calls stuck open in the editor when a turn is interrupted or canceled with `session/cancel`, and omitting error messages on failed tool calls that produced no command or diff output.
*   Fixed splitting a terminal tab in the side panel of the Remote Control browser view reloading the terminal and losing its scroll position and focus, kept the oldest pane as the group's lead pane and tab title when new split panes are added, and moved off an exited terminal tab when another terminal opened at the same time.
*   Fixed the keyboard- and screen-reader-focusable `Load older messages` pill at the top of long conversations in the Remote Control browser view clipping against the mobile title bar, scrolling back to the bottom of the chat when focused or clicked, and letting `Esc` close an enclosing mobile drawer instead of dismissing the pill.

---

### [v1.5.14](/releases?tab=cli&version=1.5.14 "View release 1.5.14")

November 21, 2026

### Live thinking stream, swarm board overview, remote plan mode, and Orchestrator model controls

Antigravity CLI 1.5.14 adds `/thinking` for live thinking streaming, a live `Overview` section in `/swarm board`, `plan` mode for `--remote-agent` sessions, and configurable `Planner` and `Executor` models for the Orchestrator, alongside security and stability fixes.

**Improvements:**

*   Added `/thinking` (`/thinking [on|off]`, saved as `"showThinking"` in `settings.json` and off by default) to stream the model's full thinking live in the transcript while it thinks and keep finished thoughts expanded without pressing `Ctrl+O`.
*   Added a live `Overview` section to `/swarm board` on terminals at least 28 rows tall, showing the swarm's goal, overall task progress (`Overview · N of M tasks done` and any blocked count), and up to six workstream threads with status indicators for which workers are working, in review, waiting on a peer, failed, or done.
*   Added `plan` mode to `--remote-agent` sessions, so a remote agent can research and write a plan for your review before editing files or running commands: switch to it with `Shift+Tab`, start in it with `--mode plan`, or choose `plan` under `Agent Mode` on the `Remote Agent` tab of `/config`.
*   Added an `Agent Mode` setting (`default`, `accept-edits`, and `plan`) to the `Remote Agent` tab of `/config` in `--remote-agent` sessions: choosing a mode saves it as your default for new remote sessions and updates the current conversation, while `Shift+Tab` switches modes for the session without changing your saved default and `--mode` overrides a resumed conversation's saved mode.
*   Added a `Switch to RTL text direction` button to the header of Markdown (`.md`, `.markdown`) and `.txt` file tabs in the side panel of the Remote Control browser view, so right-to-left prose renders cleanly without paragraphs that start with English words snapping left, while code blocks and line numbers stay left-to-right.
*   Improved the `Orchestrator` row in `/model` on consumer plans in local sessions so you can pick both its `Planner` and `Executor` models and each one's thinking `Effort` (saved under `"orchestrator"` in `settings.json` and `--settings`): press `Tab` or `Shift+Tab` to move between `Planner`, `Executor`, and their `Effort` sliders, use `←` and `→` to change the focused choice, and see the active planner next to `Orchestrator` in the status line.
*   Improved expanded tool groups in `medium` verbosity: expanding a group with `Ctrl+O` or by clicking now keeps the summary header's colors, including red status markers on failed runs, instead of dimming it to gray, and indents the expanded tool calls behind a `│` gutter.
*   Improved permission prompts for creating or editing a file outside the workspace in the Remote Control browser view: the "always allow" options now suggest the enclosing repository or project folder (or the parent folder when there is none) instead of only that single file, while sensitive files such as `.env` or SSH keys and broad folders such as your home directory or `/tmp` stay limited to the exact file, and editing the target path in the prompt overrides the suggestion.
*   Improved turns that launch several subagents in a row in the Remote Control browser view: consecutive subagent launches now collapse into a single `Started N subagents` row (`Starting N subagents` while launching) that you can expand to see and open each subagent.
*   Changed Auto mode (the default `Agent Mode`) to allow reading files outside the workspace without asking for approval; previously Auto mode prompted before reading outside the workspace unless `Non-Workspace Access` was turned on in `/config`. Writing or editing files outside the workspace still asks for approval, and your `ask` and `deny` permission rules, protected configuration files such as `mcp_config.json`, other projects' conversations, and organization policies requiring outside-workspace file review still apply.

**Fixes:**

*   Fixed a security issue on Windows where network (UNC), device, and NT object paths in workspace permission rules, `@` file mentions, plugins, `sidecars.json`, and custom agents could trigger a lookup that sent Windows credentials to a remote host; those paths are now rejected without being accessed.
*   Fixed model responses that error out, are canceled, or are cut off partway through running partial tool calls from the incomplete response or resending that broken attempt on retry, which could make later turns fail with thinking-signature validation errors.
*   Fixed wide Markdown tables in agent responses cutting off column headers with `…` and squeezing text columns until words broke mid-word on narrow terminals; headers now wrap and columns are sized to keep words intact while breaking long paths and URLs.
*   Fixed `/plugin`, `agy plugin list`, `agy plugin enable`, and `agy plugin install` listing the wrong skills, subagents, MCP servers, and hooks for plugins whose `plugin.json` declares an Agent Plugins `$schema` (such as reading `mcp_config.json` instead of `mcp.json` or reporting `hooks.json` as hooks named `$schema` and `hooks`), and fixed the `agy plugin install` summary cutting off subagent names at a `.`.
*   Fixed `agy plugin install <plugin>@<marketplace>` failing with `unknown marketplace` when you connect with a `GEMINI_API_KEY` instead of a saved sign-in.
*   Fixed plugin suggestions in agent responses telling you `The <id> plugin needs you to sign in. Open /plugin to sign in.` with a raw marketplace catalog ID even when the plugin was not installed; they now say `Open /plugin to install or sign in to this plugin.`
*   Fixed the status line permanently showing a red `AI: Out of credits` warning when AI credits are enabled and your credit balance is `0`, even while normal model quota is still available; the status line now shows AI credits only when you have a positive balance.
*   Fixed `--remote-agent` sessions offering local-only and custom models that remote agents cannot run, and showing an unexplained error when a model is unavailable remotely: `/model` now marks models that remote agents don't support as `not available for remote agents` and omits local custom models, and requests with an unsupported model report `<model> isn't available for remote conversations yet. Choose another model and try again.`
*   Fixed pressing `Esc` right after submitting a message, while the CLI already showed `esc to cancel` during pre-send checks, failing to stop the message from being sent and running a full agent turn; canceling in that window now aborts the send and shows `Message not sent: canceled before it was sent`.
*   Fixed pressing `Esc` to cancel a turn while it is still tearing down clearing the `Interrupted` status hint and rejecting an immediate follow-up message with `executor has not processed the previous input yet`; the `Interrupted` hint now stays visible and follow-up messages queue until cancellation finishes.
*   Fixed command hooks in `hooks.json` on Linux and macOS leaving child processes running in the background after a hook times out or is canceled; stopping a hook now terminates its entire process group.
*   Fixed `run_workflow` failing with `workflow syntax error: 'return' outside function` when a Python workflow script ends with a top-level `return` statement; a trailing `return` is now evaluated as the workflow's result.
*   Fixed pressing `Stop` right after submitting a follow-up message in the Remote Control browser view, before the message finished sending, dropping your message; it is now put back in the message box with its `@` mentions, attachments, and review comments, after anything new you've started typing.
*   Fixed clicking `Send Now` on a queued message in the Remote Control browser view clearing or overwriting a draft, attachments, or review comments you were typing in the message box, and kept multiple `Send Now` clicks in order.
*   Fixed inline comments added to code and other non-Markdown artifacts in the side panel of the Remote Control browser view leaving the `Review` button at zero comments, missing comment-count badges in the sidebar and Overview Panel, and splitting into separate pills when you click `Proceed`.
*   Fixed the message box in the Remote Control browser view on iPhone either sliding behind the on-screen keyboard or floating with a blank gap above it in conversations, on the home screen, and in side-panel drawers such as subagent tabs.

---

### [v1.5.13](/releases?tab=cli&version=1.5.13 "View release 1.5.13")

November 19, 2026

### Gemini 4 Neon support, column-aware table selection, faster multi-step tasks, and ACP fixes.

Antigravity CLI 1.5.13 adds support for Gemini 4 Neon via ADC and enterprise model gateways, introduces column-aware mouse selection for Markdown tables, and speeds up multi-step agent tasks by batching independent operations. This release also resolves several issues across custom model configurations, non-QWERTY keyboard shortcuts, ACP editor integrations, and the Remote Control browser view.

**Improvements:**

*   Added Gemini 4 Neon (Low, Medium, High, and XHigh) to `/model` and `--model` when you sign in with Application Default Credentials (`AGY_ADC_AUTH`), and added support for Gemini 4 Neon through an enterprise model gateway.
*   Improved mouse selection in Markdown tables in the `full screen (altscreen)` rendering mode and the artifact viewer: a drag that starts in a table now follows its columns, so you copy only the text of the column you drag in, or whole cells separated by tabs when you drag across columns, instead of the borders and the text of neighboring columns.
*   Improved how the agent works through multi-step tasks: it now runs independent searches, file reads, and edits together in one step and chains related shell commands into a single command, so tasks take fewer turns.

**Fixes:**

*   Fixed custom models in `settings.json` ignoring `modelFeatures` flags set to `false`, such as `supportsThinking` and `supportsToolCalls`, so the CLI no longer requests thinking or tool calls from a model you've marked as not supporting them.
*   Fixed agents starting a swarm on their own when you hadn't typed `/swarm`, which can use far more of your quota than a single agent; the swarm skill is no longer offered to the agent, and `/swarm` works as before.
*   Fixed `Ctrl` and `Alt` shortcuts, such as `Ctrl+C` and `Ctrl+D`, acting as a different key on non-QWERTY keyboard layouts like Neo2, Dvorak, AZERTY, or German QWERTZ in terminals such as Ghostty; shortcuts now follow your keyboard layout.
*   Fixed `Enter` adding a new line instead of running the command in `!` shell mode when Vim mode is on.
*   Fixed `agy update` on Android (Termux) failing with a `directory /apex/com.android.runtime/bin is not fully accessible` error.
*   Fixed the `/config` hint for the `Send Immediately` option of `Queued Messages`, which said it interrupts the agent; it now says your message joins the current turn and the agent reads it after its current step.
*   Fixed the `status` of `--output-format json` and `stream-json` results reading `ERROR`, with the error of a failed attempt, for runs that succeeded after the CLI retried a model request; they now report `SUCCESS`.
*   Fixed `agy acp` running the agent's shell commands in the directory the editor launched it from, such as your home directory, instead of the session's project folder.
*   Fixed `agy acp` ignoring the file contents an editor attaches to a prompt, such as a file with unsaved changes in Zed; the agent now sees the editor's copy instead of the last saved version on disk.
*   Fixed model pickers in editors connected through `agy acp`, such as Zed and JetBrains AI Chat, showing internal `MODEL_PLACEHOLDER_...` IDs and several rows with the same name when you use an enterprise model gateway; each model is now listed once under its model ID, and models that share a name show their ID next to it.
*   Fixed `agy acp` showing an `API error (attempt N)` message in the editor's chat each time the CLI retried a model request, even when the retry succeeded; retries are now silent, as in the terminal, and the chat shows an error only when every retry fails.
*   Fixed the built-in `/antigravity-guide` skill reading a redirect notice instead of the page when the agent looked up the Antigravity docs or changelog to answer your questions, such as what's new in the latest release.
*   Fixed the Remote Control browser view jumping when you answer a permission prompt; the conversation now stays where you were reading instead of sliding down as the prompt closes.
*   Fixed permission prompts in the Remote Control browser view resetting after a brief connection drop, which lost the option you had picked, your edits to the command or path, and anything you had typed for the `No` option.

---

### [v1.5.12](/releases?tab=cli&version=1.5.12 "View release 1.5.12")

November 19, 2026

### Remote Control split view, Gemini 4 Neon API key support, and faster conversation forking.

Antigravity CLI 1.5.12 introduces split view in the Remote Control browser view, adds Gemini 4 Neon support when connecting with a `GEMINI_API_KEY`, improves `/fork` speed for large conversations, and resolves several network retry, rendering, and Remote Control bugs.

**Improvements:**

*   Added split view to the Remote Control browser view, so you can keep several conversations open side by side: choose `Split Right` or `Split Down` from the `Split` submenu of a conversation's menu in the sidebar or of the ⋮ menu in its title bar (not available on phones).
*   Added Gemini 4 Neon (Low, Medium, High, and XHigh) to `/model` and `--model` when you connect with a `GEMINI_API_KEY`.
*   Added a scroll position indicator to the `full screen (altscreen)` rendering mode: while you're scrolled up, the line above the prompt shows how much of the conversation is below what you're reading, such as `↓ 25 lines · 2 turns`.
*   Improved Markdown headings in agent responses and artifacts, which now show only their text, set apart by bold, italic, or underline, instead of starting with `##` to `######` markers that looked like Markdown that failed to render.
*   Improved `/fork` for conversations whose artifact folder has grown large, for example after the agent cloned a repository or kept build output in `scratch/`: the fork now leaves those files with the original conversation and points the forked agent to them instead of copying every file, so forking takes seconds instead of up to an hour, and deleting the original conversation also deletes those files.
*   Improved scrolling back through a long conversation in the Remote Control browser view: `Loading older messages…` now shows while earlier messages load, and if they fail to load, `Couldn't load older messages · Retry` lets you try again instead of the view retrying silently every time you scroll up.
*   Improved Auto mode's review of commands that would leave the terminal sandbox so it decides faster, times out less often, and asks you to approve safe commands less often: when the review runs on Gemini 4 Hydrogen, it now uses medium instead of high thinking.

**Fixes:**

*   Fixed agent turns stopping with an error after a brief connection problem, such as a connection the server reset, a model response that broke off partway through, or the network not being ready yet right after your computer wakes from sleep; the CLI now retries these requests automatically.
*   Fixed Remote Control, `--remote-agent`, and voice dictation being offered when you connect with a `GEMINI_API_KEY`, where they could only fail, for example with a Remote Control link that never connected: `--remote-control` and `--remote-agent` now exit with code 2 at launch, and `/remote-control`, `/voice`, and `/record` are left out of autocomplete and `/help` and explain that they aren't available with a Gemini API key.
*   Fixed the status line showing a red `AI: Out of credits` when you connect with a `GEMINI_API_KEY` and AI credits are turned on in your settings; API keys don't use AI credits, so that status and the `Use AI Credits` setting in `/config` no longer appear.
*   Fixed copying a long prompt with the mouse in the `full screen (altscreen)` rendering mode putting a line break wherever the prompt wrapped on screen; a prompt you sent, or the text in the prompt box, now copies as you typed it.
*   Fixed bold text next to Chinese, Japanese, or Korean text showing its `**` markers when the bold part starts or ends with punctuation, such as `**注意：**这里`.
*   Fixed the Remote Control browser view crashing on a conversation that contains `@` mentions pasted back from a Markdown export, such as Google Docs' Copy as Markdown; such mentions now paste as plain text, and affected conversations open normally again.
*   Fixed pressing `Enter` in the Remote Control browser view sending your message while the send button was disabled, such as before an attachment finished uploading or while the conversation was still loading; `Enter` now waits until you can send, and your draft stays in the message box.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

### [v1.5.11](/releases?tab=cli&version=1.5.11 "View release 1.5.11")

November 18, 2026

### Drag-to-mention subagents, native Vim undo behavior, and remote plugin validation

This release introduces drag-to-mention for subagent tabs in the Remote Control browser view, refines Vim mode undo behavior, and expands `agy plugin validate` to support `.zip` files and GitHub URLs, alongside fixes for API key quota commands, UTF-8 BOM plugin manifests, and large file uploads.

**Improvements:**

*   Added dragging a subagent's tab from the side panel into the message box in the Remote Control browser view, which adds an `@` mention of that subagent's conversation to your message.
*   Improved undo in Vim mode to work like Vim: `u` now undoes one command at a time instead of grouping edits made close together, a change that enters Insert mode, such as `cw` or `o`, undoes together with everything you typed before `Esc`, and undoing or redoing an operator such as `dd` or `diw` puts the cursor at the start of the changed text.
*   Improved `agy plugin validate` so you can check a plugin before you install it: besides a local folder, it now accepts a plugin `.zip` file, an `https://` link to one, or a GitHub repository URL, using `https://github.com/<owner>/<repo>/tree/<branch>/<path>` for a plugin in a subfolder.
*   Changed file and artifact tabs in the side panel of the Remote Control browser view to open with their sidebar closed, so the file or artifact gets the panel's full width; previously the file tree or artifact list opened on its own whenever the panel was wide enough, and you can still open it with `Toggle sidebar` in the tab's header.

**Fixes:**

*   Fixed `/usage`, `/quota`, and `/credits` loading forever or showing an empty quota when you connect with a `GEMINI_API_KEY`, which has no account quota to show; they are now left out of autocomplete and `/help`, running one explains why and points you to the key's usage in AI Studio, and in `-p` runs they exit with code 2.
*   Fixed plugins whose `plugin.json` starts with a UTF-8 byte order mark (BOM), as some Windows editors save it, not loading even though `agy plugin install` reported success, and `agy plugin validate` rejecting them.
*   Fixed files larger than a few megabytes, such as photos and videos, failing to upload when you attach them in the Remote Control browser view; attachments up to 20 MB now upload.
*   Fixed clicking a quote in one of your messages in the Remote Control browser view doing nothing when the quoted passage was too far back in a long conversation to have loaded yet; the view now loads that part of the conversation and scrolls to the passage.
*   Fixed installing the CLI printing routine progress messages as lines starting with `ERROR: logging before google.Init`, which made a successful install look like it had failed.

---

### [v1.5.10](/releases?tab=cli&version=1.5.10 "View release 1.5.10")

November 17, 2026

### Remote agent accept-edits mode, Orchestrator for Enterprise/ADC, and Remote Control updates

Version 1.5.10 adds accept-edits mode for remote agent sessions, enables the Orchestrator model for Gemini Enterprise and ADC accounts, and introduces new navigation, quoting, and overview features to the Remote Control browser view alongside memory, rate-limit, and sandbox improvements.

**Improvements:**

*   Added `accept-edits` mode to `--remote-agent` sessions: `Shift+Tab` now switches between the default mode and `accept-edits` instead of doing nothing. Sessions still start in the default mode, where the remote agent now asks before each file edit in its workspace, so you may see edit approval prompts you didn't get before; switch to `accept-edits` to let edits go ahead without asking.
*   Added the Orchestrator model to `/model` for Gemini Enterprise accounts and sign-ins with Application Default Credentials (`AGY_ADC_AUTH`): it plans with Gemini 4 Carbon (High) and hands the plan's execution to Gemini 4 Hydrogen (High), and it appears when you can select both of those models.
*   Added a conversation navigator to the Remote Control browser view: a rail with a mark for each of your prompts previews the prompt when you hover over it and jumps to it when you click, and `[` and `]` jump to the previous or next prompt.
*   Added a `Quote` button to the Remote Control browser view: select text in an agent response and click `Quote` to add it to your next message as a quote.
*   Added clickable links to the message box and your sent messages in the Remote Control browser view: a web address you type or paste opens with `Cmd+click` (`Ctrl+click` on Windows and Linux) or a middle-click, while a plain click still places the cursor.
*   Added the time left to timers the agent sets, in the Remote Control browser view: each running timer in `Background Tasks` shows a countdown such as `59m left`, and when a timer is all that's running, the status line reads, for example, `Waiting for 1h timer · 59m left`.
*   Improved rate-limit handling: when the model API asks the CLI to wait before retrying, the CLI now waits and retries for delays of up to 4 minutes instead of stopping the turn when the delay is longer than 30 seconds, so per-minute rate and capacity limits no longer end your turn, while spend-cap, prepaid-balance, and weekly quota errors now stop the turn right away.
*   Improved `/model` when your plan offers more than one Orchestrator planner: the separate `Orchestrator (Carbon)` and `Orchestrator (Argon)` rows are now a single `Orchestrator` row with a `Planner` choice that you change with `←`/`→` or `Tab`, while `--model` and saved settings keep using the full names.
*   Improved switching to a conversation that's already open in long sessions: `/resume <id>` back to it and the switch after `/fork` no longer load the conversation's whole history first, so they no longer pause for a second or more, and `/btw` and `/help` side questions start faster too.
*   Improved memory use in long sessions: the CLI now keeps only recently used conversation steps in memory and reloads older ones from disk when it needs them, instead of holding every step for as long as the conversation is open, and it no longer loads every earlier subagent's full history at the start of each turn, which could take several GiB in sessions that ran many subagents.
*   Improved click-to-expand in the `full screen (altscreen)` rendering mode: items you can click, such as `(ctrl+o to expand)` hints, thoughts, expanded tool groups, and the pinned prompt, now highlight when you hover over them.
*   Improved the side panel in the Remote Control browser view: files and reviews open in tabs that come back when you reload the page, and a new Overview Panel, opened from the title bar or with `Cmd+Option+O` (`Ctrl+Alt+O` on Windows and Linux), lists the conversation's artifacts, modified files, subagents, and background tasks.
*   Changed the terminal sandbox to block sandboxed commands from reading `~/.config` (or your `XDG_CONFIG_HOME`) and, on Windows, `AppData\Roaming` by default, since other programs keep settings and tokens there; previously they were readable. The settings of common developer tools such as Git, Go, npm, and Python stay readable, `~/.git-credentials` is now blocked, and you can still allow other paths explicitly in your sandbox rules.

**Fixes:**

*   Fixed Auto mode asking for approval to read files outside the workspace even when `Non-Workspace Access` is turned on in `/config`; Auto mode now honors that setting.
*   Fixed long, high-effort model responses being canceled and restarted from scratch when the model went more than 5 minutes without sending anything while it was still thinking; the CLI now waits up to 10 minutes before it treats a silent response as stalled.
*   Fixed turns failing with `model output must contain either output text or tool calls`, or the conversation compacting far earlier than needed, after the agent read very large files, such as multi-megabyte PDFs, before the conversation's first compaction.
*   Fixed a rare race that could leave a new conversation unusable, with every message failing with `trajectory not found` even after a restart, when the conversation was created while the CLI was listing saved conversations, such as at startup or when an editor connected through `agy acp` refreshed its session list.
*   Fixed `agy acp` holding back what the agent did after a turn ended: when a background task or subagent finishes and wakes the agent, its replies, tool calls, and permission requests now reach the editor right away instead of at your next prompt, so the agent no longer waits on a permission request the editor never showed.
*   Fixed `agy acp` leaving a session's subagents and background tasks, such as dev servers, running after the editor canceled a prompt or closed the session, where they could keep working and wake the conversation again; canceling or closing now stops them, and closing does so even when no prompt is running.
*   Fixed signing in to a plugin right after installing it from `/plugin`, where pasting the code from its sign-in page could fail with "The sign-in link changed. Open the new one above, then paste its code."
*   Fixed plugins running while your organization turns them off with `pluginsDisabled` in managed admin settings: plugin MCP servers and other plugin processes no longer start before sign-in finishes, and they now stop as soon as an administrator turns plugins off during a session.
*   Fixed skills whose `SKILL.md` has no `name` in its frontmatter: they were all named `SKILL`, so only the first one loaded and the rest were silently dropped; each is now named after its folder, and `agy plugin validate` reports that name.
*   Fixed the agent writing LF line endings when it appends to a file that uses CRLF line endings, as is common on Windows, which left the file with mixed line endings and made later multi-line edits to it fail with `target content not found`; appended text now uses the file's own line endings.
*   Fixed OSC 7501 terminal status showing the session as done while the agent was paused waiting for background subagents or tasks to finish; the terminal's tab or window now shows it as working until that work ends, and daemon tasks such as dev servers don't count.
*   Fixed typing in the Remote Control browser view: with Chrome on Android, `Backspace` on the on-screen keyboard could stop deleting characters and later text could land in the middle of a word, and after typing with an input method or a phone keyboard's suggestions, `Enter` could add a new line instead of sending your message.
*   Fixed scrolling up through a long agent turn in the Remote Control browser view, where the view could jump back down instead of reaching your prompt.
*   Fixed the permission prompt in the Remote Control browser view letting the number or arrow keys select and submit an unavailable "always allow" option when one of your ask rules or a hook requires you to confirm each time; the keyboard now skips those options, as clicking already did.
*   Fixed the model selector in the Remote Control browser view switching to `No Model Selected` after a brief connection or server error; it now keeps your account and model list until the next successful refresh.

---

### [v1.5.9](/releases?tab=cli&version=1.5.9 "View release 1.5.9")

November 14, 2026

### Added run\_workflow tool, admin pluginControls, faster Auto mode reviews, and MCP security fixes

This release introduces the run\_workflow tool for parallel subagent Python workflows and adds pluginControls to managed admin settings, alongside improvements to Auto mode reviews, /resume performance, and /browser MP4 recordings, as well as several security and reliability fixes.

**Improvements:**

*   Added the `run_workflow` tool for everyone: the agent can run a Python workflow script that fans work out to many subagents in parallel or in stages and then combines their results. It uses the Python bundled with the CLI, so you don't need Python installed.
*   Added a `pluginControls` section to managed admin settings, so organizations that don't use Gemini Enterprise can control plugins too: `pluginsDisabled` stops all plugins from loading, including built-in ones, and blocks installing or enabling them, while `marketplaceDisabled` turns off the plugin marketplace but keeps installed plugins working. Gemini Enterprise users keep following their organization's Cloud Console policy.
*   Improved Auto mode's review of commands that would leave the terminal sandbox, so it decides faster and times out less often: the reviewer can now search the conversation, list directories, and search files directly instead of starting a sandboxed command for each check.
*   Improved `/resume`: the conversation picker no longer fetches the full history of every open conversation, so it no longer stalls on "Loading conversations..." in long sessions, and `/resume <id>` now accepts any prefix that matches exactly one conversation, such as the short ID shown in the status line, and reports `conversation <id> not found` for an unknown ID instead of silently opening the picker.
*   Improved `/browser` subagent session recordings, which are now `.mp4` files made with Chrome's built-in screen recording instead of `.webm`.

**Fixes:**

*   Fixed a security issue where custom headers configured for an HTTP MCP server, such as API keys, could be forwarded to a different host when the server responded with a redirect; they are now sent only to the configured server's own origin.
*   Fixed the terminal UI accepting malformed or implausible window-size reports, such as negative or extremely large dimensions from stray escape sequences, which could make the CLI freeze or use excessive memory; these reports are now ignored.
*   Fixed several `agy acp` issues: a session no longer fails with "Authentication required" after `agy acp --login` when `settings.json` names an auth method that has no credential (such as `gemini-api-key` without `GEMINI_API_KEY`), because the CLI now falls back to your saved login; prompts no longer fail when the ACP client passes an MCP server whose name contains spaces or other special characters; a failed turn now reports its specific error, such as a model or quota error, instead of "Agent execution terminated due to error."; and the diffs sent for completed edits no longer carry an extra trailing newline in `oldText` and `newText`.
*   Fixed more cases of files saved with a UTF-8 byte order mark (BOM) being mishandled: `"modelProvider"` in `settings.json` is now honored on the first run, `agy acp` now loads your settings and authentication options instead of falling back to defaults, and `agy plugin validate` now runs all of its checks on such a `hooks.json` and reports the real syntax error and line instead of blaming the BOM.
*   Fixed `-i`/`--prompt-interactive` together with `--remote-agent` and `--conversation` or `--continue`: the prompt is now sent to the resumed conversation after its history loads, instead of starting a new conversation, and it is handled like typed input, so it shows right away, waits behind a running turn, and reports a failed send.
*   Fixed `!` shell commands on Windows: PowerShell no longer drops double quotes, so commands like `! git commit -m "two words"` run exactly as typed, and quitting the CLI or killing the task in the tasks panel now also ends the programs the command started instead of leaving them running and the task marked as running.
*   Fixed `/copy` and other clipboard actions on Windows over SSH: the copy now reaches your local clipboard, and the copied text is no longer written to the CLI log file.
*   Fixed scheduled automations on Windows receiving only the first line of a multi-line prompt; each scheduled or manually triggered run now gets the full prompt.
*   Fixed the macOS "Keychain Not Found" dialog reappearing about once an hour: after a keychain write fails, the CLI now saves your sign-in token to its file-based storage for the rest of the session instead of retrying the keychain on every token refresh.
*   Fixed a race where reloading MCP servers while several subagents were starting could launch duplicate MCP server processes, leaving some subagents with broken MCP tools or failed sign-ins.
*   Fixed MCP server and plugin OAuth sign-in on machines without an IPv4 loopback address, such as IPv6-only VMs; the sign-in callback now falls back to `[::1]` when `127.0.0.1` is unavailable instead of failing silently.
*   Fixed signing in to a plugin from `/plugin` sometimes reporting that the sign-in didn't finish when it had just succeeded.
*   Fixed tool groups jumping around when expanded with `Ctrl+O`: the collapse hint now stays on the same line as the expand hint, and in low verbosity the token summary line no longer disappears from the expanded view.
*   Fixed the model selector in the Remote Control browser view on phones, where the list could not be scrolled by touch past the first screen, so models near the end of the list could not be selected.

---

### [v1.5.8](/releases?tab=cli&version=1.5.8 "View release 1.5.8")

November 13, 2026

### Gemini 4 Hydrogen & Carbon models, click-to-expand in full screen mode, and security fixes.

Version 1.5.8 adds support for Gemini 4 Hydrogen and Gemini 4 Carbon models, introduces click-to-expand in full screen rendering mode, adds context window usage updates to ACP sessions, and delivers important security, Windows compatibility, and reliability fixes.

**Improvements:**

*   Added Gemini 4 Hydrogen (Low, Medium, High, and XHigh) and Gemini 4 Carbon (Low, Medium, and High) to `/model` and `--model` when you connect with a `GEMINI_API_KEY`, added Gemini 4 Hydrogen (Low, Medium, High, and XHigh) when you sign in with Application Default Credentials (`AGY_ADC_AUTH`), and added support for Gemini 4 Hydrogen through an enterprise model gateway.
*   Added click-to-expand in the `full screen (altscreen)` rendering mode: clicking a tool group, a thought, a prompt's attached images, or multi-line command output now expands or collapses just that item, so you no longer have to use `Ctrl+O`. The default `Rendering Mode` is unchanged.
*   Added context window usage updates to `agy acp` sessions, so editors such as JetBrains AI Chat can show how much of the model's context window the conversation is using; the value is sent when a session starts or is reloaded, after each model call, and after a model or thinking level change.
*   Added support for two admin settings: `gateway.routeWebFetch` stops the agent's web page reads from going around an enterprise model gateway by disabling URL reading unless a `proxy.address` is configured, and `featureControls.remoteControlEnabled` lets an organization turn off Remote Control. With an enterprise model gateway, web pages are now fetched directly from your machine (through `proxy.address` when set) instead of through Google's fetch service.
*   Improved the first message of a conversation in `--remote-agent` sessions, which no longer waits for its remote environment to start or resume: the CLI now prepares a new conversation's environment as soon as the session knows its remote project, and again after `/new` or switching projects, and starts a resumed conversation's idle environment in the background as soon as it opens with `--continue` or `--conversation=<id>`.

**Fixes:**

*   Fixed a security issue in the terminal sandbox's network proxy where a command could get around path-based network rules, such as those limiting where credentials are sent or which Git and API paths are allowed, by using percent-encoded slashes (`%2F`), backslashes, or `..` segments in a URL path; every way of reading the path is now checked against the rules, and the cleaned-up path is the one sent upstream.
*   Fixed always-allow command rules on Windows so they can no longer be bypassed when the shell is `cmd`, `cmd.exe`, `powershell.exe`, `pwsh.exe`, or a full path to one of them. Commands run in PowerShell or Command Prompt now always need an exact match, because their quoting rules differ from POSIX shells. A command with hidden extra statements, such as `git status '&& del secret.txt'`, could otherwise be approved by a rule meant only for `git status`.
*   Fixed permission rules for MCP tools, such as an `mcp(server/tool)` deny or ask rule, being ignored for MCP tools that are loaded up front (marked eager in `mcp_config.json`) and for the `/browser` subagent's Chrome DevTools tools; these tools now ask for approval or are blocked according to your rules, like other MCP tools.
*   Fixed `/plugin`, `agy plugin`, and headless `-p` runs ignoring your organization's Gemini Enterprise admin controls for plugins: when an administrator disables plugins, installing, importing, or enabling one now fails with `plugins are disabled by your organization`, and when the plugin marketplace is disabled, marketplace catalogs are not fetched and marketplace installs fail; listing, disabling, and uninstalling plugins still work.
*   Fixed hook commands on Windows that contain double quotes, such as `type "C:\my dir\deny.json"`, failing and being silently skipped, which let a `PreInvocation` or `PreToolUse` hook that should block the agent go unenforced; hook commands are now passed to `cmd.exe` exactly as written.
*   Fixed files saved with a UTF-8 byte order mark (BOM), as Windows PowerShell, Visual Studio, and Notepad's "UTF-8 with BOM" option do, being silently ignored: `settings.json` and files passed to `--settings` are no longer rejected as malformed, a `hooks.json` no longer leaves `/hooks` empty with none of its hooks running, and custom agent and rule files no longer go missing from `/agents` and the agent picker or lose their frontmatter trigger.
*   Fixed opening your external editor on Windows when `EDITOR` or the `Editor` setting is a normal Windows path such as `C:\Tools\ed.cmd` or `"C:\Program Files\Vim\vim.exe"`; backslashes were dropped, so `Ctrl+G`, `/open`, `/keybindings`, and artifact review failed with an `editor ... not found in PATH` error.
*   Fixed `!` shell commands hanging forever with no output when the command wrote a lot to stderr, which was easy to hit on Windows with build tools that print progress or warnings to stderr; such commands now finish and show their stdout and stderr lines in the order they were written.
*   Fixed agent turns failing when a network connection silently went stale or the network dropped a shared HTTP/2 connection, for example with `http2: client connection force closed via ClientConn.Close` or after a socket write error; model requests now retry on a fresh connection and, if retries run out, show the CLI's network error message. Slow model responses also no longer time out after 60 seconds when an organization's admin settings configure a proxy or custom CA certificate.
*   Fixed the CLI sometimes never exiting after a session, and background requests such as generating a conversation title, worktree name, or commit message hanging, when the model answered one of those requests with an unexpectedly long reply.
*   Fixed a single empty or corrupted queued message file, for example one left behind by an unclean shutdown, blocking every later message to the agent, so background task completions, timers, and subagent replies no longer silently stop reaching it; the unreadable file is set aside and the remaining messages are delivered.
*   Fixed remote MCP servers that sign in with OAuth without a client secret signing you out as soon as the access token expired, typically after an hour; token refreshes now send the client ID the way the server requires, so you stay signed in, including with sign-ins saved by earlier versions.
*   Fixed the agent telling you to click a Sign in button or use an Accounts tab, which the CLI doesn't have, when a plugin or plugin MCP server needs you to sign in; it now tells you to sign in with `/plugin` and then send a message to continue, and `/mcp` shows the same `/plugin` guidance for a server that is waiting on a sign-in.
*   Fixed switching a conversation from a Gemini model to a custom or admin-managed non-Gemini model, such as Claude, failing with an `Invalid signature in thinking block` error.
*   Fixed `/btw` and `/help` side questions failing with `stream timed out after 5m0s` while the side question was still working: they now run until they finish or you press `Esc`, which the `Thinking...` line and the "already in progress" message now mention, and a side question that needs an approval the card can't show stops right away and tells you to ask in the main conversation instead.
*   Fixed `/learn` repeatedly appending to rule files such as `GEMINI.md` or `AGENTS.md` until they grew past the rule size limit, after which their endings were silently cut off on every turn. Before updating a rule, `/learn` now checks the documented size limits, and when an update would get close to or exceed them, it proposes condensing existing entries, splitting them into a scoped rule, or moving step-by-step guidance into a skill.
*   Fixed follow-up turns in a `--json-schema` conversation resumed with `--conversation` ending on a plain-text reply with no structured result once an earlier turn had produced one; each new message now gets its own reminders to return the structured output, up to the usual limit per message.
*   Fixed `/rewind` failing with a `step_index out of bounds` error when you pressed `Esc` while a turn was still starting and then rewound to remove that message.
*   Fixed `/diff` showing a made-up change at the end of a turn's diff for files larger than 500 KB when an earlier edit changed the file's length; the two versions are now cut off at the same line, so the preview shows only real edits.
*   Fixed `/` search in the artifact viewer missing text split across different styles, such as a sentence containing a number or inline code, and leaving the rest of a styled line unstyled after a highlighted match; the current match is also now easier to pick out from the other matches in every color scheme.
*   Fixed status messages such as "Copied 3 lines (42 characters)" after selecting text, settings save errors, and permission reload notices never appearing when you use a custom status line; they now briefly replace your custom status line, which comes back once the message clears, without shifting the layout.
*   Fixed the in-progress spinner line freezing until you restarted the CLI after you logged out while the agent was working and then signed back in; it now keeps animating.

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

### [v1.5.7](/releases?tab=cli&version=1.5.7 "View release 1.5.7")

November 12, 2026

### Default Agent Mode set to Auto, UI freeze fixes, and improved permission enforcement.

Antigravity CLI 1.5.7 sets the default Agent Mode to Auto and resolves multiple issues including UI freezes during long output rendering, Windows browser sign-in failures, enterprise gateway compatibility for Gemini 4 Carbon, and strict enforcement of admin permission policies.

**Improvements:**

*   Changed the default `Agent Mode` from Default to Auto: sessions with no saved mode, including headless `-p` runs, now start in Auto wherever Auto mode is available and in Default elsewhere; to keep the previous behavior, choose Default for `Agent Mode` in `/config`, which saves `"agentMode": ""` to `settings.json`. A `Tool Permission` setting of `strict` now also takes precedence over Auto and accept-edits modes, so file edits still ask for approval under `strict`.

**Fixes:**

*   Fixed multi-second UI freezes, which also stalled streaming and window resizing, when a command printed a very long line without spaces; line wrapping now takes time proportional to the line's length.
*   Fixed agent replies stalling for 20 seconds or more while a group of tool calls with long output was still animating its token counts; streamed steps now keep appearing while the group re-renders.
*   Fixed the agent not noticing that a command it moved to the background was waiting for input, such as a password or `y/n` prompt printed before the command went to the background; the agent is now notified once that output settles instead of waiting silently.
*   Fixed browser sign-in on Windows sometimes failing to complete because the CLI's local sign-in callback listened on only IPv4 or IPv6 while the browser redirected over the other; the callback now listens on both.
*   Fixed Gemini 4 Carbon requests through an enterprise model gateway failing with an HTTP 400 `Thinking budget is not supported for this model` error; the CLI now sends Gemini 4 Carbon a thinking level and no longer leaves the Low, Medium, or High suffix in the model ID it sends to the gateway.
*   Fixed a `PreToolUse` hook returning `auto_approve`, or a wildcard `command(*)` allow rule, bypassing an organization's admin-enforced review: commands that would leave the terminal sandbox, commands the admin policy holds for review, and file reads or writes outside the workspace under an "always ask" file-access policy now always ask for your approval.
*   Fixed saved command allow and deny rules being ignored, so that every command asked for approval, when an organization's admin policy requires commands to run in the terminal sandbox but the machine has no OS sandbox; your saved rules now apply and unlisted commands still ask before running.
*   Fixed background task details from `manage_task` losing their formatting when the task's recent output, or input sent to the task, contained Markdown code blocks or runs of backticks.
*   Fixed Remote Control showing a link that could not be opened at the end of some agent replies, such as the swarm coordinator's link to the swarm UI; Remote Control now leaves these links out.

---

### [v1.5.6](/releases?tab=cli&version=1.5.6 "View release 1.5.6")

November 11, 2026

### Swarm board visuals, smarter Auto mode sandbox checks, Stop hook continuation, and gateway fixes

Antigravity CLI 1.5.6 adds bee visuals to `/swarm board`, `continuation_active` tracking for Stop hooks, thought circulation controls for enterprise gateway models, and refined Auto mode sandbox checks alongside fixes for plugin installation, prompt undo cursor placement, and gateway tool calling.

**Improvements:**

*   Added the swarm's queen bee to the `/swarm board` header and a 🐝 beside each live member in the `Roster`; in terminals with Kitty graphics, such as Kitty and Ghostty, each member gets its own colored bee card that flaps while that member is working, and other terminals, including tmux, show the queen as pixel art when the window is at least 60×35.
*   Added a `continuation_active` field to the JSON input of Stop hooks, which is `true` while the agent is already working on a continuation an earlier Stop hook requested, so a hook such as "run the tests before finishing" can tell it has already asked and avoid looping.
*   Added a `supportsThoughtCirculation` option to admin-managed model entries (`models.list[]` in admin settings), so organizations can let non-Gemini models behind an enterprise model gateway reuse their reasoning from earlier turns; when it is unset, the model's default applies.
*   Improved Auto mode's review of commands that would leave the terminal sandbox so it asks less often on safe reads: GitHub API reads, fetches into an existing clone, and single-file downloads such as `raw.githubusercontent.com` URLs no longer get the repository popularity, age, and release checks that cloning a repository still gets, host names that start with a digit are no longer mistaken for IP addresses, and reading `~/.ssh/config`, `known_hosts`, `authorized_keys`, or public keys (`*.pub`) is no longer treated as reading secrets, while private keys still are and sending any `.ssh` file elsewhere is still blocked.
*   Improved `agy plugin validate` to warn when a plugin hook command uses `${PLUGIN_ROOT}` or `$PLUGIN_ROOT`, which older CLI versions do not set, and to suggest a relative path instead, since hooks already run in the plugin's folder; the warning fails validation only with `--strict`.
*   Changed pay-as-you-go Google Cloud accounts that sign in with Application Default Credentials (`AGY_ADC_AUTH`) to use the same permission settings as other pay-as-you-go accounts, which makes Auto mode available to them; Gemini Enterprise accounts keep following their organization's admin-controlled permission settings, including their `unsandboxed(...)` deny and ask rules, and are not offered Auto mode.

**Fixes:**

*   Fixed undo and redo in the prompt, including `u` in Vim mode, moving the cursor to the end of the input; the cursor now returns to where the undone or redone edit was made.
*   Fixed `agy plugin install` ignoring the skill folders that a Claude Code plugin lists in the `"skills"` field of its manifest; those skills are now installed and loaded, and the install summary warns about listed paths that are missing, contain no skill, or point outside the plugin.
*   Fixed `agy plugin install` and `agy plugin import` leaving a half-copied plugin that still loaded as enabled when an install failed partway; installs are now swapped in all at once and the previous version is restored on failure, plugins containing symlinks that point outside the plugin, FIFOs, or device files are refused, and a command whose file name cannot be used as a skill folder name is skipped with a warning instead of failing the import.
*   Fixed pressing `esc` in a swarm member's conversation opened from `/swarm board` with `o` dropping you back at the prompt; it now returns to the board with the same selection, filter, focused pane, and zoom.
*   Fixed a swarm coordinator sometimes ending its turn with a one-line filler reply instead of its real answer after being sent back to re-read board posts it had already read, fixed a coordinator offering a `sidecar://` board link that the CLI cannot open instead of `/swarm board` on later turns of a swarm, and fixed `agy -p` runs that start a swarm pointing you to `/swarm board`, which headless runs cannot open.
*   Fixed some models served through an enterprise model gateway being sent requests without native tool declarations, which kept the agent from calling tools reliably; every model in the gateway's catalog, including models listed in `AGY_LLM_GATEWAY_MODELS`, now gets native tool calls.
*   Fixed custom Gemini models served through an enterprise model gateway or an admin model list, such as tuned models, cutting off long edits and file writes at 8,192 output tokens; they now default to the same 65,535-token output limit as built-in Gemini models, and an explicit admin `maxOutputTokens` value still takes precedence.
*   Fixed duplicate approval prompts and sandbox errors for organizations that enforce sandbox mode on machines without an OS sandbox, such as some Windows hosts or Linux with user namespaces disabled; commands now ask for review once and then run.
*   Fixed editing project rules with `/permissions` clearing the marker that records the project's permission rules as already migrated, which made the Antigravity app migrate them again and could drop `command(...)` allow rules when the sandbox is on.

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.5.5](/releases?tab=cli&version=1.5.5 "View release 1.5.5")

November 10, 2026

### Added agent swarms preview, `/swarm board`, Gemini 4 Carbon support, and plugin import fixes.

Antigravity CLI 1.5.5 introduces a preview of agent swarms with `/swarm` and `/swarm board`, adds Gemini 4 Carbon models when using Application Default Credentials, enforces HTTPS for remote enterprise model gateways, and resolves issues with plugin imports, subagent worktrees, and headless run shutdowns.

**Improvements:**

*   Added swarms as a preview: start one with `/swarm <task>` and the agent becomes a coordinator that adds worker agents, each in its own conversation, which work on the task in parallel and collaborate through a shared message board; workers can be forked from an existing member's conversation, run on any model in the `/model` picker, and pause instead of retrying when their model runs out of quota, and a monitor worker alerts the coordinator when the whole swarm stalls. `/swarm` is labeled `(Preview & Quota Heavy)` in the `/` menu because every worker is a separate agent that uses your quota.
*   Added `/swarm board`, a full-screen live view of the current swarm that also opens with `alt+s` (rebindable as `swarm.board`), with a `Roster` of members showing each one's state and model, a `Posts` feed, and a `Message` pane that renders the selected post as Markdown; `tab` and `shift+tab` move between panes, `z` zooms the focused pane, `enter` shows or hides the message, `[` and `]` step through posts, `p` filters the feed to one member's posts and the posts that mention them, `o` opens a member's subagent details, `f` follows new posts, and `esc` backs out.
*   Added a `● Swarm(<title>)` row to the active-items tray below the prompt while a swarm runs, showing the latest post and the post count and then `Done` when the swarm finishes; press `Enter` on the row to open `/swarm board`, or `alt+x` (`swarm.dismiss`) to dismiss it.
*   Added the `ANTIGRAVITY_DISABLE_EMBEDDED_RIPGREP` environment variable, which you can set to `true` to stop the CLI from extracting and running its bundled `ripgrep`, for example when endpoint security software blocks it, so searches use a `ripgrep` on your `PATH` or the built-in search instead.
*   Added Gemini 4 Carbon (Low, Medium, and High) to `/model` and `--model` when you sign in with Application Default Credentials (`AGY_ADC_AUTH`).
*   Changed enterprise model gateway URLs to require `https://` unless the gateway runs on the same machine (`localhost`, `127.0.0.0/8`, or `::1`); a remote gateway configured with a plain `http://` URL is now rejected with an error instead of receiving your prompts unencrypted.

**Fixes:**

*   Fixed `agy plugin import` turning Claude Code plugin commands into skills that did not load or were all named `SKILL`; each command now becomes a skill named after its folder, including commands with no frontmatter or with Claude Code-style values such as `argument-hint: [base branch] [focus]`, and `agy plugin validate` no longer warns about the leftover `commands/` folder.
*   Fixed `agy plugin import` copying certain plugin's `hooks/hooks.json` unchanged, which caused the plugin's hooks to be skipped; `PreToolUse`, `PostToolUse`, `Stop`, and startup `SessionStart` hooks are now converted, with tool names in matchers mapped to built-in tools (for example `Bash` to `run_command`) and a default 60-second timeout, and hooks with no equivalent are listed as warnings in the import summary.
*   Fixed `agy -p` headless runs sometimes never exiting after printing their result when a background task, such as conversation title generation, got stuck; the CLI now finishes shutting down within 30 seconds.
*   Fixed `/teamwork` writing run state into `.agents/teamwork/` in your working directory, where two runs in the same workspace could overwrite each other; each run now keeps its state in its own folder under the CLI's app data directory.
*   Fixed links to files in agent responses showing only the file name, which made the file's location impossible to tell in terminals that cannot open clickable links, such as Terminal.app, `screen`, or over SSH; labels now show the path relative to your working directory, relative to `~/`, or the absolute path.
*   Fixed enterprise model gateways that validate the request format rejecting every request, because the CLI sent a non-standard `sessionId` field in Gemini-format requests.
*   Fixed subagents and swarm workers that get their own copy of a Git repository starting from the last commit and losing your uncommitted work; their worktree now includes your staged, unstaged, and untracked changes, and agents outside version control can give a subagent or worker an isolated copy of the workspace folder, for folders up to 100,000 entries and 4 GiB.

---

### [v1.5.4](/releases?tab=cli&version=1.5.4 "View release 1.5.4")

November 10, 2026

### Auto mode for ACP sessions, enriched hook JSON input, faster sandbox reviews, and stability fixes

Antigravity CLI 1.5.4 introduces Auto mode support for ACP editor sessions, expands hook JSON payloads with event metadata, speeds up Auto mode command reviews, and resolves stability issues across subagents, conversation paging, and authentication.

**Improvements:**

*   Added Auto mode to `agy acp` sessions, so editors can switch a session to `auto` wherever the CLI itself offers Auto mode; it approves edits inside the workspace and runs commands in the terminal sandbox, and still asks before commands that would leave the sandbox unless Auto mode's review clears them.
*   Added `hookEventName`, `cwd`, and `toolCall.id` to the JSON input that hooks receive, so a single hook command can handle several events, knows the agent's working directory, and can match a `PostToolUse` call to its `PreToolUse` call.
*   Improved Auto mode's review of commands that would leave the terminal sandbox so it decides faster and times out less often, by using a lighter-thinking Gemini Flash model for the review.

**Fixes:**

*   Fixed `agy acp` sessions dropping back to the default mode when an editor reloaded or resumed an open session, so a session in `accept-edits` no longer starts asking for permission on file writes again.
*   Fixed `agy acp` turns hanging when a tool call needed a second permission approval, such as a command that asks again after its first approval; the editor now receives a new permission request instead of the turn waiting forever.
*   Fixed crashes and freezes with subagents: the CLI no longer crashes when a subagent's question or approval prompt is drawn in a very narrow terminal or before the terminal size is known, a subagent's question no longer closes by itself while you are answering it, and opening a subagent's view no longer occasionally freezes the CLI.
*   Fixed `PgUp` and `PgDn` in the conversation skipping text: paging down could jump past an entire message when a page ended exactly on a message boundary, and in `full screen (altscreen)` rendering mode the lines hidden under the pinned prompt header were scrolled past without ever being shown.
*   Fixed a thought that follows a tool's result line, such as `Read 22 lines`, being indented as if it were part of that tool call in the expanded view (`Ctrl+O`).
*   Fixed the `remote-control` background service staying disconnected for good when it started before the network was up, such as right after a reboot, and stopped it from printing a sign-in link it could not complete when checking the saved sign-in only hit a network error.
*   Fixed the selected Gemini Enterprise plan being lost, and requests failing with permission errors, when the stored sign-in grew too large for the Windows Credential Manager or macOS Keychain; sign-ins that were already affected are repaired automatically the next time they load.
*   Fixed the `Sign-in update needed` warning, which asks you to run `/logout` and sign in again when your sign-in is missing a newly required permission, not appearing in `--remote-agent` sessions, where only a `cloud conversations are not enabled` error was shown.

---

### [v1.5.3](/releases?tab=cli&version=1.5.3 "View release 1.5.3")

November 7, 2026

### Subagent model display, plugin hook env vars, non-UTF-8 file handling, and terminal security

This release displays each subagent's model in the UI and status line JSON, adds PLUGIN\_ROOT and PLUGIN\_DATA environment variables to plugin hooks, and resolves bugs related to symlinked plugins, non-UTF-8 file encodings, and terminal sandbox security.

**Improvements:**

*   Added each subagent's model next to its name in the subagent rows above the prompt and in `/agents` (hidden on narrow terminals), with the full model and effort in a subagent's detail view, and a `model` field on each `subagents` entry in the status line JSON; `/agents` now shows a single `Tip: Press enter on a subagent to view details.` line instead of repeating `[view details]` on every row.
*   Added the `PLUGIN_ROOT` and `PLUGIN_DATA` environment variables to hook commands that come from a plugin, pointing to the plugin's folder and its persistent data folder, so plugin hooks can use files bundled with the plugin and keep state between runs; `agy plugin validate` no longer warns that these variables are not set for hooks.
*   Changed the error shown when Vertex AI reports that the selected model does not exist or that your Google Cloud project cannot use it, which now reads `The requested model was not found, or your project does not have access to it.` instead of the raw API error.
*   Improved the plugin sign-in screen in `/plugin`, which now indents the sign-in link like the surrounding text and sets it apart with a blank line, no longer underlines trailing blank space in wrapped links, and uses the plugin's display name from `plugin.json`, such as `Canva` instead of `canva`.
*   Improved `agy plugin validate` so the `category` field in `plugin.json` is accepted instead of reported as an unknown field, with a warning only when it is not a non-empty string.
*   Improved auto-generated conversation titles, which now keep abbreviations and acronyms from your request as written instead of guessing what they stand for.

**Fixes:**

*   Fixed `agy plugin uninstall`, `agy plugin enable`, `agy plugin disable`, and uninstalling from `/plugin` failing for plugins installed as symbolic links, such as plugins installed from Antigravity, or for plugins whose names contain spaces or symbols such as `c++-tools`, and `agy plugin list` shows symlinked plugins again.
*   Fixed agent turns failing with `http2: timeout awaiting response headers` when the model took more than 60 seconds to start responding, which are now retried.
*   Fixed every model request failing with a 404 error when an enterprise model gateway URL ended in `/v1beta`, even though the model list loaded; a trailing `/v1beta` in the gateway URL is now ignored.
*   Fixed the agent's requests to sign in to a plugin being dropped from the conversation, so when a plugin needs a sign-in the CLI now shows a line such as `⚠ The <plugin> plugin needs you to sign in. Open /plugin to sign in.`
*   Fixed the agent's file tools mishandling text that is not UTF-8, mostly on Windows: reading a UTF-16 or legacy code-page file now returns its text instead of treating it as binary, edits keep a file's UTF-8 byte order mark or UTF-16 encoding, and PowerShell scripts (`.ps1`, `.psm1`, `.psd1`) with non-ASCII text are written with a UTF-8 byte order mark so Windows PowerShell 5.1 reads them correctly.
*   Fixed a message sent during a turn with the `Send Immediately` queued-messages mode briefly disappearing from the conversation and reappearing when it arrived just as the turn ended.
*   Fixed hooks receiving a placeholder or empty model name when the session uses a custom model, so hooks now get the name of the model actually in use.
*   Fixed files larger than the remote read limit being silently cut off in `--remote-agent` sessions, which now load in full up to 20 MiB and report an error above that instead of showing partial content.
*   Fixed `agy acp` sessions exiting before the agent backend finished shutting down when the client closed the connection, which could interrupt saving conversation data.
*   Fixed a security issue where a command run in the terminal sandbox could change environment state later loaded by persistent terminal commands run outside the sandbox, and hardened persistent terminal IDs against path traversal.
*   Fixed garbled characters in tool-call summaries when the CLI shortens file paths that contain non-ASCII characters.
*   Fixed paths that share a prefix with your home directory, such as `/home/alice` when your home is `/home/al`, showing with a mangled `~` prefix in the `/context` file list and the keybindings reset hint.

---

### [v1.5.2](/releases?tab=cli&version=1.5.2 "View release 1.5.2")

November 6, 2026

### Cloud plugin skills in remote sessions, native macOS Option shortcuts, and security hardening.

Antigravity CLI 1.5.2 brings cloud plugin skills to remote agent sessions, enables macOS Option-key shortcuts out of the box, tightens permission and plugin security boundaries, and resolves several issues with MCP OAuth, subagent permissions, and remote file uploads.

**Improvements:**

*   Added skills from the cloud plugins you connected with `/plugin` to `--remote-agent` sessions, so they now appear in the `/` menu and can be typed at the start of a message, `/skills` lists them grouped by plugin under `Remote agent skills`, and `/skills reload` lists them again.
*   Changed the default for macOS Option-key shortcuts such as `alt+m`, which now work out of the box without setting Option to act as Alt in your terminal, where previously pressing them did nothing or typed a character such as `µ`; set `AGY_CLI_MAC_OPTION_AS_ALT=0` to go back to the old behavior.
*   Changed `--dangerously-skip-permissions` so commands on the built-in list of protected commands are no longer approved automatically and go through the usual checks, while every other command still runs without asking.
*   Changed `--dangerously-skip-permissions` and plugin agents set to auto-allow so they no longer approve terminal commands or file access outside the workspace when your Gemini Enterprise administrator requires those to be reviewed, and headless runs now deny such requests instead.
*   Changed the prompt shown when the agent asks for access to a file outside the workspace, which now reads `Allow access to this file?` and offers to always allow or deny that one path for the conversation or in `settings.json`, instead of turning on access to everything outside the workspace.
*   Improved `agy -p` runs so they no longer make a background model request to generate a conversation title that print mode never shows.
*   Improved Remote Control connections, which now retry a brief network or server error while setting up a new connection instead of dropping it.
*   Improved `agy plugin validate` so an unknown field under `extensions["com.google.antigravity"]` in `plugin.json` is reported as a warning that the field is ignored instead of an error, and the plugin's other extension settings are still checked.
*   Improved protection against malicious plugins: `agy plugin` import, install, uninstall, enable, and disable now reject plugin names that are not safe file names with `invalid plugin name`, and refuse to write outside the plugins folder or through symbolic links, so an imported plugin can no longer overwrite other configuration files such as `mcp_config.json`.
*   Improved protection against untrusted repositories: plugins and skills listed in a workspace's `.agents/plugins.json` or `.agents/skills.json` now load only from inside the workspace or its repository root, and entries that point elsewhere through absolute paths, `../`, or symbolic links are skipped.

**Fixes:**

*   Fixed subagents stalling for about 60 seconds on file permissions under `--dangerously-skip-permissions`, so reads and writes outside the workspace now go through without a prompt, and headless `-p` runs with the flag no longer wait on any remaining interaction, while your explicit deny rules still apply.
*   Fixed signing in to an MCP server that uses OAuth failing with `Invalid PKCE code_verifier` when the server reconnected during sign-in, such as when `/mcp` reloaded servers or a new turn started, so the sign-in link you already opened keeps working.
*   Fixed MCP tools that declare their own `explanation`, `toolSummary`, `toolAction`, or `waitForPreviousTools` parameter receiving calls without that argument, so the value the model sends now reaches the tool.
*   Fixed the agent re-running a failed turn in a rapid loop when messages were queued at the moment it hit an error, so queued messages now wait for your next message.
*   Fixed the `/` menu listing the commands and skills of a default agent instead of those of the agent the session actually runs, so in `agy acp` sessions it now shows that session's agent, including a custom agent's commands.
*   Fixed adding PDFs, other binary files, or files larger than about 8 MB to a remote project from `/projects` in `--remote-agent` sessions, which failed and now upload successfully.
*   Fixed voice dictation in Chinese and Japanese showing a space between every character in the live draft before the final transcript arrived, and fullwidth Latin words losing the spaces between them.

---

### [v1.5.1](/releases?tab=cli&version=1.5.1 "View release 1.5.1")

November 5, 2026

### Broader ACP model access, faster terminal exits, sandbox OAuth hardening, and Windows fixes.

Antigravity CLI 1.5.1 expands model availability across all ACP clients, speeds up terminal command completion when background processes stay open, hardens plugin OAuth token protection in the sandbox, and resolves several ACP session, Windows encoding/CRLF, and plugin authentication bugs.

**Improvements:**

*   Changed `agy acp` to offer every model available to your account to every ACP client, where previously only a fixed list of editors were offered models other than Gemini.
*   Changed the tabs in `/config` during `--remote-agent` sessions from `Local` and `Remote` to `TUI` and `Remote Agent`, so it is clear that one configures the terminal UI and the other the remote agent; the settings on each tab are unchanged.
*   Improved how quickly the agent moves on after a terminal command exits while a background process it started still holds the command's output open, which now takes at most about 1 second instead of 5.
*   Improved subagent rows above the prompt so a subagent that is blocked waiting on you names the tool it is waiting on, such as `Blocked · AskQuestion`, instead of `Blocked · Processing...`.
*   Improved how plugin OAuth credentials are protected in the terminal sandbox: a plugin's real token now replaces its stand-in only in a request's `Authorization` header, so a command can no longer get a website to echo the real token back by sending the stand-in in another header or in the URL.

**Fixes:**

*   Fixed several `agy acp` session bugs: closing, reloading, or resuming a session while a prompt runs now ends that prompt as `cancelled` instead of leaving it hanging, cancelling a prompt no longer also stops the next prompt sent right after it, `session/update` notifications no longer arrive after the `session/prompt` reply for that prompt, and permission requests and question forms now close when they are answered elsewhere or their prompt ends, instead of blocking later prompts or receiving their answers.
*   Fixed file edits on Windows failing with `target content not found` in files that use CRLF line endings, so edits now match whichever line endings the file uses and the lines they insert keep the file's line endings.
*   Fixed agent-run commands on Windows failing or returning garbled text when their output contains non-ASCII characters, by running Python in UTF-8 mode (`PYTHONUTF8=1`, unless you have set `PYTHONUTF8` yourself) and switching PowerShell's output encoding to UTF-8.
*   Fixed stdio MCP servers on Windows leaving their child processes running after the server stops, which could lock plugin folders and make plugin upgrades fail because the files were in use.
*   Fixed `agy plugin` commands being unavailable, with no plugin marketplaces listed, when you sign in with Application Default Credentials (`AGY_ADC_AUTH`) or through an enterprise model gateway.
*   Fixed the built-in `browser` agent being listed among the agents you can start a conversation with, since it is meant to run only as a subagent, which it still does.
*   Fixed copy-on-select and `/copy` inside GNU screen, so copied text now reaches your clipboard and long selections no longer leave stray characters in the terminal.

---

### [v1.5.0](/releases?tab=cli&version=1.5.0 "View release 1.5.0")

November 4, 2026

### Added ACP server mode, remote agent sessions, local project management, and MCP plugin sign-in

Antigravity CLI 1.5.0 introduces `agy acp` to run as an Agent Client Protocol server for editors, `--remote-agent` for running conversations on remote agents, and local project management in `/projects`. This release also adds sign-in flows for partner plugin MCP servers, supports tool calls in `/btw` side questions, improves headless background task handling, and fixes several UI, API retry, and plugin upgrade issues.

**Improvements:**

*   Added `acp` to `agy --help`: `agy acp` runs the CLI as an Agent Client Protocol (ACP) server over stdio, so editors can use it as their agent, with images and embedded file context in prompts, steering a running turn by sending another prompt, `default`, `accept-edits`, and `plan` session modes, `session/resume` restoring a session without replaying its history, each session keeping its own model and thinking level, and Google sign-in from a terminal with `agy acp --login` for editors connected over SSH or without a browser.
*   Added `--remote-agent` to `agy --help`, which runs the session's conversations on remote agents instead of this machine, where `--project` names a remote project by ID or name and otherwise conversations open in your default remote project; in these sessions `@`\-mention completion now searches the remote agent's files, artifacts that can't be shown in the terminal get an `Open in browser` link, the header shows `remote workspace` instead of your local directory, the `/` menu no longer offers skills from this machine, and the Remote tab in `/config` shows the conversation's own permission preset when it has one.
*   Added local projects to `/projects`, so in a local session you can list your projects with the current one marked, create one from a name and a set of folders given as absolute, `~`, or workspace-relative paths, rename a project or change its folders, and switch to a project, which adds its folders to the workspace and starts a new conversation.
*   Added sign-in for a partner plugin's MCP servers when you install it from `/plugin`, with a `Connect <plugin>` screen for each server that opens its sign-in page (`Esc` skips), a `⚠ needs sign-in` marker and a `Sign-in:` row for the plugin in the Installed tab, and the third-party developer tools notice for partner plugins at the end of the Discover list, in a plugin's details, and after `agy plugin install` or `/plugin install`.
*   Added a built-in `${HOME}` variable to plugin `sidecar.json` templates, so a sidecar can name paths under the user's home directory in `workspaceUris` and `accessGrants`, such as `file://${HOME}/worktrees`; a sidecar argument named `HOME` still takes precedence.
*   Changed headless `-p` runs without `--print-timeout` to wait for background tasks to finish, where they previously stopped them after a hidden 30-minute limit and exited with success; when `--print-timeout` cuts a turn short, the run now exits with code `3`, prints an `AGY_ERROR` line naming the tasks it terminated, and writes a `[agy] print timeout after ...` line to stderr.
*   Changed `/btw` side questions to be able to call tools, such as reading files or searching, showing each call live in the `/btw` card and a `Called N tools` summary once the answer is done, while any tool call that would ask for permission is denied automatically; this fixes side questions failing with an empty-response error when the model wanted to use a tool.
*   Changed the `no flickering (altscreen)` option under `Rendering Mode` in `/config` to `full screen (altscreen)`; the saved setting is unchanged.
*   Improved the error for a stdio MCP server whose command isn't installed, which now says, for example, `"uvx" is not installed or not on PATH, install it or set "command" to its full path` instead of a raw `executable file not found in $PATH` error.
*   Improved Auto mode's review of commands that would leave the terminal sandbox so it times out and asks less often on safe commands, such as uploads that don't request a review, stopping a job the agent started, installing or removing packages from a registry, and removing files that can be restored from version control.

**Fixes:**

*   Fixed `/diff` drawing an empty `↕ ···` fold divider at the top of new files and of edits starting at line 1, where nothing was folded away, and fixed undo in the prompt bringing back a message you had already sent, and undo in `!` shell or `:` search mode bringing back prompt text that `Enter` would then run as a command or search.
*   Fixed conversations using a `GEMINI_API_KEY` re-sending a prompt forever when the API's safety filter blocks it, which now ends the turn with a content-filter message, and the `pro` and `flash` subagents on that connection running models two generations older instead of Gemini 4 Argon and Gemini 3.8 Flash.
*   Fixed certain models failing a turn on rate-limit (`429`) and server (`5xx`) errors instead of retrying them, now honoring the server's `Retry-After` header, and fixed plugin auto-upgrades of a plugin installed under a different folder name, such as after a rename, writing to a new folder and retrying on every startup instead of updating the existing folder in place.

---

### [v1.4.12](/releases?tab=cli&version=1.4.12 "View release 1.4.12")

October 30, 2026

### Optional plugin API key providers and streaming Markdown table scrollback alignment

Adds optional API key support in plugin auth.json configurations for services with unauthenticated free tiers, and keeps streaming Markdown tables in the live view until complete so terminal scrollback renders with aligned column widths.

**Improvements:**

*   Added `"optional": true` for API key providers in a plugin's `auth.json`, for services that work without a key but raise rate limits with one: when you haven't set the key, the plugin's commands now see the variable as unset and make unauthenticated requests at the free rate limit, instead of failing with `401` errors or asking you to sign in.

**Fixes:**

*   Fixed Markdown tables in long streaming replies leaving misaligned borders and repeated text in your terminal scrollback: a table's rows now stay in the live view until the table is complete, so they reach scrollback with their final column widths.

---

### [v1.4.11](/releases?tab=cli&version=1.4.11 "View release 1.4.11")

October 30, 2026

### Google Cloud billing model selection, PreInvocation hook termination, JSON finished\_reason reporting, and Claude plugin MCP import fixes

Adds Google Cloud sign-in billing model selection (Gemini subscription or Pay As You Go), PreInvocation hook turn termination and custom error messages, a finished\_reason field in JSON output modes, collapsible shelves in the /plugin Discover tab, and expanded Claude Code marketplace plugin and remote MCP server import.

**Improvements:**

*   Added a billing model choice after you sign in with Google Cloud, so you can pick either a Gemini subscription or Pay As You Go.
*   Added `terminationBehavior` to `PreInvocation` hooks: returning `"terminate"` stops the turn before the model is called, for example to block a prompt that contains sensitive data, and hooks can now inject an `errorMessage` whose `userMessage` is shown to you without being sent to the model, which also makes a `-p` run exit with a non-zero code.
*   Added a `finished_reason` field to the result of `--output-format json` and `stream-json` runs that says why a turn ended early, `print_timeout` when `--print-timeout` expired and the response is partial, `interrupted` when the run was canceled such as with `Ctrl+C`, or `error` for any other failure, so scripts can tell a cut-off answer from a complete one; the field is omitted when the turn finishes normally.
*   Improved the `/plugin` Discover tab for long shelves: each shelf now shows its first 6 plugins followed by a `⋯ N more — enter to show` row, `Ctrl+E` expands or collapses the shelf under the cursor, and `[` and `]` jump to the previous or next shelf.

**Fixes:**

*   Fixed `agy plugin import claude` printing `No claude extensions found.` for plugins installed from a Claude Code marketplace: it now reads Claude Code's list of installed plugins, skipping plugins disabled in Claude Code's settings and plugins installed for a single project only, and imported plugins now keep their remote MCP servers (`"type": "http"` with `url` and `headers`) and servers from `.mcp.json` files without an `mcpServers` wrapper, expand `${CLAUDE_PLUGIN_ROOT}` to the installed plugin's directory, and list servers that can't be converted, such as ones using the legacy SSE transport, with a warning instead of reporting them as installed.

---

### [v1.4.10](/releases?tab=cli&version=1.4.10 "View release 1.4.10")

October 29, 2026

### Low-bandwidth terminal scrollback streaming, post-startup memory reclamation, accurate compaction size metrics, and automatic image resizing

Reduces terminal streaming output by ~70% using native scrollback and batched text wrapping, reclaims ~100 MB of startup memory after launch, reports full post-compaction context size in /context, and automatically resizes large attached images to prevent request size errors.

**Improvements:**

*   Improved streaming of agent replies: lines that scroll off the top of the screen are now scrolled into your terminal's scrollback instead of repainting the whole screen, and text wrapping writes whole runs of text at a time, so streaming writes about 70% fewer bytes to the terminal and stays much smoother over slow SSH connections.
*   Improved memory use shortly after startup: the CLI now returns about 100 MB of memory left over from startup to the operating system 15 seconds after the interactive UI opens; print and headless modes are unaffected.
*   Improved the after-compaction size shown in the compaction marker and in `/context` to also count what the summary carries into the next prompt, such as your earlier requests and artifact, subagent, and running-task snapshots, so it is closer to the real size; the `(N summary)` label still shows the summary alone.

**Fixes:**

*   Fixed subagents losing the task their parent agent gave them, and the parent's ID, after their context was compacted, including with `/compact`; a subagent's summary now keeps the parent agent's 10 most recent messages.
*   Fixed conversations with many or large images, such as screenshots or pasted images, being rejected for exceeding the model's request size limit: images are now capped at 2000 pixels per side and large PNGs are sent as JPEGs when that is much smaller, and an image saved as JPEG but labeled PNG, such as a pasted image or browser screenshot, is no longer rejected for a mismatched type.
*   Fixed the `/browser` subagent not receiving the current page's snapshot when the selected page belongs to an isolated browser context, such as a page opened with `isolatedContext` or attached from an Incognito window.

---

### [v1.4.9](/releases?tab=cli&version=1.4.9 "View release 1.4.9")

October 28, 2026

### Native terminal image paste and drag-and-drop, categorized marketplace shelves in /plugin, and per-origin Google app URL permissions

Adds native terminal shortcut and drag-and-drop image attachment (including over SSH with X11 or Wayland forwarding), organizes the /plugin Discover tab into marketplace shelves, validates plugin names and logos in agy plugin validate, and separates execute\_url approvals for sensitive Google apps.

**Improvements:**

*   Added image pasting through your terminal's own paste shortcut, such as `Cmd+V` or `Ctrl+Shift+V` with only an image copied, and by dragging image files into the prompt, which attaches them instead of inserting their paths; image paste now also works over SSH with X11 or Wayland forwarding, and the CLI's paste key now says `No image or video found in the clipboard` when there is nothing to attach and names the clipboard tool to install, such as `wl-clipboard` on Wayland, when one is missing.
*   Improved the `/plugin` Discover tab to group marketplace plugins into the same sections as the Antigravity plugin marketplace instead of one flat list, listing a plugin under every section it belongs to.
*   Improved `agy plugin validate` to warn when a plugin's `name` isn't lowercase kebab-case, such as `Neo4j` or `foo_bar`, which the marketplace can't publish, and to suggest a valid name, failing under `--strict`; it now also checks the plugin's `logo`, noting when `plugin.json` has none and warning when the logo path is blank, uses backslashes, is absolute or points outside the plugin, sits in a folder the marketplace bundle leaves out such as `.github/`, or is a URL that won't be shown, with the same checks for context provider `iconUri` values.
*   Improved the position indicator under long `/diff` lists to say what it counts, such as `[1-44 of 195 files]` in `All Changes` and `[1-44 of 195 rows]` in `Per Turn`, where turn headers count as rows, so it no longer appears to disagree with the file count.
*   Improved Auto mode's review of commands that would leave the terminal sandbox: the reviewer now knows whether the working directory is inside a Git or other repository, so it no longer spends its time budget running `git status` in folders that aren't repositories and times out less often.
*   Changed `execute_url` permissions so approving a Google site such as `www.google.com` or `cloud.google.com` no longer also allows sensitive Google apps such as `mail.google.com`, `docs.google.com`, `drive.google.com`, `accounts.google.com`, or `console.cloud.google.com`; each of these now needs its own approval.

**Fixes:**

*   Fixed always-allow rules for multi-line commands, such as a `python -c` or `node -e` script spanning several lines, never taking effect, which made the CLI ask again every time and pile up unusable entries in your settings; existing multi-line rules now apply.
*   Fixed onboarding screens being cut off in small terminals and hiding their buttons: text and links now wrap to the terminal width, the color preview is cropped or hidden in very narrow terminals, the banner only shows when the whole step fits, and a step that is still too tall scrolls with `Shift+↑`/`Shift+↓` or `PgUp`/`PgDn` while the buttons stay visible.
*   Fixed Vim mode's `r`, `f`, `F`, `t`, and `T` canceling when the target character is a space, so `r<space>`, `f<space>`, and `df<space>` now work, commands on an empty last line acting on the line above, and a half-typed operator such as `d` carrying over after you submit a prompt.
*   Fixed invisible U+FFF9 and U+FFFA characters reaching the terminal around wrapped code in agent replies, which made some terminals and multiplexers draw boxes or leave stale characters on screen.
*   Fixed conversations failing every later model request with `INVALID_MEDIA` after the agent viewed a corrupt image or one with text in front of its header, such as a screenshot captured with `adb exec-out screencap -p > screenshot.png` that also captured a warning; such images are now rejected with an error that says where the real image header starts, so the agent can fix the command.
*   Fixed conversations getting stuck failing on every turn after a tool result was left without its matching tool call, such as after older history was trimmed; unmatched tool calls and results are now left out of the request.
*   Fixed conversations with certain models on a Google Cloud project failing for the rest of the conversation once the system prompt, tools, or an earlier message changed after a thinking block; outdated thinking blocks are now dropped instead of rejected.
*   Fixed the `/browser` subagent not receiving the current page's snapshot at the start of each turn with Chrome DevTools MCP 1.11 and later, because the snapshot request left out the now-required page ID and failed silently.

---

### [v1.4.8](/releases?tab=cli&version=1.4.8 "View release 1.4.8")

October 27, 2026

### Turn navigation shortcuts and progressive loading in /diff, longer Auto mode review timeouts, and detailed plugin install summaries

Adds \[ and \] turn-jump shortcuts and progressive background loading to /diff, extends Auto mode sandbox review timeouts, and expands agy plugin install and validate output, alongside fixes for failed tool call error reporting, forked /goal cancellation, and Windows clipboard image paste.

**Improvements:**

*   Added `[` and `]` to the `Per Turn` tab in `/diff` to jump to the first file of the previous or next turn, wrapping around at either end, in both the file list and the file view; the `All Changes` and `Per Turn` key-hint footers now wrap onto a second row on narrow terminals instead of being cut off.
*   Improved how quickly `/diff` opens in large repositories and long conversations: `All Changes` and `Commit Tree` appear as soon as tracked changes are ready, showing `checking for untracked files…` while untracked files load in the background, and `Per Turn` shows the newest turns first and loads older ones in the background with a `checking N older turn(s)…` indicator, caching finished turns so reopening `/diff` only recomputes the latest one.
*   Improved `/diff` in checkouts with large untracked files: binary files and untracked files over 1 MB are listed with a note such as `binary file` or `7.3 MB, over the 1 MB limit` instead of being read into memory, untracked files containing lines that start with `++` followed by a space are no longer shown incorrectly, and a file deleted while `/diff` is loading no longer makes the whole file list fail.
*   Improved Auto mode's review of commands that would leave the terminal sandbox: it now has more time to decide and stops any single slow check after 10 seconds, so it times out less often and asks you to approve safe commands less often.
*   Improved `agy plugin install` output to name each installed skill, agent, rule, command, MCP server, and hook, to stop listing component types the plugin doesn't contain as skipped, and to print the folder the plugin was installed to, adding `(replaced existing installation)` when it overwrote an earlier copy.
*   Improved `agy plugin validate` to check the `author`, `homepage`, and `repository` fields in `plugin.json`, warning when `author` is neither a name string nor a `{"name", "url"}` object or when a URL isn't a valid `https://` link, and plugin listings now show the author's name when `author` is written as an object instead of leaving it blank.
*   Improved resuming a conversation to use about 10% less CPU by not rendering already finished tool calls a second time.

**Fixes:**

*   Fixed failed tool calls, including calls to a tool that doesn't exist and canceled or interrupted calls, being passed back to the agent as ordinary results; the agent now sees them as errors and can recover on its next step.
*   Fixed conversations forked from one with an active `/goal`, including `/btw` side questions and forked subagents, inheriting that goal and being unable to stop; the inherited goal is now canceled at the fork point.
*   Fixed subagents failing to run when their custom agent's `name` contains a colon.
*   Fixed deleting a conversation leaving its running subagents, their saved history, and their shared or branched workspaces behind; they are now stopped and cleaned up with it.
*   Fixed a memory leak in long sessions with plugins that run sidecars, where every sidecar run left a background task running for the rest of the session.
*   Fixed pasting images on Windows when they were copied from a browser, Snipping Tool, or another app that puts PNG or V5 bitmap data on the clipboard, and pasting now retries when another app briefly holds the clipboard.

---

### [v1.4.7](/releases?tab=cli&version=1.4.7 "View release 1.4.7")

October 24, 2026

### Hook stdin lastUserInput field, seasonal Halloween theme, 10 KB on-demand MCP tool outputs, and ADC customization loading fix

Passes lastUserInput to hook stdin payloads, adds an opt-in seasonal Halloween theme in /config, increases on-demand MCP tool inline output limits to 10 KB, and reduces headless -p CPU overhead, alongside fixes for ADC customization loading and per-user MCP OAuth token isolation.

**Improvements:**

*   Added `lastUserInput` to the JSON that hook commands receive on stdin, so a hook can inspect the latest message you sent, for example to screen prompts before the agent acts on them.
*   Added a temporary opt-in Halloween theme: turn on `Seasonal Themes` in `/config`, a row shown only while the theme is in season, for a Halloween startup banner, a moon-phase spinner, and a themed running light and prompt box borders.
*   Improved Auto mode to ask for approval less often on routine commands, such as cleaning up temporary files, stopping a local process, or running a code formatter.
*   Improved headless `-p` runs to use much less CPU, especially for long answers and when you have many saved conversations: they no longer build the conversation search index or render the transcript for display, and no longer start your custom status line and window title commands, none of which print mode shows.
*   Improved rendering speed while a response streams, when a permission prompt appears, and when you resize the window.
*   Improved MCP tools that are loaded on demand to return results of up to 10 KB directly to the agent; previously anything over 4 KB was saved to a file that the agent had to read in an extra step.
*   Improved the `/help` shortcuts tab by leaving out basic navigation keys such as the arrow keys, so the more useful shortcuts are easier to find.

**Fixes:**

*   Fixed skills, rules, custom agents, plugins, plugin MCP servers, and hooks not loading when you sign in with Application Default Credentials (`AGY_ADC_AUTH`).
*   Fixed conversations compacting over and over when a single message, tool output, or attached document was too large to fit in the context.
*   Fixed long links that wrap inside a Markdown table cell being linked only on their first line, to a truncated URL, so the whole link can now be clicked or copied. Tables in the default `Terminal` color scheme now use box-drawing borders instead of ASCII `|`, matching the other color schemes.
*   Fixed copying a long command that wraps across rows in a code block or inline code, which now copies as a single line instead of with a line break at each wrap point; wrapped code-block lines also now break between words and keep the block's indentation.
*   Fixed Vim mode's `r` replace, in Normal and Visual mode, leaving part of a collapsed `[Pasted text #N]` placeholder behind; the whole placeholder is now replaced.
*   Fixed plugin and MCP server sign-ins not being saved on macOS and Windows when the token was too large for the system keychain; such tokens are now stored in the CLI's private secrets file.
*   Fixed plugin MCP servers that sign in with OAuth being able to use a token saved by another user of the same computer account, or keeping the previous user's connection after you switch accounts or sign out. Their tokens now belong to the signed-in user and these servers reconnect when the user changes, so you may need to sign in to them again.

---

### [v1.4.6](/releases?tab=cli&version=1.4.6 "View release 1.4.6")

October 23, 2026

### Plugin MCP server configuration UI, stronger sandbox credential protections, word-level /diff highlights, and subagent permission inheritance

Adds a Configure MCP servers action for installed plugins in /plugin, restricts sandbox access to ~/.docker, ~/.kube, and ~/\_netrc credentials by default, preserves attached media across compaction summaries, and highlights word-level edits in /diff.

**Improvements:**

*   Added a `Configure MCP servers...` row for installed plugins in `/plugin`, so you can set or change a plugin's MCP server variables at any time without disabling and re-enabling it; plugins with missing values show `⚠ needs setup`, each server shows `✓ configured` or the variables it still needs, and saving restarts an enabled plugin's servers so the new values take effect.
*   Improved terminal sandbox defaults to protect more credentials: sandboxed commands can no longer read or modify `~/.docker`, `~/.kube`, or `~/_netrc` unless you grant access explicitly. Previously `~/.docker` and `~/.kube` were writable inside the sandbox, so sandboxed commands that use Docker registry or Kubernetes cluster credentials now need an explicit grant.
*   Improved context compaction, including `/compact`, to keep images, PDFs, and other files you attached in the conversation summary, so the agent can still see them after older history is summarized.
*   Improved permission prompts so that allowing an action for the conversation, in the main agent or in a subagent, applies across the main conversation and all of its subagents instead of asking again for the same action.
*   Improved the in-progress status line to show what the agent is waiting on, such as initializing MCP servers or retrying an unavailable model (for example `Model unavailable (attempt 2/10), retrying in 12s` with a live countdown), instead of a generic working label.
*   Improved `/diff` to highlight the exact words that changed within each modified line, in every color scheme.
*   Improved `agy plugin validate`: it now has `--help`, checks a plugin's context providers (missing `label` or `command`, invalid or duplicate triggers, unknown fields, missing command files), warns about `skills` entries in `plugin.json` that don't exist or contain no `SKILL.md`, and reports every `SKILL.md` the plugin loader skips, including skills listed through `plugin.json` or `skills.json`.

**Fixes:**

*   Fixed terminal commands occasionally failing to start with `argument list too long` when the model returned a very large reasoning signature with the tool call.
*   Fixed text cursors drifting away from the insertion point after wide characters (CJK, emoji), tabs, other Unicode spaces, and on soft-wrapped lines, including `Up`/`Down` landing on the wrong row, in the prompt and in the settings, permission amend, plugin setup, feedback, hooks, and artifact search boxes.
*   Fixed the `Esc disabled during file edits` warning naming the wrong reject key when the prompt shows an extra choice, such as for edits outside the workspace in accept-edits mode.
*   Fixed sign-in not persisting across restarts on macOS and Windows for enterprise accounts, because the saved credential exceeded the system keychain's size limit.

---

### [v1.4.5](/releases?tab=cli&version=1.4.5 "View release 1.4.5")

October 22, 2026

### Streamlined collapsed thought blocks, folded-line match counts in /diff search, jittered cron schedules, and lower idle CPU usage

Refines collapsed thought blocks in agent responses, counts hidden matches inside folded lines during /diff search, adds per-schedule jitter offsets to recurring cron schedules, and cuts idle and streaming CPU usage, alongside fixes for content safety retry loops and marketplace plugin download retries.

**Improvements:**

*   Improved how agent responses read: a blank line now separates the collapsed thought block from the response, and once the response starts, the collapsed thought shows only its `Thought for …` header instead of repeating a snippet of the thinking; expand it to see the full thinking.
*   Improved `/` search in the `/diff` file view to count matches inside folded unchanged lines, such as `match 2/5 · +3 hidden` or `no matches · +1 hidden`, and the `f` hint now reads `show N hidden matches`.
*   Improved `/diff`'s `Commit Tree` to mark the selected commit with the same `>` cursor and selection color as `All Changes` and `Per Turn` instead of a highlighted bar, and made `Per Turn` start with the cursor on the first file instead of its turn header.
*   Improved recurring cron schedules created with the agent's `schedule` tool to fire at a consistent per-schedule offset instead of exactly on the cron boundary, to avoid traffic spikes: schedules that repeat within a day, such as every 30 minutes or hourly, now fire somewhere within their period, fixed-time schedules such as daily at 9:00 still fire within their scheduled minute, and the agent can request exact timing when a schedule needs it. `@every` schedules are unchanged.
*   Improved idle CPU usage by pausing screen refreshes while nothing on screen changes, roughly halving the CLI's CPU use when it is idle.
*   Improved CPU usage while a response streams by skipping redundant screen updates and refreshing the credit balance less often.
*   Improved rendering speed for long conversations, and made long conversations load faster when you resume them.
*   Improved startup CPU usage when the CLI refreshes its conversation summaries.
*   Improved memory usage by allocating storage for the prompt and other text inputs as you type instead of reserving it up front.

**Fixes:**

*   Fixed the agent silently retrying, potentially without end, when a model response was blocked by content safety filters.
*   Fixed plugins failing to load when `plugin.json` gives `skills` as a single path string, such as `"skills": "./skills/"`, instead of an array, as some plugins written for other tools do.
*   Fixed marketplace plugin installs and automatic updates failing with a checksum mismatch or network error when a download was briefly stale or interrupted; the CLI now retries the download once.

---

### [v1.4.4](/releases?tab=cli&version=1.4.4 "View release 1.4.4")

October 21, 2026

### Windows 11 Auto mode, /diff whole-file toggle and hunk folding, and streaming performance optimizations

Adds Auto mode on Windows 11 24H2+, whole-file toggle and hunk folding in /diff with combined per-turn file diffs, root conversation ID metadata on MCP tool calls, and streaming CPU/memory optimizations, alongside fixes for subagent plugin inheritance, Remote Control tablet layouts, and prompt undo behavior.

**Improvements:**

*   Added Auto mode on Windows 11 version 24H2 and later for personal Google Accounts, selectable via `--mode auto`, `Agent Mode` in `/config`, `Shift+Tab`, or Remote Control Settings (`Agent` remains the default).
*   Added whole-file toggle (`f`) and hunk folding (`Ctrl+O`) to `Commit Tree` and `Per Turn` views in `/diff`, and consolidated `Per Turn` diffs so multiple edits to a file in one turn appear as a single combined diff.
*   Added `_meta["antigravity.google/root_conversation_id"]` to MCP `tools/call` requests so MCP servers receive the top-level conversation ID even when a tool is called from a nested subagent.
*   Improved Auto mode's review of commands that leave the terminal sandbox to include the assistant's preceding question on short replies like `yes`, check every subcommand in pipelines, and prompt before destructive Git or file commands.
*   Improved `agy plugin validate` with stricter checks across `plugin.json`, MCP server configs, `hooks.json`, and sidecar manifests for invalid JSON syntax, unknown fields, bad variable placeholders, unrecognized hook tool matchers, and missing hook scripts.
*   Improved CPU and memory usage while streaming responses by caching streamed code-block syntax tokens, rendered Markdown blocks, and inline file-edit confirmation diffs across frames.
*   Improved `/compact` and automatic compaction to retain tool declarations on summarization requests so the model API reuses its cached prompt prefix.
*   Improved Remote Control on tablets and foldables to use the multi-pane layout with touch-sized controls instead of collapsing to the phone view, and kept popovers open while dragging scrollbars.

**Fixes:**

*   Fixed subagents losing plugins inherited from the parent session, and fixed plugin-bundled subagents with `plugins.inherit_user: false` and restricted MCP tools failing to start with `mcp spec not found for provider`.
*   Fixed rules and `SKILL.md` skills loading twice when discovered from both a standalone customization folder and an enabled plugin.
*   Fixed long rows wrapping instead of truncating at the terminal width in `/diff`'s `Commit Tree` and `Per Turn` lists, and `Per Turn` headers truncating prompts at 50 characters.
*   Fixed the prompt box staying mid-screen after closing panels, dropdowns, or inline prompts, and blank gaps appearing above the prompt in `Medium` verbosity mode.
*   Fixed `Ctrl+Z` undo in the prompt mishandling pasted text, merging typing with recalled history entries, recording no-op `Backspace` or `Delete` steps, and truncating characters near emoji.
*   Fixed MCP client sessions and background connection routines leaking when `tools/list` failed during server startup or when the CLI shut down while a server was connecting.
*   Fixed the system prompt's user rules wording so `GEMINI.md` and `AGENTS.md` rules explicitly override earlier built-in instructions instead of only instructions that follow them.
*   Fixed supported media attachments with parameterized MIME types such as `audio/webm; codecs=opus` being rejected as unsupported.
*   Fixed several UI issues in Remote Control, including clipped headers and dialogs on phones, iOS Safari zoom on input focus, `Enable Telemetry` and `Marketing Emails` reverting while Settings loads, and dragged URLs losing query or `#` parameters.
*   Fixed rendering and export bugs in Remote Control, including broken nested code blocks, `$VAR` shell variables parsed as LaTeX, broken media previews, blurry or blank diagrams in `Copy Image` and `Export as PDF`, and background-tab timer drift.

---

### [v1.4.3](/releases?tab=cli&version=1.4.3 "View release 1.4.3")

October 20, 2026

### Interactive /diff search, hook and sidecar plugin validation, and CJK/emoji cursor handling fixes

Adds live / search across the /diff file list and file view, expands agy plugin validate to inspect hooks, sidecars, and component manifests, formats task timer durations in human-readable units, and resolves multiple subagent, Windows plugin update, and CJK/emoji cursor positioning issues.

**Improvements:**

*   Added `/` search to the `/diff` file list and file view: matches are highlighted as you type, the search prompt shows how many matches the diff and each file contain, `Enter` jumps to the first match, and `n`/`N` step through matches one at a time across every file, with `match A/B` in the file view header. `n`/`N` in the artifact viewer now also step through matches one at a time, including several on the same line, instead of jumping from line to line.
*   Improved `agy plugin validate` to also check a plugin's hooks, sidecars, and component lists: it reports an error when `hooks.json`, a `sidecar.json`, or a `skills.json`, `rules.json`, `agents.json`, or `sidecars.json` file can't be parsed, and warns about unknown hook events, hook matchers that aren't valid regular expressions and so never match, a `hooks/hooks.json` file (which isn't read), list entries with no path or with a path missing from the plugin, `commands/` folders and `workflows/` Markdown files (which plugins don't load), and a Claude Code-style top-level `"hooks"` key, which loads as a single hook named `hooks`.
*   Improved timer labels in `/tasks` and the active task list to show durations in days, hours, minutes, and seconds, such as `1d 2h timer` or `5m timer`, instead of raw seconds such as `93784s timer`.

**Fixes:**

*   Fixed Gemini 4 Argon not shown in `/model` and `--model` when you connect with a `GEMINI_API_KEY`.
*   Fixed the CLI offering options that need the terminal sandbox on systems where it can't run, such as Linux systems that block unprivileged user namespaces and Windows before Windows 11 24H2.
*   Fixed subagents and custom agents in Auto mode asking you to approve every command that would leave the terminal sandbox; like the main agent's, their commands are now first reviewed by a separate agent, so safe commands run without asking and risky ones still prompt you.
*   Fixed the agent losing track of its most recently started subagents after a conversation was compacted, because the summary included each subagent's full initial prompt and was cut off before their conversation IDs; the summary now keeps only each subagent's type, role, and result, which also leaves more room in the context window.
*   Fixed a `PostToolUse` hook that fails to run, for example because its command is missing, exits with an error, times out, or prints invalid JSON, marking the tool call it follows as failed even though the tool succeeded; the failure is now logged and the tool keeps its result.
*   Fixed the agent failing to create empty files such as `__init__.py` or `.gitkeep`, and failing to write or edit regular project files with `... is not a valid artifact path` when the model sent blank artifact details.
*   Fixed updating or reinstalling a marketplace plugin on Windows leaving it half-deleted when another `agy` session, the Antigravity desktop app, or the Remote Control background service had it open; the installed plugin now stays intact until the new copy is in place, and the previous version is restored if the replacement fails.
*   Fixed `agy plugin install` and `agy plugin import` writing color codes into piped or redirected output, ignoring `NO_COLOR`, and showing raw codes in older Windows consoles; like `agy plugin validate`, they now use color only in a terminal and follow `NO_COLOR`, `CLICOLOR`, and `CLICOLOR_FORCE`.
*   Fixed Remote Control on iPhone and iPad asking you to accept the `Security Notice & Data Use` terms and showing the `Enable Notifications` prompt again every time you reopened it; it now remembers your answers, along with your theme, layout, and dismissed tips.
*   Fixed the prompt cursor appearing in the wrong place after resizing the terminal (sometimes on the `↑ N more lines` indicator or below the input box), when a slash command's completion hint didn't fit on the last line of the prompt (the hint is now shortened or left out), when the prompt was taller than the terminal, after pressing `Up` or `Down` onto a line with CJK characters or emoji, and after entering Vim visual mode, which also rewrapped the text.
*   Fixed the cursor drifting on lines with emoji such as 👩‍💻, 👍🏽, or ⚠️ inside tmux 3.6 and later, and after returning from your external editor (`Ctrl+G`) or a `Ctrl+Z` suspend in terminals that support grapheme-cluster widths.
*   Fixed the cursor drifting and lines wrapping too early under Japanese, Chinese, or Korean locales such as `LANG=ja_JP.UTF-8` when text contains characters like `→`, `…`, `─`, or `•`, which parts of the CLI counted as two columns wide while the rest drew them as one.
*   Fixed `Left`, `Right`, `Backspace`, and `Delete` in the prompt and other text boxes moving over or deleting only part of an emoji such as 👩‍💻 or 👍🏽, a flag, or a letter with a combining accent, and fixed text boxes cutting off a wide character, such as a CJK character or emoji, at the end of a wrapped line instead of moving it to the next line.
*   Fixed lines containing combining marks or other zero-width characters wrapping too early or leaving blank rows in `/diff` and the inline diff preview, and being cut off with `…` too soon in `/artifact` previews.

---

### [v1.4.2](/releases?tab=cli&version=1.4.2 "View release 1.4.2")

October 18, 2026

### Remote Control daemon mode conversation history fix

Fixes an issue where conversation history did not appear in Remote Control when running in daemon mode.

**Fixes:**

*   Fixed conversation history not showing in Remote Control in daemon mode.

---

### [v1.4.1](/releases?tab=cli&version=1.4.1 "View release 1.4.1")

October 17, 2026

### Plugin validation for skills, subagents, and rules, syntax-highlighted inline diff previews, and prompt rendering optimizations

Expands agy plugin validate to check skills, subagents, and rules, adds syntax highlighting and background tints to inline diff previews, reduces CPU usage during prompt rendering, and fixes Business account telemetry settings, Windows sandbox fallback, and network socket retry handling.

**Improvements:**

*   Improved `agy plugin validate` to also check a plugin's skills, subagents, and rules: for skills, it errors on a `SKILL.md` with missing or invalid frontmatter and warns when `name` or `description` is missing, when `name` doesn't match its folder, when the body is over the 24 KB limit, or when a skill in `skills/` is skipped because an earlier skill has the same name; for subagents, it errors on an `agents/` Markdown file with invalid frontmatter or a missing `name` or `description`, an unparseable `agent.json`, or a name reserved for a built-in agent, and warns on duplicate agent names, Markdown files in `agents/` without frontmatter, and `agent.json` files, which the CLI ignores; and for rules, it errors on a rule with invalid frontmatter or without a valid `trigger` (skipping a `README.md` in `rules/` without frontmatter), and warns on a `model_decision` rule without a `description`, a `glob` rule without `globs`, content cut to fit the 24 KB limit, or an `AGENTS.md` or `GEMINI.md` at the plugin root instead of in `rules/`.
*   Improved the inline diff preview when the agent asks to edit or create a file so it renders like the `/diff` file view, with syntax highlighting for your color scheme, background tints on added and removed lines (picked from your terminal's light or dark background when using the `Terminal` color scheme), and an untinted line-number gutter.
*   Improved CPU usage while typing and while the agent is working by rendering the prompt area once per frame, reusing measured line widths for unchanged rows across frames, and rendering the animated status line in styled runs instead of one character at a time.

**Fixes:**

*   Fixed `Enable Telemetry` in `/config` remaining editable for Business accounts (such as Google Cloud project and Application Default Credentials sign-in via `AGY_ADC_AUTH`), where prompts, content, and model responses are never collected: the row now shows `off (disabled)` and explains why, and first-run setup with `AGY_ADC_AUTH` now shows the Google Cloud Platform Terms of Service without the consumer telemetry opt-in checkbox.
*   Fixed agent commands failing to start on Windows versions that don't support the terminal sandbox (Windows 10 and Windows 11 before version 24H2) when a sandboxed permission mode was selected: the CLI now turns off the terminal sandbox and falls back to asking before running commands, and the Remote Control browser Settings modal hides sandboxed permission options on those systems.
*   Fixed socket disconnect errors such as `broken pipe`, `software caused connection abort`, `network is down`, and `http2: client connection lost` (for example after laptop sleep or a Wi-Fi change) stopping the turn with `Agent execution terminated due to error.` instead of retrying automatically and reporting a network error if retries fail.
*   Fixed an MCP server continuing to show as `Ready` in `/mcp` after its process exited unexpectedly, which left later tool calls failing with `client is closing: EOF`; the server is now marked as `Error` and its closed session is removed.
*   Fixed large structured tool outputs (such as JSON results from MCP tools) bypassing the per-step token limit while still being counted as truncated, which could push long conversations past the model's context window before automatic compaction ran.
*   Fixed clickable links in agent responses whose URL contains `;` opening a URL cut off at the first `;` in terminals and multiplexers that split link sequences on semicolons.
*   Fixed `/title` and `/remote-control` rejecting `on` and `off` when typed with uppercase letters, such as `/title ON` or `/remote-control Off`.

---

### [v1.4.0](/releases?tab=cli&version=1.4.0 "View release 1.4.0")

October 16, 2026

### OSC 7501 terminal status reporting, alt+m message queue toggle, and enhanced agy plugin validate diagnostics

Adds terminal status reporting over OSC 7501, the alt+m shortcut to toggle between immediate and queued message delivery, and comprehensive plugin validation rules in agy plugin validate with --strict and --json flags, alongside fixes for startup eligibility checks, MCP header variable expansion, and 100-commit history in /diff.

**Improvements:**

*   Added terminal status reporting over OSC 7501: in terminals that support it, the tab or window shows whether the CLI is working, waiting for your input, done, or failed. The CLI checks for support first, so other terminals are unaffected. Set `AGY_CLI_OSC7501=off` to turn it off, `AGY_CLI_OSC7501=on` for a terminal that supports it but doesn't answer the check, or `AGY_CLI_OSC7501_MESSAGES=brief` to show only the status without details such as the pending command or question.
*   Added the `alt+m` shortcut (`Option+m` on macOS when Option is set to act as Alt) to send a message using the opposite of your `Queued Messages` setting in `/config`, so you can send right away while in `Queue` mode, or queue a message while in `Send Immediately` mode.
*   Improved `agy plugin validate` so it checks a plugin with the same rules the CLI uses to load it, instead of simplified checks that rejected valid plugins (such as a manifest without a `name`) and missed problems that kept a plugin from loading. It lists each error and warning with its file and line, accepts a plugin directory or its `plugin.json`, warns about common `plugin.json` mistakes such as unknown fields (with "did you mean" suggestions), invalid names, and components placed inside `.antigravity-plugin/` instead of the plugin root, and adds `--strict` to fail on warnings and `--json` for a machine-readable report in CI.

**Fixes:**

*   Fixed the CLI refusing every message with `Eligibility check failed` until you restarted it when the service was briefly unavailable or rate-limited at launch; the check now retries temporary errors and no longer locks the session.
*   Fixed plugin MCP servers that use a variable in a request header, such as `"Authorization": "Bearer ${TOKEN}"`, sending the literal placeholder and failing to authenticate; headers now get the value you configured, like the server's command, arguments, and environment already did.
*   Fixed the `/diff` Commit Tree view: the header now counts commits instead of lines, the cursor stops only on commit rows and `Enter` opens that commit, the view fills the terminal height, and it shows the latest 100 commits (previously 10) with scrolling.
*   Fixed the agent losing track of its file changes, tasks, and session cost when a background command finished while the agent kept working; they no longer roll back to the point where that command started.
*   Fixed a background command's final output sometimes missing from its task log; the output is now always recorded when the command finishes or is canceled.
*   Fixed links to directories disappearing from agent responses; they now show the directory name, for example `pipelines/`.

---

### [v1.3.6](/releases?tab=cli&version=1.3.6 "View release 1.3.6")

October 15, 2026

### Claude 5.5 models via ADC, enhanced Auto mode sandbox reviews, colorized Commit Tree in /diff, and model stall recovery

Adds support for Claude Opus 5.5 and Claude Sonnet 5.5 via Application Default Credentials, enhances Auto mode sandbox egress reviews, colorizes the /diff Commit Tree view, and introduces automatic cancellation and retry for stalled model connections.

**Improvements:**

*   Added Claude Opus 5.5 and Claude Sonnet 5.5 for Application Default Credentials (`AGY_ADC_AUTH`) sign-in. Claude models now appear in `/model` only if your Google Cloud project can use them.
*   Improved Auto mode's review of commands that would leave the terminal sandbox: the review is faster and no longer times out without a decision, it allows the workspace's own format, lint, and fix commands instead of asking about them, and it blocks commands that would upload sensitive data.
*   Improved the `/diff` Commit Tree view with colors: commit hashes and change IDs are highlighted, descriptions are dimmed, the `Working Copy (Uncommitted Changes)` row stands out, and `@` is bold, so hashes, timestamps, and descriptions no longer run together.

**Fixes:**

*   Fixed the agent hanging indefinitely when the model connection stalled: if no data arrives for 5 minutes the request is now canceled and retried automatically, and a stalled request no longer leaves an empty response step behind.
*   Fixed questions asked by subagents and workflow agents being lost, which left the subagent waiting forever: the alert now reads `<agent> has a question` and shows it, and `Ctrl+K` or `a` in the subagent's view opens a question picker that sends your answer to that agent. Headless `-p` runs skip these questions so the subagent can continue.
*   Fixed agent shell commands hanging on an invisible editor when a version control command wants one, such as `git commit` without `-m` or `jj describe`: the CLI now sets `GIT_EDITOR`, `HGEDITOR`, and `JJ_EDITOR` to `false` for agent commands, so they fail right away instead.
*   Fixed skills, rules, workflows, and Markdown agents failing to load with `mapping values are not allowed in this context` when an unquoted `description:` contains a colon, such as `description: Runs checks: formatters and linters.`
*   Fixed Mermaid diagrams that start with YAML frontmatter, a `%%{init: ...}%%` directive, or `%%` comments, or that use Mermaid v11 syntax such as `id@{ shape: ..., label: ... }` nodes, showing as raw source instead of rendering in agent responses and the artifact viewer.
*   Fixed the `@` file-mention dropdown staying open after a newline in a multi-line prompt, where it took over `Up`/`Down` and made `Enter` pick a file instead of inserting the newline.
*   Fixed `/` search in the file and artifact viewer highlighting the wrong characters, or crashing, on lines with letters whose lowercase form has a different length such as `İ`; `n` and `N` now stop only on lines that show a highlight.
*   Fixed long lines and file paths containing CJK or other multi-byte text turning into replacement characters in `/codesearch` results; they are now cut cleanly with an ellipsis.
*   Fixed `agy plugin validate`, the summary `agy plugin install` prints, and marketplace previews in the `/plugin` Discover tab leaving out subagents a plugin declares in its root `agents.json`.
*   Fixed plugin names and manifests being case-sensitive where the agent was not: `/plugin` subcommands such as `/plugin List` now work in any case instead of failing with `Unknown subcommand`, and a manifest named `Plugin.json` is now found by `agy plugin install`, `agy plugin validate`, and enable and disable.

---

### [v1.3.5](/releases?tab=cli&version=1.3.5 "View release 1.3.5")

October 14, 2026

### Auto mode for autonomous command approvals, on-demand /compact conversation summarization, and syntax highlighting with folding in /diff

Introduces Auto mode to approve safe file edits and commands autonomously with secondary agent verification for sandbox escapes, adds the /compact slash command for on-demand context reduction, and delivers syntax highlighting, code folding, and virtualization to the /diff file viewer.

**Improvements:**

*   Added Auto mode, which approves file edits and safe commands without asking and still prompts before irreversible actions; commands that would leave the terminal sandbox are first reviewed by a separate agent. Choose it with `--mode auto`, from `Agent Mode` in `/config`, or by pressing `Shift+Tab` to cycle modes. Auto mode is available on Linux and macOS, with Windows support coming later.
*   Added the `/compact` command to compact the conversation on demand and free up the context window: `/compact` on its own summarizes the conversation and ends the turn, and `/compact <message>` summarizes it and then answers your message. While it runs the CLI shows a `Compacting conversation...` progress label that you can cancel with `Esc`, and when it finishes it shows how many steps were summarized and how much smaller the context became.
*   Added syntax highlighting to the `/diff` file view, with token colors for each color scheme and a background tint on added and removed lines. With the `Terminal` color scheme the CLI detects whether your terminal has a light or dark background and picks matching colors. The color scheme previews in `/config` and first-run setup now show a sample exactly as `/diff` draws it.
*   Added folding to the `/diff` file view: each hunk header now shows how many unchanged lines are hidden above it, `Ctrl+O` expands or collapses the fold nearest the cursor, and `f` switches between showing only the changes and the whole file. Both keys work on uncommitted changes when the file on disk still matches the diff, and the footer explains when they can't be used.
*   Improved `/diff` performance on very large files by rendering only the rows on screen, so scrolling, expanding folds, and opening the whole file no longer freeze the CLI. Expanding folds and showing the whole file are turned off for files over 100,000 lines or 10 MB, and the footer says why.

**Fixes:**

*   Fixed colors being reduced to 256 colors in iTerm2 over SSH, where `COLORTERM` is not forwarded; the CLI now uses full 24-bit color when `LC_TERMINAL=iTerm2` is set, unless `COLORTERM` or `NO_COLOR` says otherwise.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v1.3.4](/releases?tab=cli&version=1.3.4 "View release 1.3.4")

October 13, 2026

### JSON output for plugin listing, default thinking level selection, and browser settings synchronization for Remote Control

Adds a --json flag to plugin listings, allows selecting base models without an explicit thinking effort, improves Remote Control settings synchronization between CLI and browser, and fixes retry backoffs, OAuth session persistence for remote MCP servers, and colored repository diffs.

**Improvements:**

*   Added a `--json` flag to `agy plugin list` for machine-readable output, and fixed the command showing only imported plugins: it now lists every installed plugin, including ones installed from a marketplace, with its version and whether it is enabled.
*   Changed `--model` and `/model` to accept a base model name without `--effort`: instead of failing with an error asking for `--effort`, the CLI now picks the model's default thinking level (the server's default for that model, otherwise medium, otherwise the lowest available).
*   Improved Remote Control so the browser's Settings modal opens for CLI sessions and shows the settings the CLI actually uses (project and global permissions, queued messages, AI credits, telemetry, and artifact review) instead of a notice that settings can't be changed in the browser, and `agy remote-control serve` sessions now use your saved `settings.json` and save changes made in the browser back to it.
*   Improved the `/model` picker for Business sign-in with a Google Cloud project on pay-as-you-go: third-party models your project can't access are now hidden instead of failing when you send a message.

**Fixes:**

*   Fixed long stalls when model requests fail repeatedly: the agent now waits at most 30 seconds between automatic retries instead of up to 4 minutes.
*   Fixed remote MCP servers that use OAuth signing you out after a temporary network failure, timeout, or server error; saved sign-ins are now cleared only when the server or its authorization server actually rejects them.
*   Fixed `--agent` silently running the default agent when the name matches no agent: headless `-p` runs now exit with code 1 and list the available agents, and interactive sessions show an `Agent Not Found` warning before falling back to the default agent.
*   Fixed combining `--print` with `--prompt-interactive` exiting with status 0 after reporting the conflict; it now exits with status 2 like other print-mode usage errors.
*   Fixed `/diff` showing `No uncommitted changes` in Git, Mercurial, and Jujutsu repositories configured to always color output, for example with `color.ui = always`.
*   Fixed `@conversation:` suggestions getting stuck on `Fetching matches for ...` when conversation search is slow; after 2 seconds the list now falls back to your local conversations.
*   Fixed the `Agents:` row in `/plugin` plugin details leaving out subagents a plugin declares in its root `agents.json`; it now lists every loaded agent by name instead of by its `agents/` folder name.
*   Fixed "Always allow" rules approved from a Remote Control browser session still applying after you removed them in the browser's rules editor or the shared tab of `/permissions`; these rules are now saved only to the shared `config.json`.
*   Fixed requests failing with `thinking_budget and thinking_level are not supported together` when signed in with Application Default Credentials and using a model that has a thinking level.
*   Fixed a conversation failing on every later request after the agent read a truncated or header-only WebM file; such files are now rejected when read instead of being attached.

---

### [v1.3.3](/releases?tab=cli&version=1.3.3 "View release 1.3.3")

October 10, 2026

### Pinned prompt headers, MCP always-load tools, plugin agents.json, and sandbox protection for user application data

Adds pinned prompt headers during transcript scrolling, support for MCP servers to mark tools as always loaded, root-level agents.json support for plugins, and enhanced sandbox protection blocking reads to application data directories by default, alongside fixes for expired authentication and Jujutsu pager handling.

**Improvements:**

*   Added a pinned prompt header in no flickering mode while you scroll back through a long conversation: the prompt that produced the response you're reading stays at the top of the transcript, and clicking it jumps back to that prompt.
*   Added support for MCP servers to mark a tool as always loaded by setting `_meta: {"antigravity/alwaysLoad": true}` on it in their `tools/list` response, so the agent gets that tool directly instead of discovering it on demand.
*   Added support for a root-level `agents.json` in plugins, so a plugin can declare its subagents the same way it declares skills and rules with `skills.json` and `rules.json`.
*   Changed the macOS terminal sandbox to block sandboxed commands from reading `~/Library/Application Support` by default, since desktop apps keep credentials and session tokens there; previously it was readable, and you can still allow it explicitly in your sandbox rules.
*   Improved error messages: a request that fails with an HTML error page, for example from a corporate proxy, now shows the page title instead of the raw HTML, other long non-JSON error bodies are cut off after 500 bytes, and reaching your individual quota is reported right away instead of being retried.
*   Improved search in the `/plugin` Installed tab: you can now type spaces in a search query, press `Enter` to finish searching, then use `Space` to toggle the selected plugin and `Enter` to expand its details; start typing again to resume the search.

**Fixes:**

*   Fixed an expired or revoked sign-in showing an unclear error mid-session; the agent now says `Authentication expired. Please log back in.`, and a token refresh that was already in flight no longer restores the expired credentials.
*   Fixed `/add-dir` claiming it added a path that doesn't exist or isn't a directory; it now reports `directory not found` or `not a directory`.
*   Fixed `/btw` side questions running your user and workspace hooks, which could make hooks such as stop hooks loop or add extra steps to a quick question.
*   Fixed Jujutsu (`jj`) commands run by the agent, such as `jj diff` or `jj log`, hanging in an interactive pager; agent commands now set `JJ_PAGER=cat` alongside `PAGER` and `GIT_PAGER`.
*   Fixed subagents started with a `branch` or `share` workspace in a multi-repository workspace silently working in your real checkout; each repository now gets its own isolated copy.
*   Fixed a stopped subagent staying in the active agents list while it still had an approval pending; stopping it now clears its pending approvals right away.
*   Fixed `--remote-control` failing when you sign in with Application Default Credentials (`AGY_ADC_AUTH`); Remote Control doesn't support ADC yet, so the flag now exits with a clear error and the `/remote-control` command is hidden.
*   Fixed custom `alt` keybindings such as `alt+s` not working with the macOS Option key in terminals that don't treat Option as Meta, such as Terminal.app and VS Code-based terminals.
*   Fixed `/keybindings` silently doing nothing when the configured editor can't be found; it now shows an error.
*   Fixed `agy plugin validate` and plugin listings missing skills declared through the `skills` field in `plugin.json` or ignoring `skills.json` exclusions, so they now match the skills that actually load, and fixed a race that could drop results when importing plugins.
*   Fixed sandboxed commands failing with `Access is denied.` on Windows when PowerShell 7 was installed from the Microsoft Store; the agent now falls back to Windows PowerShell in that case.
*   Fixed `/diff` showing the error from `git diff HEAD` instead of the real cause, such as a corrupt index, when the fallback `git diff` also fails.
*   Fixed file links in agent responses whose line anchor was percent-encoded, such as `file.go%23L795`; the label now shows the line number and the link opens the correct line.
*   Fixed separate links to the same URL highlighting together when you hover over one of them in terminals that support clickable links.
*   Fixed counts in tool steps and the `/codesearch` panel, which now read "Found 1 result", "1 match", "1 file", and "Wrote 1 line" instead of "1 results", and the file-creation step reporting one line too many.

---

### [v1.3.2](/releases?tab=cli&version=1.3.2 "View release 1.3.2")

October 8, 2026

### Interactive plugin marketplace manager, authoring capabilities, and /diff Commit Tree navigation

Introduces /plugin, an interactive manager for the official Antigravity plugin marketplace, alongside expanded plugin authoring options, permission controls in /plan mode, CPU efficiency improvements during heavy shell output, and navigation fixes for the /diff Commit Tree.

**Improvements:**

*   Added `/plugin`, an interactive manager for the official Antigravity plugin marketplace: browse and install plugins that bundle skills, MCP servers, subagents, rules, and hooks, or install them from your shell without opening the CLI with `agy plugin install <plugin-name>@antigravity-plugins-official`; install one straight from a folder on your computer with `+ Install from local directory...`; fill in any settings a plugin needs in a simple form before it turns on; and manage installed plugins with `/plugin install`, `uninstall`, `enable`, `disable`, and `list`.
*   Added more options for plugin authors: keep the manifest in a `.antigravity-plugin/` or `.gemini-plugin/` folder, list skills in `plugin.json`, store data in a per-plugin folder available as `PLUGIN_DATA`, and ship command-line tools in a `bin/` folder that the agent can run by name.
*   Improved plugin installs: the plugin list opens instantly, an interrupted install never leaves a half-installed plugin behind, and installing or removing plugins on Windows is more reliable.
*   Improved plugin compatibility: plugins load every skill in their `skills/` folder, remote MCP servers start correctly once their settings are filled in, and a plugin's subagents can use the plugin's own MCP servers.
*   Changed `--dangerously-skip-permissions` to stop auto-approving the agent's implementation plan in `/plan` mode: the flag now only skips tool permission prompts, so plans wait for your review again. Set `Artifact Review` in `/config` if you want plans and other artifacts to proceed automatically.
*   Improved CPU usage while the agent runs long shell commands with a lot of output, since output that is already valid UTF-8 is no longer rescanned in full on every update.

**Fixes:**

*   Fixed `Tab`, `→`, and `←` in the `/diff` Commit Tree view moving the cursor to other lines instead of switching views as the `←/→ switch view` hint says, and added `Shift+Tab` to switch to the previous view in every `/diff` tab.
*   Fixed the `/resume` conversation picker crashing when you pressed `Enter` to import a conversation from the `Other` tab on a narrow terminal, and conversation titles with CJK characters being cut off mid-character.
*   Fixed conversations that collect many images failing on Claude models: images the agent views or you attach are now scaled down to at most 2576 pixels per side (previously 4096), keeping them within the model's limits however many images a conversation contains.
*   Fixed a timer the agent scheduled with a wake-up condition keeping a CPU core at 100% until it expired when the condition could no longer be met; the timer now waits idly and fires on schedule.

---

### [v1.3.1](/releases?tab=cli&version=1.3.1 "View release 1.3.1")

October 7, 2026

### Enhanced /diff navigation and position indicators, Windows plugin lifecycle management, and subagent and task status fixes

Enhances `/diff` file view navigation with preserved cursor positions, cross-file `n`/`N` change traversal, and a `change A/B · file X/Y` header indicator, while fixing `/rewind` on compacted messages, Windows `/plugin` MCP server lifecycle handling, relative paths in Markdown custom agents, subagent error states, and background task tracking.

**Improvements:**

*   Improved navigation in the `/diff` file view: `←`/`→` now open the next or previous file at its first change with the hunk header and leading context in view, each file remembers its cursor and scroll position when you switch files or go back to the file list, `n`/`N` continue into the next or previous file's changes instead of stopping at the last change in the current file, and the key-hint footer drops the generic scroll and page hints and wraps onto extra lines instead of being cut off on narrow terminals.
*   Improved the `/diff` file view header to show where you are: it now ends with a right-aligned `change A/B · file X/Y` position, counting the block of added or removed lines under the cursor and the file's place in the file list (`file X/Y` is left out when only one file changed, and the position is hidden on narrow terminals).

**Fixes:**

*   Fixed `/rewind` in very long conversations listing older messages as `(empty message)` and failing with an error when you picked one: messages that were cleared to save space now show their original text, dimmed and labeled `cleared to save space, can't rewind here`, and can no longer be selected.
*   Fixed installing, reinstalling, and uninstalling plugins with `/plugin` on Windows failing while one of the plugin's MCP servers was running: the CLI now stops the plugin's MCP servers before replacing or deleting its folder and restarts them afterwards, and if another Antigravity process such as another `agy` session, the Antigravity Hub, or the `remote-control` daemon still holds the plugin open, it tells you to close it and retry. Plugin manifests, `mcp_config.json`, and `hooks.json` files saved with a UTF-8 byte-order mark now load, and installing from a marketplace no longer overwrites an existing plugin folder that came from a different source.
*   Fixed markdown custom agents ignoring `skills:`, `plugins:`, `rules:`, `agents:`, and `hooks:` entries written as paths relative to the agent's own file when the agent ran as a subagent or as the main agent; such entries now resolve against the agent's directory, so an agent that lists `agents: [child.md]` can invoke `child`.
*   Fixed subagents that stopped on an error, such as running out of quota or model capacity, being shown as `Done` in `/agents` and the list of running agents; they now show `Error:` with the reason, and the error clears once the subagent makes further progress.
*   Fixed `/tasks`, the active task list, and the status line's task count showing only background shell commands; timers and recurring jobs the agent schedules, and other tools running in the background, now appear there too and are shown as `completed` or `failed` without a made-up exit code.
*   Fixed messages sent with `Queued Messages` set to `Send Immediately` in `/config` being silently queued until the end of the turn whenever the agent had already written or updated an artifact, such as a task list or plan, during that turn; they now reach the agent right away.
*   Fixed terminal notifications not firing when the agent stops to ask you a question; with `Notifications` turned on in `/config`, the CLI now alerts you for pending questions just as it does for tool permission prompts.
*   Fixed restarting an MCP server from `/mcp` sometimes leaving it stopped, with an error such as `Failed to stop existing instances for reload: ... signal: killed`, when the old server process took too long to exit; the server now always starts again.
*   Fixed the sign-in error for accounts that need to verify their identity or appeal a Terms of Service block sometimes showing only `Verify your account to continue.` with no link; the verification or appeal link now always appears, and the CLI no longer suggests logging out and back in when that would not help.
*   Fixed `GEMINI_API_KEY` sessions failing a turn as if you had cancelled it when the connection to the Gemini API was dropped internally; the CLI now retries the request instead.

---

### [v1.3.0](/releases?tab=cli&version=1.3.0 "View release 1.3.0")

October 6, 2026

### Medium default verbosity, Vim-style j/k line navigation in /diff, and smooth trackpad scrolling

Updates the default `Verbosity` setting to `medium` to group related tool calls and thoughts into concise summaries, aligns `j` and `k` in the `/diff` file view with standard line-by-line cursor movement, smooths trackpad and mouse-wheel scrolling over SSH and `tmux`, and fixes special-character and Windows drive path handling.

**Improvements:**

*   Changed the default `Verbosity` setting from `high` to `medium`, so the conversation view now groups related tool calls and thoughts into concise summaries while keeping commands and responses visible. This applies to everyone who never picked a verbosity, including anyone who selected `high` while it was still the default; set `Verbosity` back to `high` in `/config` to see every tool call, command, and thought in full again.
*   Changed `j` and `k` in the `/diff` file view to move the line cursor like the up and down arrow keys, matching the file list and Vim, instead of jumping to the next or previous file; use the left and right arrow keys to switch files.

**Fixes:**

*   Fixed trackpad and mouse-wheel scrolling in the conversation view jumping back and forth, most noticeably over SSH or inside tmux, by ignoring the sideways part of diagonal swipes and limiting how far a single fast scroll step can move; `Page Up` and `Page Down` still move a full page.
*   Fixed files and folders whose paths contain spaces, `#`, `%`, or other special characters, or that sit on a Windows drive, being mishandled across the CLI: `@` file mentions, `/codesearch` results, and file links in agent responses now open the right file, and workspace trust and project-scoped custom agents now recognize projects created in the Antigravity desktop app in such folders.

---

### [v1.2.17](/releases?tab=cli&version=1.2.17 "View release 1.2.17")

October 5, 2026

### Dismissible announcement cards, non-admin Windows command sandboxing, and Markdown table alignment fixes

Introduces dismissible announcement cards above the prompt for model launches and service notices, improves the Windows command sandbox to run without administrator rights with out-of-the-box support for Python, Git, and `npm`, and fixes Markdown table alignment with emoji and `.tiff` image MIME handling.

**Improvements:**

*   Added announcement cards above the prompt for model launches, deprecations, and other service notices. Cards appear one at a time, newest first; press `Esc` on an empty prompt to dismiss the current card permanently and show the next one, and sending a message hides the card for the rest of the session.
*   Improved the Windows command sandbox so sandboxed commands no longer need administrator rights, and common tools such as Python, Git, and `npm` work inside the sandbox out of the box.

**Fixes:**

*   Fixed markdown table columns drifting out of alignment when a cell contains emoji such as ⚠️ or 👍🏽 or scripts with combining characters such as Hindi, which affected every session over SSH or inside tmux.
*   Fixed `.tiff` images being reported with the wrong file type and silently converted to PNG when the agent viewed them.

---

### [v1.2.16](/releases?tab=cli&version=1.2.16 "View release 1.2.16")

October 3, 2026

### Quick config value cycling, altscreen resize performance, built-in image-generator subagent, and selection improvements

Adds left/right arrow shortcuts to cycle settings in `/config`, improves altscreen resize performance and mouse text selection across the conversation and artifact viewers, delegates image creation to a built-in `image-generator` subagent, refines `go` command allow-listing and `Send Immediately` message queueing, and resolves background process crashes and subdirectory manifest loading.

**Improvements:**

*   Added `←`/`→` shortcuts to `/config`: on a highlighted setting they switch to the previous or next value and save it right away, without opening the dropdown, and the footer shows a `←/→ Change` hint.
*   Improved responsiveness in long conversations in no flicker (altscreen) mode: resizing the terminal no longer freezes or lags the CLI, the full-screen view redraws the messages on screen first instead of showing text wrapped for the old width until the whole conversation has re-rendered, and interrupting the agent with `Esc` or resuming a conversation no longer re-renders every step already on screen.
*   Improved mouse text selection in the `altscreen` view and in the artifact viewer: dragging past the top or bottom now auto-scrolls, the selection stays on its text while the agent streams or you scroll with the wheel, and copying includes lines that scrolled off screen, without line numbers or comment previews from the artifact viewer.
*   Improved the always-allow suggestion when approving `go` commands: approving a command such as `go vet` or `go build` now offers to allow that subcommand with any arguments, while `go run`, `go test`, `go generate`, `go install`, and `go tool` still require the exact command.
*   Improved the `Send Immediately` option for Queued Messages in `/config`: a message you send while earlier messages are still queued now goes to the agent together with them, in order, instead of joining the queue, and a message that fails to send mid-turn goes back to the queue instead of being lost.
*   Changed how the agent generates images: it now hands image requests to a built-in `image-generator` subagent, which writes the prompt, checks each result with up to three attempts, and saves the images to the conversation's artifacts, so image generation appears as a subagent run in the conversation.

**Fixes:**

*   Fixed the agent stalling when a background command it was waiting on crashed or was killed by the system, for example when it ran out of memory; the agent now sees the command finish with its exit code, such as `137` or `134`, and keeps going.
*   Fixed headless `-p` runs sometimes exiting before the agent could respond to a background command that finished after its first turn.
*   Fixed `k` in Vim Normal mode recalling the last history entry instead of your queued messages when pressed on the top line, which could send a queued message twice; `k` now pulls queued messages back into the editor like the `Up` arrow does.
*   Fixed `skills.json`, `rules.json`, and other customization manifests in a parent `.agents/` directory being ignored when a session started in a subdirectory; manifests now load from every `.agents/` directory between the working directory and the project root.
*   Fixed the `/` menu listing built-in skills that the current agent does not enable, which inserted instructions for tools the agent could not use when selected.
*   Fixed settings failing to load when `~/.gemini/config/config.json` starts with a UTF-8 byte order mark, as files saved by Notepad or PowerShell `Set-Content` on Windows do.
*   Fixed slash-command output and alerts where a line exactly as wide as the terminal had its last word pushed to the start of the next line without indentation.

---

### [v1.2.15](/releases?tab=cli&version=1.2.15 "View release 1.2.15")

October 2, 2026

### Native Android Termux binaries, lower-memory streaming redraws, and SSH and quota fixes

Adds prebuilt native Android binaries for Termux, reduces memory allocations during typing and streaming redraws, displays `/usage` quota reset times in the local time zone, scopes `repo` command allow-listing to subcommands, and fixes terminal resize freezes, exhausted AI credit retries, and SSH terminal image probing.

**Improvements:**

*   Added prebuilt native Android binaries of the CLI that can run directly in Termux, without requiring a proot-distro environment.
*   Improved responsiveness while typing, scrolling, and streaming agent output by sharply reducing the memory the CLI allocates on every update and redraw.
*   Improved `-p "/usage"` to show quota reset times in your local time zone when printing to a terminal; piped and `--json` output still use UTC timestamps, so existing scripts are unaffected.
*   Improved the always-allow suggestion when approving `repo` commands: it is now limited to the subcommand, such as `repo status`, instead of allowing every `repo` command, matching `git`, `hg`, and `jj`.
*   Improved how the agent handles a permission request that is not approved, such as one raised by a subagent that cannot ask you: it now respects the denial and no longer tries to work around it with other commands, scripts, or tools.

**Fixes:**

*   Fixed the conversation view freezing for the rest of the session, with no new steps appearing while the agent kept working, after redraws such as several quick terminal resizes in a long conversation; the CLI now reconnects automatically, warns only if reconnecting fails, and sending a new message recovers a lost connection.
*   Fixed requests made after your plan quota is used up and your AI credits balance cannot cover them: instead of retrying on `Working...` for about two and a half minutes and then showing the generic "Agent execution terminated due to error.", the CLI now immediately says "Your AI credits balance is too low to continue."
*   Fixed text like `Ga=q,f=32,s=1,v=1,i=31;AAAAAA==` being left behind in macOS Terminal.app after exiting the CLI over SSH; the CLI now asks the terminal to identify itself before probing for image support, and over SSH only Kitty and Ghostty are treated as image-capable, so WezTerm and Konsole no longer show garbled image placeholders.
*   Fixed the Vim mode cursor stopping inside emoji such as 👩‍💻 or ⚠️ and characters with combining marks such as Devanagari: `h`, `l`, and other motions now move over whole characters, and `x` and `r` delete or replace the whole character instead of a hidden part of it.
*   Fixed the search box in the `/resume` conversation picker wrapping long queries so that their beginning scrolled out of view; the box now uses the full terminal width.
*   Fixed the agent being blocked from reading your global rules and customization files in `~/.gemini/config`, including the `rules/` folder, `AGENTS.md`, `GEMINI.md`, `skills.json`, `rules.json`, `plugins.json`, and `agents.json`; it can now read them and asks before editing them, while other files in that folder stay off-limits.
*   Fixed global rules being added to the agent's context more than once when `~/.gemini/GEMINI.md`, `~/.gemini/AGENTS.md`, or their `~/.gemini/config/` counterparts are symlinks to the same file.
*   Fixed signing in to MCP servers whose OAuth client registration responds with HTTP `200` instead of `201`, which previously failed with `registration failed with status 200`.
*   Fixed large WebP images opened by the agent not being scaled down to fit image size limits the way PNG and JPEG images are.

---

### [v1.2.14](/releases?tab=cli&version=1.2.14 "View release 1.2.14")

September 30, 2026

### Queued messages configuration, systemd-free remote-control, faster conversation loading, and cursor and file handling fixes

Adds a configurable Queued Messages option in `/config`, supports running `remote-control` on Linux systems without systemd, accelerates resuming long conversation transcripts, factors attachments into automatic thread titles, hardens `--json-schema` validation, and fixes unicode cursor drift, special file hangs, and corrupted transcript step recovery.

**Improvements:**

*   Added the `Queued Messages` option to `/config`: keep the default `Queue` to hold follow-up messages until the current turn ends, or choose `Send Immediately` to interrupt the agent with them; it can also be set with `"queuedMessages": "send-immediately"` in `settings.json`, which was previously ignored.
*   Improved `remote-control start` on Linux machines without a systemd user service manager, such as most containers: instead of failing, it now starts the daemon as a background process and warns that it will not restart after a crash or start at boot; `remote-control status` shows its PID and `remote-control stop` shuts it down.
*   Improved loading long conversations: resuming a conversation with thousands of steps is noticeably faster because the CLI no longer scans every step up front.
*   Improved automatically generated conversation titles to take images and files attached to your first message into account, so screenshot- or file-driven requests get specific titles and messages with only attachments get a title too.
*   Improved the sign-in error shown to accounts blocked for a Terms of Service violation, which now includes a link to submit an appeal.
*   Changed `--json-schema` to reject plain text, bare type names such as `string`, and missing schema files instead of silently treating them as a string schema; these inputs, and any schema whose root is not `"type": "object"`, now fail at startup with an error and exit code `1`.

**Fixes:**

*   Fixed the prompt cursor drifting away from the end of the text after emoji such as ⚠️ or 👩‍💻, or scripts with combining marks such as Devanagari and Thai, especially inside `tmux`, and fixed prompt wrapping splitting such characters across two lines.
*   Fixed the agent hanging when it tried to view a pipe, socket, or device file, and a conversation getting stuck with `INVALID_ARGUMENT` errors after the agent viewed a truncated MP4, MOV, or M4A recording; both are now rejected up front with a clear message.
*   Fixed resuming a conversation whose history had a missing step, for example after a crash or an interrupted write, hiding the most recent steps and letting new messages overwrite them.

---

### [v1.2.13](/releases?tab=cli&version=1.2.13 "View release 1.2.13")

September 29, 2026

### Dynamic retry delays for rate limits, rendering performance optimizations, and narrow terminal text wrapping

Adopts server-requested retry delays for API rate limits while halting early on extended caps, optimizes conversation redraw rendering efficiency to reduce CPU and memory churn, clarifies artifact viewer mode toggle hints, and fixes text clipping on narrow terminals.

**Improvements:**

*   Improved rate-limit handling when the model API returns a retry delay: the CLI now waits the delay the server asks for instead of a fixed 5 seconds, and stops right away instead of retrying when the delay is longer than 30 seconds or the quota is a daily or billing cap.
*   Improved rendering efficiency, cutting CPU use and memory churn while the conversation view redraws, such as during fast scrolling or while the agent is working.
*   Improved the artifact viewer's `m` hint to name the content and the mode it switches to, such as `diagram ASCII`, `diagram source`, or `math image`, instead of `toggle ASCII` or `toggle raw`.

**Fixes:**

*   Fixed the workspace trust dialog, the `/help` panel, and the sign-in and MCP authentication screens clipping text on narrow terminals of around 40 columns; long lines and navigation hints now wrap, and the `/help` tab bar compacts to fit.

---

### [v1.2.12](/releases?tab=cli&version=1.2.12 "View release 1.2.12")

September 27, 2026

### Smooth full-screen scrolling, fast quota exhaustion handling, and replay and terminal fixes

Coalesces bursts of scroll events to reduce latency in full-screen views, terminates exhausted Gemini API key sessions immediately without wasteful retries, speeds up long conversation replays in lower verbosities, prevents corrupt terminal titles inside screen/tmux/Zellij multiplexers, and fixes Vim mode multibyte character navigation and undo history.

**Improvements:**

*   Improved scrolling in the full-screen view: bursts of mouse-wheel or trackpad events are now coalesced before redrawing, which cuts CPU use and reduces scroll lag in long conversations and the artifact viewer.
*   Improved `GEMINI_API_KEY` sessions to stop immediately when the Gemini API reports an exhausted daily quota, a project or billing-account spend cap, or depleted prepaid credits, instead of spending several minutes on retries that cannot succeed; short-lived per-minute rate limits are still retried.

**Fixes:**

*   Fixed resuming a long conversation in `medium` or `low` verbosity taking many seconds and lagging while history replayed: earlier tool groups now appear already finished instead of each re-animating, and keys pressed during the replay no longer refresh a half-loaded transcript.
*   Fixed the terminal or tab title changing to a string like `Ga=q,f=32,...` every time the CLI starts inside GNU `screen`, `tmux` (including iTerm2 `tmux -CC` tabs), or Zellij; the CLI no longer sends its image-support probe through a multiplexer, and `CLI_GRAPHICS=kitty` still forces image mode.
*   Fixed Vim mode ignoring non-ASCII characters such as `é` or `中` after `r`, `f`, `F`, `t` and `T`, `fv` and `fV` in Visual mode leaving Visual mode instead of extending the selection, and `D`, `C`, or Visual `~`/`u`/`U` recording an empty undo step and clearing redo history when they changed nothing.

---

### [v1.2.11](/releases?tab=cli&version=1.2.11 "View release 1.2.11")

September 25, 2026

### Model reasoning effort level controls, unconfigured plugin handling, and terminal rendering and selection fixes

Introduces reasoning effort level controls selectable with `--effort` or `/effort`, adjusts unconfigured plugin loading behavior, restores ASCII fallbacks for Mermaid diagrams and LaTeX in WezTerm and VS Code terminals, improves artifact viewer copy interactions, and fixes project custom agent discovery across workspaces and headless runs.

**Improvements:**

*   Improved reasoning effort level for models with different support, selectable with `--effort` or from the effort gauge in `/effort` and `/model`.
*   Changed plugins placed directly in `~/.gemini/config/plugins` so that a plugin whose MCP server needs configuration variables now starts disabled until you enable it, matching plugins installed through `/plugin`.

**Fixes:**

*   Fixed Mermaid diagrams and LaTeX rendering as rows of garbled placeholder characters in WezTerm and the VS Code integrated terminal; these terminals are no longer assumed to support Kitty graphics and now show the ASCII fallback.
*   Fixed copying text from the artifact viewer when `Copy on Select` is turned off in `/config`: the viewer no longer captures the mouse, so your terminal's own selection and copy shortcut work, and `Ctrl+C` goes back to interrupting or exiting.
*   Fixed project custom agents in `.agents/agents/` not being found or selectable in workspaces created in the Desktop App, in already-trusted workspaces, under execution with `--agent`, in headless (`-p` / `--prompt`) runs, and in the `/agents` panel.

---

### [v1.2.10](/releases?tab=cli&version=1.2.10 "View release 1.2.10")

September 24, 2026

### Medium verbosity mode, artifact viewer background rendering, sandbox improvements, and error handling fixes

Introduces medium verbosity mode to group related tool calls into concise summaries, pre-renders Mermaid diagrams and LaTeX in the artifact viewer for Kitty terminals, enhances terminal sandbox behavior and directory configuration scanning, and fixes headless run exit codes and subagent worktree artifact handling.

**Improvements:**

*   Added `medium` verbosity mode to `/config`, between `high` and `low`, which groups related tool calls and thoughts into concise summaries (such as `Explored N files`) while keeping commands and responses visible; the Verbosity setting and each option now describe what they show.
*   Improved Mermaid diagram and LaTeX rendering in the artifact viewer on Kitty-compatible terminals: artifacts are pre-rendered in the background so diagrams appear as soon as the viewer opens, images are uploaded once at a smaller size, and zooming with `Ctrl+=` / `Ctrl+-` no longer flickers between the old and new sizes.
*   Improved the artifact viewer footer by combining the separate top and bottom hints into one `g/G top/bottom` entry, labeling `m` with the view it switches to (diagram, LaTeX, ASCII, or raw), and fixing hints that contain arrow symbols wrapping onto a new line too early.
*   Improved terminal sandbox behavior so the agent asks to bypass the sandbox less often: it now knows sandboxed commands can read and write its own artifact and scratch directories, and it tries the sandbox first even after an earlier command needed a bypass.
*   Changed the step title of commands that exit with a non-zero code from `Errored` to `Failed`.
*   Changed how directory entries in `skills.json`, `rules.json`, `agents.json`, and `plugins.json` are scanned: an entry now loads only the items directly inside the directory, the same as a `.agents/skills/` folder, instead of recursively loading everything beneath it; to load a nested item, name it in `include_only`, for example `{"path": "shared_skills", "include_only": ["category/my-skill"]}`.

**Fixes:**

*   Fixed pressing `Esc` while the suggestions dropdown is open interrupting the agent's turn; it now closes the dropdown, and a second `Esc` interrupts.
*   Fixed Mermaid diagrams and LaTeX leaving a blank gap inside `tmux` or GNU `screen` when the outer terminal supports Kitty graphics; the CLI now falls back to ASCII diagrams unless images actually reach the terminal, and `CLI_GRAPHICS=kitty` still forces image mode for setups with image passthrough configured.
*   Fixed headless (`-p` / `--prompt`) runs that streamed part of a response and then ended on a model or agent error exiting with code 0; they now exit with code `3` and print the `AGY_ERROR` line, and JSON error output includes the partial response, while multi-turn `stream-json` sessions still warn and continue.
*   Fixed machines set up with the old Remote Control installer script crash-looping after an upgrade; when the CLI is launched by that deprecated background service it now unregisters the service and points to `remote-control start` instead of restarting repeatedly.
*   Fixed files that subagents write inside their own Git worktree being treated as artifacts, which demanded artifact metadata and left `.metadata.json` files in the worktree; subagent worktrees now live under a `worktrees/` directory in the app data directory.

---

### [v1.2.9](/releases?tab=cli&version=1.2.9 "View release 1.2.9")

September 23, 2026

### Direct subagent messaging syntax, Vim numeric count multipliers, headless lifecycle handling, and concurrency fixes

Introduces direct `@<subagent> <message>` prompt syntax with interactive autocomplete, adds Vim count multipliers across Normal and Visual modes, enhances headless execution lifecycle and task timeout handling, and fixes file-lock concurrency issues in conversation history databases along with streaming response stability fixes.

**Improvements:**

*   Added `@<subagent> <message>` prompt syntax to send a message directly to a subagent conversation, with autocomplete listing running and completed subagents.
*   Added Vim numeric count multipliers so counts apply to operators, motions, and actions in Normal and Visual modes, including `3dw`, `2d3w`, `3dd`, `3x`, `3rX`, `3p`, `3u`, `[count]G`/`gg`/`$`, and counted text objects such as `2di(`.
*   Improved `GEMINI_API_KEY` sessions to reduce behavior discrepancies with the non-API-key sign-in path.
*   Improved the artifact viewer to show a Left/Right pan hint in the footer when a wide diagram overflows the window.
*   Improved `/rewind` to show a relative timestamp for each step and to focus the most recent step when the panel opens.
*   Improved command allow-listing suggestions to recognize `jj config` and `jj op` subcommands when offering to always allow a command.

**Fixes:**

*   Fixed headless (`-p` / `--prompt`) runs leaving daemon background processes running after exit, which could hang scripts reading the CLI's output until end-of-file; daemon processes now terminate when the run ends.
*   Fixed headless (`-p` / `--prompt`) runs cancelling still-running background tasks about 5 seconds after the agent went idle; runs now wait for background tasks until the `--print-timeout` deadline, up to a 30-minute cap.
*   Fixed a conversation-history database corruption risk where checking the database file for write access could silently drop file locks held by concurrent CLI processes on the same file.
*   Fixed context compaction failing when the tool configuration used for compaction checkpoints was rejected in certain scenarios.
*   Fixed a backend crash when a streamed model response chunk arrived without its response envelope, which terminated the session with connection errors.
*   Fixed markdown table column alignment when a table cell contains file links that wrap across lines.
*   Fixed markdown file links to code symbols dropping their display text and rendering the raw path instead.
*   Fixed incomplete enterprise sign-ins (for example closing the browser window before finishing license or project selection) leaving behind a stuck partial credential; such credentials are now cleared automatically so sign-in can be retried cleanly.
*   Fixed the browser companion page title to read `Antigravity CLI` instead of `Antigravity Cli`.

---

### [v1.2.8](/releases?tab=cli&version=1.2.8 "View release 1.2.8")

September 22, 2026

### Proportional context compaction budgets, full-window sizing, custom model media support, and leak fixes

Improves context compaction by spreading user-request budgets proportionally across all prompts and sizing truncation ceilings from the model's full context window, enables default PDF and audio support for custom models, routes `Ctrl+G` editor launches to a real terminal stdout, caps voice dictation recordings to avoid deadline failures, and resolves resource and memory leaks across conversations and background pollers.

**Improvements:**

*   Improved context compaction to spread its user-request budget across all captured prompts, so a long initial instruction is no longer truncated to a small fixed slice when the other prompts in the conversation are short.
*   Improved context compaction to size summary and truncation budgets from the model's full context window instead of the compaction trigger threshold, so compacted summaries and background-task lists are no longer prematurely cut short.

**Fixes:**

*   Fixed PDF and audio tool outputs and attachments failing with `unsupported mime type` errors on custom models configured in `settings.json`; custom models now accept PDFs by default and honor the `modelFeatures` media flags for images, video, PDF, and audio.
*   Fixed pressing `Ctrl+G` to edit the prompt in a full-screen terminal editor such as `vim` hanging with `Vim: Warning: Output is not to a terminal`; external editors now run against a real terminal stdout.
*   Fixed voice dictation sessions longer than 4 minutes failing with a deadline error and erasing the drafted transcription; recordings now automatically stop and finalize at 3 minutes 30 seconds.
*   Fixed the startup banner displaying a Google Cloud Project ID for consumer (non-enterprise) sign-ins.
*   Fixed a stack-overflow crash when loading or compacting conversations containing background-task, subagent-management, messaging, or scheduling steps.
*   Fixed forked conversations inheriting step output data from steps after the fork point, which could collide with new steps produced in the fork.
*   Fixed a background poller and timer leaking for every conversation session, slowly accumulating memory over long-running sessions.
*   Fixed canceled conversation and workspace creation requests continuing to provision resources in the background; aborted requests now stop immediately.
*   Fixed quitting the CLI taking around 5 extra seconds before the process exited; shutdown now cancels open streaming connections immediately instead of waiting for a forced timeout.

---

### [v1.2.7](/releases?tab=cli&version=1.2.7 "View release 1.2.7")

September 19, 2026

### Inline Kitty graphics for math and Mermaid diagrams, interactive ask\_question navigation, dedicated rule token budgets, and 30s retry backoff

Introduces inline Kitty graphics rendering for LaTeX math and Mermaid diagrams in the artifact detail viewer with ASCII fallback and horizontal panning, interactive question navigation with write-in previews in `ask_question`, dedicated 20,000-token rule budgets to prevent customization eviction, and caps model retry backoff at 30 seconds, alongside plugin lifecycle hardening, Bubble Tea v2.0.9 upgrades, and headless background task logging.

**Improvements:**

*   Added inline Kitty graphics rendering for LaTeX math equations (`$$...$$` and fenced `math`, `latex`, and `tex` blocks) and Mermaid flowcharts and sequence diagrams in the artifact detail viewer, with Unicode ASCII fallback, Left/Right arrow horizontal panning for wide diagrams, and `m` to cycle between Image, ASCII, and Raw views.
*   Improved the `ask_question` interactive prompt with Left/Right arrow navigation between questions, inline previews of confirmed write-in answers, check marks on answered options, and single-step submission on the final question.
*   Improved the CLI startup banner for enterprise accounts to display the active Google Cloud Project ID beneath the signed-in account and plan tier.
*   Improved model API retry responsiveness by capping per-attempt retry backoff at 30 seconds instead of waiting up to 4 minutes between attempts.
*   Improved customization token budgeting by giving user and workspace rules a dedicated 20,000-token budget (cutting oversized rules on newline boundaries and listing over-budget rules by path and description) so large rule sets no longer evict skills, workflows, subagents, or MCP tools.
*   Improved the `/usage` panel by removing the duplicate remaining-quota percentage line beneath each progress bar.
*   Improved the default agent and subagent toolset by retiring the legacy `find_by_name`, `grep_search`, and `list_dir` tools from the default baseline while keeping them available to custom agents that explicitly list them in `tools`.

**Fixes:**

*   Fixed plugin skill slash commands being double-prefixed (`/<plugin>:<plugin>:<skill>`) when a skill's frontmatter name already includes the plugin prefix, or being shadowed when multiple plugins define skills with the same short name.
*   Fixed plugin upgrades leaving old MCP server and sidecar processes running from deleted install directories, and pruned superseded plugin versions and staging directories from the marketplace cache on startup.
*   Fixed disabled plugins disappearing from the `/plugin` list after enabled-only customization queries, and hardened plugin ID path validation on uninstall.
*   Fixed terminal rendering and Kitty keyboard protocol stack handling on exit and screen clear by upgrading Bubble Tea to v2.0.9.
*   Fixed headless (`-p` / `--prompt`) runs occasionally skipping the background-task waiting notice, logged background SDK tool progress to task log files, and reduced memory usage by cloning truncated command output previews.
*   Fixed starting the CLI unpinning conversations or marking them unread in the desktop app.

---

### [v1.2.6](/releases?tab=cli&version=1.2.6 "View release 1.2.6")

September 18, 2026

### Session-scoped Remote Control, unlimited headless run timeouts, structured error reporting, and artifact text selection

Introduces session-scoped Remote Control using `--remote-control` and `/remote-control`, lifts the default 5-minute timeout on headless runs, adds structured `AGY_ERROR` output on stderr, improves word-wise navigation in the prompt editor, and fixes Remote Control workspace permission inheritance, oversized file edit storage limits, full-screen artifact text selection, queued `/model` switching, and `/rewind` snapshot resolution.

**Improvements:**

*   Added Remote Control (start a connection using `--remote-control` startup flag or `/remote-control` slash command) to create a session-scoped remote connection for following and controlling your active terminal session from another device. Typing `/remote-control off` or closing the session automatically tears down the tunnel and unregisters the device from the active Remote Control session list.
*   Changed the default timeout for headless (`-p` / `--prompt`) runs from 5 minutes to unlimited so long-running agent turns run until the response completes unless `--print-timeout` is passed explicitly, and enabled daemon background commands in headless `GEMINI_API_KEY` sessions so background servers stay running after the turn finishes.
*   Improved headless (`-p` / `--prompt`) error reporting when a turn terminates on an agent or model API failure: the CLI now prints a structured `AGY_ERROR: {...}` JSON line on stderr with canonical status, HTTP or gRPC error code, retryability, and error ID (including HTTP status mapping for `GEMINI_API_KEY` SDK errors) and exits with code `3` instead of `1`.
*   Improved word-wise cursor movement (`Alt+F`, `Alt+B`, and `Ctrl`/`Alt`+Arrow keys) and word deletion (`Ctrl+W`, `Alt+Backspace`, and `Alt+D`) in the prompt editor to stop at punctuation boundaries instead of only whitespace, making it easy to step through or delete individual segments of file paths, URLs, and flags.

**Fixes:**

*   Fixed turns triggered from a connected Remote Control session or running across secondary workspaces executing without the CLI session's active permission mode, cycle mode, and non-workspace file access grants.
*   Fixed artifacts in the Remote Control companion rendering as plain `<name>.md` file links instead of rich artifact cards when the CLI's application data directory differs from the default bundle name.
*   Fixed text selection in the full-screen artifact viewer capturing the line-number gutter and trailing padding; dragging across the viewer now highlights and copies only the document text, with `Ctrl+C` to re-copy an active selection, `Esc` to clear it, and `Shift`+drag for native terminal selection.
*   Fixed submitting `/model <name> <prompt>` while a turn is already running switching the active model immediately in the middle of the in-flight turn; the one-shot model switch now waits until the queued prompt begins executing so the running turn and any earlier queued prompts finish on the session's original model.
*   Fixed file edits with diffs larger than 1 MiB exceeding the conversation storage limit and force-clearing the session; oversized edits now preserve their line-change statistics while omitting the raw diff body from stored conversation history and skipping the elided diff during `/rewind` reverts.
*   Fixed `/rewind` conversation reverts and forks sweeping backward to an older workspace snapshot when recent snapshot commits were skipped, which could silently overwrite kept work; snapshot lookup now sweeps forward from the target step and falls back to step-by-step revert replay when no later snapshot exists.

---

### [v1.2.5](/releases?tab=cli&version=1.2.5 "View release 1.2.5")

September 17, 2026

### Subagent roster prompt injection, background task names, credential invalidation handling, and thinking frame freeze fixes

Introduces automatic subagent roster and instruction injection for custom Markdown agents, preserves explicit background task names across notifications and lists, cleanly clears invalidated auth credentials, and fixes interrupted command exit codes, remote cancellation indicators, artifact viewer window resizing, and frozen thinking frames.

**Improvements:**

*   Added automatic subagent guidance for custom agents defined in Markdown: agents that list `invoke_subagent` in their tools now receive the roster of available subagents and usage instructions in their system prompt, so they can actually delegate to the subagents they declared.
*   Improved background task naming so a task keeps the name it was given when sent to the background; completion notifications and task lists now show that name instead of a generic auto-derived one.

**Fixes:**

*   Fixed stale credentials lingering after the sign-in server definitively rejects them (for example a revoked or invalidated enterprise account); the CLI now signs you out and clears the stale tokens so you can sign in again cleanly, while temporary network failures, server errors, and rate limits never cost you your session.
*   Fixed commands killed by an outside signal (for example when the whole session shuts down mid-run) being recorded as successful runs with exit code 0; such commands now finish as canceled while keeping the output collected before the interruption.
*   Fixed the `Interrupted` hint only appearing when Esc was pressed locally in the terminal; it now appears whenever the current turn is actually cancelled, including when it is stopped from a connected remote session.
*   Fixed the artifact viewer leaving markdown text stuck at its original width after a terminal resize; content now re-wraps to the new window size.
*   Fixed in-progress thinking frames occasionally freezing permanently in the conversation history (for example showing `Thinking... (31s)` forever), including after a terminal resize or session reload.

---

### [v1.2.4](/releases?tab=cli&version=1.2.4 "View release 1.2.4")

September 16, 2026

### Live skill reloading, interactive model search, mid-session thought signature fixes, and self-correcting tool validation

Adds `/skills reload` for live skill discovery, introduces fuzzy search and autocomplete for `/model`, improves OAuth scope error guidance, and resolves mid-conversation model switching errors with Gemini thinking models, `search_web` summarization failures, tool schema validation recovery, and daemon conversation resumption.

**Improvements:**

*   Added a `/skills reload` subcommand to asynchronously reload discovered skills and slash commands without restarting the session or blocking user input.
*   Added an inline argument autocomplete dropdown when typing `/model` and a live fuzzy search bar inside the interactive `/model` picker to filter models by name or ID.
*   Improved authentication error messages when OAuth tokens lack required scopes by including explicit instructions to run `/logout` and `/login`.

**Fixes:**

*   Fixed mid-conversation model switching to Gemini thinking models failing with `thought_signature` validation errors when prior turns were generated by non-Gemini models.
*   Fixed web search (`search_web`) failing with `"no summary returned from GenerateContent"` when the summarization model emits leading thought parts.
*   Fixed agent turns terminating prematurely with `NO_TOOL_CALL` when a tool call fails schema validation, allowing the agent loop to return the validation error and self-correct.
*   Fixed MCP tool schema augmentation mutating tool definitions in place, preventing strict argument validation failures.
*   Fixed `hooks.json` configurations being silently dropped when customization token budget truncation is active.
*   Fixed custom subagents losing configured `exclude` skill filters when runtime skill filtering is applied.
*   Fixed subagent status and termination tracking under pubsub batch coalescing so killed subagents are not reset to active by late step updates.
*   Fixed conversations with active turns or running daemon background tasks failing to auto-resume after a restart.
*   Fixed terminal `ERROR` steps (such as failed tool executions or timeouts) being omitted from `transcript.jsonl` conversation logs.
*   Fixed raw OSC 8 escape sequences rendering in `Apple_Terminal` over SSH connections by disabling unsupported hyperlink sequences.

---

### [v1.2.3](/releases?tab=cli&version=1.2.3 "View release 1.2.3")

September 15, 2026

### Copy support for side questions, native backend tool-choice constraints, and subagent MCP inheritance

Introduces `/copy btw` to copy side-question responses directly to the clipboard, translates tool-choice constraints to native backend function calling, and fixes plugin hook discovery, subagent MCP server inheritance, relative config path resolution, and premature proactive feedback prompts.

**Improvements:**

*   Added the `/copy btw` slash subcommand to copy the full text of the active `/btw` side-question response to the clipboard even when the response card is collapsed or scrolled, along with argument ghost hints when typing `/copy`.
*   Improved tool-calling fidelity by translating per-request tool-choice constraints (`any`, `required`, and named functions) into native backend function-calling configurations.

**Fixes:**

*   Fixed the `/hooks` command and hook inspection utilities omitting hooks bundled inside enabled plugins when listing active `hooks.json` configurations.
*   Fixed custom subagents created with `enable_mcp_tools: true` receiving an empty MCP server list instead of inheriting the parent agent's configured MCP servers, and fixed declarative subagent configurations failing to resolve relative config file paths (`relative_path_to_config`) against the parent agent's directory.
*   Fixed proactive feedback prompts triggering prematurely during the first few turns of a session or on transient, recovered tool errors.

---

### [v1.2.2](/releases?tab=cli&version=1.2.2 "View release 1.2.2")

September 12, 2026

### Plugin MCP namespacing, conversation memory leak fixes, oversized file guardrails, and unsandboxed rule migration warnings

Enhances startup migration diagnostics for unsandboxed permission rules, speeds up `/resume` with stale caches, automatically namespaces plugin MCP servers to avoid collision, resolves step-cache goroutine leaks, and fixes critical issues with Gemini API thinking block retention, oversized binary file loading, artifact reviews, and database cleanup.

**Improvements:**

*   Improved the startup warning for deprecated `unsandboxed` permission rules across CLI, shared, and project configuration files to list each affected file path, up to five offending rules, and step-by-step instructions for migrating them to `command` rules.
*   Improved `/resume` startup responsiveness when opening a large conversation history with a cold or stale summary cache.

**Fixes:**

*   Fixed MCP servers bundled inside plugins colliding with each other or with user-configured servers in `mcp_config.json` when they shared the same server name by automatically namespacing plugin MCP servers as `<plugin>_<server>`.
*   Fixed a memory leak where opening or scanning conversations left background step-cache eviction goroutines running for the rest of the session, significantly reducing memory usage after opening `/resume` or switching conversations.
*   Fixed `view_file` attempting to parse non-UTF-8 binary files as text or loading files larger than 100 MB into the model context; unsupported binary formats and oversized files are now rejected with a clear error before overflowing the context window.
*   Fixed Gemini API (`GEMINI_API_KEY`) sessions dropping model thinking blocks from prior turns on subsequent user messages and failing to propagate thought signatures on text and thought parts.
*   Fixed artifact review failing to trigger when a directory name above `.gemini/` matched a skipped path component such as `scratch`, prevented conversation forks and snapshot reverts from copying internal `.system_generated/subagents` and `.system_generated/worktrees` directories, and cleaned up subagent metadata records when deleting a conversation.
*   Fixed deleted conversations being recreated as empty, schema-less SQLite database files when background queries reconnected after deletion.
*   Fixed conversations launched without a workspace folder inheriting workspace paths and customizations from other open sessions.

---

### [v1.2.1](/releases?tab=cli&version=1.2.1 "View release 1.2.1")

September 11, 2026

### Custom agent component exclusions, resilient model API retry handling, and conversation continuation fixes

Introduces `excludeDefaultComponents` for custom agent Markdown definitions, adds automated exponential backoff retries for transient model API errors, improves MCP open object schema validation, and fixes issues with `--continue` workspace resolution, inline terminal screen flashes, Remote Control auth display, and sandbox status indicators.

**Improvements:**

*   Added support for `excludeDefaultComponents: true` in custom agent Markdown frontmatter, allowing custom agents to opt out of default prompt sections and built-in tools while preserving post-invocation hooks.
*   Improved model API error resilience and diagnostics: transient `genai.APIError` failures (`502`, `503`, `504`, per-minute `429` rate limits, and mid-stream interruptions) automatically retry in-process with exponential backoff while preserving completed tool call outputs, and unrecovered `503` and `429` responses surface clear user-facing error messages.
*   Improved MCP and provider tool schema validation to preserve open object schemas (such as `{"type": "object"}` or explicit `additionalProperties: true`) instead of rejecting undeclared arguments on schemas that allow them.
*   Improved per-turn responsiveness and reduced memory usage when opening large conversations.

**Fixes:**

*   Fixed `--continue` starting a brand-new conversation when launched from a subdirectory, after a crash, or while another session is open in the same workspace; it now falls back to the most recent non-empty conversation in the current workspace or its parent/child directories.
*   Fixed full-screen blank flashes in inline mode when content first pushes to scrollback, at the end of a turn, or when clearing the screen with `Ctrl+L`.
*   Fixed remote companion UIs connected to an interactive CLI session using Remote Control displaying an unauthenticated sign-in screen instead of the active session's signed-in state.
*   Fixed the status line reporting the terminal sandbox as disabled when the session was launched with the `--sandbox` command-line flag.
*   Fixed image zoom keys (`Ctrl+=` and `Ctrl+-`) and the footer zoom hint appearing in the artifact viewer when a Mermaid diagram is rendered in ASCII mode instead of as a Kitty image.

---

### [v1.2.0](/releases?tab=cli&version=1.2.0 "View release 1.2.0")

September 10, 2026

### Background service registration with remote-control, expanded half-page scrolling, and content safety reporting

Introduces remote-control service manager subcommands to run the CLI as a persistent background daemon, broadens half-page scrolling support and keybindings, and resolves issues with content filter handling, scratch directory watchers, plugin MCP initialization, schema validation, and conversation resumption.

**Improvements:**

*   Added `remote-control start`, `remote-control status`, and `remote-control stop` subcommands to register the CLI with your operating system's service manager as a background daemon that persists across logouts and reboots, including `--name <label>` for custom instance labels and `--session` to scope to the active login session.
*   Improved half-page scrolling across all views (altscreen mode, diff viewer, and detail panels where `Ctrl+D` no longer triggers exit prompts) and added `Shift+Up` and `Shift+Down` default keybindings (`navigation.half_page_up` and `navigation.half_page_down`).

**Fixes:**

*   Fixed prompts or model responses blocked by content safety filters failing with generic errors or empty turns by surfacing explicit content-filter stop reasons.
*   Fixed temporary files in `scratch/` directories triggering recursive filesystem watchers and cluttering artifact reviews and checkpoints.
*   Fixed MCP servers bundled inside global plugins failing to initialize at CLI startup or failing to update running states when plugins are toggled.
*   Fixed schema validation errors for third-party MCP server tools whose input schemas omit `additionalProperties`.
*   Fixed redundant filesystem customization discovery walks running on every message when no slash commands were invoked.
*   Fixed spurious `ERROR: logging before google.Init` log lines appearing in `cli.log` and background daemon outputs.
*   Fixed macOS background service lifecycle issues, legacy script cleanup, and paid Google Cloud project license availability for Remote Control.
*   Fixed older conversations failing to load with `unknown step type` errors upon resumption.

---

### [v1.1.28](/releases?tab=cli&version=1.1.28 "View release 1.1.28")

September 9, 2026

### Model API retry resilience, headless print optimizations, and detailed tool approval prompts

Improves resilience to transient model API errors with extended exponential backoff, accelerates startup and sign-in by reading cached credentials, streamlines headless execution and error reporting, enhances tool approval prompts with contextual action descriptions and reasons, and fixes issues across plugin reinstalls, plugin MCP working directories, subagent lifecycle states, and command memory leaks.

**Improvements:**

*   Improved resilience to transient model API errors by retrying errors such as `503 Unavailable` with extended exponential backoff to prevent brief hiccups from aborting sessions.
*   Improved sign-in and startup speed by reading signed-in identity details from stored credentials instead of making network requests on every launch.
*   Improved headless (`-p`) runs to exit promptly upon delivering final answers, waiting for non-daemon background tasks and scheduled timers within `--print-timeout` while preserving running background daemons.
*   Improved failure reporting in headless (`-p`) runs by printing fatal errors to stderr with stable `error:` markers and adding truncation notifications.
*   Improved headless (`-p`) latency by eliminating up to 200 ms of idle delay per turn and skipping unused conversation title generation model calls.
*   Improved tool approval prompts to display specific action requests (for example, `Run this command?`, `Allow access to this URL?`, or `Allow calling this tool?`), restricting command editing to commands and including a `Reason:` explanation when triggered by hooks or cross-project files.
*   Improved model selection auditability by logging alias resolutions, `--effort` variant mappings, and deprecated model replacements in `cli.log`.
*   Changed `--print-timeout` expiration behavior in headless mode to return partial output and exit successfully with a warning on stderr instead of raising a timeout failure.
*   Changed default URL fetching permissions to prompt for approval by default before reading external URLs unless access has been pre-granted.

**Fixes:**

*   Fixed plugin reinstalls leaving behind files deleted from the source by replacing managed plugin directories cleanly, preventing self-directory installation corruption, and cleaning up disabled state entries from `config.json` upon uninstall.
*   Fixed plugin-defined MCP servers resolving relative working directories incorrectly by scoping them directly to the plugin's root directory.
*   Fixed a startup race condition where subagents could fail to discover tools from MCP servers that were still initializing.
*   Fixed subagents occasionally appearing stuck in running states in large conversations, resolving delays delivering queued idle messages.
*   Fixed a memory leak where finished terminal command executions retained internal state throughout long-running sessions.
*   Fixed headless (`-p`) runs hanging indefinitely on interactive implementation-plan approval prompts by proceeding through plan review automatically in non-interactive mode.
*   Fixed sign-in failing with project access errors after switching from a business account with a selected project to a personal account by resetting cached project and license data.

---

### [v1.1.27](/releases?tab=cli&version=1.1.27 "View release 1.1.27")

September 5, 2026

### Mid-conversation model execution, custom agent subagent dependencies, and MCP parameter validation fixes

Introduces /model <name> <prompt> for running one-off prompts with alternative models, adds conversation\_title metadata to status line scripts, adds subagent dependency declarations in custom agent Markdown frontmatter, and delivers fixes for MCP argument schema validation, headless permission handling, Vim normal mode shortcuts, and cross-conversation artifact access prompts.

**Improvements:**

*   Added `/model <name> <prompt>`, which runs a single prompt on another model and then returns the session to the model it was using, so you can consult a different model mid-conversation without disturbing your saved default.
*   Added a `conversation_title` field to the JSON payload passed to custom status line and window title scripts, so they can show the active conversation's name and pick up renames immediately.
*   Added an `agents` list to custom agent Markdown frontmatter, letting an agent declare the subagents it depends on using the same workspace-relative, absolute, and agent-relative path rules as `skills`.
*   Improved `/model` to show a `[model]` argument hint as you type, so the command's arguments are discoverable without opening help.
*   Improved the `/settings` panel so each Verbosity option explains itself as you highlight it, describing whether tool calls, commands, and thoughts are shown in full or collapsed into a token metrics table.
*   Improved the sign-in and Google Cloud setup screens to use the CLI's standard styled key hints, which follow your color scheme and keybindings and drop the navigation hint when only one option is available.
*   Changed `/model <name>` to report `Model already set to <name>` when the session is already using that model, instead of reporting a switch that did not happen.

**Fixes:**

*   Fixed tool calls to MCP servers accepting arguments the server's own schema never declared, so an invented parameter is now rejected and corrected instead of being silently dropped.
*   Fixed headless runs with `-p` silently skipping tool actions they were not permitted to take, which now end with a notice naming the refused actions and report them as `denied_actions` in the JSON output.
*   Fixed `?` in Vim Normal mode opening the shortcuts panel while the prompt already contained text, so character-search and replace operators such as `f?`, `t?`, and `df?` work; `?` still opens shortcuts on an empty prompt.
*   Fixed `/model` with no argument doing nothing when run before the session had finished starting up, so it now opens the model picker.
*   Fixed print mode (`-p`) exiting before the session finished shutting down, which could drop the run's trailing conversation history before it reached disk.
*   Fixed a redundant approval prompt when the agent reads or writes another conversation's artifact files after you have already allowed access to files outside your workspace.

---

### [v1.1.26](/releases?tab=cli&version=1.1.26 "View release 1.1.26")

September 4, 2026

### Artifact viewer half-page scrolling, workspace picker grouping setting, and SQLite WAL flushing

Adds half-page scrolling (Ctrl+D / Ctrl+U) to the artifact viewer, adds the pickerGrouping configuration setting for /resume, improves Mermaid flowchart ASCII rendering, updates unselected model reasoning defaults to medium, and resolves issues with worktree cleanup, SQLite WAL checkpointing on exit, and subagent approval prompts.

**Improvements:**

*   Added half-page scrolling with `Ctrl+D` and `Ctrl+U` to the artifact viewer.
*   Added the `pickerGrouping` setting to `/config` and `settings.json` to configure the default conversation list view in `/resume` (flat or grouped by workspace).
*   Improved terminal ASCII diagram rendering for Mermaid flowcharts in the artifact viewer and conversation.
*   Improved `/logout` execution time by short-circuiting token removal directly to file storage when keyring storage is bypassed or unreachable.
*   Changed unselected model families in the interactive `/model` picker to default to medium reasoning effort instead of low.

**Fixes:**

*   Fixed subagent tasks unexpectedly prompting for tool approval in always-proceed mode while viewing the subagent details panel.
*   Fixed orphaned Git worktrees accumulating on disk under `.system_generated/worktrees` when killing subagents or deleting conversations.
*   Fixed SQLite database WAL checkpointing on CLI exit so trailing session metadata updates are flushed to disk before shutdown.
*   Fixed customization discovery logging spurious errors when accessing temporary directories or paths outside the active workspace.

---

### [v1.1.25](/releases?tab=cli&version=1.1.25 "View release 1.1.25")

September 3, 2026

### Workspace-grouped resume view, Gemini 3.8 Flash support, and Markdown agent ambient customization inheritance

Adds an opt-in workspace-grouped view to the `/resume` picker with `Ctrl+F` toggling, adds Gemini 3.8 Flash to the model catalog for `GEMINI_API_KEY` users, updates Markdown-defined custom agents to inherit ambient skills, rules, and subagents by default, and delivers fixes for long MCP OAuth authorization codes, Windows skill path separators, `/boost` worker tools, and runtime nil pointer crashes.

**Improvements:**

*   Added an opt-in workspace-grouped view to the `/resume` conversation picker, allowing users to toggle between a flat list and conversations grouped by directory with `Ctrl+F`.
*   Added Gemini 3.8 Flash to the model catalog when connecting with a `GEMINI_API_KEY`.
*   Changed custom agents defined in Markdown to inherit ambient skills, rules, and subagents by default, matching the configuration of default agents.

**Fixes:**

*   Fixed MCP OAuth authentication failing when authorization servers return authorization codes longer than 1024 characters.
*   Fixed skill path matching and grouping in the `/skills` panel on Windows where host path separators (`\`) caused global and workspace skills to be misclassified.
*   Fixed relative path resolution in Markdown-defined custom agents so relative subagent and plugin paths resolve correctly against the agent definition's directory.
*   Fixed duplicate permission grants accumulating in configuration settings across session reloads and subagent invocations.
*   Fixed `/boost` failing at runtime by improving worker tool configurations.
*   Fixed a fatal nil pointer crash in the agent runtime caused by background summary updates attempting to read cached steps after trajectory closure.
*   Hardened Remote Control reverse-tunnel routing.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v1.1.24](/releases?tab=cli&version=1.1.24 "View release 1.1.24")

September 2, 2026

### MCP panel navigation improvements, multi-line comment support in mcp\_config.json, and headless stream cleanup

Improves `/mcp` panel arrow key navigation and action cycling, adds support for comments and trailing commas in `mcp_config.json`, ensures headless CLI streams close cleanly on exit, and delivers fixes for duplicate agent listings, deleted working directory startup, and `/btw` side questions with active goals.

**Improvements:**

*   Improved `/mcp` panel navigation so up and down arrow keys strictly navigate between MCP servers and plugins, left and right arrow keys cycle available actions, and `Esc` exits action mode or the panel.

**Fixes:**

*   Fixed duplicate agent entries appearing in the `/agents` picker when an agent with the same name is discovered across multiple configuration sources or plugins.
*   Fixed tool initialization and agent startup failing when launched from an inaccessible or deleted working directory by using absolute URI schemes for in-memory parameter schemas.
*   Fixed headless CLI invocations with piped standard output or standard error hanging on exit by setting `FD_CLOEXEC` on the preserved streams so child processes do not keep the caller's pipes open.
*   Fixed MCP configuration parsing failing when `mcp_config.json` contains single-line (`//`) comments, multi-line (`/* */`) comments, or trailing commas.
*   Fixed orphaned annotation files accumulating in local storage when deleting conversations.
*   Fixed `/btw` side questions in conversations with an active `/goal` being forced to continue and making unintended tool calls.

---

### [v1.1.23](/releases?tab=cli&version=1.1.23 "View release 1.1.23")

September 1, 2026

### Model autocompletion improvements, subagent streaming optimizations, and MCP tool resolution fixes

Improves `/model <name>` autocompletion with Tab acceptance, reduces subagent streaming telemetry overhead, and delivers stability fixes for prompt hooks, MCP tools in subagents, tool call IDs in request history, and OAuth token refreshes.

**Improvements:**

*   Improved `/model <name>` autocompletion to accept the proposed model name ghost text using `Tab`.
*   Reduced subagent streaming overhead by sending subagent trajectory metadata once per subtrajectory instead of with every step.

**Fixes:**

*   Fixed commands with subcommands (such as `models` or `agents`) hanging on inherited standard input pipes.
*   Fixed CLI crashes caused by prompt hooks by catching hook panics and rejecting nil completion configurations in model requests.
*   Fixed tool invocations and results omitting tool-call IDs when reconstructing request history for Gemini models.
*   Fixed tool permission prompts for native and MCP tool calls displaying generic titles instead of human-readable action descriptions.
*   Fixed unconfigured or interrupted Google Cloud authentication dropping into broken chat sessions instead of reprompting the sign-in screen.
*   Fixed transient authentication errors from clock skew by proactively refreshing browser and WIF OAuth tokens 5 minutes before expiration.
*   Fixed instructional cycle mode placeholders reappearing in the input prompt after typing and clearing content.
*   Fixed subagents defined with `enable_mcp_tools=true` failing with unknown tool errors by ensuring the MCP dispatcher is available to the subagent executor.
*   Fixed prompts submitted immediately after login being discarded by queueing them until background account verification finishes.
*   Fixed cancelled or killed subagents remaining stuck in the "Running" state in the UI task drawer across ancestor conversations.
*   Fixed parsing MCP JSON configuration files on Windows when saved with a UTF-8 byte order mark (BOM).

---

### [v1.1.22](/releases?tab=cli&version=1.1.22 "View release 1.1.22")

August 27, 2026

### Model selection command arguments, reasoning effort autocompletion, transient retry handling, and UI performance fixes

Adds direct `/model <name>` switching with inline ghost text autocompletion, dynamic `/effort` hint completion, artifact filesystem event coalescing, and fixes for transient HTTP 502 retries, CPU redraw utilization, and Windows path resolution.

**Improvements:**

*   Added a `/model <name>` argument to switch models by name, slug, or label and set defaults in one step with inline ghost text autocompletion.
*   Improved the `/effort` hint to complete typed text dynamically instead of displaying a static placeholder.
*   Improved artifact handling in sessions generating many files by coalescing bursts of filesystem events into a single rescan.

**Fixes:**

*   Fixed selectable reasoning effort configuration for Gemini 3.1 Pro and Gemini 3.5 Flash when authenticating using Gemini API keys.
*   Fixed continuous interface redraws when the tasks panel or subagent detail panel was open with no active tasks, significantly reducing idle CPU usage.
*   Fixed running subagent elapsed timers freezing on screen while the parent agent was in a waiting state.
*   Fixed transient HTTP 502 Bad Gateway errors terminating runs by adding automatic retry handling with backoff.
*   Fixed `self` subagents launched from unconfigured sessions re-resolving configurations from scratch and drifting from parent autonomous execution modes.
*   Fixed Windows file deletion sharing violations by retrying deletions with backoff before failing.
*   Fixed headless daemon startup banner printing unsupported localhost browser URLs to service manager logs.
*   Fixed the built-in `migrate-workflows` skill to properly handle Windows path separators and home directories.

---

### [v1.1.21](/releases?tab=cli&version=1.1.21 "View release 1.1.21")

August 26, 2026

### Voice dictation, embedded ripgrep code search, status line cost metrics, and UTF-8 encoding fixes

Adds `/voice` dictation with `mic-serve` SSH forwarding, embedded ripgrep for consistent agent code search, custom status line cost tracking, granular script runner permission suggestions, and UTF-8 file editing and MCP error fixes.

**Improvements:**

*   Added `/voice` dictation to transcribe speech directly into the prompt with `f5` and `/voice` toggle shortcuts, introduced the `mic-serve` subcommand to forward a local microphone over SSH, and improved quota messaging for concurrent stream limits.
*   Added a `cost` field to the status line data model, exposing unrounded estimated session costs to track running token spend.
*   Improved agent code search by bundling an embedded `ripgrep` binary instead of invoking external system binaries, increasing search performance and cross-platform consistency.
*   Improved the `always-proceed` permission mode to auto-approve MCP tool calls and page reads without prompting.
*   Improved allow-always permission suggestions for script runners (`npm run`, `yarn`, `pnpm`, `cargo run`) by scoping approvals to specific script names.
*   Improved conversation titles by generating them automatically on creation, providing meaningful session names in the resume picker.
*   Improved error diagnostics when an MCP server configured for Google credentials cannot locate Application Default Credentials (ADC).

**Fixes:**

*   Fixed corrupted file edits in documents containing non-ASCII text (CJK characters, accented letters, emoji) caused by inexact offset matches producing invalid UTF-8.
*   Fixed sessions stalling mid-response when a tool result or file diff contained invalid UTF-8.
*   Fixed file writes being reported as failures after successfully saving to disk, preventing unnecessary agent retry loops on large files and notebooks.
*   Fixed precedence resolution so explicitly configured skill and plugin paths take priority over automatically discovered customizations during name collisions.

---

### [v1.1.20](/releases?tab=cli&version=1.1.20 "View release 1.1.20")

August 25, 2026

### Skill icon branding, empty directory indexing in @-completion, and headless exit code fixes

Adds skill icon branding with Unicode alignment in catalogs and slash commands, indexes empty directories in `@` path completion, auto-approves workspace-scoped read access in review mode, and fixes headless print mode error handling.

**Improvements:**

*   Added skill icon and visual branding support across the CLI, displaying emoji icons declared under `metadata.icon` in `SKILL.md` frontmatter across the `/skills` catalog list view, detail inspection headers, and slash command autocompletion popups with multi-byte Unicode display width calculation.
*   Improved `@` file path autocompletion by indexing empty directories alongside files in ripgrep search results, enabling directory-only and unpopulated structures to be traversed.
*   Improved permission management by automatically granting workspace-scoped read access under the default review mode, removing repetitive approval prompts for reading or listing workspace files while strictly maintaining confirmation for modifications and external access.
*   Improved Git repository inspection performance by skipping recursive submodule worktree scans while continuing to track commit pointer updates.

**Fixes:**

*   Fixed print mode (`-p`/`--print`, including `--output-format json` and `stream-json`) treating benign tool execution errors and permission denials as fatal run failures with non-zero exit codes.
*   Fixed the CLI overwriting and discarding unparsed configuration in `settings.json` when encountering an unrecognized setting value or syntax error on startup.
*   Fixed `/skills`, `/plugins`, `/agents`, and `/hooks` commands reporting that no customizations were found when invoked without an explicit agent configuration by mounting built-in customizations.
*   Fixed CJK draft jitter in the main prompt by normalizing boundary whitespace in streaming transcript updates.
*   Fixed the conversation spinner animation loop continuing to tick in the background after turn completion, eliminating idle CPU wakeups.

---

### [v1.1.19](/releases?tab=cli&version=1.1.19 "View release 1.1.19")

August 22, 2026

### Dynamic remote control port allocation, banner logo toggles, and rendering flags

Introduces automatic free port selection for `--remote-control`, environment controls to suppress logo art for narrow terminals and screen readers, and renderer bypass options.

**Improvements:**

*   Added the `AGY_CLI_HIDE_LOGO` environment variable for narrow terminals, screen readers, and recordings to suppress logo art while retaining version and account details.
*   Added `AGY_CLI_DISABLE_ESCAPE_SEQUENCE_OPTIMIZATIONS` to bypass the renderer's dirty-rectangle and diffing optimizations.

**Fixes:**

*   Fixed `--remote-control` failing when a default port was occupied by automatically binding to an available port provided by the operating system.

---

### [v1.1.18](/releases?tab=cli&version=1.1.18 "View release 1.1.18")

August 22, 2026

### Project name flags, customizable picker keybindings, typo-tolerant @-completion, and audio attachments

Adds support for passing project names to `--project`, customizable keybindings for conversation management, typo-tolerant `@` file completion, and standard audio attachments alongside reliability and terminal layout fixes.

**Improvements:**

*   Added support for passing a project name to `--project`, which previously accepted only a project ID and failed on anything else.
*   Added `item.rename` and `item.delete` keybindings for the conversation picker's rename and delete actions, allowing `F2` and `F4` to be rebound in `keybindings.json` on keyboards without function keys.
*   Improved `@` file path completion with a typo-tolerant fallback, so a query with a transposed or mistyped character still finds the file without outranking exact matches.
*   Improved audio attachments by recognizing standard formats Gemini models accept, including `.wav`, `.mp3`, `.m4a`, `.aac`, `.flac`, and `.opus`.
*   Improved keystroke responsiveness on Windows by discarding key-release events reported by the console, cutting rendering work per keystroke.
*   Improved the artifact viewer footer by placing the outline shortcut next to scroll and page hints for clearer document navigation.

**Fixes:**

*   Fixed print mode (`-p`) exiting successfully with an empty response when the agent state stream dropped mid-run; it now surfaces the stream error and exits non-zero.
*   Fixed a valueless prompt flag swallowing the next flag as its prompt (such as `--print --sandbox "do the task"`), turning both that and stray trailing arguments into explicit errors.
*   Fixed expanded `/btw` cards pushing footer hints and prompt off-screen on long answers by clamping output to terminal height with scroll support.
*   Fixed `/resume` opening below the fold instead of the active workspace when running the CLI from a subdirectory.
*   Fixed text losing styling after file links where the link's styling reset also cleared surrounding prose formatting.
*   Fixed stray characters appearing in the prompt every few seconds by restricting periodic input-mode re-arming to terminal multiplexers.

---

### [v1.1.17](/releases?tab=cli&version=1.1.17 "View release 1.1.17")

August 20, 2026

### Consolidated agent execution harness and media attachment fixes

Consolidated agent execution harness for consistent tool, hook, and prompt behavior, alongside fixes for slash command visibility, Vim insert mode task navigation, and Ogg audio/video attachment MIME types.

**Improvements:**

*   Improved the agent execution harness by consolidating onto a single execution path, giving more consistent tool, hook, and prompt behavior.

**Fixes:**

*   Fixed `/teamwork-preview` and some other slash commands disappearing for some users.
*   Fixed `Enter` not opening an active background task or subagent while the prompt was in Vim insert mode.
*   Fixed attaching Ogg audio and video files such as `.ogg`, `.opus` and `.ogv`, which the model rejected because they were sent as the generic `application/ogg`.

---

### [v1.1.16](/releases?tab=cli&version=1.1.16 "View release 1.1.16")

August 20, 2026

### CLI mcp management commands, debounced @ path completion, and MCP resource handling fixes

`mcp` management subcommands (`add`, `remove`, `list`, `enable`, `disable`) for `mcp_config.json`, debounced `@` file path completion powered by bundled `ripgrep`, Gemini API key reasoning effort adjustment for Gemini Flash models, and comprehensive fixes for binary MCP resource offloading, Workforce Identity Federation token refresh, `/mcp` configuration preservation, Kitty keyboard protocol handling, `/btw` with custom agents, and finished task status tracking.

**Improvements:**

*   Added `mcp` subcommands (`add`, `remove`, `list`, `enable`, `disable`) for managing MCP servers in your user-level `mcp_config.json` without hand-editing it, covering both stdio and HTTP servers through `--type`, `--env` and `--header`.
*   Improved `@` file path completion in large workspaces by running the lookup through the bundled `ripgrep` and debouncing keystrokes, and by ranking a file whose name matches your query above a directory or generated artifact that merely contains it.
*   Improved `/effort` so it adjusts reasoning effort for Gemini 3.6 Flash and Gemini 3.7 Flash when you sign in with a Gemini API key, a route that previously reported those models as not adjustable even though the same models were adjustable on every other sign-in path.

**Fixes:**

*   Fixed links printing as raw escape sequences on terminals that do not implement OSC 8 hyperlinks, such as Terminal.app, and extended the same detection to command output and alert bodies, which still emitted hyperlinks unconditionally.
*   Fixed a `=` character accumulating in the prompt every couple of seconds on terminals that do not implement the Kitty keyboard protocol, where the renderer's periodic re-arming of that protocol was printed as literal text instead of being interpreted.
*   Fixed `@` file path completion showing files that were in your `.antigravityignore`.
*   Fixed the artifact list showing a percent-escaped filename such as `quarterly%20plan.md` for artifacts whose name contains a space, so the list row, the inline preview and the detail header all spell the name the same way.
*   Fixed the prompt editor's cursor becoming misaligned when text wrapped.
*   Fixed the `/mcp` panel dropping `enabledTools`, `timeoutSeconds`, `url` and `tools.eager` from `mcp_config.json` when you toggled a server on or off; it now preserves any field it does not recognize, so configuration written by a newer client survives an edit.
*   Fixed `read_resource` discarding non-image binary content returned by an MCP server, which now offloads every blob to disk and inlines only small text and image resources, so large PDFs, audio and other binary resources are usable instead of silently dropped.
*   Fixed Workforce Identity Federation sign-in signing you out roughly every hour, because the token refresh went to the standard sign-in endpoint rather than the federated one.
*   Fixed skills that ship with the CLI being reported as not built-in, so the `builtin` flag in the `/skills` listing under `--output-format json` is accurate and the `/skills` panel groups them correctly.
*   Fixed the reasoning-effort description under the timeline gauge in the `/effort` and `/model` pickers overflowing on narrow terminals, where it is now omitted so the gauge stays readable.
*   Fixed `/btw` failing with a planner configuration error in conversations driven by a custom or SDK-defined agent, so side questions work regardless of which agent you are running.
*   Fixed a failed `/btw` side question always reporting `model returned an empty response`, which was a hardcoded guess rather than the real failure; the card now shows the side question's own error when there is one.
*   Fixed the status line, the active-items list and the `/tasks` panel continuing to show background tasks that had already finished.
*   Fixed the CLI overwriting a `settings.json` it could not parse with default settings, which silently reverted every setting the next time anything was saved; a refused save now leaves the file byte-identical so you can repair it by hand, and the status line names the file.
*   Fixed a subagent whose definition leaves `model` at `inherit` failing to start when the parent agent has no model of its own, which now falls back to the default fast tier.

---

### [v1.1.15](/releases?tab=cli&version=1.1.15 "View release 1.1.15")

August 19, 2026

### Stream-JSON input mode, markdown agent explicit rules, and startup credential fixes

Stream-JSON print input mode for persistent session drivers, direct rule file configuration in markdown agent frontmatter, plugin rule support using `rules.json`, current tool call hints on the spinner, and fixes for allocator preloading on Cloud TPU VMs, keyring credential restoration, terminal scrolling and unicode display in the model picker, and artifact subdirectories.

**Improvements:**

*   Added `--input-format stream-json` to print mode, which reads newline-delimited JSON prompts from stdin and runs one turn per message in a single conversation, so a driver can keep a session open.
*   Added a `rules:` key to markdown agent frontmatter, so an agent can name rule files directly instead of inheriting your whole rule tree; a rule named this way always applies.
*   Added plugin support for a top-level `rules.json`, so a plugin can declare the rule files it ships the same way it already declares its skills.
*   Added a more specific hint on the spinner line, which now names the tool call the agent is currently running.

**Fixes:**

*   Fixed the CLI aborting at startup on hosts that preload their own allocator through `LD_PRELOAD`, such as Cloud TPU VM images, where it died before the interface appeared.
*   Fixed personal accounts hitting a resource-exhausted error at startup when saved credentials were restored from the system keyring, and cut the repeated account checks that followed.
*   Fixed your billing project, and the license tier it selects, being lost when the CLI restarted and restored saved credentials from the system keyring.
*   Fixed a spurious "Out of credits" message for enterprise users signed in through Application Default Credentials.
*   Fixed the `/model` picker cutting off models, and its own header, on terminals too short to show every model; the list now scrolls.
*   Fixed the `/model` picker misaligning its columns for model names that are not plain ASCII, by measuring column widths in display cells rather than bytes.
*   Fixed the spinner line flickering to a generic label between quick tool calls.
*   Fixed streamed text corrupting non-ASCII characters into replacement characters, in both the interactive display and `--output-format stream-json` text deltas.
*   Fixed artifacts written into a subdirectory of a conversation's artifact directory, such as `scratch/`, never appearing in the artifact list.
*   Fixed reading a `.wav` file failing as an unsupported media type, by normalizing non-canonical MIME types such as `audio/wave` before they reach the model.

---

### [v1.1.14](/releases?tab=cli&version=1.1.14 "View release 1.1.14")

August 18, 2026

### Enterprise sign-in fast path, MCP OAuth metadata documents, /context scrolling, and markdown agent customizations

Fast return path for enterprise sign-in, support for OAuth client ID metadata documents in MCP servers, terminal-sized scrollable `/context` and `/usage` panels, unified `inheritCustomizations` configuration for markdown agents, read-only permissions outside the workspace, and fixes for language server crashes, hyperlink rendering, artifact approval tracking, MCP error isolation, and bracketed paste.

**Improvements:**

*   Added a faster return path for enterprise sign-in, offering returning users a single `Continue with ...` option naming the authentication method they last used.
*   Added support for OAuth client ID metadata documents when connecting to an MCP server, allowing servers implementing this specification to connect without requiring a manually supplied client ID or dynamic client registration.
*   Improved the `/context` panel, making it scrollable and dynamically sized to the terminal, with `/usage` sized the same way.
*   Improved markdown-defined agents with a single `inheritCustomizations` switch that controls whether an agent adopts skills, rules, plugins, subagents, and MCP servers, replacing inconsistent per-kind defaults.
*   Improved workspace boundary settings: accessing paths outside the workspace now grants read access only, with writes requiring authorization based on the active execution mode.

**Fixes:**

*   Fixed the CLI exiting silently when its language server failed at startup or during execution; failures are now logged to the terminal and exit with a non-zero status.
*   Fixed sign-in URLs and hyperlinks rendering as garbled escape sequences on terminals that do not support OSC 8 hyperlinks (such as GNU `screen`), detecting unsupported terminals and rendering plain text instead.
*   Fixed `Enter` keystrokes being swallowed while the path-suggestion popup was loading, which previously sent the prompt and popped results open above it.
*   Fixed the artifact list marking previously unreviewed, commented, or rejected artifacts as approved when reopening the list.
*   Fixed malformed MCP server configurations causing all other servers to fail; invalid entries are now logged and skipped while remaining servers continue loading.
*   Fixed built-in skills, rules, and plugins being stripped when an agent configured `inherit_user: false`, ensuring built-in capabilities remain available while personal customizations are excluded.
*   Fixed conversation branching and rollbacks failing with `too many SQL variables` on long trajectories.
*   Fixed conversation titles unexpectedly jumping to older messages after trajectory truncation by protecting the title checkpoint.
*   Fixed multi-line pastes submitting individual prompts per line on terminals that do not support bracketed paste.

---

### [v1.1.13](/releases?tab=cli&version=1.1.13 "View release 1.1.13")

August 14, 2026

### GEMINI\_API\_KEY authentication, custom agent task management, embedded ripgrep caching, and conversation database fixes

Direct `GEMINI_API_KEY` authentication support, `/codesearch` fallback resilience, cached artifact list scrolling, `manage_task` access for custom declarative agents, embedded ripgrep caching with SHA-256 verification, and critical fixes for trajectory truncation, database growth, transcript race conditions, and subagent path validation.

**Improvements:**

*   Added support for `GEMINI_API_KEY`, allowing the CLI to run directly against the Gemini API without signing in. Set `modelProvider: "gemini"` in `settings.json`, export `GEMINI_API_KEY`, and optionally configure `GOOGLE_GEMINI_BASE_URL` for custom endpoints. The banner and `/help` show `Gemini API key` as the credential, and `/logout` explains that it originates from the environment.
*   Improved `/codesearch` resilience by falling back to a local search when the `ripgrep` binary cannot be executed, such as when blocked by endpoint security software.
*   Improved artifact list scrolling performance by caching each file's preview line count instead of re-reading every listed file from disk on every keypress.
*   Improved custom agent support by making `manage_task` available to declarative agents that have not opted out of fundamental components, enabling custom agents to list and kill background tasks, with clearer step descriptions like `Killed task X` and `Checked task X`.
*   Improved `search_web` step visualization by displaying the query while the search is in progress rather than only after completion.
*   Improved agent behavior after backgrounding tasks by removing anti-polling reminder text from `manage_task` and `manage_inbox` tool responses to prevent unintended polling loops.
*   Improved the `/resume` picker by clearly relabeling its second tab.
*   Improved deleting conversations in the `/resume` picker by remapping the shortcut from `ctrl+delete` to `f4` for reliable cross-platform terminal compatibility on macOS.
*   Improved the load time when opening large conversations by fetching step headers in batches without reading each step's full payload.
*   Improved embedded `ripgrep` reliability and security by extracting binaries into the user cache directory instead of `/tmp`, adding SHA-256 integrity verification, and using atomic renaming to prevent concurrent execution races.

**Fixes:**

*   Fixed distorted startup banner rendering in Cloud Shell by automatically enabling a conservative rendering mode for web terminals.
*   Fixed direct Gemini API mode getting stuck on the sign-in screen instead of launching into the main UI, and resolved failures with custom `GOOGLE_GEMINI_BASE_URL` endpoints by omitting unsupported session fields.
*   Fixed conversations disappearing from the `/resume` picker after switching tabs, and preserved the `tab` hint in the shortcut bar even when a tab is empty.
*   Fixed trajectory truncation over-pruning conversation history by charging the size budget solely against reclaimable steps rather than protected checkpoints or already-cleared residues.
*   Fixed unbounded growth of the SQLite conversation database during background task and subagent wakeups caused by duplicate grants and settings being appended to persisted rows.
*   Fixed transcript corruption caused by background messages appending while context compaction was rewriting the log.
*   Fixed an issue where a hung sandbox initialization prevented subsequent messages from being processed.
*   Fixed path traversal vulnerability in `define_subagent` by strictly validating model-supplied agent names before creating directories.
*   Fixed artifact list rendering bugs involving wide CJK characters and emoji, boundary handling when entries disappear, and viewport scrolling overflow.
*   Fixed `Esc` key in the artifact viewer triggering duplicate review submission confirmations for previously completed reviews.
*   Fixed missing tool call line rendering in collapsed/expanded tool groups for `invoke_subagent`, `send_message`, `manage_subagents`, `define_subagent`, and `generate_image`.

---

Model launch·August 13, 2026

### Gemini 3.7 Flash

Gemini 3.7 Flash plans multi-step work and tool calls more carefully than 3.6 Flash, with gains in first-pass code accuracy and web development.

[ Read on the Antigravity blog](/blog/gemini-3-7-flash-in-google-antigravity)

---

### [v1.1.12](/releases?tab=cli&version=1.1.12 "View release 1.1.12")

August 11, 2026

### Artifact heading outline, print-mode commands, artifact alerts/carousels, improved terminal hyperlinks, and extensive CLI fixes

Artifact outline viewer navigation, print-mode read-only slash commands, machine-readable output for `models` and `agents`, alert callout and carousel rendering in markdown artifacts, terminal hyperlink improvements, and fixes for headless `--mode`, startup diagnostics, subagent messaging, and quota reporting.

**Improvements:**

*   Added a heading outline to the artifact viewer, opened with `t`, so a long markdown document's structure is visible at a glance and you can jump straight to a section instead of scrolling.
*   Added non-interactive answers for more read-only slash commands in print mode, so `-p "/permissions"`, `/hooks`, `/help`, `/changelog` and `/config` each emit one tab-separated record per line — or a structured payload under `--output-format json` and `stream-json` — without starting an agent turn, spending quota or leaving a conversation behind, with `/help` listing exactly the commands print mode answers and `/changelog` printing the release notes.
*   Added machine-readable output to the `models` and `agents` subcommands through an `--output-format` flag accepting `json` and `stream-json`, and moved their error messages and progress spinner off stdout so captured output contains only the list.
*   Added a `disable-slash-command: true` flag for a skill's `SKILL.md` frontmatter, which hides that skill from the `/` menu and from `/name` resolution while leaving it discoverable and invocable by the model, so a large skill library no longer floods the command menu.
*   Added rendering for alert callouts (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) and for carousel blocks in markdown artifacts, which previously showed as raw markup.
*   Improved terminal hyperlink support, enabling clickable links over SSH and in hyperlink-capable `tmux`, keeping word-wrapped URLs clickable past their first line, linking URLs that the markdown renderer had left as plain text including ones inside code blocks, no longer highlighting unrelated links together on hover, and fixing horizontal scrolling and text selection on lines that contain a link.
*   Improved tool call headers so every native and MCP tool call carries a short summary of what it is doing instead of a bare name or a raw argument blob, with the same summary naming background tasks and subagents in the activity list and the matching action phrase describing the request in permission prompts.
*   Improved headroom for large toolsets by raising the per-session limit on tool declarations, so heavy MCP, plugin and skill setups stop being rejected for having too many tools.
*   Improved sign-in with Application Default Credentials by resolving the quota project automatically, so service-account logins work without extra configuration.
*   Improved repository detection so a Git repository nested inside a larger multi-repository checkout resolves to the intended root, with submodules and worktrees covered.
*   Improved headless `-p` runs so the agent settles a choice itself where it would otherwise ask, instead of stalling on a question nobody is there to answer.
*   Improved the `schedule` tool by dropping the redundant `Timer Cancelled` notification when a one-shot timer with an early-termination condition is cancelled, and by naming both the condition and the exact sender whose message satisfied it in the step result.
*   Improved file paths in tool step lines by collapsing your home directory to `~` instead of truncating the front of the path, so the interesting end of a long path stays on screen.

**Fixes:**

*   Fixed `--mode` being ignored in headless `-p` runs, where a valid value such as `accept-edits` or `plan` was never applied and an unrecognized value produced no warning at all.
*   Fixed startup diagnostics being swallowed into the log file instead of reaching the terminal, including crash notices, the `--conversation` not-found warning, the `--print` and `--prompt-interactive` conflict, conversation load errors, and the `--mode` and `--agent` warnings.
*   Fixed a character disappearing from your submitted prompt where it wrapped at the terminal's right edge, caused by the echoed prompt being indented after it had already been wrapped to the full width.
*   Fixed file citations in a response losing their line numbers, so a cited range renders as `path:10-25` again instead of just the file name.
*   Fixed a write-in answer in a multi-select question discarding the boxes you had already ticked, and fixed a stale write-in being submitted after you went back to a predefined option.
*   Fixed large background tasks crowding out the prompt by limiting each active item below the input box to a single line.
*   Fixed corruption of `config.json` by writing user config atomically, so a crash or a concurrent writer can no longer leave a truncated file that silently breaks settings persistence.
*   Fixed the CLI giving up on a slow OS keyring after one second and falling back to empty storage, which forced a re-login; it now waits five seconds, as every other keyring operation already did.
*   Fixed conversation preview titles derived from the first user message by cutting them at the first line and capping them at 500 characters, so a large pasted or scripted prompt no longer produces a multi-megabyte stored title.
*   Fixed a crash on Windows when resolving the conversation transcript path, by honoring the path's drive letter in the trajectory log artifact converter.
*   Fixed a subagent going silent on its parent when its own message failed to send, and fixed the parent being handed an empty notice when a subagent went idle without a final response.
*   Fixed the `read_url_content` tool leaking a connection on every call, which could eventually exhaust the machine's available ports.
*   Fixed the status line reporting model quota that was always one fetch out of date, so it now matches the quota you actually have left.

---

### [v1.1.11](/releases?tab=cli&version=1.1.11 "View release 1.1.11")

August 7, 2026

### Vim modal editing mode, Vim-aware submission, print-mode slash-command enhancements, and various CLI and permission fixes

Vim modal editing mode with Normal, Insert, Visual, and Visual Line modes, Vim-aware prompt submission, Vim editing in comment/diff views, print-mode slash-command and non-interactive enhancements, plugin configuration improvements, and fixes for command auto-approval, MCP servers, and autocomplete history.

**Improvements:**

*   Added a Vim editing mode, off by default and switched on from `/settings` under `Editor Mode`, bringing modal editing to the prompt with Normal, Insert, Visual and Visual Line modes, a mode badge in the status line and a Vim tab in `/help`, and covering the `h`/`j`/`k`/`l`, `w`/`b`/`e` and `W`/`B`/`E` motions, the `0`/`^`/`$`/`gg`/`G` boundaries, the `f`/`F`/`t`/`T` character searches with their `;` and `,` repeats, the `i`/`a`/`I`/`A` insert entries, the `d`/`c`/`y` operators alongside `x`, `D` and `C` filling the unnamed register for `p`, and the `iw`/`aw`/`iW`/`aW`/`ip`/`ap` text objects.
*   Added Vim-aware submission so a prompt can be sent without leaving modal editing, through an `Editor Mode > Insert First` toggle that opens the prompt in Insert mode where a bare `Enter` submits and a modified key such as `shift+enter` or `ctrl+j` inserts a newline, `ctrl+s` and `ctrl+enter` keys that submit from Normal mode, an `Enter` binding available as `vim.insert.submit`, and the full set of `vim.*` scopes in `keybindings.json` for remapping any of it.
*   Added Vim editing to the comment editors in the diff and artifact-detail views, whose footer hints follow the active mode rather than showing one fixed set of bindings, and made a collapsed block behave as a single unit under Vim motions.
*   Added non-interactive answers for the read-only slash commands in print mode, so `-p "/usage"`, `/quota`, `/credits`, `/model`, `/effort` and `/skills` emit one tab-separated record per line — or a structured payload under `--output-format json` and `stream-json` — without starting an agent turn, spending quota, or leaving a conversation behind.
*   Added an explicit refusal for the remaining interactive-only slash commands in print mode, which previously fell through as literal prompt text and let the model answer as though the command had run, so `-p "/clear"` reported the context cleared while nothing was cleared; each now fails with the flag or subcommand that replaces it.
*   Improved plugin enable and disable so `config.json` is the only place enablement lives, seeded once from each plugin's manifest, which stops a plugin that later ships `"disabled": true` from switching itself off under someone who was already running it and stops a shipped-default change from moving every user on the next release.
*   Improved the artifact detail view by wrapping long lines in code files instead of clipping them at the right edge.
*   Improved model retries by honoring the server-supplied retry delay instead of the client's own backoff, so a retry after a rate limit or an overload waits exactly as long as the server asks.
*   Improved model-loading errors so a permission failure such as a missing license or a missing IAM role is shown as itself, with a troubleshooting link, instead of a generic failure during the run.

**Fixes:**

*   Fixed an allowlist entry that tokenizes to zero command words — `command(time)`, a comment-only entry, or an empty compound such as `()` — matching every command and silently auto-approving anything the agent ran; such an entry now matches nothing.
*   Fixed commands being auto-approved while the session was in request-review or strict permission mode.
*   Fixed admin controls being skipped for MCP servers at startup, where a fetch made before authentication cached "admin controls not applicable" and allowed every server for the next five minutes, and fixed the built-in Chrome DevTools MCP server being blocked outright by admin controls.
*   Fixed MCP progress callbacks being dropped and the task log file not being initialized, so long-running MCP tool calls report progress again.
*   Fixed a slash command receiving the collapsed `[Pasted text #N]` placeholder instead of the pasted content when its argument was pasted into the prompt.
*   Fixed the prompt saving the typed prefix rather than the completed command name to history when an autocompleted slash command was submitted, so up-arrow recall replays what actually ran, and made an alias require an exact match before auto-executing so a partial alias fills the prompt instead of running a command you did not finish typing.
*   Fixed an asynchronous settings refresh re-enabling the feedback survey partway through a print-mode run that had switched it off.
*   Fixed spurious "Out of credits" errors, where an empty credits response was read as a balance of zero.
*   Fixed the "Use AI Credits" setting being offered to accounts signed in through a Google Cloud project or application default credentials, where it does not apply.

---

### [v1.1.10](/releases?tab=cli&version=1.1.10 "View release 1.1.10")

August 3, 2026

### Gemini Enterprise & WIF authentication, read-only .git sandbox rules, hook ordering improvements, and subagent and CLI fixes

Gemini Enterprise Business sign-in, Workforce Identity Federation (WIF) and Application Default Credentials (ADC) auth support, read-only `.git` sandbox access, hook ordering improvements, and fixes for subagent tree termination, `--model`/`--effort` flag resolution, and multi-select spacebar toggling.

**Improvements:**

*   Added Business sign-in for Gemini Enterprise accounts, so you can authenticate with a Google Cloud project under Google Cloud terms, use a license seat allocated or auto-assigned from your organization's GE-Standard or GE-Plus subscription, run inference in a chosen region, and have your organization's administrator controls applied to various features.
*   Added Workforce Identity Federation sign-in for enterprise users, available as the `Use advanced SSO config` option on the Google Cloud sign-in screen, so organizations that federate identity through an external provider can authenticate with their own identity provider.
*   Added sign-in with Application Default Credentials so you can use Agent Platform.
*   Added a non-blocking advisory banner when the same conversation is already open in another CLI instance on the same machine, pointing at `/fork` so two sessions no longer interleave writes into one trajectory.
*   Improved the terminal sandbox by granting read-only rather than writable access to a Git repository's `.git` directory, so the agent can inspect repository metadata without being able to rewrite it from inside the sandbox.
*   Improved hook ordering so hooks defined in `hooks.json` run before the built-in termination checks, which lets `PostInvocation` hooks observe the final invocation of a turn and lets `Stop` hooks run at all instead of sitting unreachable behind the built-ins.
*   Improved the `schedule` tool to accept `DurationSeconds` and `MaxIterations` when a model emits them as bare JSON numbers rather than strings, accepting integral values and rejecting non-integral ones with a clear error instead of failing the call.

**Fixes:**

*   Fixed `--model` and `--effort` being ignored in interactive sessions and in headless `-p` runs, where the flags were applied after model configuration had already been initialized so the run silently fell back to the persisted or default model.
*   Fixed a bare `--effort` resolving against the default model instead of the model you actually have selected, which could silently move you to a different model.
*   Fixed stopping a subagent tree stopping only the conversation it was invoked from, while every descendant subagent and the background tasks they owned kept running and the CLI still reported them as killed.
*   Fixed a forced-continuation deadlock where a coordinator waiting on active subagents or background tasks would loop injecting empty continue steps until it hit the invocation limit, wasting tokens and blocking progress.
*   Fixed the spacebar not toggling an option in multi-select prompts, including the `ask_question` dialog and the onboarding import checkbox, which left `x` as the only working toggle; the hint bar now advertises it.
*   Fixed the Left and Right arrow keys being captured to navigate the input box suggestion dropdown, so you can move the cursor and edit text again while suggestions are showing.
*   Fixed the model picker's "No models available" state rendering without its header and footer, so it now shows the standard chrome and an `esc` hint to go back.
*   Fixed tools that an MCP server marks to always run in the background executing as blocking calls that stalled the turn.
*   Fixed an MCP process leak when a server connection dropped unexpectedly.
*   Fixed the artifact viewer corrupting plain documents by horizontally clipping every document rather than only the diagram artifacts that need it.
*   Fixed the sandbox not recording blocked network requests when the command itself exited successfully, which hid the fact that a request had been denied.

---

### [v1.1.9](/releases?tab=cli&version=1.1.9 "View release 1.1.9")

July 31, 2026

### Slash-command expansion in print mode, non-blocking MCP startup, session-wide permission memory, system temp directory write grants, and hook and UI stability fixes

Added slash-command and skill expansion in print mode, non-blocking background MCP loading during interactive startup, session-scoped permission pattern recording, system temporary directory write grants, and stability fixes for stop/PostToolUse hooks, artifact viewer, and MCP authentication.

**Improvements:**

*   Added slash-command and skill expansion to print mode, so a headless run such as `-p "/my-skill review this diff"` now resolves and applies the skill instead of sending it as literal text, with `--disable-slash-commands` to opt out.
*   Improved interactive startup so a slow or hanging MCP server no longer stalls the first agent turn, loading MCP servers in the background for the interactive session while headless and one-shot runs keep blocking so their single scripted turn still sees the full toolset.
*   Improved permission grants so a pattern approved at a prompt is recorded for the rest of the conversation, letting later commands that match it run without prompting again.
*   Improved the default system temporary-directory grant to cover writes as well as reads, so agents no longer trigger a permission prompt when creating or updating files there.

**Fixes:**

*   Fixed stop hooks that always block hanging the agent forever; after a configurable number of consecutive continuations, the hook can no longer block and the turn ends normally.
*   Fixed `PostToolUse` hooks firing on non-tool steps such as user input and model responses, which also caused them to ignore their configured matchers.
*   Fixed slash commands not being recognized when separated from their arguments by a newline or tab, so a prompt starting with a command followed by a newline is now parsed as a command instead of being sent verbatim.
*   Fixed deleting into a collapsed paste placeholder removing one character at a time, which left a visible fragment in the prompt while the full pasted content was still submitted; the block is now deleted atomically.
*   Fixed the artifact viewer losing syntax highlighting when returning from the editor view, and returning to the wrong panel when exiting the artifact detail view.
*   Fixed the headless `stream-json` `init` event advertising tools that are not available in your build.
*   Fixed MCP servers forcing a full re-authentication after a dropped connection.

---

### [v1.1.8](/releases?tab=cli&version=1.1.8 "View release 1.1.8")

July 28, 2026

### Print mode structured output formats, custom JSON schema enforcement, copyOnSelect TUI setting, and compound-command permission improvements

Added structured output formats (`json`, `stream-json`) for print mode, support for custom JSON schema validation, enriched tool and subagent payloads, `copyOnSelect` configuration setting, and improved compound-command permission rules.

**Improvements:**

*   Print mode (`-p` / `--print`) now supports structured, machine-readable output using the `--output-format` flag (`text` (default), `json`, or `stream-json`), so headless runs in CI, eval harnesses, and scripts can consume the CLI's output programmatically; these flags are now discoverable in `--help`.
*   Added the `stream-json` output format: a strongly-typed NDJSON event stream that emits typed `init`, `step_update`, and terminal `result` events with a stable, closed-vocabulary `step_type` discriminator, so consumers receive progress incrementally instead of waiting for the whole run to finish.
*   Added the `--json-schema` flag to enforce a custom JSON schema on the structured output, accepting either an inline schema string or a path to a schema file; for `stream-json` the schema applies to the final `result` event.
*   Enriched the structured stream with a `tool_info` object for each tool call (canonical tool name, parameters, and output) and a `subagent_info` payload for delegated subagents (including `conversation_id` and `log_uri`) so consumers can correlate child trajectories.
*   The JSON usage object emitted by `json` and `stream-json` now reports token accounting including `cache_read_tokens`, so non-interactive consumers can attribute prompt-cache hits.
*   Added a `copyOnSelect` setting (default on, toggleable in `/settings`) that controls whether releasing a mouse text-selection auto-copies it to the system clipboard in the TUI's altscreen rendering mode; disable it to stop the automatic copy on release — useful when the auto-copy is unwanted or corrupts certain payloads.
*   Improved compound-command permissions so an exact chained command (such as `git fetch && git rebase`) can be saved as an allow-always rule and no longer re-prompts on the next identical run.

---

### [v1.1.7](/releases?tab=cli&version=1.1.7 "View release 1.1.7")

July 24, 2026

### Permission prompts for compound commands, and fixes for disabled plugins, MCP OAuth, and clipboard corruption

Improved permission prompts for compound shell commands, and fixed disabled plugins running hooks, MCP OAuth issuer validation, CJK clipboard copying on Windows, and `/btw` error on startup.

**Improvements:**

*   Improved permission prompts for compound shell commands so the full command is shown when any part of it needs approval.

**Fixes:**

*   Fixed disabled plugins still running their hooks and contributing other customizations, which could keep a broken hook active and break file-editing tools even after the plugin was turned off.
*   Fixed MCP OAuth against providers that do not strictly follow the spec (such as Salesforce and Atlassian) by relaxing issuer validation and including the `refresh_token` grant.
*   Fixed `/btw` failing with a "parent conversation not found" error when used as the very first action in a fresh session.
*   Fixed clipboard corruption of CJK and other non-ASCII text when copying on Windows.
*   Fixed print mode (`-p`) sending a prompt before the account-eligibility check finished.

---

### [v1.1.6](/releases?tab=cli&version=1.1.6 "View release 1.1.6")

July 24, 2026

### Markdown format custom agents, /copy index support, progressive /codesearch streaming, default temp directory access, and stability fixes

Added support for defining custom agents in Markdown format (`agent.md`), optional index argument for `/copy`, progressive streaming in `/codesearch`, default read access to system temporary directory, and resolved various TUI jitter, artifact viewer, and sandbox fixes.

**Improvements:**

*   Added support for defining custom agents using Markdown files (`agent.md`) with YAML frontmatter and H1-delimited system prompts. Markdown agents support `mainAgent`, `subagent`, `hidden`, `inheritMcp`, and `commandExecutionPolicy` frontmatter fields for fine-grained control over agent behavior. Dynamically defined subagents (using `define_subagent`) now also write Markdown format so they resolve correctly on external builds.
*   Added an optional index argument to `/copy` so `/copy <n>` copies the n-th most recent response to the clipboard, while `/copy` and `/copy 1` still copy the latest.
*   Improved `/codesearch` to render results progressively as they stream in, showing a live count while loading and letting you cancel an in-flight search with `Esc` instead of blocking until the whole search finishes.
*   Improved default file access by granting read access to the system temporary directory out of the box, resolved correctly per platform, so agents no longer trigger permission prompts when reading temporary files.
*   Improved support for markdown-based custom agents so custom agent management and selection behave more consistently.
*   Improved customization discovery by sorting rules and discovered paths deterministically, preventing unstable prompt ordering and needless prompt-cache misses.
*   Improved overall reliability and stability across the CLI with additional hardening and fixes for intermittent failures in background tasks, print mode, and interactive flows.

**Fixes:**

*   Fixed switching from a custom agent back to the default agent using `/agents`, which previously failed silently and left the conversation stuck on the custom agent's persona.
*   Fixed a crash when a command was blocked by sandbox permissions before its output was captured, and cleaned up the permission approval and denial messages.
*   Fixed the artifact viewer emitting garbage escape bytes when cycling to image mode on terminals that are detected but cannot actually render Kitty graphics, such as iTerm2.
*   Fixed the first keystroke (such as `Esc`) being dropped when opening the first artifact view on some non-Kitty terminals.
*   Fixed conversation jitter and a stranded input box during streaming so transient markdown reflow no longer shifts the pending line and input box upward.
*   Fixed print mode (`-p`) surfacing the real conversation-creation failure instead of a misleading "no active conversation" error.
*   Fixed the message list dropping its header when rewinding or resetting conversation steps.
*   Fixed a background auto-updater double-spawn race where two processes could each spawn an updater within a single update window.
*   Fixed sandbox error reporting so blocked actions are recorded even when the network proxy is disabled.
*   Fixed the screen going blank after the authentication page.
*   Fixed the `ctrl+b` shortcut being hardcoded to background shell commands even when none were running, so a remapped `ctrl+b` is now respected whenever there are no running shell commands in the conversation.

---

Model launch·July 21, 2026

### Gemini 3.6 Flash

Gemini 3.6 Flash improves coding, knowledge work, and multimodal tasks over 3.5 Flash while using up to 17% fewer tokens at a lower cost per token.

[ Read on the Antigravity blog](/blog/gemini-3-6-flash-in-google-antigravity)

---

### [v1.1.5](/releases?tab=cli&version=1.1.5 "View release 1.1.5")

July 21, 2026

### Reasoning effort command, model slug pinning, subagent model configuration, and TUI stability improvements

Added `/effort` command and `--effort` flag for reasoning effort selection, stable model slugs, subagent model config, redesigned `/model` picker, scrollable `/settings` panel, and various MCP and background task fixes.

**Improvements:**

*   Added a `/effort` command to view and change the current model's reasoning effort, with a left/right timeline-gauge picker and a direct `/effort <level>` form so you can trade latency for depth on the fly.
*   Added an `--effort` flag to select a model's reasoning-effort variant when launching the CLI.
*   Added stable, user-facing model slugs that appear in the `/model` picker and are accepted by `--model`, so you can pin a specific model reliably across sessions.
*   Added a `model` option to custom agent frontmatter so an agent runs at a chosen model tier (such as `flash` or `pro`) when invoked as a subagent, defaulting to `inherit` (the parent's model).
*   Redesigned the `/model` picker to group models by their base model and choose reasoning effort from a timeline gauge navigable with Left and Right, and added an effort badge to the status line for models that expose multiple effort variants.
*   Improved the `/settings` (`/config`) panel by making it a bounded, scrollable list so it renders correctly in short terminals instead of overflowing, and stopped it from flickering when opening and closing dropdowns.
*   Improved background-task reliability by moving long-running work onto a shared lifecycle with deterministic startup and shutdown and panic-safe launching, so a failure in one background task no longer disrupts the session and pending analytics are flushed on exit instead of dropped.
*   Improved responsiveness of bursty background refreshes by coalescing rapid repeated triggers into a single run, cutting redundant work.

**Fixes:**

*   Fixed a crash when triggering Authenticate on a remote MCP server in the `/mcp` panel.
*   Fixed MCP tool results containing embedded resources being silently dropped, so text and inline media returned by MCP servers now surface in the conversation.
*   Fixed permission checks splitting a single command into a pipeline when an argument contained quoted shell metacharacters (such as `--grep="a|b"`), which caused spurious permission prompts.
*   Fixed the file-view and file-search tools failing with invalid-UTF-8 errors when a multi-byte character was split at a truncation boundary.
*   Fixed a data race when collecting customization rules by guarding the shared structures.

---

### [v1.1.4](/releases?tab=cli&version=1.1.4 "View release 1.1.4")

July 18, 2026

### Slash command chaining, diff scrolling fixes, and headless policy enforcement

Added slash command stacking (chaining multiple commands in a single prompt), diff viewer scroll fixes, headless mode settings.json policy enforcement, and subagent declaration fixes.

**Improvements:**

*   Added support for stacking multiple leading slash commands in a single prompt, so a chain like `/plan /grill-me <prompt>` parses, activates, and renders every command in the order you typed them.
*   Improved scrolling in the `/diff` viewer so paging through a diff no longer jitters or pushes the status line off the screen when lines wrap or comments expand.

**Fixes:**

*   Fixed custom agents that declare `subagent: false` still appearing in the available-subagents list and being invocable as subagents.
*   Fixed headless (`-p` / `--print`) runs so they now honor persisted `settings.json` policies, including `permissions`, file access, sandbox mode, auto-execution, and artifact review.
*   Fixed `/btw` side-questions leaking into the conversation list as duplicate entries that carried the parent conversation's title.
*   Fixed the prompt to honor a custom Enter binding to `prompt.insert_newline`, so a remapped Enter inserts a newline instead of submitting.
*   Fixed eligibility error messages so the CLI shows the real reason again instead of defaulting to a generic "unknown reason".

---

### [v1.1.3](/releases?tab=cli&version=1.1.3 "View release 1.1.3")

July 16, 2026

### Codesearch command, copy-on-select, and performance optimizations

New `/codesearch` command for regex workspace searches, copy-on-select, async skill discovery, and stability fixes.

**Improvements:**

*   Added a `/codesearch` command (aliases `/cs` and `/search`) to interactively search code across your workspace, interpreting queries as regex by default with `-F`/`--literal` for exact matching and `f:`/`file:` globs to include or exclude paths.
*   Added copy-on-select in no-flickering mode so dragging highlights text and releasing the mouse copies the ANSI-stripped selection to the clipboard, and hides the virtual scrollbar so it no longer interferes with copying multi-line output.
*   Added an indicator at each context-compaction boundary so you can see where earlier compaction happened.
*   Improved interactive startup latency by loading skills asynchronously so the CLI no longer blocks on a synchronous, filesystem-heavy skill-discovery pass during bring-up.
*   Improved eligibility error handling by showing errors with a verification URL inline in the input loop instead of stacking them above the screen.
*   Improved customization loading latency for skills, rules, agents, and hooks by consolidating directory walks and caching filesystem lookups to cut redundant I/O during discovery.
*   Removed the padding spaces around inline code for tighter rendering.

**Fixes:**

*   Fixed code-block corruption where `$..$` math expansion desynced from the Markdown parser and mangled fenced shell snippets such as `git fetch "$GIT_REMOTE"` by detecting fenced code blocks line-by-line.
*   Fixed headless (`-p`) runs hanging or silently auto-approving tools that require a permission confirmation, so the CLI now soft-denies such tools and prints a stderr notice naming the allow-rule needed to permit them.
*   Fixed outside-of-workspace file writes being incorrectly auto-approved in always-proceed mode.
*   Fixed high CPU and unbounded render cost on large conversations in no-flickering mode by making index rebuilds idempotent so the conversation index converges instead of growing on every rebuild.
*   Fixed lingering artifact comments after dismissing the artifact detail view and corrected no-flickering-mode row math so the status line renders correctly within the viewport.
*   Fixed repeated sign-in prompts on Linux caused by the OS keyring: the CLI now bypasses the keyring when no D-Bus session bus is present (headless hosts and containers), skips it for an hour after a timeout, and uses longer keyring timeouts so a slow-but-successful credential read is no longer cut short and forced into a fresh login.
*   Fixed MCP servers hanging the agent indefinitely when a server never responds by bounding connection, tool-listing, and per-tool-call attempts with timeouts.
*   Fixed conversations breaking after certain tool calls, which previously corrupted the conversation history and blocked all further responses.
*   Fixed customization rules being loaded twice when a rules directory is reachable through a symlink.

---

### [v1.1.2](/releases?tab=cli&version=1.1.2 "View release 1.1.2")

July 13, 2026

### Full diff preview, OAuth print mode improvements, and lag fixes

Added full-screen diffs for file creations, OAuth authorization code pasting in print mode, and 5000+ step latency optimizations.

**Improvements:**

*   Added an `f` (full diff) shortcut to the create-file tool review screen so new-file confirmations can open a full-screen diff view, matching the existing file-edit experience.
*   Added support for pasting the OAuth authorization code in print mode (-p) using the controlling terminal (/dev/tty on POSIX and CONIN$ on Windows) when stdin is consumed by a piped prompt, and made truly headless runs fail fast with an actionable message instead of blocking.
*   Improved responsiveness on large conversations (5000+ steps) in no flickering mode by switching hot-path line-count methods to pointer receivers, cutting the per-frame prefix-sum cost and eliminating sustained 99% CPU and keystroke lag.

**Fixes:**

*   Fixed print mode silently downgrading to the default model when --model cannot be resolved by hard-failing with a non-zero exit and listing the available models, while interactive sessions keep the fallback-with-warning behavior.
*   Fixed permission checks not respecting the allowlist for nested command substitutions, so a command like echo "$(dirname $(git rev-parse --show-toplevel))" now runs without prompting when echo and git are allowlisted, instead of double-counting the nested command and prompting for review.
*   Fixed the CLI keybindings file staying out of sync with /keybindings when new default bindings are introduced by persisting the injected defaults while preserving user overrides.
*   Fixed garbled builtin tool headers such as CodeSearch(4 files found...) by mapping generic tool steps back to clean summaries like Read(/path) and CodeSearch(query).
*   Fixed mcp manager failing to resolve tool schema paths in standalone mode and leaking MCP server subprocesses after shutdown, which previously caused panics and cleanup failures for custom agents loading MCP tools.
*   Fixed a data race and copy-on-write violation when updating subagent states by cloning their stats before in-place mutation, preventing corrupted step counts and status for parallel subagents.

---

### [v1.1.1](/releases?tab=cli&version=1.1.1 "View release 1.1.1")

July 10, 2026

### Custom agents flag, in-file keyword search, and Jujutsu diff fixes

Added `--agent` flag, in-file keyword search for artifacts, recursive subagent updates, and Jujutsu workspace diff fixes.

**Improvements:**

*   Added the `--agent` flag and `agent/agents` subcommand, allowing users to select a custom agent at launch and list available agents.
*   Added in-file keyword search (`/`) and jump navigation (`n/N`) to the artifact detail viewer, allowing users to find and cycle through matches without disrupting terminal escape sequences or image grids.
*   Added support for displaying nested subagents (grandchild and deeper) and handling tool confirmation requests across all subagent depths by recursively relaying nested subtrajectory updates to the root conversation.
*   Changed the default mode to respect write\_file permissions allowlisted in `settings.json` under `permission.allow`, so pre-approved file writes no longer prompt for review.
*   Changed the default name for the newly initialized project to `CLI Project` for clearer workspace identification.
*   Improved the session exit output by placing the resume command on its own line, making it easier to copy and paste in terminals and tools like tmux.

**Fixes:**

*   Fixed print mode (`--print` / `-p`) silently exiting with a success code and empty output when a request failed server-side, now writing the error to stderr and returning a non-zero exit code.
*   Fixed `agy -p` hanging when run inside a shell script or subprocess by no longer reading stdin when a prompt is provided using a flag.
*   Fixed a data race on the `/btw` cancellation function.
*   Fixed interactive `/diff` viewer defects in Jujutsu (jj) workspaces by correctly prioritizing `.jj` over `.git` in colocated repos, fixing commit hash regex boundaries, and correctly highlighting active `@` graph nodes.
*   Fixed workspace-local hooks defined in `<workspace>/.agents/hooks.json` not loading after trusting a folder by reloading hooks whenever workspaces change.
*   Fixed misaligned markdown tables containing file links in chat output.

---

### [v1.1.0](/releases?tab=cli&version=1.1.0 "View release 1.1.0")

July 8, 2026

### Request-review mode, execution mode cycling, and line-level diff previews

Public release of mode cycling, default request-review mode with interactive line-level diff previews, and settings panel integration.

**Improvements:**

*   Agent execution mode cycling is now publicly available: `default` > `accept-edits` > `plan`).
*   Added `request-review` (default) mode as the default execution behavior: automatically pauses before file write operations to display an interactive, line-level diff preview (`f` shortcut) where users can review, accept, or reject individual code modifications before they are saved to disk.
*   Added an `Agent Mode` option to the `/settings` panel so users can set and persist a default execution mode (`default`, `accept-edits`, `plan`) without manually editing `settings.json` or passing `--mode` on startup, with real-time synchronization so changes take effect immediately.
*   Added a dedicated `"Create file"` confirmation preview for new file creations (`write_to_file` without overwrite): renders new content as an addition-only diff preview.
*   Added `/plan` mode to replace legacy `/planning`, and removed `/fast` slash commands: consolidated and simplified execution mode switching around `shift+tab` mode cycling and the `/plan` mode prefix
*   Improved file-edit diff preview rendering: computed accurate line-level diffs with context lines (`3` lines) and hunk separators, capped inline preview height with truncation hints, and added a comment confirmation prompt when exiting the diff view with unsent comments.
*   Improved UI footer keybinding hints across all panels (such as `/tasks`, `/agents`, `/permissions`, and `/mcp`) by replacing hardcoded hint strings with centralized layout helpers that dynamically respect customized global and local keybinding configurations (`keybindings.json`).
*   Improved the multiline conversation rename view in the `/resume` picker by dynamically adjusting input box width and padding, and right-aligning metadata columns (`workspace`, `steps`, `time`) on the top line to prevent horizontal scrolling or layout shifts during active renaming.

**Fixes:**

*   Fixed the tool confirmation dialog to accurately check normalized file URIs against active workspace directories, resolving an issue where valid in-workspace file creations and reads were incorrectly flagged with an `"Reason: outside workspace"` warning.
*   Fixed workspace initialization failures when launching the CLI inside dot-prefixed directories (such as .parent\_dir/project ) by scoping path exclusion filters strictly to relative paths inside the workspace rather than rejecting dot-prefixed ancestor directories.
*   Fixed the `/agents` view header displaying `agent.json` instead of `agent.md` when creating new subagents.
*   Fixed the `/agents` panel's `"Create New Agents"` section displaying the wrong global configuration directory (`~/.gemini/antigravity-cli/` instead of `~/.gemini/config/`), ensuring users create global subagents in the location actively scanned during startup discovery.
*   Fixed statusline shortcut hints (`? for shortcuts`) and redundant escape hints (`Esc to cancel`) erroneously appearing inside full-screen overlay panels (such as `/changelog`, `/artifact`, and `/settings`) by correctly tracking overlay panel states.
*   Fixed inconsistent timestamp formatting in the `/tasks` panel and task detail views by converting agent-initiated background task timestamps (`time.Time`) from UTC to the local timezone.

---

### [v1.0.16](/releases?tab=cli&version=1.0.16 "View release 1.0.16")

July 2, 2026

### Streaming task logs, model generation retries, and markdown subagents

Auto-scrolling background task logs, automatic client-side generation retries, and markdown-based dynamic subagents.

**Improvements:**

*   Improved the `/tasks` detail panel to automatically scroll to the bottom as new background task logs stream in, and default to the latest output when opened while preserving scroll position if scrolled up manually.
*   Improved model generation resilience by adding automatic client-side retries when encountering transient errors.

**Fixes:**

*   Fixed dynamically defined subagents by transitioning definitions from JSON to Markdown format, fixing an issue where dynamically created subagents failed to invoke.
*   Fixed a crash occurring when executing background tasks or terminal commands that produce empty outputs (such as `sleep`).
*   Fixed shutdown resource leaks by integrating the shared SQLite summary store for background synchronization and resolving goroutine and database connection leaks on CLI exit.
*   Fixed a permission manager hook error by safely handling empty decision strings returned by pre-tool hooks instead of failing with an "unknown pre-tool hook decision" error.

---

### [v1.0.15](/releases?tab=cli&version=1.0.15 "View release 1.0.15")

July 1, 2026

### Subagent & task status bar, editor warnings, and Windows fixes

New interactive status bar for subagents and background tasks, clipboard image pasting improvements, and Windows fixes.

**Improvements:**

*   Introduced a new interactive status indicator below the input box that displays active subagents and background tasks in real-time, making it easy to monitor and navigate parallel workflows at a glance.
*   Added `ctrl+g` on the artifact view to open $EDITOR. Also added a warning confirmation prompt before opening the editor in the artifact detail view if there are unsent comments, and ensured these comments are preserved upon reload if the artifact content was not modified.
*   Added `alt+v` as an alternative paste shortcut on Windows to resolve issues where ctrl+v is intercepted by the terminal emulator, enabling reliable image pasting.
*   Improved the `/permissions` panel to dynamically reload configurations from disk and prevent accidental overwrites.
*   Increased the MCP connection timeout to 60 seconds to improve reliability for slow-starting custom MCP servers.

**Fixes:**

*   Fixed a bug on Windows where print mode and other non-TUI command outputs were silently discarded when run in non-TTY environments (such as pipes or subprocesses).
*   Fixed Windows editor fallback to use "edit" or "notepad" when the editor setting is "auto" and no editor is configured, instead of attempting to use "vim".
*   Fixed the subagent approval TUI to dynamically render user-defined custom keybindings (such as alternative approval keys) instead of showing hardcoded defaults.
*   Fixed alignment and wrapping issues in the comment editor for multiline comments, ensuring all lines are indented consistently.

---

### [v1.0.14](/releases?tab=cli&version=1.0.14 "View release 1.0.14")

June 30, 2026

### Indefinite goals, subagent auto-approvals, and plugin fixes

Indefinite goals support, subagent auto-approval mode for artifacts, and directory preservation during plugin imports.

**Improvements:**

*   Allowed image pasting from the clipboard in local tmux sessions.
*   Removed the max limit for the `/goal` command, allowing goals to run indefinitely until completed or cancelled.
*   Enabled "always proceeds" mode for subagents to auto approve artifacts, preventing them from hanging when the parent is blocked.

**Fixes:**

*   Fixed plugin import logic to copy the entire plugin directory, preventing it from stripping non-skill directories (like `shared/`).
*   Fixed an MCP configuration path mismatch in the CLI and permission manager to ensure reliable custom MCP server loading.
*   Fixed a TUI layout race condition caused by stale input state in the conversation model.
*   Fixed a bug where the inline viewport was not properly reset after a conversation rewind.

---

### [v1.0.13](/releases?tab=cli&version=1.0.13 "View release 1.0.13")

June 27, 2026

### Optimistic slash commands, strict permission matching, and multiline undo

Optimistic slash command rendering, strict non-regex permission matching, and unified undo/redo prompt history.

**Improvements:**

*   Improved command permission security by making "Always Approve" rule matching strict (non-regex) by default, while allowing users to explicitly opt-in to regex matching by prepending rules with `regex:`.
*   Improved command permission usability by relaxing redirection checks, allowing safe commands with output redirection (for example, `tool > file`) to match without requiring strict full-command approval.

**Fixes:**

*   Fixed a bug where the CLI would temporarily render skill commands without their slash prefix during optimistic updates by deferring prefix stripping to the serialization boundary, ensuring the UI always displays exactly what the user typed.
*   Fixed a redundant CLI exit message by removing the "Resume in the same project" hint line, leaving only the standard resume command to simplify exit output.
*   Resolved bugs during UI transitions (such as opening subagent details or logging out) by introducing a unified synchronization mechanism that prevents key lockups and ensures overlay panels like the /help view are properly reset.
*   Fixed a bug in the CLI prompt editor where undo and redo history stacks could become desynchronized during rapid mutations by decoupling the history state into a unified, pointer-backed structure.
*   Fixed a bug where browser-related prompt sections were missing from the agent's prompt registry, ensuring browser-based tasks execute reliably.

---

### [v1.0.12](/releases?tab=cli&version=1.0.12 "View release 1.0.12")

June 24, 2026

### Project launch flags, terminal hyperlinks, and shift+n diff cycling

Added `--project` launch flags, dynamic OSC8 terminal hyperlinks, reverse diff cycling, and permission priorities.

**Improvements:**

*   Added support for `--project` and `--new-project` launch flags to allow users to explicitly set or create projects, and updated the project resolution logic to default regardless of the active workspace.
*   Added a confirmation prompt when pressing `Esc` in comment mode with unsaved modifications to prevent users from accidentally discarding their work in review views.
*   Added dynamic OSC8 terminal hyperlink support to render clickable links in supporting terminals, with automatic fallback stripping for backward compatibility.
*   Introduced reverse diff cycling navigation mapped to `shift+n` in unified diff review mode to allow users to easily cycle backwards through diff blocks.
*   Improved permission config merging priorities by ensuring project-specific configurations (located in `~/.gemini/config/projects/`) take precedence over global settings in `~/.gemini/antigravity-cli/settings.json`.

**Fixes:**

*   Fixed a regression where `ctrl+o` scrollback clearing failed by restoring the use of cached fields rather than shared pointer comparisons for trajectory toggle detection.
*   Fixed a rendering bug where Makefile syntax (like `$(call ...)`) inside code blocks was mistakenly parsed and mangled by LaTeX math expansion, by introducing a state machine that restricts expansion to prose segments.
*   Fixed an enterprise network connectivity issue by restoring AES-NI compile-time optimizations, which prevents Deep Packet Inspection (DPI) firewalls from incorrectly flagging and resetting TLS connections.
*   Fixed incorrect key strings by removing the unsupported backtab default binding and correcting invalid `pgdn` references to `pgdown` to align with Bubble Tea v2 canonical names.

---

### [v1.0.11](/releases?tab=cli&version=1.0.11 "View release 1.0.11")

June 24, 2026

### Ctrl+C interrupt flow, persistent resume cache, and AltScreen tool review

Added `ctrl+c` interrupt and exit handling, parallel `/resume` metadata caching, and expanded AltScreen tool confirmations.

**Improvements:**

*   Added `ctrl+c` as an exit and interrupt key: The first press cancels active agent operations (like streaming responses), and a double-press triggers the exit flow. Also added a dynamic exit hint in the status line.
*   Improved `/resume` loading performance by implementing a persistent metadata cache and parallel loader, eliminating severe latency with large conversation histories and preventing background loading log spam.
*   Added an expanded AltScreen view for tool confirmations (accessible using `ctrl+g`), allowing users to view and edit the full command and associated permissions in a dedicated full-screen view, replacing the inline edit (`e`) key.
*   Added the `AGY_CLI_CMD_OUTPUT_PERCENTAGE` environment variable, allowing users to customize the maximum height of command outputs in the TUI as a percentage of the terminal height.
*   Added strict key name validation to the keybindings system to reject invalid key names (like typos) and suggest canonical alternatives, preventing "dead keys" from being registered.
*   Added a validation warning when `ctrl+c` is mapped to a non-default action, clarifying that the system always intercepts `ctrl+c` to interrupt active operations or exit, and providing instructions on how to resolve the warning.
*   Improved command output rendering by making the output height dynamic, improving the readability of commands like `/keybindings`.
*   Improved text rendering with ANSI-aware word wrapping at word boundaries and prevented URLs containing hyphens from being incorrectly split across lines.
*   Improved the `/resume` experience: added support for pasting clipboard text into the search filter and rename fields, upgraded the rename input to a multiline editor to prevent long titles from being hidden, and fixed a bug where the navigation cursor could disappear.
*   Improved keybinding validation warning messages to use user-facing names (for example, `cli.escape`) instead of internal representation names.
*   Improved startup behavior by only creating the `keybindings.json` configuration file when the user explicitly runs the `/keybindings` customization command, rather than automatically generating it on every startup.
*   Improved keybinding error presentation by replacing the persistent error footer with transient error alerts, freeing up valuable terminal space.

**Fixes:**

*   Fixed `ctrl+d` behavior to act as a forward-delete when the input prompt contains text, only triggering the exit flow when the prompt is empty.
*   Fixed the `ctrl+c` exit safety valve to ensure it always works as an interrupt or exit key, regardless of how it is mapped in the user's custom keybindings configuration.
*   Fixed VCS commit tree rendering to reserve the `@` marker exclusively for the actual current commit in the VCS history rather than the synthetic "Working Copy" entry, helping users easily identify the working copy parent.
*   Fixed authentication error handling to gracefully handle unsigned-in states by returning an empty configuration and suppressing noisy error logs.

---

### [v1.0.10](/releases?tab=cli&version=1.0.10 "View release 1.0.10")

June 19, 2026

### ARM64 device support, builtin guide skill, and ASCII node graphs

Expanded ARM64 device compatibility, added builtin `antigravity_guide` skill, and enabled ASCII Git log graphs.

**Improvements:**

*   Improved compatibility with a broader set of ARM64 devices (such as Raspberry Pi 4B).
*   Added `antigravity_guide` builtin skill to provide instant, in-context reference guides for the Antigravity 2.0, CLI, IDE, and SDK.
*   Improved commit history navigation: scrolling now immediately loads and displays changed files and diffs.
*   Improved Git integration by enabling ASCII node graphs (`git log --graph`) for visual parity with hg/jj.
*   Improved commit hash matching to seamlessly resolve short (6-char) to long (64-char) hashes using prefix comparison.
*   Added alert message type for system errors/warnings, separating them from standard command output.
*   Added the CLI log file path to the `/help` menu for easy troubleshooting.
*   Improved markdown rendering by upgrading `glamour` to v2.0.1 for cleaner headings and block padding.
*   Improved authentication to automatically launch browser sign-in using `rundll32`.

**Fixes:**

*   Fixed a bug where "ask" permissions were dropped during settings updates, ensuring `settings.json` preservation.
*   Fixed permission engine matching bugs by escaping regex metacharacters (like `$` or `.`) in saved rules, preventing infinite prompt loops.
*   Fixed environment flag parsing to prevent ignored disablement flags.
*   Fixed bash mode argument escaping (preventing swallowed stdout) and defaulted shell resolution to PowerShell.

---

### [v1.0.9](/releases?tab=cli&version=1.0.9 "View release 1.0.9")

June 17, 2026

### Git submodule plugins, read-only permissions, and sandbox hardening

Automatic Git submodule resolution for plugins, read-only access for builtin skills, and sandbox path hardening.

**Improvements:**

*   Added submodule support for plugins installation. External plugin installation now automatically resolves and initializes Git submodules.
*   Optimized customizations permissions: Automatically grants read-only access to the builtin customizations directory, eliminating redundant permission prompts on startup.
*   Improved glamour parser error handling (like nested checkboxes inside list emphasis) and preventing it from crashing the TUI, falling back to raw text with a warning banner.
*   Updated bubbletea to v2.0.7: Resolves a potential TUI panic when terminal input is unavailable, fixes a data race in mouse handling within the Cursed Renderer, and corrects mouse release behavior under the Kitty Keyboard protocol.

**Fixes:**

*   Hardened command execution permission checks by enforcing strict exact-match verification for PowerShell scripts, complex shell redirections ( `>` , `2>&1` ), and unparseable strings to prevent sandbox escapes.
*   Hardened sandbox execution by adding `.git` to the core list of dangerous paths, preventing unauthorized or destructive repository modifications.
*   Fixed a bug where allowlisted terminal commands with quoted arguments (for example, `python -c "print(1)"`) would silently fail to match at runtime due to flawed whitespace tokenization.
*   Fixed a bug in headless print mode resumption (`--conversation`/`-c` `-p ...`) where the CLI would dump the entire historical conversation transcript instead of only printing the newly generated response.
*   Fixed a CPU compatibility issue on ARM64 devices without AES hardware support.

---

### [v1.0.8](/releases?tab=cli&version=1.0.8 "View release 1.0.8")

June 12, 2026

### Slash command history, Models & Quota page, and TUI performance

Replay slash command history with Up arrow, redesigned Models & Quota page, and statusline quota usage indicators.

**Improvements:**

*   Added support for capturing slash command history, allowing users to use the up arrow to replay previously entered slash commands.
*   Redesigned the "Models & Quota" page (enabled by default, replacing the legacy usage page) to gracefully handle disabled quota buckets by displaying a dimmed "Disabled" status and omitting the progress bar.
*   Added display of quota usage and execution mode in the status line.
*   Improved `/btw` to be more token efficient and support streaming responses for a smoother user experience and fixed premature truncation.
*   Added a per-line guard against extremely long single-line pastes in the TUI prompt editor to prevent performance lag, replacing them with an expandable placeholder.
*   Redesigned the `/resume` conversation picker to align the workspace column and added adaptive column dropping (workspace, time, steps) to support narrow terminals.
*   Redesigned the `/tasks` list and detail views for better alignment and readability, placing start times on the left, right-aligning status, and capping the panel height.
*   Improved configuration saving by propagating write failures as transient error flashes on the statusline.
*   Improved settings inheritance by ensuring the CLI inherits the `use_ai_credits` setting from global user settings on startup.

**Fixes:**

*   Fixed a bug where the `/hooks` command wrote configurations to `~/.gemini/antigravity-cli/hooks.json` instead of the shared `~/.gemini/config/hooks.json`, ensuring hooks remain synchronized between the TUI and the backend.
*   Fixed a CPU compatibility issue (SIGILL on non-AES-NI CPUs), preventing immediate crashes on startup on older CPUs (like Intel Ivy Bridge) or VM environments that lack AES-NI support.
*   Fixed dynamic reloading of custom skills and system slash commands, ensuring they are instantly discovered in autocomplete upon conversation switch or `/add-dir`.
*   Fixed a TUI hang in the artifact view during long sessions by optimizing the rendering complexity of large step histories.
*   Fixed an autocomplete bug where a command that is an exact prefix of another (for example, `/conv` vs `/conv-switch`) would aggressively auto-complete and hide the suggestions menu.
*   Fixed a race condition where sending a message immediately after denying a permission request would fail due to incomplete backend cleanup.
*   Fixed potential OOM risks when reading large clipboard files by verifying file size before reading.
*   Fixed Windows and Wayland-only Linux distributions clipboard image and file reading.

---

### [v1.0.7](/releases?tab=cli&version=1.0.7 "View release 1.0.7")

June 9, 2026

### Configurable MCP timeouts, artifact gutter line mapping, and Wayland clipboard

Configurable MCP server connection timeouts, accurate line-numbered artifact gutters, and native Wayland clipboard support.

**Improvements:**

*   Added a configurable timeout for launching MCP servers, allowing users to specify a custom timeout or set it to `-1` to disable the timeout completely.
*   Revamped the artifact viewer gutter numbering and line mapping to accurately align terminal viewport lines with actual 1-based source file line numbers, including support for wrapped lines and collapsed Mermaid diagrams.
*   Increased the maximum tool calls limit to 512 for Gemini models, allowing agents to perform significantly more complex, multi-step tasks in a single turn.
*   Added support for installing plugins directly from GitHub subpaths (with branch resolution).
*   Added native Wayland clipboard support (wl-paste) on Linux, falling back to `xclip` for X11 environments, and prioritized copied files (from file managers) over raw image data.
*   Preserved unknown fields in `settings.json` during read, write, and merge operations, preventing settings from being silently wiped out when switching between different CLI versions or builds.

**Fixes:**

*   Fixed a bug where the CLI could get stuck in a pending state (showing a transient spinner) after sending a message due to stale status updates.
*   Fixed a bug where the wrong workspace directory was displayed in the header and `/help` menu when multiple workspaces were active.
*   Fixed a desync bug in the agent state management where stale callbacks from previous runs could be used upon cache hits in new agent state.
*   Fixed Windows-specific sandbox network proxy issues, resolving a hang during connection hijacking and correcting tunnel response protocols.
*   Fixed a bug where the archival status timestamp was not correctly saved when archiving conversations.
*   Fixed a potential stack overflow crash by introducing a non-recursive warning output mechanism for pre-conversation errors.
*   Fixed variable resolution in plugins, ensuring gemini cli variables like `${extensionPath}` correctly resolves to the final installation directory.
*   Fixed layout boundary overflow, scrolling visibility, and out-of-bounds scrolling bugs in the artifact detail view when inline comments are present.

---

### [v1.0.6](/releases?tab=cli&version=1.0.6 "View release 1.0.6")

June 6, 2026

### Path auto-completion, optimistic prompt rendering, and fuzzy matching

Path autocompletion for `/open` and `/add-dir`, optimistic chat prompt rendering, and fuzzy slash command matching.

**Improvements:**

*   Added shell-style path auto-completion for `/open` and `/add-dir`.
*   Added optimistic rendering for user chat prompt submissions, injecting messages immediately into the viewport to eliminate perceived input lag.
*   Added fuzzy and partial substring matching across slash commands. For example, `/el` suggests `/help` and `/model` where previously no completions were suggested.
*   Skipped subagent conversations from `/resume`, keeping the standalone conversation picker focused purely on direct user initiated conversations.
*   Added a `stack_with_default` flag to the `statusLine` configuration to render both the default Antigravity status line and custom status line output vertically stacked.

**Fixes:**

*   Fixed a bug when suggestion was not triggered when `@` is typed after `(`. Enabled unconditional typeahead suggestions whenever `@` is typed without preceding whitespace, streamlining mention workflows.
*   Fixed a bug where entering a prompt immediately after pressing `Esc` (to interrupt an active agent stream) caused the newly typed input to be swallowed or rejected.
*   Fixed `--sandbox` flag propagation in headless print mode (`-p` / `--print`), ensuring sandbox isolation is correctly enforced during non-interactive execution.

---

### [v1.0.5](/releases?tab=cli&version=1.0.5 "View release 1.0.5")

June 3, 2026

### Model selection flags, in-CLI permissions editor, and URL MCP servers

Added `--model` launch flag, interactive `/permissions` editor, and URL-configured MCP servers.

**Improvements:**

*   Added `--model` to set model when launching CLI. Also a new `models` subcommand to list available models.
*   Added `/permissions` command which allows to add/edit/remove permissions rules for each of the three configs above directly inside the CLI.
*   Allowed opening the Artifact Review panel (shortcut `ctrl+r`) while answering pending questions or tool permission confirmations, preserving your current progress when toggling back.
*   Improved statusline layout by merging active tip and artifact status on a single line and truncating with ellipsis on narrow terminals to prevent collisions.
*   Improved customization support by allowing directories in the customization manager to be passed as workspace directories, enabling correct trajectory metadata population and `/add-dir` support.
*   Added support for `url` in `mcp_config.json` to configure MCP servers directly using a URL.
*   Improved `/resume` performance: optimized lazy loading of conversation details, filtered out empty conversations, and added support for scanning SQLite database files (`.db` and `.db-wal`).
*   Improved autocomplete: Tab completion for slash commands now resolves to the matched alias instead of the primary command name (for example, `/se` autocompletes to `/settings` instead of `/config`).
*   Integrated the permissioning system with the rest of Antigravity. CLI permissions now merges project level permissions, permissions from user settings shared with Antigravity, and permissions from the CLI `settings.json`.

**Fixes:**

*   Fixed a bug that metadata was written in the current directory as opposed to `~/.gemini/antigravity-cli/cache` when running using `-p`.

---

### [v1.0.4](/releases?tab=cli&version=1.0.4 "View release 1.0.4")

June 1, 2026

### SQLite conversation store, LaTeX math rendering, and centralized project cache

SQLite conversation database format, terminal LaTeX math rendering, and centralized project discovery cache.

**Improvements:**

*   Added SQLite (.db) conversation support and will be CLI’s conversation format. Fixed a bug when importing SQLite conversation from Antigravity 2.0 to CLI.
*   Added LaTeX math rendering, enabling the CLI to display beautiful mathematical formulas directly in the terminal viewport. Set `AGY_CLI_DISABLE_LATEX` environment variable to turn off LaTeX rendering globally if desired.
*   Decoupled project discovery from local `.antigravitycli` workspace directories. The CLI now stores workspace-to-project mappings in a centralized `~/.gemini/antigravity-cli/cache/projects.json` file, eliminating repository clutter and speeding up project discovery to a single-map lookup.
*   Collapses all newlines and consecutive whitespaces in conversation previews and titles before rendering list items, preventing visual UI layout breaks in the picker rows.
*   Styled the separator space between the line number column and diff content to match the text blocks, ensuring background highlights stretch seamlessly across the viewport width in tool outputs and `/diff` details.
*   Aligned the interactive `/changelog` and `agy changelog` cache paths to both use `antigravity-cli`, and made the caching process synchronous to resolve a race condition where immediate process exit terminated the cache write.
*   Moved VCS detection out of the synchronous CLI startup path to prevent slow initialization.
*   Parallelized the MCP server initialization sequence, preventing slow or hanging custom MCP servers from blocking independent, fast-starting servers (like local plugins) from loading on startup or configuration reloads.

**Fixes:**

*   Resolved sporadic and permanent UI hangs caused by a stateful callback streamer race condition during network drops or extremely fast agent steps.
*   Resolved inconsistent behavior where selecting skill-derived slash commands from autocompletion suggestions cleared the input without executing. Autocompleted skill commands are now correctly submitted to the backend.
*   Resolved an issue where exclusion rules and allowlists configured in rules.json were silently ignored, causing the discovery engine to load every .md rule file unconditionally at boot.

---

Model launch·May 19, 2026

### Gemini 3.5 Flash

Gemini 3.5 Flash launched at Google I/O 2026 as the default Gemini Flash model in Antigravity, built for agentic coding and long-horizon tasks.

[ Read on the Antigravity blog](/blog/gemini-3-5-flash-in-google-antigravity)

---

### [v1.0.3](/download#antigravity-cli "View release 1.0.3")

January 1, 2026

### G1 AI credits support, /credits panel, and input prompt fixes

G1 AI credits support when standard quotas run out, in-CLI `/credits` panel, and prompt input fixes.

**Improvements:**

*   Added support for G1 credits in the Antigravity CLI. Users can now utilize G1 credits when their standard quota runs out. This includes a new `UseG1Credits` setting to enable automatic credit usage and a real-time display of remaining credits in the status bar.
*   Added a new `/credits` panel that provides an in-CLI interface with a direct link to purchase additional G1 credits.
*   Redesign CLI logo on Apple Terminal.
*   Improved color scheme preview in settings and onboarding: added warnings and thought process examples to the preview, and corrected link styling to only underline the URL.

**Fixes:**

*   Fixed an infinite loop in the prompt input. Navigating left (`wordLeft`) when encountering spaces at the very beginning of the input no longer causes an infinite hang.
*   Fixed custom MCP server disabling using the TUI. Resolved a directory path mismatch where pressing the `[Disable]` button wrote to the legacy `mcp_config.json` path instead of the migrated `config/mcp_config.json` path, ensuring custom MCP servers can now be successfully disabled and unloaded.
*   Fixed `$EDITOR` environment variable parsing: Resolved issues where arguments containing `=` (for example, `--alternate-editor=vi`) were incorrectly split, causing editor launch failures.
*   Fixed `/diff` detail view truncation: implemented dynamic line wrapping based on terminal viewport width and added automatic tab-to-space expansion to prevent layout overflow.
*   Fixed project discovery robustness: updated the CLI to skip invalid or broken symlinks in `.antigravitycli/` rather than failing immediately, allowing discovery of valid projects.
*   Fixed `AskQuestion` state management: memorizes selected options, write-in values, and UI states when navigating back and forth (`KeyLeft`) between questions in multi-question dialogs.

---

### [v1.0.2](/download#antigravity-cli "View release 1.0.2")

January 1, 2026

### Account hiding flag, subagent timeouts, and TUI fixes

Added `AGY_CLI_HIDE_ACCOUNT_INFO` flag, subagent-specific interaction timeouts, and TUI fixes.

**Improvements:**

*   Added `AGY_CLI_HIDE_ACCOUNT_INFO` environment variable to hide email and plan tier from the header.
*   Improved `/help` shortcuts tab by sorting shortcuts by keybinding key, adding missing keybindings (like `ctrl+r`, `ctrl+o`, `alt+j`, `ctrl+k`), and generalizing scrolling (PageUp/PageDown/GoToTop/GoToBottom) for both Commands and Shortcuts tabs.

**Fixes:**

*   Fixed timeout overrides: restricted the default 60-second interaction timeout specifically to subagents, preventing the main agent from being unconditionally capped.
*   Fixed a nil-pointer panic in Sandbox Mode: resolved a typed nil interface comparison when fetching URL content.
*   Fixed fallback skill discovery in Standalone mode: ensures custom/fallback skills are successfully loaded even if the standard configuration directory is missing, and added automatic path deduplication to prevent duplicates.
*   Fixed command rendering in message history: prefixed slash commands with a caret (`>`) in response block headers to clearly distinguish user-typed commands from agent outputs.
*   Fixed plugin installation path mismatch: updated the `plugin` subcommand to install downloaded plugins directly to the shared configuration directory (`~/.gemini/config/`) rather than the private application data folder, making them instantly discoverable.
*   Fixed Git short-hash support in diff selection: updated the commit hash recognition pattern in the /diff commit selection tree to match Git's standard 7-character short hashes (and up to 40-character full hashes).
*   Fixed statusline subcommand handling and recursive loops: added case-insensitive subcommand parsing (help, delete, reset, enable/on, disable/off) to the /statusline command, providing direct control to toggle or revert custom statuslines and blocking recursive shell hangs during help queries.

---

### [v1.0.1](/download#antigravity-cli "View release 1.0.1")

January 1, 2026

### Sandbox auto-approvals, plugin discovery, and clipboard fixes

Added `proceed-in-sandbox` auto-approvals, automated plugin skill discovery, and clipboard image reading.

**Improvements:**

*   Added `proceed-in-sandbox` tool permission mode. Auto-approves terminal commands that run inside the secure sandbox, requesting manual approval only when a command attempts to bypass the sandbox.
*   Integrates consumer/free-tier onboarding directly into the CLI.
*   Added plugin discovery for skills and agents. Automatically scans installed plugin directories to make custom skills and specialized agents available for execution in the CLI.
*   Moves the **terminal** color scheme to the top of the selection list, making it the default choice during onboarding and in `/settings`.
*   Improved `/usage` and `/quota` commands. Forces a real-time reload of model configuration and remaining quotas, allowing you to see updated real-time consumption statistics immediately.
*   Improved step rendering layout. Calculates available terminal width dynamically and uses middle-truncation (`/foo/.../bar`) for file path tools to prevent layout shifting on narrow screens.
*   Improved session deletion keybinding in `/resume`. Changed the shortcut from `ctrl+d` to `ctrl+delete` to resolve conflicts with the global exit keybinding (`ctrl+d` `ctrl+d`) and preserve Emacs-style forward-delete in search input fields.
*   Restored automatic table wrapping, preventing long cells inside markdown tables from being truncated.

**Fixes:**

*   Fixed OAuth token persistence and authentication hangs.
*   Fixed Windows log redirection and resizing issues. Resolved a critical bug where logs were not redirected correctly on Windows, which previously caused the terminal to swallow window resize events and shut down slowly.
*   Fixed pasted text line counting. Corrected line counting for user inputs to ensure extremely long inputs are correctly folded into a `[Pasted text #X +Y lines]` placeholder to keep the viewport clean.
*   Fixed onboarding stability. Resolved a race condition where a concurrent terminal resize event during onboarding could revert the UI to a blank onboarding screen.
*   Resolved an issue where deleted files (represented by `+++ /dev/null`) had their deletion lines incorrectly merged into the previous file's diff.

---

### [v1.0.0](/download#antigravity-cli "View release 1.0.0")

January 1, 2026

### Initial release of Antigravity CLI

Initial public release of the Antigravity CLI.

**Improvements:**

*   Initial release of the Antigravity CLI.

---

## IDE Extensions

VS CodeVisual StudioJetBrainsZedXcodeEclipse

[Extension docs→](/docs/ide/extensions/vscode)

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

### [v1.13.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

Latest

November 16, 2026

### Keybinding scheme selector, standardized shortcuts, voice dictation, file attachments, and inline diff fixes

Introduces a keybinding scheme selector in **Shortcuts** settings with standardized commands and shortcuts, adds microphone voice dictation and Explorer file attachment actions, and resolves image download, inline diff, authentication, and layout issues.

**Improvements:**

*   Keybinding Scheme Selector: Added a **Shortcuts** settings page with **VS Code Default** and **Antigravity (AGY) Style** schemes and a native shortcuts link.
*   Standardized Commands & Shortcuts: Added keyboard shortcuts for conversation search, settings, model selection, history navigation, and canceling generation under consistent command titles.
*   Voice Dictation Support: Added microphone capture support in the chat input for dictating prompts directly inside the extension.
*   Context Menu Attachment: Added **Antigravity: Add to Antigravity Chat** to Explorer menus, editor tabs, and `Ctrl+L` / `Cmd+L` without a selection.
*   Proxy Certificate Fallback: Added fallback support for standard Node.js trusted certificate environment variables during extension sign-in and proxy connections.
*   Turn Navigation Shortcuts: Added keyboard shortcuts (`Ctrl+Alt+[` / `Ctrl+Alt+]` or `Cmd+Option+[` / `Cmd+Option+]`) to jump between conversation prompts.
*   Skill Pill Navigation: Updated skill pills so clicking a pill opens its definition file directly.

**Fixes:**

*   Chat File Drag-and-Drop: Fixed dragging and dropping local files, folders, and remote workspace items into chat.
*   Image & Diagram Downloads: Fixed downloading agent-generated images and diagrams from the chat preview modal.
*   Editor Find Shortcuts: Fixed `Alt+Enter` and `Option+Enter` shortcuts in the Find widget and terminal being intercepted during active chats.
*   Startup Connection Reliability: Fixed an issue where premature startup failure screens could appear while loading.
*   External File Reverts: Fixed inline diff reviews staying active and causing save conflicts after reverting files externally.
*   Background Inline Diffs: Fixed files with deletions opening as unsaved tabs when auto-opening edited files is disabled.
*   Auto-Open Edited Files: Fixed newly edited files not opening automatically when the auto-open files setting is enabled.
*   Integration Sign-In Links: Fixed authentication links for extensions and MCP servers failing to open in the system browser.
*   Subscription Selection Recovery: Fixed an issue where refreshing models could get stuck instead of reopening subscription selection.
*   Offline Sign-In Persistence: Fixed an issue where transient offline startups could sign out saved sessions.
*   Follow-Up Message Delivery: Fixed follow-up messages in new workspace conversations queuing instead of sending immediately.
*   Narrow Sidebar Layout: Fixed header controls, greeting text, and the chat input clipping in narrow sidebars.
*   Mention Menu Positioning: Fixed `@` and `/` suggestion menus clipping off-screen in top-docked new-conversation panels.
*   Question Input Drafts: Fixed custom text entered in single-select prompts clearing when switching between options.
*   Voice Permission Timeouts: Fixed voice capture hanging indefinitely when microphone permission prompts remain pending.
*   Voice Shortcut Focus: Fixed the voice dictation shortcut targeting the wrong input when comment boxes or side panes are open.
*   Screen Reader Accessibility: Fixed UI freezes on Markdown dividers and restored native link announcements for inline entities.
*   Addressed other minor user interface issues.

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.12.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

November 9, 2026

### Background update checks, instant startup, remote sign-in port forwarding, and Windows recovery fixes

Introduces background update checks with instant backend startup, adds automatic port tunneling for remote sign-in and in-conversation search shortcuts, and resolves Windows notification routing and background recovery issues.

**Improvements:**

*   Startup Readiness Budget: Increased the default backend startup readiness timeout from 30 to 60 seconds to improve startup reliability on Windows.
*   Remote Workspace Sign-In: Added automatic port forwarding and authorization code fallback for sign-in across remote development environments.
*   Fast Background Startup: Enabled immediate startup on installed backend binaries without blocking editor activation on release checks.
*   Background Update Checks: Added recurring background release checks and a notification prompt to restart when an update is ready.
*   Conversation Search Shortcuts: Added keyboard shortcuts to search within conversations when the Antigravity chat panel is focused.
*   Screen Reader Navigation: Added visually hidden semantic headings to conversation messages to improve turn-by-turn navigation for screen readers.
*   Enterprise Proxy Authentication: Added support for custom root certificate authorities and proxy configurations during extension sign-in.

**Fixes:**

*   Windows Recovery Handling: Fixed background recovery loops attempting doomed restarts during Windows desktop logoff or system shutdown.
*   Backend Binary Management: Fixed an issue where opening multiple editor windows on shared release channels could cause unintended backend binary downgrades.
*   Recovery Re-Download Prevention: Fixed an issue where transient recovery timeouts could wipe local metadata and trigger unnecessary binary re-downloads.
*   Notification Window Routing: Fixed task completion notifications on Windows focusing the incorrect window across multi-window workspaces.
*   Addressed other minor user interface issues.

---

### [v1.11.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

November 2, 2026

### Clickable terminal context pills, status bar and editor menus, scoped diff review commands, and multi-window sign-in sync

Introduces clickable terminal context pills with snippet previews and dedicated terminal shortcuts, adds quick-access status bar, editor context, and view title menus, disambiguates diff accept and reject commands by scope, and delivers faster Cloud Workstation startup alongside multi-turn diff review, Auto Save, and multi-window authentication fixes.

**Improvements:**

*   Improved **Antigravity: Add Terminal Selection or Output to Chat** (`antigravity.insertTerminalSnippet`, `Ctrl+L` or `Ctrl+Alt+L` on Windows and Linux when text is selected, `Ctrl+Alt+L` when no text is selected, and `Cmd+L` on macOS) with a dedicated bottom terminal context-menu group, clickable `<terminal>: <snippet preview>` composer pills that focus the originating terminal on click, fallback `terminal:<name>` pills on fresh terminals, and lossless clipboard preservation when `terminal.integrated.copyOnSelection` is enabled.
*   Added three quick-access command surfaces in VS Code: a grouped status bar menu (**Antigravity: Show Menu**, `antigravity.statusMenu`) for Chat, Review, Settings, Help, and Account actions, an **Antigravity** editor right-click submenu with selection, comment, inline diff, and panel focus commands, and **New Conversation** (`+`), **Provide Feedback**, and **More Actions...** (`...`) actions in the Antigravity view title bar.
*   Updated diff review commands in the Command Palette and **Antigravity** editor context submenu to clearly distinguish target scope across **Accept Focused Change** / **Reject Focused Change** (`antigravity.inlineDiff.acceptFocusedHunk` / `antigravity.inlineDiff.rejectFocusedHunk`, `Alt+Enter` / `Alt+Shift+Enter` on Windows and Linux or `Option+Enter` / `Option+Shift+Enter` on macOS), **Accept Changes in Current File** / **Reject Changes in Current File** (`antigravity.inlineDiff.acceptAll` / `antigravity.inlineDiff.rejectAll`), and **Accept Changes in All Files** / **Reject Changes in All Files** (`antigravity.acceptAllChanges` / `antigravity.rejectAllChanges`), hiding commands that do not apply to the current editor state.
*   Improved startup in Cloud Shell and Cloud Workstations by using the pre-installed `/usr/bin/agy` binary directly when present, avoiding redundant binary downloads into `$HOME` and enabling startup in restricted-VPC workstations without internet egress.
*   Updated onboarding billing and license selection copy to present **Subscription** ("Use Antigravity through your Gemini subscription.") and **Choose a Subscription** alongside updated pay-as-you-go billing descriptions.

**Fixes:**

*   Fixed multi-turn diff review tracking when follow-up prompts are queued while an agent turn is still editing files so Non-Cumulative mode (`antigravity.autoAcceptOnChat: true`) automatically accepts earlier-turn background files and shows only the latest turn's diff on re-edited files, while Cumulative mode (`antigravity.autoAcceptOnChat: false`) keeps all modified files open in **Changes Overview** and merges same-file edits against the initial baseline.
*   Fixed false `"The content of the file is newer"` save conflicts and dirty editor tab indicators when staging inline diff reviews with Auto Save (`files.autoSave: afterDelay`) or manual Save (`Ctrl+S` / `Cmd+S`), and preserved background inline diff reviews across closed tabs and preview-tab navigation.
*   Fixed inline diff reviews on new files and pure-addition edits with `files.autoSave: off` stripping trailing newlines or mismatching `CRLF` line endings and leaving the editor tab marked unsaved.
*   Fixed side-by-side diff reviews (`antigravity.enableInlineDiff: false`) and the **Files With Changes** overview bar displaying `+0 -0` on in-place line replacements instead of actual line-level insertion and deletion counts.
*   Fixed signing in, signing out, or switching Google Accounts in one VS Code window leaving other open VS Code windows showing stale account state in the sidebar chat, **Account** settings tab, and status bar until reload.
*   Fixed **Antigravity: Sign In** appearing instead of **Antigravity: Sign Out** in the Command Palette and view title menu when running with older backend CLI builds (`<= 1.4.7`), and suppressed premature sign-in or sign-out menu items until authentication status is initialized.
*   Fixed startup failures on Windows when an OS-allocated ephemeral port collides with a Hyper-V, WSL2, or system reserved port range (`WSAEACCES`) by automatically retrying once on a fresh ephemeral port without showing a false-positive crash error.
*   Fixed **Provide Feedback** and **Give Feedback** entry points appearing in the Command Palette, view title bar, status menu, and Settings for Gemini Enterprise accounts where consumer feedback submission is disabled.

---

### [v1.10.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

October 26, 2026

### Agent editor comments, status bar sign-in indicator and Sign Out command, automatic backend recovery, and sidecar startup caching

Introduces inline editor and diff commenting to queue feedback for the agent, adds a live status bar sign-in indicator and Command Palette sign-out action, enables automatic background server recovery and webview reconnection by default, and improves startup performance with sidecar version caching and cross-window install locking alongside port fallback, CPU diagnostic, and VS Code Web origin fixes.

**Improvements:**

*   Added inline editor and diff commenting for the agent (`antigravity.enableComments`, enabled by default), providing `+` commenting gutters on local, remote, Git, and diff documents along with **Antigravity: Add Comment** (`antigravity.commentForSelection`, `Ctrl+Alt+M` on Windows and Linux or `Cmd+Alt+M` on macOS) and **Antigravity: Clear All Comments** (`antigravity.clearComments`) to queue line-scoped code comments for your next prompt.
*   Added the **Antigravity: Sign Out** (`antigravity.signOut`) Command Palette command, added an **Open Antigravity panel** button to the **Authentication Required** card in standalone **Antigravity - Settings** tabs when signed out, and updated the status bar item to reflect live sign-in status ("Antigravity: Sign in" when signed out, or "Antigravity — signed in as <email>" on hover when signed in) and route clicks to the sign-in sidebar (`antigravity.signIn`) or the `Antigravity:` command menu (`antigravity.statusMenu`).
*   Enabled automatic recovery by default when the language server crashes or stops responding, displaying an in-panel `"Reconnecting to Antigravity (attempt n of 3)..."` progress state and automatically reconnecting the chat sidebar and open secondary panels (**Settings**, **Artifact**, and **Terminal**) once the server recovers.
*   Improved warm startup speed and multi-window binary management by caching verified backend binary and release-channel metadata in `~/.gemini/bin/agy.version.json`, coordinating concurrent updates across windows with `.agy-install.lock` so secondary windows start immediately on the existing binary while an upgrade downloads in the background, and treating 15-second version-check timeouts on existing binaries as valid instead of triggering a blocking re-download.
*   Improved startup and mid-session error diagnostics by detecting unsupported Linux x86\_64 CPU instruction sets (`SIGILL` when `SSE4.1` or `SSE4.2` is missing in virtual machines) and incompatible backend CLI flags, skipping futile auto-recovery retries on non-retriable errors, and displaying actionable remediation steps (`-cpu host` / `x86-64-v3` or `antigravity.serverUrl`) directly in the error screen.
*   Added a bundled `CHANGELOG.md` so the extension's **Changelog** tab renders in the VS Code Extensions view and Marketplace, and added the **Antigravity: Open Changelog** (`antigravity.openChangelog`) Command Palette command.
*   Added support for the `antigravity.defaultGroupByNone` setting to open the conversation list with no grouping by default until a grouping mode is selected.

**Fixes:**

*   Fixed multi-window startup failures when a fixed `antigravity.serverPort` is configured by detecting when the port is already bound on `127.0.0.1`, automatically falling back to an available ephemeral port for additional windows, and displaying a notification with an **Open Settings** action.
*   Fixed the Antigravity panel rendering blank in VS Code Web (`code serve-web`) and custom-domain Cloud Developer Environments by validating `*.vscode-cdn.net` webview origins against trusted top-level frames, populating `AGY_ALLOWED_DOMAINS` from the workstation environment (`$WEB_HOST`), and propagating `cde=true` for all Cloud Developer Environment sessions.
*   Fixed clicking file pills for binary files (such as images and PDFs) failing with a binary file error by opening them with VS Code's default viewer, fixed symlinked directory pills so they reveal in the Explorer view, and removed duplicate trailing spaces when inserting context pills or terminal snippets.

---

### [v1.9.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

October 19, 2026

### Inline diff hunk keyboard shortcuts, unified telemetry settings, Cloud Workstations ambient authentication, and server auto-recovery

Introduces keyboard shortcuts for accepting or rejecting focused inline diff hunks, unifies telemetry controls in Account settings, adds seamless ambient authentication in Google Cloud Workstations and Google Cloud Shell, and enables opt-in automatic language server crash recovery and liveness probing alongside inline diff and chat reconnection fixes.

**Improvements:**

*   Added keyboard shortcuts (`Alt+Enter` on Windows and Linux or `Option+Enter` on macOS to accept, and `Alt+Shift+Enter` or `Option+Shift+Enter` to reject) for the focused inline diff change (`antigravity.inlineDiff.acceptFocusedHunk` and `antigravity.inlineDiff.rejectFocusedHunk`), with automatic fallback to accepting or rejecting all changes in the active side-by-side diff tab.
*   Updated the **Enable Telemetry** toggle in **Settings > Account** to serve as the unified control for both conversation trajectory uploads and extension usage metrics, added the **Antigravity: Manage Data Sharing & Telemetry** (`antigravity.openTelemetrySettings`) command, and deprecated the legacy `antigravity.enableTelemetry` VS Code setting with a one-time **Open Account settings** migration notice.
*   Added seamless ambient authentication in Google Cloud Workstations and Google Cloud Shell via the Cloud Developer Environments companion extension (`google.cloud-developer-environments-auth`), enabling zero-click language server startup and direct webview routing to license and project selection while falling back to interactive terminal login when ambient credentials are unavailable.
*   Added opt-in automatic language server crash recovery (`antigravity.autoRecover`, up to 3 restarts within 10 minutes with jittered backoff and cached binary reuse) and periodic `/healthz` liveness heartbeat probing (`antigravity.heartbeatIntervalMs`, defaulting to 15 seconds with OS sleep and suspend drift detection) to automatically detect and restart hung or crashed background server processes.

**Fixes:**

*   Fixed `Cmd+L` / `Ctrl+L` closing the Antigravity chat panel when pressed inside the integrated terminal by restricting the toggle-close keybinding (`antigravity.toggleChatFocus`) to when neither the editor nor the terminal has focus (`!editorTextFocus && !terminalFocus`).
*   Fixed switching conversations, starting a new conversation, or reloading the chat webview unexpectedly auto-accepting open inline diff reviews, preserving pending diff decisions so they are restored when returning to the conversation.
*   Fixed follow-up or revert agent edits that result in zero diff hunks leaving editor tabs marked dirty or keeping stale file entries in the **Changes Overview** bar during inline diff reviews.
*   Fixed reconnecting after a connection interruption clearing the active conversation and opening a blank chat prompt instead of resuming the current conversation unless **Start New Chat** is explicitly selected.
*   Fixed duplicated titles, repeated ellipses during language server installation progress, and ambiguous headings in VS Code notification toasts.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v1.8.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

October 12, 2026

### Cumulative multi-turn inline diff reviews, automatic external disk-change detection, and reliability fixes for inline diff restoration and startup

Introduces cumulative multi-turn inline diff reviews and automatic disk-change detection, while improving inline diff restoration across window reloads and conversation rollbacks.

**Improvements:**

*   Preserved open inline diff reviews across consecutive agent turns when `antigravity.autoAcceptOnChat` is disabled (`false`), keeping earlier per-change **Accept** and **Reject** decisions and manual edits in a cumulative review instead of auto-accepting the previous turn's changes, and surfacing an **Open review** notification for older background reviews after 5 turns.
*   Added automatic disk-change detection for files under inline diff review so external modifications (such as `git checkout` or external formatters) clear stale inline diff controls within a second and provide **Reload from disk** and **Save agent version** actions when the editor has unsaved changes.
*   Added 24-hour deduplication to one-click **Report issue** load-failure notifications for repeated occurrences of the same error, with a **Send anyway** action to submit an additional report on demand.
*   Optimized the packaged extension JavaScript bundle, reducing the VSIX bundle size by ~70% for faster installation and startup.

**Fixes:**

*   Fixed inline diff reviews losing manual user edits made while the agent is generating changes or during an active review, preserving edits across multi-edit turns, **Reject all**, and **Developer: Reload Window**, and presenting overlapping line edits as an explicit **Accept** / **Reject** review hunk instead of triggering save-conflict dialogs.
*   Fixed restoring partly reviewed inline diffs after **Developer: Reload Window** so identical changes stay separate, accepted insertions restore at the exact line without off-by-one shifts, and whitespace-only edits that already match the file do not reopen an empty review.
*   Fixed rolling back a conversation turn so open inline and side-by-side diff reviews in the editor immediately revert to pre-turn file contents, close side-by-side diff tabs, and clear stored review decisions for the rolled-back turn.
*   Fixed a startup race condition when restoring secondary Antigravity views (such as an artifact viewer, terminal, or settings tab) alongside the primary chat sidebar that could double-render panels or route notifications to a secondary tab.
*   Fixed one-click **Report issue** diagnostic bundles to redact local file paths, workspace paths, tokens, email addresses, and IP addresses and deduplicate log streams before attachment.
*   Fixed `PendingMigrationError: navigator is now a global in nodejs` deprecation warnings logged in the VS Code Extension Host console during extension startup.

---

### [v1.7.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

October 5, 2026

### Native Windows desktop notifications, undo/redo and side-by-side actions for diff reviews, Cloud Workstations authentication, and inline diff stability fixes

Introduces native Windows desktop notifications when unfocused, undo/redo and side-by-side tab actions for diff reviews, interactive authentication in Cloud Workstations and Cloud Shell, and stability fixes for inline diff reviews and language server installation.

**Improvements:**

*   Added native Windows toast notifications with direct conversation navigation when the VS Code window is unfocused, with automatic fallback to in-IDE notifications.
*   Added undo and redo support (`Ctrl+Z` / `Cmd+Z` and `Ctrl+Y` / `Cmd+Shift+Z`) for individual and file-level **Accept** and **Reject** actions during inline diff reviews, keeping the changes overview bar synchronized.
*   Added **Accept All** and **Reject All** action buttons to the side-by-side diff editor tab title bar and automatic diff tab opening when starting a review or selecting files from the changes overview with inline diffs disabled (`antigravity.enableInlineDiff: false`).
*   Updated read-only (`Resolved`) diffs to display the saved **Accept** or **Reject** outcome in the tab title and mark rejected changes inline with a **Rejected** indicator.
*   Added an interactive authentication prompt card, pre-flight credential validation, native login terminal workflow, and automatic background token refresh when running in Google Cloud Workstations or Google Cloud Shell.
*   Improved language server download and installation error messages to surface specific network failure causes (such as DNS lookup, connection reset, or TLS certificate-trust errors) and actionable certificate remediation guidance.

**Fixes:**

*   Fixed release manifest and language server download failures on macOS and corporate networks by falling back to Node's bundled root certificates (and `NODE_EXTRA_CA_CERTS`) when VS Code's certificate list cannot verify the release host.
*   Fixed an issue where VS Code Auto Save could overwrite or prematurely resolve active inline diff reviews by keeping deleted lines out of the saved buffer, prompting to disable Auto Save or switch to side-by-side diffs, and deferring diff renderer changes until active reviews finish.
*   Fixed redundant in-IDE completion toast notifications appearing when the Antigravity chat panel is already open and displaying the active conversation.
*   Fixed inline diff review handling so individual hunk **Accept** and **Reject** decisions are preserved when saving (`Ctrl+S` / `Cmd+S`), clicking **Accept all** or **Reject all**, closing tabs with or without saving, or starting the next chat turn.
*   Fixed inline diff review lifecycle issues to preserve exact end-of-file bytes and newlines, keep pending reviews editable across window reloads and file renames, and prevent stale creation diffs from overwriting user-modified files.
*   Fixed clicking **Review** or a file in the chat and review panes so past turns without an active review open as read-only diffs without reopening or auto-accepting other files' pending reviews, and normalized file URIs on Windows.
*   Fixed UI lag in the inline diff changes toolbar and unresponsive **Accept all** actions when opening workspaces inside large or home-directory Git repositories.
*   Fixed clicking chat file links with `#L` line or line-range fragments (such as `#L42` or `#L10-L20`) opening duplicate editor tabs instead of focusing the existing workspace file and selecting the target lines.
*   Updated in-IDE feedback reports to include the installed Antigravity extension version and omit local binary filesystem paths.

---

### [v1.6.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

September 29, 2026

### Terminal context integration (@terminal), native notifications, auto-accept inline diffs on chat send, and faster startup

Introduces `@terminal` context integration to reference active terminals and command output in chat, adds in-editor and native Linux desktop notifications when the agent finishes or needs input, enables auto-accepting pending background inline diffs on chat send, and delivers faster extension startup, resilient binary downloads, and comprehensive inline diff lifecycle fixes.

**Improvements:**

*   Added `@terminal` context integration in chat to capture and reference open VS Code terminals, recent shell commands, exit codes, and up to 8 KiB of output per terminal directly in your prompts.
*   Added **Antigravity: Add Terminal Selection or Output to Chat** (`antigravity.insertTerminalSnippet`, `Cmd+L` on macOS) to the terminal right-click context menu, with automatic clipboard fallback.
*   Added native VS Code information notifications with **Open Chat** and **Dismiss** actions when an agent task completes or needs input while the Antigravity chat panel is unfocused, automatically suppressing duplicate notifications when chat already has focus.
*   Added native Linux desktop notifications (`notify-send`) with the VS Code desktop entry and Antigravity icon when the VS Code window is unfocused.
*   Added the `antigravity.autoAcceptOnChat` setting (enabled by default) to automatically accept pending inline diffs in background files when sending a new chat message, while keeping the active file's inline diff open for review.
*   Added an in-panel error recovery screen when the background server fails to start or crashes mid-session, with **Try again** to reconnect and automatic recovery polling.
*   Added one-click **Report issue** diagnostic submission from the error screen that packages host and installation logs (`diagnostics.json.gz`) and submits feedback even when the backend CLI is offline.
*   Improved extension startup latency by caching binary version checks using file metadata instead of computing a full-file SHA-256 hash on every launch.
*   Improved initial backend binary downloads by replacing the fixed 120-second deadline with a 30-second rolling inactivity timer and automatic HTTP `Range` resume across retries.
*   Improved backend download progress reporting with monotonic 10% step updates capped cleanly at 100%.
*   Improved activation cleanup to automatically remove abandoned temporary staging files and unpack directories older than 24 hours.
*   Improved backend installation retries to re-fetch the latest release manifest before retrying so mid-download release updates do not fail checksum verification.
*   Increased the default backend startup timeout (`antigravity.serverStartupTimeoutMs`) to 30 seconds and improved startup diagnostics to distinguish early process exits and signal kills from timeouts.
*   Improved the loading screen progress bar with hardware-accelerated animations and synchronized transitions into the chat view.
*   Updated the Antigravity activity bar icon to a crisp monochrome vector asset and refreshed the extension marketplace icon so it renders without clipping.

**Fixes:**

*   Fixed manual save (`Cmd+S` / `Ctrl+S`) and tab close (**Don't Save**) behavior in files with active inline diffs to prevent saving raw diff markers or leaving unintended edits on disk.
*   Fixed inline diff application so unsaved manual edits made before or on top of agent changes are preserved.
*   Fixed closing a tab with active inline diffs so selecting **Save** accepts the changes, **Don't Save** rejects them, and **Cancel** keeps the tab and diff review open.
*   Fixed inline diff review zones disappearing across consecutive multi-turn agent edits.
*   Fixed the editor tab dirty indicator (`●`) remaining visible and triggering save-conflict dialogs after accepting or rejecting inline diffs.
*   Fixed inline diff disposal and `files.autoSave: onFocusChange` handling when switching between editor tab groups.
*   Fixed reviewing earlier conversation turns so the diff view accurately shows cumulative file changes.
*   Fixed diff view behavior when opening resolved versus unresolved files from the **Files Changed** sidebar.
*   Fixed repeated "Choose a repository" prompts appearing after every inline diff edit in multi-repository workspaces.
*   Fixed reopening an older conversation unexpectedly re-applying its file edits to the workspace.
*   Fixed artifact review webviews clearing their own **Proceed** button when mounting.
*   Fixed backend server readiness checks failing behind localhost proxy settings, validated the working directory before spawning when a workspace folder is deleted, and added automatic rollback if binary promotion fails on Windows.

---

### [v1.5.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

September 23, 2026

### Faster startup binary verification, refreshed activity bar and marketplace icons, and inline diff save and history review fixes

Introduces faster startup binary verification using cached file metadata, refreshes the Antigravity activity bar and marketplace icons, and fixes inline diff save and tab-close behavior, historical turn diff reviews, and multi-repository Git prompts.

**Improvements:**

*   Improved extension startup latency by caching binary version checks using file metadata instead of computing a full-file SHA-256 hash on every launch.
*   Updated the Antigravity activity bar icon to a crisp monochrome vector asset and refreshed the extension marketplace icon so it renders without clipping.

**Fixes:**

*   Fixed manual save (`Cmd+S` / `Ctrl+S`) and tab close (**Don't Save**) behavior in files with active inline diffs to prevent saving raw diff markers or leaving unintended edits on disk.
*   Fixed reviewing earlier conversation turns so the diff view opens in a read-only view without overwriting newer file edits on disk.
*   Fixed diff view behavior when opening resolved versus unresolved files from the **Files Changed** sidebar.
*   Fixed empty or stale side-by-side virtual diff documents when opening percent-encoded file paths or refreshing diff contents across turns.
*   Fixed repeated "Choose a repository" prompts appearing after every inline diff edit in multi-repository workspaces.
*   Fixed reopening an older conversation unexpectedly re-applying its file edits to the workspace.
*   Fixed artifact review webviews clearing their own **Proceed** button when mounting.
*   Fixed a duplicate `antigravity.resetConversationState` command registration error during extension activation.

---

### [v1.4.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

September 17, 2026

### In-IDE feedback reporting with diagnostic logs, resilient auto-updates with offline fallback, and Windows file-lock recovery

Introduces in-editor feedback and diagnostic log reporting, resilient backend auto-updates with fast-path offline startup, Windows binary upgrade file-lock recovery, and faster secondary panel loading.

**Improvements:**

*   Added the **Antigravity: Provide Feedback** command (`antigravity.feedback`) and an **Antigravity - Settings** status bar item to open extension settings and submit feedback or issue reports directly from VS Code.
*   Added automatic buffering of extension installation and server operational logs so diagnostic logs can be attached when submitting feedback.
*   Improved backend auto-updater reliability with exponential-backoff retries (`Retry-After` header support), offline fallback to an existing valid binary when network downloads fail, and a 3-second fast-path startup check so unresponsive update servers do not block extension startup.
*   Updated the minimum required Antigravity backend version to `1.1.11`.

**Fixes:**

*   Fixed Windows `EPERM` and `EBUSY` file-locking errors during backend binary upgrades by staging running executables aside before replacement, retrying locked file operations with exponential backoff, and cleaning up stale `.old` binary backups.
*   Fixed blank webview screens and reduced latency when opening secondary panels (Settings, Artifacts, and Terminal) by skipping redundant loading-screen rebuilds once the backend server connection is cached.

---

### [v1.3.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

September 10, 2026

### OS root CA certificate and proxy inheritance, refreshed initialization UI, faster startup and Settings load, and Git index and focus fixes

Introduces automatic host OS root CA certificate and proxy inheritance for enterprise networks, a refreshed initialization screen, faster startup and Settings loading, and fixes for Git index stability and editor focus.

**Improvements:**

*   Added automatic detection and inheritance of host OS root CA certificates and proxy environment settings (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`) for the background server.
*   Updated the initialization loading screen with the Antigravity emblem, title typography, and an animated progress bar.
*   Improved load times when opening Settings and artifact views by caching local server connection state.

**Fixes:**

*   Fixed a 10-second startup delay and blank screen during initial extension load.
*   Fixed an issue where applying inline diff hunks or agent edits could corrupt `.git/index` in Git repositories.
*   Fixed an issue where the chat panel could unexpectedly steal keyboard focus from the active editor or terminal.
*   Fixed spurious `NotFound` error logs in the output channel when switching focus before a conversation is active.
*   Addressed other minor user interface issues.

---

### [v1.2.1](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

September 8, 2026

### Fixes a webview message serialization conflict affecting third-party extensions such as GitLens

Introduces a patch fix resolving a webview message serialization conflict with third-party extensions such as GitLens.

**Fixes:**

*   Fixed a webview message serialization conflict that could break webviews and cause RPC timeouts in third-party extensions such as GitLens.
*   Addressed other minor user interface issues.

---

### [v1.2.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

September 3, 2026

### Status bar settings shortcut, autoOpenFiles and serverPort settings, browser clipboard and CORS fixes, and inline diff lifecycle improvements

Introduces a status bar shortcut for Settings, new configuration options for auto-opening edited files and pinning the server port, and fixes for browser-based VS Code environments, inline diff lifecycles, and duplicate tabs.

**Improvements:**

*   Added an **Antigravity - Settings** status bar item and the **Antigravity: Open Antigravity Settings** (`antigravity.openSettings`) command for quick access to extension settings.
*   Added the `antigravity.autoOpenFiles` setting (defaulting to `false`) to control whether files are automatically opened in the editor when the agent proposes edits.
*   Added the `antigravity.serverPort` setting to allow pinning a fixed port for the background language server in remote and port-forwarded environments.
*   Improved startup performance by caching verified CLI binary versions in memory using SHA-256 checksums.

**Fixes:**

*   Fixed a spurious `"The extension 'google.antigravity' cannot be installed because it was not found"` error notification after signing in.
*   Fixed paste (`Cmd+V` / `Ctrl+V`) and clipboard shortcuts (`Cut`, `Copy`, `Select All`) in browser-based VS Code environments such as GitHub Codespaces and `vscode.dev`.
*   Fixed Private Network Access (PNA) CORS errors and a repeated webview reload loop during startup in remote and browser-based VS Code environments.
*   Fixed inline diff lifecycle issues where starting a new chat auto-accepted pending diffs, closing an editor tab reverted changes on disk, and GitLens showed stale blame annotations on newly added lines.
*   Fixed a modal `"Git: There are no available repositories"` error dialog when creating a project or refreshing inline diffs in workspaces without an active Git repository.
*   Fixed an issue where opening Settings or artifact files from different UI entry points or split editor groups could spawn duplicate editor tabs.
*   Addressed other minor user interface issues.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v1.1.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

August 27, 2026

### Google Antigravity Marketplace branding, resilient CLI download retries, auto-jump diff hunk navigation, and theme and diff persistence fixes

Introduces Google Antigravity Marketplace branding, automatic CLI download retries with an interactive retry card, automatic navigation to the next diff hunk on accept or reject, and fixes for theme colors and diff persistence.

**Improvements:**

*   Updated the extension display name to **Google Antigravity** (`google.google-antigravity`) for Visual Studio Marketplace uniqueness.
*   Added automatic retry with exponential backoff and an interactive retry card when downloading and verifying the background server binary.
*   Added automatic editor scrolling to focus the next remaining diff hunk after accepting or rejecting a hunk.

**Fixes:**

*   Fixed light and dark theme background color mismatches across the chat sidebar, settings editor, artifact viewer, and terminal panel.
*   Fixed an issue where starting a new conversation or switching conversations discarded pending agent edits instead of saving them to disk.
*   Fixed an issue where bulk **Accept All** and **Reject All** diff actions were not persisted across window reloads, causing resolved diffs to reappear.
*   Fixed an issue where agent edits unconditionally opened modified files in the editor, preventing `"Content of file is newer"` save conflicts.
*   Fixed an issue where extension state queries with an empty key filter returned an empty object instead of all stored settings.
*   Fixed console error noise when synchronizing file diff states before the webview is ready.
*   Addressed other minor user interface issues.

---

### [v1.0.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

August 18, 2026

### Initial 1.0.0 release of Antigravity for VS Code with agentic chat, in-editor inline diffs, interactive plan review, and Remote-SSH support

Introduces the 1.0.0 release of Antigravity for VS Code, bringing an agentic AI coding assistant with sidebar chat, in-editor inline diff review, interactive implementation plan artifacts, and Remote-SSH workspace support.

**Improvements:**

*   Added automatic installation, integrity verification, and channel-aware updates for the local Antigravity backend server.
*   Added the Antigravity sidebar chat view with keyboard shortcuts to add editor selections to chat (`Cmd+L` / `Ctrl+L`), toggle chat focus (`Cmd+L` / `Ctrl+L`), start a new conversation (`Cmd+Shift+L` / `Ctrl+Shift+L`), accept (`Alt+Enter`) or reject (`Alt+Shift+Enter`) agent steps, and interrupt the agent (`Escape`).
*   Added in-editor inline diff decorations and CodeLens actions (`Accept` / `Reject`) for reviewing agent code changes, along with **Accept All Changes**, **Reject All Changes**, and **Antigravity: Toggle Inline Diff** (`antigravity.enableInlineDiff`) to switch between inline and side-by-side diff views.
*   Added the **Antigravity Artifact Viewer** custom editor for previewing, commenting on, and approving agent implementation plans and Markdown artifacts, along with support for exporting conversations.
*   Added automatic port-forwarding resolution and tunnel connection retry support for VS Code Remote-SSH and remote development workspaces.
*   Scoped conversations to the active workspace folder and preserved pending conversation state when opening or switching workspace folders.
*   Synchronized VS Code theme colors and editor font families with the Antigravity chat view, and added support for right-click context menus, native Cut/Copy/Paste shortcuts, and mouse back/forward navigation.
*   Added the **Antigravity: Reset Conversation State** and **Antigravity: Show Third Party Notices** commands, dedicated **Antigravity** and **Antigravity LS** output channels, and streamlined extension settings.

**Fixes:**

*   Fixed OAuth sign-in browser launch, post-login callback focus, and authentication state revalidation across Antigravity views.
*   Fixed `Cmd+L` / `Ctrl+L` so it reliably focuses the chat input when opening the Antigravity sidebar and toggles the sidebar closed when the chat input is already focused.
*   Fixed agent diff handling so switching conversations or editing files externally preserves user changes in a read-only diff view instead of overwriting the file, and prevented background agent edits from stealing editor focus.
*   Fixed the **Proceed** button in planning mode, directory navigation in the VS Code Explorer, and `BigInt` message serialization in webview communication.
*   Addressed other minor user interface issues.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

### [v1.0.261116.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

Latest

November 16, 2026

### Voice dictation support in the chat interface, and improved reliability when reviewing inline diffs.

Introduces microphone-based voice dictation in the chat interface and improves inline diff review reliability across editor sessions.

**Improvements:**

*   Voice Dictation Support: Added microphone support for voice dictation in the chat interface.

**Fixes:**

*   Inline Diff Review: Fixed an issue where rejecting suggested code changes in the editor could fail.

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.0.261109.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

November 9, 2026

### Voice-to-text input support, smoother sign-in flow, and update and gateway reliability improvements.

Introduces voice-to-text input support in Visual Studio and improves sign-in, update, and gateway reliability.

**Improvements:**

*   Voice Input: Enabled microphone access to support voice-to-text dictation within the chat tool window.

**Fixes:**

*   Sign-In Flow: Fixed an issue where completing sign-in prompted to open an external application instead of returning to the editor.
*   Update Reliability: Fixed an issue where installed background components could be downgraded when checking for updates.
*   Gateway Error Handling: Fixed an issue where reasoning responses from custom gateways could trigger an unexpected empty output error.

---

### [v1.0.261102.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

November 2, 2026

### Inline diffs enabled by default with syntax highlighting, Tools Options configuration, review card diffs, Help menu feedback

Introduces in-editor inline diffs enabled by default with syntax-highlighted deletion blocks, read-only side-by-side diff views from conversation review cards, and a **Help > Antigravity: Provide Feedback** command in Visual Studio.

**Improvements:**

*   Enabled syntax highlighting for deleted code blocks within inline diff views.
*   Added the **Enable In-Place Inline Diff** setting (enabled by default) under **Tools > Options > Antigravity > General** to review agent code changes inline with per-hunk and file-level **Accept** and **Reject** controls.
*   Added support for opening read-only side-by-side file comparisons directly from conversation review cards and deduplicated open comparison tabs.
*   Added the **Help > Antigravity: Provide Feedback** command for eligible accounts.

**Fixes:**

*   Resolved an issue where reopening a document with an active diff session failed to rebind the editor buffer.
*   Fixed an issue where the editor typing caret remained visible during active inline diff sessions.

---

### [v1.0.261026.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

October 26, 2026

### Terminal and Output window context (@terminal), Send to Terminal chat action, VSIX changelog, and unified telemetry settings

Introduces `@terminal` context mentions and context-menu actions for Visual Studio's integrated terminal and **Output** window, adds a **Send to Terminal** action in chat, bundles the extension changelog with a **Help > Antigravity Changelog** command, and unifies telemetry settings alongside initialization, diff tracking, and feedback reporting fixes.

**Improvements:**

*   Added `@terminal` context integration in chat to reference open Visual Studio integrated terminals (such as Developer PowerShell and Developer Command Prompt) with up to 8 KB of recent terminal output, as well as non-empty **Output** window panes (`Output: <pane>`, up to 8 KB), with click-to-focus support from context pills.
*   Added **Add Terminal/Output Selection to Chat** (`Ctrl+\, Ctrl+Alt+T`) to the **Output** window right-click context menu (falling back to the trailing 8 KB of pane output when no text is selected) and **Add Terminal Selection to Chat** to the integrated terminal's `Shift+Right-Click` menu, reading terminal selections directly without overwriting the system clipboard.
*   Added **Send to Terminal** to the chat right-click context menu to insert selected commands or text directly at the active or newly opened integrated terminal prompt without auto-executing them, prompting for confirmation before inserting multi-line snippets.
*   Added a bundled `CHANGELOG.md`, a Visual Studio Marketplace **Release Notes** link, and a **Help > Antigravity Changelog** menu command to open the Antigravity for Visual Studio release notes.
*   Updated extension usage telemetry to follow the unified **Enable Telemetry** toggle in **Settings > Account** while continuing to honor existing `Enable Telemetry: False` opt-outs in **Tools > Options > Antigravity > General**.

**Fixes:**

*   Fixed the **Changes Overview** bar in chat to stay synchronized with per-file line insertion and deletion counts as agent file edits are proposed, accepted, or rejected.
*   Fixed a UI thread deadlock that could occur during extension package and telemetry initialization.
*   Fixed diagnostic feedback reports to record the Antigravity extension version and the Visual Studio IDE version separately instead of reporting the IDE version for both fields.
*   Fixed the standalone **Antigravity - Settings** window showing a non-functional **Sign In** button in **Account** settings after a failed sign-in attempt instead of the **Authentication Required** prompt.

---

### [v1.0.261016.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

October 16, 2026

### Fixes an issue where the Antigravity chat panel could hang in a Working... state when sending a prompt

Fixes an issue where the Antigravity chat panel could hang indefinitely in a "Working..." state when sending a prompt.

**Fixes:**

*   Fixed an issue where the Antigravity chat panel could hang indefinitely in a "Working..." state when sending a prompt by multiplexing all background and interactive chat streams over a WebSocket connection instead of exhausting the browser's per-origin HTTP/1.1 connection pool.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v1.0.261012.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

October 12, 2026

### Fixes for conversation history persistence across Visual Studio restarts, chat input focus after agent file edits, and multi-turn diff review handling

Fixes conversation restoration across Visual Studio restarts, resolves a chat input focus bug after agent file edits, and improves multi-turn diff review handling.

**Fixes:**

*   Fixed the Antigravity tool window resetting to the home screen after restarting Visual Studio by persisting and restoring the last active conversation for the current solution or workspace.
*   Fixed a focus issue where clicking the chat input box after the agent opened or modified files in the editor failed to focus the chat input and instead highlighted the sidebar toggle button.
*   Fixed multi-turn agent edit reviews to preserve the original pre-agent file baseline across consecutive turns before a review is resolved, keep target editor buffers read-only while a diff review is pending, and match active edit sessions using case-insensitive file paths on Windows.

---

### [v1.0.261005.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

October 5, 2026

### Automatic environment diagnostics in feedback submissions and chat feedback dialog fix

Introduces automatic Visual Studio environment diagnostics in feedback submissions and resolves an issue opening the feedback dialog from the chat interface.

**Improvements:**

*   Enhanced in-IDE feedback submissions to automatically attach Visual Studio version details and local server diagnostic logs for faster troubleshooting.

**Fixes:**

*   Fixed an issue where clicking feedback thumbs-up, thumbs-down, or **Report an Issue** actions in the chat view failed to open the feedback dialog in the Settings tool window.
*   Addressed other minor user interface issues.

---

### [v1.0.260928.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

September 29, 2026

### Improved inline diff accuracy and cross-platform line-ending normalization

Introduces improved inline diff accuracy and line-change calculations using Visual Studio's native hierarchical diff engine.

**Improvements:**

*   Improved inline diff accuracy and line-change calculations using Visual Studio's native hierarchical diff engine with word-level comparison and cross-platform line-ending (`CRLF`/`LF`) normalization.

**Fixes:**

*   Addressed other minor user interface issues.

---

### [v1.0.260921.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

September 21, 2026

### Fixes for docked tool window tab visibility and chat keyboard focus

Introduces fixes for docked tool window tab-switching visibility and keyboard focus in the chat interface.

**Fixes:**

*   Fixed an issue where switching between docked tool window tabs could leave the Antigravity view blank or hidden until resized.
*   Fixed a keyboard focus issue in the Antigravity tool window where clicking into the chat input failed to register typing focus or unexpectedly stole focus from other Visual Studio windows.
*   Addressed other minor user interface issues.

---

### [v1.0.260914.2](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

September 17, 2026

### Unsaved @file context support, diff persistence and non-UTF-8 encoding fixes, and tool window stability

Introduces `@file` context support for unsaved editor buffers and resolves issues with inline diff persistence, non-UTF-8 file encoding in diffs, external browser links, and tool window responsiveness.

**Improvements:**

*   Added support for referencing unsaved (`Untitled`) editor buffers using `@file` mentions in chat.

**Fixes:**

*   Fixed an issue where resolved inline diff views could reopen after reloading a workspace or switching solutions, and ensured open diff tabs close cleanly when changing workspaces.
*   Fixed an issue where opening a diff preview for non-UTF-8 files (such as `Windows-1252` or `UTF-16`) could display encoding warnings or corrupted characters.
*   Fixed an issue where external links (such as Terms of Service in the Settings window) did not open in the default system browser.
*   Fixed a UI hang when dragging the Antigravity tool window and resolved rendering overlap where the tool window bled over adjacent docked Visual Studio panes or lost visibility when switching tabs.
*   Fixed a keyboard focus issue in the Antigravity tool window where clicking into the chat input failed to register typing focus or unexpectedly stole focus from other Visual Studio windows.
*   Addressed other minor user interface issues.

---

### [v1.0.260907.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

September 10, 2026

### Background service reliability and diagnostic reporting stability improvements

Introduces background service reliability and diagnostic reporting stability improvements.

**Improvements:**

*   Improved background service reliability and diagnostic reporting stability.

**Fixes:**

*   Addressed other minor user interface issues.

---

### [v1.0.260901.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

September 3, 2026

### Improved Visual Studio Marketplace extension categories and search discoverability

Introduces updated Visual Studio Marketplace extension categories and search tags to improve extension discoverability alongside internal reliability updates.

**Improvements:**

*   Updated Visual Studio Marketplace extension categories and search tags to improve extension discoverability in the Visual Studio Extension Manager.

**Fixes:**

*   Addressed other minor user interface issues.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v1.0.260826.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

August 27, 2026

### First-install tool window activation, active chat protection on solution switch, CLI download retries, and theme and docked window fixes

Introduces automatic first-install tool window activation, active chat protection when switching solutions, resilient CLI download retries, and fixes for theme synchronization and docked window rendering.

**Improvements:**

*   Added automatic opening of the Antigravity tool window on the first Visual Studio launch after installing the extension.
*   Added a confirmation prompt when switching solutions or folders during an active chat session so in-progress conversations are not accidentally interrupted, along with full workspace synchronization for **Open Folder** workspaces.
*   Added automatic retry logic with exponential backoff when downloading and verifying the Antigravity CLI binary to handle transient network interruptions.
*   Synchronized background colors and theme palettes across the Chat, Settings, and Artifact views to match the active Visual Studio theme without an initial light/dark flash on load.

**Fixes:**

*   Fixed an issue where the **Accept All** / **Reject All** agent edits bar failed to appear or update after unloading and reloading the Antigravity tool window.
*   Fixed an issue where docked auto-hide tool windows overlapped by or adjacent to the Antigravity tool window failed to collapse on click or suffered from rendering bleed.
*   Fixed a potential crash when closing the Antigravity or Settings tool windows during shutdown.
*   Fixed an authentication issue during initial startup that could prevent theme and onboarding state from synchronizing with the local server, and resolved a sign-in redirect loop during onboarding project or license selection.
*   Addressed other minor user interface issues.

---

### [v1.0.260818.0](/docs/ide/extensions/visual-studio "View Visual Studio extension docs")

August 18, 2026

### Initial release of Antigravity for Visual Studio with agentic chat, side-by-side diff previews, interactive planning artifacts, and chorded keyboard shortcuts

Introduces the initial release of the Google Antigravity extension for Visual Studio, featuring an integrated AI agent chat tool window, native side-by-side diff previews with batch edit controls, interactive planning artifact tabs, automatic CLI management, and full Visual Studio theme and shortcut integration.

**Improvements:**

*   Added native in-memory agent edit previews using Visual Studio's side-by-side diff viewer, along with an **Accept All** / **Reject All** action bar and automatic document saving without external file-reload prompts.
*   Added support for opening interactive planning mode artifacts (such as implementation plans and walkthroughs) directly in Visual Studio document tabs.
*   Added a standalone, dockable Antigravity Settings tool window with single-instance focus management and automatic state restoration across Visual Studio restarts.
*   Added `Ctrl+\` chorded keyboard shortcuts for toggling the Antigravity window with active editor selection context (`Ctrl+\, Ctrl+Alt+L`), starting a new conversation (`Ctrl+\, Ctrl+Shift+L`), approving or rejecting agent steps (`Ctrl+\, Alt+Enter` / `Ctrl+\, Shift+Alt+Enter`), and interrupting the agent (`Ctrl+\, Escape`).
*   Added automatic background management of the Antigravity CLI (`~/.gemini/bin`), including automatic downloads, checksum verification, multi-instance lock detection, ephemeral port allocation, and offline fallback.
*   Added automatic Visual Studio Light and Dark theme detection and live theme synchronization across the loading screen, Chat, Settings, and Artifact views.
*   Added a dedicated **Google Antigravity Language Server** Output window pane for live backend log streaming alongside the **Google Antigravity** extension Output pane.
*   Added bundled End User License Agreement (EULA), Marketplace README overview, and a **Third-Party Notices** command in the Visual Studio **Help** menu.

**Fixes:**

*   Fixed workspace synchronization when opening or switching Visual Studio solutions and **Open Folder** workspaces, and added support for switching workspaces directly from the chat view.
*   Fixed standard editing shortcuts (`Ctrl+V`, `Ctrl+C`, `Ctrl+X`, `Ctrl+A`, `Ctrl+Z`, `Ctrl+Y`) and **Edit** menu commands when focus is inside the Antigravity tool window.
*   Fixed an issue where signing in or out in the Settings window could trigger a sign-in redirect loop or lose the active workspace context.
*   Addressed other minor user interface issues.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.5.0](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

Latest

November 10, 2026

### Multi-root workspace support, per-turn token breakdowns, expanded model options, and MCP tool and sign-in fixes

Introduces multi-root workspace support and per-turn token usage breakdowns, expands available model options, and resolves MCP tool attribution and Linux sign-in issues.

**Improvements:**

*   Multi-Root Workspace Support: Added support for secondary project folders in multi-root workspaces across file tools, project skills, and session hooks.
*   Per-Turn Token Breakdowns: Added end-of-turn token usage summaries covering input, output, thinking, and cached tokens.
*   Context Window Reporting: Enabled immediate context window capacity updates when starting a session or switching models and thinking levels.
*   Expanded Model Options: Expanded available model options across supported clients.

**Fixes:**

*   MCP Tool Attribution: Fixed MCP tool calls missing server and tool names in permission prompts, live streaming, and session history.
*   Linux Sign-In Reliability: Fixed an issue on Linux where opening the browser during sign-in or running terminal commands could fail.
*   IPv4 Environment Startup: Fixed an issue where the agent service failed to start in IPv4-only container and workstation environments.
*   Sign-In Error Clarity: Fixed an issue where sign-in error messages displayed blank details when no verification link was needed.
*   Session Cleanup Reliability: Fixed background subprocesses remaining open when session startup failed or disconnection was canceled.

---

### [v1.4.1](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

October 16, 2026

### Grouped Claude thinking-level variants, Android Studio third-party model support, and model availability filtering fixes

Groups multi-effort Claude model variants under the `thinking_level` selector, enables third-party models in Android Studio, and fixes model tier filtering and custom LLM gateway header merging.

**Improvements:**

*   Grouped multi-effort Claude model variants under the `thinking_level` session config picker so each model family appears as a single entry in the model selector.
*   Enabled non-Gemini third-party models in the model picker for Android Studio.

**Fixes:**

*   Fixed the model picker listing models marked disabled or unavailable for the user's subscription tier, which previously failed with `404` on prompt execution.
*   Fixed custom LLM gateway `customHeaders` merging case-insensitively across configuration tiers, dropping reserved transport headers, and preserving the server `User-Agent`.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v1.4.0](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

October 12, 2026

### Interactive /usage command, dedicated thinking-level picker, eager MCP tool loading, and custom system instructions

Introduces the `/usage` token and quota command, a dedicated `thinking_level` session config picker, dynamic enterprise LLM gateway model discovery, eager MCP tool loading, and custom system prompt instructions.

**Improvements:**

*   Added the `/usage` slash command to display cumulative session token usage (prompt, completion, thinking, and cached tokens) and remaining quota limits for Consumer OAuth and Gemini Enterprise accounts.
*   Added a dedicated `thinking_level` (`thought_level`) session config picker (`Low`, `Medium`, `High`, `Extra`, `Max`) that groups Gemini model variants by family and defers agent rebuilds until the next prompt turn so switching models or thinking levels responds instantaneously.
*   Added four-tier enterprise LLM gateway model catalog resolution (`models.list`, `models.listSource`, live `GET /v1beta/models` and `GET /v1/models` endpoint discovery, and built-in catalog fallback) with per-model context window size reporting.
*   Exposed user subscription tier metadata (`_meta.antigravity.tier` with `name`, `id`, and `upgradeUri`) in `authenticate`, `session/new`, `session/resume`, and `session/load` responses.
*   Added support for eager MCP tool loading (`_meta.antigravity.eagerMcpServers` and per-server `_meta.antigravity.forceAllToolsEager`) and configurable per-session MCP tool output size limits (`_meta.antigravity.mcpMaxOutputBytes`).
*   Added support for client-provided custom system instructions via `_meta.antigravity.systemPrompt.append` on `session/new`, `session/load`, and `session/resume`, preserved across model switches.

**Fixes:**

*   Fixed the Gemini Enterprise license auto-assign form showing the **Choose Region** selector before a valid Google Cloud project ID is entered.
*   Fixed the Windows ACP Server executable (`agy_acp_server.exe`) crashing at startup with a missing `steps_pb2` module import.

---

### [v1.3.0](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

September 29, 2026

### Enterprise LLM gateway routing, real-time token usage streaming, and third-party model support for Xcode, JetBrains, and Zed

Introduces enterprise custom LLM gateway routing with proxy and custom CA support, real-time context window usage streaming, and third-party model availability across Xcode, JetBrains IDEs, and Zed.

**Improvements:**

*   Added enterprise custom LLM gateway routing (`admin_settings.json` and `AGY_LLM_GATEWAY_*` environment overrides) with policy-enforced authentication selection, custom model catalog allowlists (`AGY_LLM_GATEWAY_MODELS`), outbound HTTP proxy (`AGY_LLM_GATEWAY_PROXY_URL`) and custom TLS CA certificate (`caCertPath`) support, and live session credential rotation on re-authenticate.
*   Added real-time context window token usage streaming (`usage_update` notifications reporting `used` tokens and model context window `size`) during step streaming and at the end of each prompt turn.
*   Enabled non-Gemini third-party models in the model picker for Xcode, JetBrains IDEs, and Zed when advertised by the backend.
*   Improved backend API execution error messages to strip internal RPC debug metadata and surface actionable account verification or appeal links when an account check is required.

**Fixes:**

*   Fixed the Gemini Enterprise browser subagent failing on outdated npm packages by pinning `chrome-devtools-mcp@>=1`, automatically retrying the prompt turn without browser tools if the MCP server fails to start, and separating unavailability notices from assistant replies.
*   Fixed local backend WebSocket connections failing when `HTTPS_PROXY` or `HTTP_PROXY` is set in the environment without `localhost` in `NO_PROXY`.

---

### [v1.2.1](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

September 23, 2026

### Intel macOS binary support, Gemini 3.8 Flash models, client gateway authentication, and per-session tool filtering

Introduces Intel macOS (`darwin-x86_64`) release binaries, Gemini 3.8 Flash model options, client `gateway` authentication, and per-session built-in tool filtering.

**Improvements:**

*   Added Intel macOS (`darwin-x86_64`) release binary support alongside Apple silicon (`darwin-arm64`), Linux, and Windows builds.
*   Added Gemini 3.8 Flash (`gemini-3.8-flash-high` default, `medium`, and `low`) to the Gemini API key and Agent Platform (Vertex AI) model catalog.
*   Added `gateway` authentication method support (`_meta.gateway` with `baseUrl` and custom `headers`) for ACP clients that advertise `clientCapabilities.auth._meta.gateway`.
*   Added support for filtering built-in agent tools per session via `_meta.agy.enabledTools` and `_meta.agy.disabledTools` on `session/new` and `session/load`.

**Fixes:**

*   Fixed the interactive `ask_question` tool being omitted from the model's tool declarations so the agent can present structured multiple-choice questions in the editor.

---

### [v1.2.0](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

September 16, 2026

### Gemini Enterprise source citations, grounded web search summaries, and license sign-in reliability fixes

Introduces source citation blocks and grounded `search_web` summaries on Gemini Enterprise, while streamlining license selection and sign-in error recovery.

**Improvements:**

*   Added source citation blocks (`Sources:`) at the end of assistant responses on Gemini Enterprise when generated output matches cited source repositories.
*   Improved `search_web` tool call completions and session replays to include the grounded search summary and numbered `Sources:` list in both `content` and `rawOutput`.
*   Improved Gemini Enterprise sign-in to pre-select and confirm the configured license on interactive browser login, reuse cached credentials silently on subsequent sessions, and fall back to the interactive license picker when a configured project has no valid license.

**Fixes:**

*   Fixed `search_web` tool calls failing on Gemini Enterprise connections by routing searches through `enterprise_web_search`.
*   Fixed closing the browser tab during Gemini Enterprise license selection leaving the editor stuck in `Authenticating...` indefinitely.
*   Fixed changing model or session mode options after `/logout` returning a `resource_not_found` (`-32002`) error instead of `auth_required` (`-32000`) to reopen the sign-in picker.
*   Fixed the Gemini Enterprise license picker highlighting two license cards simultaneously when switching selections.

---

### [v1.1.2](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

September 3, 2026

### Automatic enterprise model fallback and compatibility fixes for Xcode MCP tool payloads and Gemini API key authentication

Introduces automatic session model fallback when enterprise-allowed models change and resolves MCP tool argument and Gemini API key authentication issues in Xcode.

**Improvements:**

*   Added automatic session model fallback and `config_option_update` client notifications when an enterprise-allowed or retired model is withdrawn mid-session or on session restore.

**Fixes:**

*   Fixed MCP tool call `rawInput` payloads to include tool arguments both flattened at the top level and nested under `arguments` for compatibility with Xcode and other ACP clients.
*   Fixed Gemini API key authentication in Xcode by reading client-supplied API keys from `_meta` during `authenticate` with environment variable (`GEMINI_API_KEY`) fallback.
*   Fixed selecting **Gemini API key** without `GEMINI_API_KEY` set failing silently by surfacing actionable setup instructions in the editor authentication prompt.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v1.1.1](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

September 2, 2026

### Enterprise terminal command sandboxing, Gemini Enterprise license picker refinements, and regional license routing fixes

Introduces enterprise terminal command sandboxing and refines the Gemini Enterprise license picker and regional endpoint routing.

**Improvements:**

*   Added enterprise terminal command sandboxing support (`sandbox_mode` and `PROCEED_IN_SANDBOX` auto-execution policy) on macOS Seatbelt, Windows, and Linux user namespaces, automatically falling back to interactive confirmation when OS sandboxing is unavailable.
*   Updated the Gemini Enterprise license picker to render licenses as radio-selectable cards with the first license pre-selected by default and a keyboard-accessible **Next** confirmation button.

**Fixes:**

*   Fixed the **Continue** button on the Gemini Enterprise license auto-assign form remaining enabled when the Google Cloud project input is empty, and improved responsive layout styling for narrow sidebar panes.
*   Fixed Gemini Enterprise session initialization failing with a false permission error for regional (`us` and `eu`) licenses by routing configuration and license self-assignment calls to the regional endpoint.
*   Fixed `/logout` recreating a deleted `settings.json` file or retaining stale in-memory project settings across subsequent sign-ins.

---

### [v1.1.0](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

August 31, 2026

### Interactive Gemini Enterprise license picker and self-assignment during OAuth sign-in, plus Agent Client Protocol 0.12.1 support

Introduces an interactive browser-based Gemini Enterprise license picker with self-assignment support during OAuth sign-in and updates the server to Agent Client Protocol (`acp`) `0.12.1`.

**Improvements:**

*   Added an interactive browser-based Gemini Enterprise license picker during OAuth sign-in that lists available subscriptions and persists the selected `gcp.project` and `gcp.location` to `settings.json`.
*   Added a project and region self-assignment screen (**Other License**) to the Gemini Enterprise license picker so users without a pre-assigned license can request one directly during sign-in.
*   Updated the server implementation for Agent Client Protocol (`acp`) `0.12.1` compatibility.

---

### [v1.0.0](/docs/ide/extensions/jetbrains "View JetBrains extension docs")

August 20, 2026

### Initial Agent Client Protocol (ACP) server release with multi-method authentication, model and mode selectors, MCP tool streaming, and Gemini Enterprise policy controls

Introduces the Google Antigravity Agent Client Protocol (ACP) server (`antigravity-acp`) for Xcode, JetBrains IDEs, Zed, and custom ACP clients, with multi-method authentication, configurable model and session mode selectors, rich tool and permission streaming, and Gemini Enterprise administrator policy controls.

**Improvements:**

*   Added Agent Client Protocol (`acp 0.11.0`) server support (`antigravity-acp`, **Google Antigravity**) for Xcode, JetBrains IDEs, Zed, and custom ACP clients, with multi-method authentication (`oauth-personal`, `oauth-business` for Gemini Enterprise, `gemini-api-key`, and `vertex-ai` / `agent-platform`), Hjson `settings.json` configuration (`auth.type`, `gcp.project`, `gcp.location`) with persistent `auth.type` selection, OS keychain OAuth credential storage on macOS with `0600` file fallback, and in-app `logout` / `/logout` command support.
*   Added model and session mode (`default`, `auto_edit`, `yolo`) selection via ACP `configOptions` (`model` and `mode` selectors on `session/new`, `session/load`, `session/resume`, and `session/set_config_option`), with Gemini 3.7 Flash (`gemini-3.7-flash-high` default, `medium`, and `low`), Gemini 3.6 Flash, Gemini 3.5 Flash, and Gemini 3.1 Pro support and automatic session rebuilds across authentication-method switches.
*   Added rich tool-call execution and permission streaming (`session/request_permission` with workspace-scoped `Allow Always` caching, reconciled single-row permission and execution updates, structured file diffs and affected locations, `run_command` exit codes and combined output, and inline base64 image previews for `generate_image`) alongside Model Context Protocol (MCP) server loading from `<GEMINI_HOME>/config/mcp_config.json`, workspace skill (`~/.gemini/config/skills`) and `@file` reference resolution, and lifecycle hooks (`hooks.json`).
*   Added Gemini Enterprise administrator policy enforcement (terminal command auto-execution policy, outside-workspace file-access `DENY` / `ALWAYS_ASK` / `NOT_ENFORCED` policy, custom MCP server enablement and `mcpAllowlist` filtering, and an administrator-gated `chrome_devtools` browser subagent with non-fatal `npx` preflight checks) plus interactive Workspace Trust verification before loading repository-local skills, hooks, or auto-approve modes.

**Fixes:**

*   Fixed session reliability and workspace hygiene by storing conversation artifacts under `<GEMINI_HOME>/antigravity-acp` instead of the user's project directory, expanding `~` in session `cwd` paths, automatically recovering sessions from closed local backend WebSocket connections, stripping stale thought signatures on session resume, removing the 60-second request timeout on long-running permission prompts, and sending `.json` attachments as `text/plain` on Gemini Enterprise.
*   Fixed duplicate or spurious permission prompts on file edits and `ask_question`, suppressed internal policy-denial text and MCP schema cache reads from streaming into assistant responses, and surfaced actionable error messages for MCP server initialization failures, missing `GEMINI_API_KEY` or Gemini Enterprise license setup, and quota exhaustion.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.5.0](/docs/ide/extensions/zed "View Zed extension docs")

Latest

November 10, 2026

### Multi-root workspace support, per-turn token breakdowns, expanded model options, and MCP tool and sign-in fixes

Introduces multi-root workspace support and per-turn token usage breakdowns, expands available model options, and resolves MCP tool attribution and Linux sign-in issues.

**Improvements:**

*   Multi-Root Workspace Support: Added support for secondary project folders in multi-root workspaces across file tools, project skills, and session hooks.
*   Per-Turn Token Breakdowns: Added end-of-turn token usage summaries covering input, output, thinking, and cached tokens.
*   Context Window Reporting: Enabled immediate context window capacity updates when starting a session or switching models and thinking levels.
*   Expanded Model Options: Expanded available model options across supported clients.

**Fixes:**

*   MCP Tool Attribution: Fixed MCP tool calls missing server and tool names in permission prompts, live streaming, and session history.
*   Linux Sign-In Reliability: Fixed an issue on Linux where opening the browser during sign-in or running terminal commands could fail.
*   IPv4 Environment Startup: Fixed an issue where the agent service failed to start in IPv4-only container and workstation environments.
*   Sign-In Error Clarity: Fixed an issue where sign-in error messages displayed blank details when no verification link was needed.
*   Session Cleanup Reliability: Fixed background subprocesses remaining open when session startup failed or disconnection was canceled.

---

### [v1.4.1](/docs/ide/extensions/zed "View Zed extension docs")

October 16, 2026

### Grouped Claude thinking-level variants, Android Studio third-party model support, and model availability filtering fixes

Groups multi-effort Claude model variants under the `thinking_level` selector, enables third-party models in Android Studio, and fixes model tier filtering and custom LLM gateway header merging.

**Improvements:**

*   Grouped multi-effort Claude model variants under the `thinking_level` session config picker so each model family appears as a single entry in the model selector.
*   Enabled non-Gemini third-party models in the model picker for Android Studio.

**Fixes:**

*   Fixed the model picker listing models marked disabled or unavailable for the user's subscription tier, which previously failed with `404` on prompt execution.
*   Fixed custom LLM gateway `customHeaders` merging case-insensitively across configuration tiers, dropping reserved transport headers, and preserving the server `User-Agent`.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v1.4.0](/docs/ide/extensions/zed "View Zed extension docs")

October 12, 2026

### Interactive /usage command, dedicated thinking-level picker, eager MCP tool loading, and custom system instructions

Introduces the `/usage` token and quota command, a dedicated `thinking_level` session config picker, dynamic enterprise LLM gateway model discovery, eager MCP tool loading, and custom system prompt instructions.

**Improvements:**

*   Added the `/usage` slash command to display cumulative session token usage (prompt, completion, thinking, and cached tokens) and remaining quota limits for Consumer OAuth and Gemini Enterprise accounts.
*   Added a dedicated `thinking_level` (`thought_level`) session config picker (`Low`, `Medium`, `High`, `Extra`, `Max`) that groups Gemini model variants by family and defers agent rebuilds until the next prompt turn so switching models or thinking levels responds instantaneously.
*   Added four-tier enterprise LLM gateway model catalog resolution (`models.list`, `models.listSource`, live `GET /v1beta/models` and `GET /v1/models` endpoint discovery, and built-in catalog fallback) with per-model context window size reporting.
*   Exposed user subscription tier metadata (`_meta.antigravity.tier` with `name`, `id`, and `upgradeUri`) in `authenticate`, `session/new`, `session/resume`, and `session/load` responses.
*   Added support for eager MCP tool loading (`_meta.antigravity.eagerMcpServers` and per-server `_meta.antigravity.forceAllToolsEager`) and configurable per-session MCP tool output size limits (`_meta.antigravity.mcpMaxOutputBytes`).
*   Added support for client-provided custom system instructions via `_meta.antigravity.systemPrompt.append` on `session/new`, `session/load`, and `session/resume`, preserved across model switches.

**Fixes:**

*   Fixed the Gemini Enterprise license auto-assign form showing the **Choose Region** selector before a valid Google Cloud project ID is entered.
*   Fixed the Windows ACP Server executable (`agy_acp_server.exe`) crashing at startup with a missing `steps_pb2` module import.

---

### [v1.3.0](/docs/ide/extensions/zed "View Zed extension docs")

September 29, 2026

### Enterprise LLM gateway routing, real-time token usage streaming, and third-party model support for Xcode, JetBrains, and Zed

Introduces enterprise custom LLM gateway routing with proxy and custom CA support, real-time context window usage streaming, and third-party model availability across Xcode, JetBrains IDEs, and Zed.

**Improvements:**

*   Added enterprise custom LLM gateway routing (`admin_settings.json` and `AGY_LLM_GATEWAY_*` environment overrides) with policy-enforced authentication selection, custom model catalog allowlists (`AGY_LLM_GATEWAY_MODELS`), outbound HTTP proxy (`AGY_LLM_GATEWAY_PROXY_URL`) and custom TLS CA certificate (`caCertPath`) support, and live session credential rotation on re-authenticate.
*   Added real-time context window token usage streaming (`usage_update` notifications reporting `used` tokens and model context window `size`) during step streaming and at the end of each prompt turn.
*   Enabled non-Gemini third-party models in the model picker for Xcode, JetBrains IDEs, and Zed when advertised by the backend.
*   Improved backend API execution error messages to strip internal RPC debug metadata and surface actionable account verification or appeal links when an account check is required.

**Fixes:**

*   Fixed the Gemini Enterprise browser subagent failing on outdated npm packages by pinning `chrome-devtools-mcp@>=1`, automatically retrying the prompt turn without browser tools if the MCP server fails to start, and separating unavailability notices from assistant replies.
*   Fixed local backend WebSocket connections failing when `HTTPS_PROXY` or `HTTP_PROXY` is set in the environment without `localhost` in `NO_PROXY`.

---

### [v1.2.1](/docs/ide/extensions/zed "View Zed extension docs")

September 23, 2026

### Intel macOS binary support, Gemini 3.8 Flash models, client gateway authentication, and per-session tool filtering

Introduces Intel macOS (`darwin-x86_64`) release binaries, Gemini 3.8 Flash model options, client `gateway` authentication, and per-session built-in tool filtering.

**Improvements:**

*   Added Intel macOS (`darwin-x86_64`) release binary support alongside Apple silicon (`darwin-arm64`), Linux, and Windows builds.
*   Added Gemini 3.8 Flash (`gemini-3.8-flash-high` default, `medium`, and `low`) to the Gemini API key and Agent Platform (Vertex AI) model catalog.
*   Added `gateway` authentication method support (`_meta.gateway` with `baseUrl` and custom `headers`) for ACP clients that advertise `clientCapabilities.auth._meta.gateway`.
*   Added support for filtering built-in agent tools per session via `_meta.agy.enabledTools` and `_meta.agy.disabledTools` on `session/new` and `session/load`.

**Fixes:**

*   Fixed the interactive `ask_question` tool being omitted from the model's tool declarations so the agent can present structured multiple-choice questions in the editor.

---

### [v1.2.0](/docs/ide/extensions/zed "View Zed extension docs")

September 16, 2026

### Gemini Enterprise source citations, grounded web search summaries, and license sign-in reliability fixes

Introduces source citation blocks and grounded `search_web` summaries on Gemini Enterprise, while streamlining license selection and sign-in error recovery.

**Improvements:**

*   Added source citation blocks (`Sources:`) at the end of assistant responses on Gemini Enterprise when generated output matches cited source repositories.
*   Improved `search_web` tool call completions and session replays to include the grounded search summary and numbered `Sources:` list in both `content` and `rawOutput`.
*   Improved Gemini Enterprise sign-in to pre-select and confirm the configured license on interactive browser login, reuse cached credentials silently on subsequent sessions, and fall back to the interactive license picker when a configured project has no valid license.

**Fixes:**

*   Fixed `search_web` tool calls failing on Gemini Enterprise connections by routing searches through `enterprise_web_search`.
*   Fixed closing the browser tab during Gemini Enterprise license selection leaving the editor stuck in `Authenticating...` indefinitely.
*   Fixed changing model or session mode options after `/logout` returning a `resource_not_found` (`-32002`) error instead of `auth_required` (`-32000`) to reopen the sign-in picker.
*   Fixed the Gemini Enterprise license picker highlighting two license cards simultaneously when switching selections.

---

### [v1.1.2](/docs/ide/extensions/zed "View Zed extension docs")

September 3, 2026

### Automatic enterprise model fallback and compatibility fixes for Xcode MCP tool payloads and Gemini API key authentication

Introduces automatic session model fallback when enterprise-allowed models change and resolves MCP tool argument and Gemini API key authentication issues in Xcode.

**Improvements:**

*   Added automatic session model fallback and `config_option_update` client notifications when an enterprise-allowed or retired model is withdrawn mid-session or on session restore.

**Fixes:**

*   Fixed MCP tool call `rawInput` payloads to include tool arguments both flattened at the top level and nested under `arguments` for compatibility with Xcode and other ACP clients.
*   Fixed Gemini API key authentication in Xcode by reading client-supplied API keys from `_meta` during `authenticate` with environment variable (`GEMINI_API_KEY`) fallback.
*   Fixed selecting **Gemini API key** without `GEMINI_API_KEY` set failing silently by surfacing actionable setup instructions in the editor authentication prompt.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v1.1.1](/docs/ide/extensions/zed "View Zed extension docs")

September 2, 2026

### Enterprise terminal command sandboxing, Gemini Enterprise license picker refinements, and regional license routing fixes

Introduces enterprise terminal command sandboxing and refines the Gemini Enterprise license picker and regional endpoint routing.

**Improvements:**

*   Added enterprise terminal command sandboxing support (`sandbox_mode` and `PROCEED_IN_SANDBOX` auto-execution policy) on macOS Seatbelt, Windows, and Linux user namespaces, automatically falling back to interactive confirmation when OS sandboxing is unavailable.
*   Updated the Gemini Enterprise license picker to render licenses as radio-selectable cards with the first license pre-selected by default and a keyboard-accessible **Next** confirmation button.

**Fixes:**

*   Fixed the **Continue** button on the Gemini Enterprise license auto-assign form remaining enabled when the Google Cloud project input is empty, and improved responsive layout styling for narrow sidebar panes.
*   Fixed Gemini Enterprise session initialization failing with a false permission error for regional (`us` and `eu`) licenses by routing configuration and license self-assignment calls to the regional endpoint.
*   Fixed `/logout` recreating a deleted `settings.json` file or retaining stale in-memory project settings across subsequent sign-ins.

---

### [v1.1.0](/docs/ide/extensions/zed "View Zed extension docs")

August 31, 2026

### Interactive Gemini Enterprise license picker and self-assignment during OAuth sign-in, plus Agent Client Protocol 0.12.1 support

Introduces an interactive browser-based Gemini Enterprise license picker with self-assignment support during OAuth sign-in and updates the server to Agent Client Protocol (`acp`) `0.12.1`.

**Improvements:**

*   Added an interactive browser-based Gemini Enterprise license picker during OAuth sign-in that lists available subscriptions and persists the selected `gcp.project` and `gcp.location` to `settings.json`.
*   Added a project and region self-assignment screen (**Other License**) to the Gemini Enterprise license picker so users without a pre-assigned license can request one directly during sign-in.
*   Updated the server implementation for Agent Client Protocol (`acp`) `0.12.1` compatibility.

---

### [v1.0.0](/docs/ide/extensions/zed "View Zed extension docs")

August 20, 2026

### Initial Agent Client Protocol (ACP) server release with multi-method authentication, model and mode selectors, MCP tool streaming, and Gemini Enterprise policy controls

Introduces the Google Antigravity Agent Client Protocol (ACP) server (`antigravity-acp`) for Xcode, JetBrains IDEs, Zed, and custom ACP clients, with multi-method authentication, configurable model and session mode selectors, rich tool and permission streaming, and Gemini Enterprise administrator policy controls.

**Improvements:**

*   Added Agent Client Protocol (`acp 0.11.0`) server support (`antigravity-acp`, **Google Antigravity**) for Xcode, JetBrains IDEs, Zed, and custom ACP clients, with multi-method authentication (`oauth-personal`, `oauth-business` for Gemini Enterprise, `gemini-api-key`, and `vertex-ai` / `agent-platform`), Hjson `settings.json` configuration (`auth.type`, `gcp.project`, `gcp.location`) with persistent `auth.type` selection, OS keychain OAuth credential storage on macOS with `0600` file fallback, and in-app `logout` / `/logout` command support.
*   Added model and session mode (`default`, `auto_edit`, `yolo`) selection via ACP `configOptions` (`model` and `mode` selectors on `session/new`, `session/load`, `session/resume`, and `session/set_config_option`), with Gemini 3.7 Flash (`gemini-3.7-flash-high` default, `medium`, and `low`), Gemini 3.6 Flash, Gemini 3.5 Flash, and Gemini 3.1 Pro support and automatic session rebuilds across authentication-method switches.
*   Added rich tool-call execution and permission streaming (`session/request_permission` with workspace-scoped `Allow Always` caching, reconciled single-row permission and execution updates, structured file diffs and affected locations, `run_command` exit codes and combined output, and inline base64 image previews for `generate_image`) alongside Model Context Protocol (MCP) server loading from `<GEMINI_HOME>/config/mcp_config.json`, workspace skill (`~/.gemini/config/skills`) and `@file` reference resolution, and lifecycle hooks (`hooks.json`).
*   Added Gemini Enterprise administrator policy enforcement (terminal command auto-execution policy, outside-workspace file-access `DENY` / `ALWAYS_ASK` / `NOT_ENFORCED` policy, custom MCP server enablement and `mcpAllowlist` filtering, and an administrator-gated `chrome_devtools` browser subagent with non-fatal `npx` preflight checks) plus interactive Workspace Trust verification before loading repository-local skills, hooks, or auto-approve modes.

**Fixes:**

*   Fixed session reliability and workspace hygiene by storing conversation artifacts under `<GEMINI_HOME>/antigravity-acp` instead of the user's project directory, expanding `~` in session `cwd` paths, automatically recovering sessions from closed local backend WebSocket connections, stripping stale thought signatures on session resume, removing the 60-second request timeout on long-running permission prompts, and sending `.json` attachments as `text/plain` on Gemini Enterprise.
*   Fixed duplicate or spurious permission prompts on file edits and `ask_question`, suppressed internal policy-denial text and MCP schema cache reads from streaming into assistant responses, and surfaced actionable error messages for MCP server initialization failures, missing `GEMINI_API_KEY` or Gemini Enterprise license setup, and quota exhaustion.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.5.0](/docs/ide/extensions/xcode "View Xcode extension docs")

Latest

November 10, 2026

### Multi-root workspace support, per-turn token breakdowns, expanded model options, and MCP tool and sign-in fixes

Introduces multi-root workspace support and per-turn token usage breakdowns, expands available model options, and resolves MCP tool attribution and Linux sign-in issues.

**Improvements:**

*   Multi-Root Workspace Support: Added support for secondary project folders in multi-root workspaces across file tools, project skills, and session hooks.
*   Per-Turn Token Breakdowns: Added end-of-turn token usage summaries covering input, output, thinking, and cached tokens.
*   Context Window Reporting: Enabled immediate context window capacity updates when starting a session or switching models and thinking levels.
*   Expanded Model Options: Expanded available model options across supported clients.

**Fixes:**

*   MCP Tool Attribution: Fixed MCP tool calls missing server and tool names in permission prompts, live streaming, and session history.
*   Linux Sign-In Reliability: Fixed an issue on Linux where opening the browser during sign-in or running terminal commands could fail.
*   IPv4 Environment Startup: Fixed an issue where the agent service failed to start in IPv4-only container and workstation environments.
*   Sign-In Error Clarity: Fixed an issue where sign-in error messages displayed blank details when no verification link was needed.
*   Session Cleanup Reliability: Fixed background subprocesses remaining open when session startup failed or disconnection was canceled.

---

### [v1.4.1](/docs/ide/extensions/xcode "View Xcode extension docs")

October 16, 2026

### Grouped Claude thinking-level variants, Android Studio third-party model support, and model availability filtering fixes

Groups multi-effort Claude model variants under the `thinking_level` selector, enables third-party models in Android Studio, and fixes model tier filtering and custom LLM gateway header merging.

**Improvements:**

*   Grouped multi-effort Claude model variants under the `thinking_level` session config picker so each model family appears as a single entry in the model selector.
*   Enabled non-Gemini third-party models in the model picker for Android Studio.

**Fixes:**

*   Fixed the model picker listing models marked disabled or unavailable for the user's subscription tier, which previously failed with `404` on prompt execution.
*   Fixed custom LLM gateway `customHeaders` merging case-insensitively across configuration tiers, dropping reserved transport headers, and preserving the server `User-Agent`.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v1.4.0](/docs/ide/extensions/xcode "View Xcode extension docs")

October 12, 2026

### Interactive /usage command, dedicated thinking-level picker, eager MCP tool loading, and custom system instructions

Introduces the `/usage` token and quota command, a dedicated `thinking_level` session config picker, dynamic enterprise LLM gateway model discovery, eager MCP tool loading, and custom system prompt instructions.

**Improvements:**

*   Added the `/usage` slash command to display cumulative session token usage (prompt, completion, thinking, and cached tokens) and remaining quota limits for Consumer OAuth and Gemini Enterprise accounts.
*   Added a dedicated `thinking_level` (`thought_level`) session config picker (`Low`, `Medium`, `High`, `Extra`, `Max`) that groups Gemini model variants by family and defers agent rebuilds until the next prompt turn so switching models or thinking levels responds instantaneously.
*   Added four-tier enterprise LLM gateway model catalog resolution (`models.list`, `models.listSource`, live `GET /v1beta/models` and `GET /v1/models` endpoint discovery, and built-in catalog fallback) with per-model context window size reporting.
*   Exposed user subscription tier metadata (`_meta.antigravity.tier` with `name`, `id`, and `upgradeUri`) in `authenticate`, `session/new`, `session/resume`, and `session/load` responses.
*   Added support for eager MCP tool loading (`_meta.antigravity.eagerMcpServers` and per-server `_meta.antigravity.forceAllToolsEager`) and configurable per-session MCP tool output size limits (`_meta.antigravity.mcpMaxOutputBytes`).
*   Added support for client-provided custom system instructions via `_meta.antigravity.systemPrompt.append` on `session/new`, `session/load`, and `session/resume`, preserved across model switches.

**Fixes:**

*   Fixed the Gemini Enterprise license auto-assign form showing the **Choose Region** selector before a valid Google Cloud project ID is entered.
*   Fixed the Windows ACP Server executable (`agy_acp_server.exe`) crashing at startup with a missing `steps_pb2` module import.

---

### [v1.3.0](/docs/ide/extensions/xcode "View Xcode extension docs")

September 29, 2026

### Enterprise LLM gateway routing, real-time token usage streaming, and third-party model support for Xcode, JetBrains, and Zed

Introduces enterprise custom LLM gateway routing with proxy and custom CA support, real-time context window usage streaming, and third-party model availability across Xcode, JetBrains IDEs, and Zed.

**Improvements:**

*   Added enterprise custom LLM gateway routing (`admin_settings.json` and `AGY_LLM_GATEWAY_*` environment overrides) with policy-enforced authentication selection, custom model catalog allowlists (`AGY_LLM_GATEWAY_MODELS`), outbound HTTP proxy (`AGY_LLM_GATEWAY_PROXY_URL`) and custom TLS CA certificate (`caCertPath`) support, and live session credential rotation on re-authenticate.
*   Added real-time context window token usage streaming (`usage_update` notifications reporting `used` tokens and model context window `size`) during step streaming and at the end of each prompt turn.
*   Enabled non-Gemini third-party models in the model picker for Xcode, JetBrains IDEs, and Zed when advertised by the backend.
*   Improved backend API execution error messages to strip internal RPC debug metadata and surface actionable account verification or appeal links when an account check is required.

**Fixes:**

*   Fixed the Gemini Enterprise browser subagent failing on outdated npm packages by pinning `chrome-devtools-mcp@>=1`, automatically retrying the prompt turn without browser tools if the MCP server fails to start, and separating unavailability notices from assistant replies.
*   Fixed local backend WebSocket connections failing when `HTTPS_PROXY` or `HTTP_PROXY` is set in the environment without `localhost` in `NO_PROXY`.

---

### [v1.2.1](/docs/ide/extensions/xcode "View Xcode extension docs")

September 23, 2026

### Intel macOS binary support, Gemini 3.8 Flash models, client gateway authentication, and per-session tool filtering

Introduces Intel macOS (`darwin-x86_64`) release binaries, Gemini 3.8 Flash model options, client `gateway` authentication, and per-session built-in tool filtering.

**Improvements:**

*   Added Intel macOS (`darwin-x86_64`) release binary support alongside Apple silicon (`darwin-arm64`), Linux, and Windows builds.
*   Added Gemini 3.8 Flash (`gemini-3.8-flash-high` default, `medium`, and `low`) to the Gemini API key and Agent Platform (Vertex AI) model catalog.
*   Added `gateway` authentication method support (`_meta.gateway` with `baseUrl` and custom `headers`) for ACP clients that advertise `clientCapabilities.auth._meta.gateway`.
*   Added support for filtering built-in agent tools per session via `_meta.agy.enabledTools` and `_meta.agy.disabledTools` on `session/new` and `session/load`.

**Fixes:**

*   Fixed the interactive `ask_question` tool being omitted from the model's tool declarations so the agent can present structured multiple-choice questions in the editor.

---

### [v1.2.0](/docs/ide/extensions/xcode "View Xcode extension docs")

September 16, 2026

### Gemini Enterprise source citations, grounded web search summaries, and license sign-in reliability fixes

Introduces source citation blocks and grounded `search_web` summaries on Gemini Enterprise, while streamlining license selection and sign-in error recovery.

**Improvements:**

*   Added source citation blocks (`Sources:`) at the end of assistant responses on Gemini Enterprise when generated output matches cited source repositories.
*   Improved `search_web` tool call completions and session replays to include the grounded search summary and numbered `Sources:` list in both `content` and `rawOutput`.
*   Improved Gemini Enterprise sign-in to pre-select and confirm the configured license on interactive browser login, reuse cached credentials silently on subsequent sessions, and fall back to the interactive license picker when a configured project has no valid license.

**Fixes:**

*   Fixed `search_web` tool calls failing on Gemini Enterprise connections by routing searches through `enterprise_web_search`.
*   Fixed closing the browser tab during Gemini Enterprise license selection leaving the editor stuck in `Authenticating...` indefinitely.
*   Fixed changing model or session mode options after `/logout` returning a `resource_not_found` (`-32002`) error instead of `auth_required` (`-32000`) to reopen the sign-in picker.
*   Fixed the Gemini Enterprise license picker highlighting two license cards simultaneously when switching selections.

---

### [v1.1.2](/docs/ide/extensions/xcode "View Xcode extension docs")

September 3, 2026

### Automatic enterprise model fallback and compatibility fixes for Xcode MCP tool payloads and Gemini API key authentication

Introduces automatic session model fallback when enterprise-allowed models change and resolves MCP tool argument and Gemini API key authentication issues in Xcode.

**Improvements:**

*   Added automatic session model fallback and `config_option_update` client notifications when an enterprise-allowed or retired model is withdrawn mid-session or on session restore.

**Fixes:**

*   Fixed MCP tool call `rawInput` payloads to include tool arguments both flattened at the top level and nested under `arguments` for compatibility with Xcode and other ACP clients.
*   Fixed Gemini API key authentication in Xcode by reading client-supplied API keys from `_meta` during `authenticate` with environment variable (`GEMINI_API_KEY`) fallback.
*   Fixed selecting **Gemini API key** without `GEMINI_API_KEY` set failing silently by surfacing actionable setup instructions in the editor authentication prompt.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v1.1.1](/docs/ide/extensions/xcode "View Xcode extension docs")

September 2, 2026

### Enterprise terminal command sandboxing, Gemini Enterprise license picker refinements, and regional license routing fixes

Introduces enterprise terminal command sandboxing and refines the Gemini Enterprise license picker and regional endpoint routing.

**Improvements:**

*   Added enterprise terminal command sandboxing support (`sandbox_mode` and `PROCEED_IN_SANDBOX` auto-execution policy) on macOS Seatbelt, Windows, and Linux user namespaces, automatically falling back to interactive confirmation when OS sandboxing is unavailable.
*   Updated the Gemini Enterprise license picker to render licenses as radio-selectable cards with the first license pre-selected by default and a keyboard-accessible **Next** confirmation button.

**Fixes:**

*   Fixed the **Continue** button on the Gemini Enterprise license auto-assign form remaining enabled when the Google Cloud project input is empty, and improved responsive layout styling for narrow sidebar panes.
*   Fixed Gemini Enterprise session initialization failing with a false permission error for regional (`us` and `eu`) licenses by routing configuration and license self-assignment calls to the regional endpoint.
*   Fixed `/logout` recreating a deleted `settings.json` file or retaining stale in-memory project settings across subsequent sign-ins.

---

### [v1.1.0](/docs/ide/extensions/xcode "View Xcode extension docs")

August 31, 2026

### Interactive Gemini Enterprise license picker and self-assignment during OAuth sign-in, plus Agent Client Protocol 0.12.1 support

Introduces an interactive browser-based Gemini Enterprise license picker with self-assignment support during OAuth sign-in and updates the server to Agent Client Protocol (`acp`) `0.12.1`.

**Improvements:**

*   Added an interactive browser-based Gemini Enterprise license picker during OAuth sign-in that lists available subscriptions and persists the selected `gcp.project` and `gcp.location` to `settings.json`.
*   Added a project and region self-assignment screen (**Other License**) to the Gemini Enterprise license picker so users without a pre-assigned license can request one directly during sign-in.
*   Updated the server implementation for Agent Client Protocol (`acp`) `0.12.1` compatibility.

---

### [v1.0.0](/docs/ide/extensions/xcode "View Xcode extension docs")

August 20, 2026

### Initial Agent Client Protocol (ACP) server release with multi-method authentication, model and mode selectors, MCP tool streaming, and Gemini Enterprise policy controls

Introduces the Google Antigravity Agent Client Protocol (ACP) server (`antigravity-acp`) for Xcode, JetBrains IDEs, Zed, and custom ACP clients, with multi-method authentication, configurable model and session mode selectors, rich tool and permission streaming, and Gemini Enterprise administrator policy controls.

**Improvements:**

*   Added Agent Client Protocol (`acp 0.11.0`) server support (`antigravity-acp`, **Google Antigravity**) for Xcode, JetBrains IDEs, Zed, and custom ACP clients, with multi-method authentication (`oauth-personal`, `oauth-business` for Gemini Enterprise, `gemini-api-key`, and `vertex-ai` / `agent-platform`), Hjson `settings.json` configuration (`auth.type`, `gcp.project`, `gcp.location`) with persistent `auth.type` selection, OS keychain OAuth credential storage on macOS with `0600` file fallback, and in-app `logout` / `/logout` command support.
*   Added model and session mode (`default`, `auto_edit`, `yolo`) selection via ACP `configOptions` (`model` and `mode` selectors on `session/new`, `session/load`, `session/resume`, and `session/set_config_option`), with Gemini 3.7 Flash (`gemini-3.7-flash-high` default, `medium`, and `low`), Gemini 3.6 Flash, Gemini 3.5 Flash, and Gemini 3.1 Pro support and automatic session rebuilds across authentication-method switches.
*   Added rich tool-call execution and permission streaming (`session/request_permission` with workspace-scoped `Allow Always` caching, reconciled single-row permission and execution updates, structured file diffs and affected locations, `run_command` exit codes and combined output, and inline base64 image previews for `generate_image`) alongside Model Context Protocol (MCP) server loading from `<GEMINI_HOME>/config/mcp_config.json`, workspace skill (`~/.gemini/config/skills`) and `@file` reference resolution, and lifecycle hooks (`hooks.json`).
*   Added Gemini Enterprise administrator policy enforcement (terminal command auto-execution policy, outside-workspace file-access `DENY` / `ALWAYS_ASK` / `NOT_ENFORCED` policy, custom MCP server enablement and `mcpAllowlist` filtering, and an administrator-gated `chrome_devtools` browser subagent with non-fatal `npx` preflight checks) plus interactive Workspace Trust verification before loading repository-local skills, hooks, or auto-approve modes.

**Fixes:**

*   Fixed session reliability and workspace hygiene by storing conversation artifacts under `<GEMINI_HOME>/antigravity-acp` instead of the user's project directory, expanding `~` in session `cwd` paths, automatically recovering sessions from closed local backend WebSocket connections, stripping stale thought signatures on session resume, removing the 60-second request timeout on long-running permission prompts, and sending `.json` attachments as `text/plain` on Gemini Enterprise.
*   Fixed duplicate or spurious permission prompts on file edits and `ask_question`, suppressed internal policy-denial text and MCP schema cache reads from streaming into assistant responses, and surfaced actionable error messages for MCP server initialization failures, missing `GEMINI_API_KEY` or Gemini Enterprise license setup, and quota exhaustion.

---

### [v1.2.0](/docs/ide/extensions/eclipse "View Eclipse extension docs")

Latest

November 19, 2026

### In-IDE issue reporting and retry actions, improved mid-session crash recovery, and sign-in flow reliability improvements

Introduces in-IDE issue reporting and recovery actions on error panels alongside reliability fixes for browser authentication and session stability.

**Improvements:**

*   In-IDE Feedback Reporting: Added direct issue reporting and retry actions to error views across chat, settings, and artifact panels.

**Fixes:**

*   Service Crash Recovery: Fixed an issue where unexpected service terminations were not detected and displayed across open tool views.
*   Sign-In Experience: Fixed an issue where completing sign-in prompted to launch an external desktop application instead of returning to the editor.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.1.0](/docs/ide/extensions/eclipse "View Eclipse extension docs")

November 10, 2026

### Terminal context in chat, changelog viewer menu, external link handling, and editor persistence fixes

Introduces terminal context referencing in chat conversations, external link navigation from extension views, a dedicated changelog viewer, and key stability fixes across theme switching and editor persistence.

**Improvements:**

*   Terminal Context: Added support for referencing terminal and console output in chat conversations.
*   Changelog Navigation: Added a View Changelog option to the Antigravity menu to view extension release notes.
*   External Link Handling: Added support for opening web links and email addresses from extension views in the system browser.

**Fixes:**

*   Theme Synchronization: Fixed an issue where switching themes did not reliably update across all open extension views.
*   Artifact Tab Restoration: Fixed an issue where open artifact tabs could restore as empty tabs following an unexpected restart.
*   Feedback Options: Fixed an issue where the feedback menu option was incorrectly displayed.
*   Addressed other minor user interface issues.

---

### [v1.0.0](/docs/ide/extensions/eclipse "View Eclipse extension docs")

October 27, 2026

### Initial release of Antigravity for Eclipse with agentic chat, side-by-side diff review, artifact previews, workspace trust, and theme synchronization.

Introduces Antigravity for Eclipse with an embedded agentic chat view, side-by-side compare editor diffs, interactive artifact previews, smart project import suggestions, workspace trust controls, and automatic Eclipse theme synchronization.

**Improvements:**

*   Added the Antigravity chat view, a top-level Antigravity menu, a main toolbar toggle button, and automatic first-launch view docking alongside the Eclipse editor area.
*   Added editor, Terminal, and Console context menu actions to send selected code or terminal output to Antigravity chat, along with automatic tracking of open editors and cursor selection.
*   Added cross-platform keyboard shortcuts and two-key chords to toggle Antigravity chat (`Ctrl+Alt+K` on Windows and Linux, `Cmd+Option+E` on macOS), focus the prompt input, send selections to chat, return focus to the active editor (`Escape` or `F12`), and accept or reject agent steps.
*   Added side-by-side Eclipse Compare editor diff review for agent file edits with Accept and Reject actions, divergence detection for unsaved editor buffers, and single-step undo via **Edit > Undo Antigravity Agent Edit**.
*   Added dedicated Eclipse editor tabs for previewing agent-generated artifacts (such as implementation plans and markdown reports) and managing Antigravity account settings and feedback.
*   Added automatic workspace synchronization across open Package Explorer and Project Explorer projects, in-place workspace switching, and smart import notifications when agent turns create new Maven, Gradle, or Eclipse projects.
*   Added workspace trust verification before starting the background agent or sharing project paths, with an untrusted-project banner, composer lock, **Window > Preferences > Google Antigravity** trust management, and synchronization with the Antigravity CLI trust store.
*   Added automatic theme and font synchronization between the Eclipse workbench (including Dark, Light, and OS system-default themes) and embedded Antigravity views.
*   Added automatic background download, checksum verification, and lifecycle management for the local Antigravity server, external browser sign-in handoff, and diagnostic setup views with copyable package commands when WebKitGTK or Edge WebView2 dependencies are missing.
*   Added the **Window > Preferences > Google Antigravity** page for configuring startup timeouts, automatic file opening, and account telemetry preferences, along with **Antigravity > View Third-Party Notices** and automatic Eclipse update site registration.

**Fixes:**

*   Fixed chat input caret navigation after sending selections to chat, `Shift+Enter` newline insertion on macOS and Linux, and two-step `Escape` focus return from the chat input to the active editor.
*   Fixed sign-in, sign-out, and preference updates in the Antigravity Settings tab so open chat and artifact views update immediately without reopening the view.
*   Fixed light-theme color mismatches when the Eclipse UI thread is busy during startup and prevented serif font fallback in the Antigravity view on macOS.
*   Fixed rejecting agent file edits so both open editor buffers and on-disk files revert cleanly without re-displaying resolved changes.
*   Fixed orphaned empty Settings tabs after unexpected IDE exits and ensured open Antigravity views and editors close cleanly when uninstalling the plugin.
*   Fixed sign-in card clipping and scrolling in narrow Eclipse side panes and prevented chat input height collapse when opening an untrusted project.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

## Antigravity SDK

### [v0.1.24](/download#antigravity-sdk "View release 0.1.24")

Latest

November 16, 2026

### Default model gemini-4-hydrogen, LiteRT vision and prefix caching, and cancellation cleanup.

Antigravity SDK v0.1.24 updates the default model to gemini-4-hydrogen and maps ThinkingLevel.EXTRA\_HIGH to xhigh, expands LiteRTAgentConfig with on-device vision support, multi-turn KV prefix caching, and thought-channel streaming, and strengthens runtime reliability with deterministic subprocess and transport cleanup on cancellation, structured LocalOpenAIConnection error and usage reporting, and multi-turn state isolation.

**Improvements:**

*   **Default Model (`gemini-4-hydrogen`) & `ThinkingLevel.EXTRA_HIGH` Mapping**: Updated the SDK default model (`DEFAULT_MODEL`) from `"gemini-3.8-flash"` to `"gemini-4-hydrogen"` and mapped `ThinkingLevel.EXTRA_HIGH` to `"xhigh"` across Gemini API, Vertex AI, and Interactions API surfaces (normalizing per-request `"extra_high"` overrides in `localharness`). Override the default anytime via `model` or `ModelTarget` on `LocalAgentConfig`.<pre><code>from google.antigravity import (
*   **On-Device Vision Support (`LiteRTAgentConfig`)**: Added automatic vision capability and hardware backend detection (`"gpu"` / `"cpu"`) via `litert_lm.ModelInfo` (with optional `vision_backend` override) and OpenAI-to-LiteRT multimodal image translation (`from_file`, `Image`) for vision-capable `.litertlm` checkpoints such as Gemma 4 26B (requires `litert-lm >= 0.19.1`).<pre><code>from google.antigravity import Agent, LiteRTAgentConfig, from\_file
*   **LiteRT Multi-Turn Prefix Caching**: Reuses the active `LiteRT-LM` conversation KV cache across sequential loopback turns when message prefixes and tool schemas match, prefilling only newly added prompts and tool responses.
*   **`LocalOpenAIConnection` Usage, Latency, and Retry Metadata**: Populates token usage (`Usage`) and latency metadata on streaming SSE chunks for OpenAI Chat Completions and Responses APIs, and parses HTTP `Retry-After` headers to support automatic retries on transient 429 and 5xx responses.
*   **Tool Media Return Values (`struct_converter`)**: Added support for returning SDK media primitives (`Image`, `Audio`, `Video`, `Document`) and Pydantic models directly from custom tools, serializing them as `Content` protos while summarizing inline binary media cleanly in JSON step content.
*   **Callable Tool Wrapping (`ToolRunner`)**: Preserved underlying function names, docstrings, and deferred stringified type hints (`from __future__ import annotations`) when wrapping `functools.partial` callables and callable class instances as tools.

**Fixes:**

*   **Reliable Subprocess and Transport Cleanup on Cancellation**: Session startup, cancellation via `asyncio.CancelledError`, and disconnection now reliably terminate and reap local runtime subprocesses and close stdio pipes and WebSocket or loopback transports without blocking on non-UTF-8 `stderr` or child file descriptors. Non-zero runtime exits during teardown now surface `AntigravityExecutionError` directly (resolving GitHub issue #279).<pre><code>import asyncio
*   **LiteRT Thought Channel Streaming**: Resolved an issue where model thought tokens were omitted from LiteRT responses by emitting the thought channel as `reasoning` and `reasoning_content` fields in streaming SSE deltas and synchronous payloads (GitHub issue #267).
*   **`LocalOpenAIConnection` Error Classification**: Non-200 HTTP responses now surface as `AntigravityConnectionError` (consistent with Gemini local connections) rather than generic execution errors, marking transient 429 and 5xx errors as retryable.
*   **`ToolCall.canonical_path` Path Traversal Normalization**: Wire path normalization now resolves `.` and `..` segments for `file://` URIs and plain paths so traversal paths cannot bypass prefix-based workspace checks in user hooks.
*   **Conversation Compaction Tracking**: `Conversation.compaction_indices` now records only root-level (`depth == 0`) `StepType.COMPACTION` steps once they reach `StepStatus.DONE`, ignoring in-progress `ACTIVE` updates and subagent compactions (`depth > 0`).
*   **Multi-Turn `ChatResponse` & `Conversation` State Isolation**: Isolated per-turn response state by snapshotting `structured_output()`, `usage_metadata`, and `stop_reason` on turn completion, scoping `Conversation.get_last_structured_output()` to root (`depth == 0`) steps of the current turn, re-raising stream errors on repeat `structured_output()` calls, and draining any active unconsumed `ChatResponse` before starting a new turn.
*   **Documentation & Examples**: Fixed the `types.AntigravityCancelledError` import in the cancellation guide, updated prioritized inference documentation to pass `GeminiAPIEndpoint` via `ModelTarget`, clarified default tool permissions (`confirm_run_command` gating `run_command`) in `README.md`, and updated Gemini documentation URLs to `aistudio.google.com`.

---

### [v0.1.23](/download#antigravity-sdk "View release 0.1.23")

October 26, 2026

### Programmatic workflow tool calls, multi-turn workflow agents, LiteRT conversation caching, and custom system instruction titles

Google Antigravity Python SDK v0.1.23 expands dynamic workflow orchestration with programmatic tool execution, reusable multi-turn workflow agents, and structured workflow input arguments, while adding multi-turn conversation caching for local LiteRT models and custom section titles for replacement system instructions. This release also improves OpenAPI/JSON Schema metadata preservation, deterministic tool path normalization, media home-directory expansion, and workflow JSON-RPC stream resilience.

**Improvements:**

*   **Programmatic Tool Execution, Multi-Turn Agents & Workflow Args (`beta.workflows`)**: Execute built-in and custom tools programmatically via `beta.workflows.call_tool`, run stateful multi-turn workflow agents with `WorkflowAgent` (`beta.workflows.agent`), and pass structured runtime inputs via `beta.workflows.args` and `agent.beta.run_workflow(..., args=...)`.
*   **Multi-Turn Conversation Caching (`LiteRTAgentConfig`)**: Enable multi-turn conversation caching and KV cache reuse in `LiteRTAgentConfig`'s local loopback server to reduce latency and resource overhead across consecutive model turns and tool calls.
*   **Custom System Instruction Section Titles (`CustomSystemInstructions`)**: Configure an optional `title` on `CustomSystemInstructions` to render custom prompt instructions under dedicated `<title>` XML tags rather than the generic `<System>` section.
*   **Tool Schemas**: Preserved literal metadata fields (`title`, `description`, `summary`, `format`, `pattern`) without altering type-like strings and added `read_only` (`readOnly`) and `write_only` (`writeOnly`) OpenAPI/JSON Schema keyword mappings.
*   **Tool Execution & Argument Normalization**: Stripped injected `ToolContext` parameters from public callable annotations in `ToolRunner`, cached callable signatures in `_coerce_args`, and normalized wire tool path arguments and `canonical_path` in a single deterministic pass.
*   **Tool Responses**: Serialized custom tool JSON responses without ASCII escaping (`ensure_ascii=False`) so non-ASCII UTF-8 text is delivered to the model unescaped.
*   **Media Loaders & MIME Validation**: Expanded user home directory (`~`) prefixes in `from_file` media loaders and normalized MIME type strings via case-insensitive, whitespace-trimmed validation.

**Fixes:**

*   **Workflow Execution & Validation**: Prevented `stderr` output from corrupting workflow JSON-RPC streams, rejected `print()` calls during `@beta.workflows.define` AST validation while preserving trailing expression nodes, generalized temporary workflow script materialization fallback across read-only workspace mounts, and fixed `ToolExecutionError` argument ordering in `Agent.run_workflow`.

---

### [v0.1.22](/download#antigravity-sdk "View release 0.1.22")

October 12, 2026

### Dynamic workflow orchestration, in-memory skill definitions, and configurable per-step output token limits

Google Antigravity Python SDK v0.1.22 introduces beta support for dynamic workflow orchestration, in-memory skill definitions, and configurable per-step output token limits for extended model decodes. This release also standardizes subagent invocation naming on `BuiltinTools.INVOKE_SUBAGENT` and provides fine-grained controls over MCP tool payload limits and eager tool registration.

**Improvements:**

*   **Dynamic Workflow Orchestration (`beta.workflows`)**: Author and execute multi-step agent workflows with typed workflow primitives (`phase`, `log`, `agent`, `parallel`, `pipeline`), the `@beta.workflows.define` decorator, and `agent.beta.run_workflow()`.
*   **In-Memory Skills (`InlineSkill`)**: Define and register in-memory skills directly on agent configurations using `InlineSkill`, eliminating the requirement for disk-based skill files.
*   **Configurable Output Token Limits (`GeminiModelOptions`)**: Configure per-step output generation limits via `max_output_tokens` in `GeminiModelOptions` to support long decodes exceeding 64k tokens.
*   **Canonical Subagent Tool Naming (`BuiltinTools.INVOKE_SUBAGENT`)**: Standardize subagent invocation around `BuiltinTools.INVOKE_SUBAGENT`, deprecating `BuiltinTools.START_SUBAGENT` while retaining automatic coercion and dictionary lookup compatibility.
*   **Configurable MCP Output Byte Limits (`CapabilitiesConfig`)**: Configure byte thresholds for Model Context Protocol (MCP) tool responses via `mcp_max_output_bytes` on `CapabilitiesConfig` to handle large payloads without truncation.
*   **Eager MCP Tool Loading (`force_all_tools_eager`)**: Opt out of lazy tool-search loading to force all tools from an MCP server into the model's eager tool list.
*   **Dynamic Workflows**: Added the `google.antigravity.beta.workflows` module with orchestration primitives (`phase`, `log`, `agent`, `parallel`, `pipeline`), `@beta.workflows.define` decorator, AST script extraction, and the `agent.beta.run_workflow` entry point.
*   **In-Memory Skills**: Exposed `InlineSkill` at the root package level and added the `inline_skills` parameter across `AgentConfig`, `LocalAgentConfig`, `LiteRTAgentConfig`, and `LocalOpenAIAgentConfig`. Passing both `skills_paths` and `inline_skills` simultaneously is validated and rejected.
*   **Subagent Model Configuration**: Added support for assigning dedicated model configurations to individual subagents via `SubagentConfig(model=...)`, enabling multi-tier or multi-provider agent swarms.
*   **SandboxStatus Type Export**: Added `SandboxStatus` to `google.antigravity` root exports and surfaced `is_sandboxed` across session contexts.
*   **UsageMetadata Reflected Subtraction**: Implemented `__rsub__` on `UsageMetadata` to support reverse subtraction against numeric zero values.
*   **Tool Lifecycle Call IDs**: Propagated `call_id` across tool hooks (`pre_tool_call`, `post_tool_call`) to correlate execution timing and telemetry traces.
*   **Workflow Tool Default**: `BuiltinTools.RUN_WORKFLOW` is now enabled by default across standard tool suites.
*   **Gemini Max Output Tokens**: Added `max_output_tokens` to `GeminiModelOptions`, allowing models to generate responses up to target token lengths.
*   **Subagent Invocation Tool Name**: Replaced `BuiltinTools.START_SUBAGENT` with `BuiltinTools.INVOKE_SUBAGENT` across tool definitions and documentation.
*   **MCP Lazy Loading Opt-Out**: Added `force_all_tools_eager` to MCP server configuration to disable lazy tool search and load all server tools immediately.
*   **MCP Output Byte Limit**: Added `mcp_max_output_bytes` to `CapabilitiesConfig` for customizable tool response payload limits.

**Fixes:**

*   **Skill Lookup Steps**: Server-side skill lookups were misclassified as `StepType.AGENT_ACTION` instead of `StepType.SKILL_LOOKUP` in trajectory parsing.
*   **ToolContext Type Detection**: Import aliases ending in `.ToolContext` (such as `import foo as ToolContext`) were incorrectly matched as tool context injections.

---

### [v0.1.21](/download#antigravity-sdk "View release 0.1.21")

October 5, 2026

### Experimental API isolation with @beta namespaces, declarative subagent skills configuration, and bulk hook registration

This release introduces experimental API isolation using the `@beta` decorator and `.beta` namespaces, granular skills configuration for subagents, and bulk hook registration during agent initialization. It also expands typing support for tool context annotations, refines `UsageMetadata` arithmetic operations, and resolves an issue where tool calls with empty string IDs were unintentionally deduplicated.

**Improvements:**

*   **Experimental API isolation with beta namespaces**: Introduces the `@beta` decorator and `google.antigravity.beta` module, enabling access to preview and experimental features on class and instance namespaces without polluting the stable API surface.
*   **Declarative subagent skills configuration**: Adds `skills_config` support to `SubagentConfig`, allowing developers to explicitly configure subagent skill inheritance, override skills, or isolate subagents from parent skills.
*   **Bulk hook registration**: Enables registering sequences of hooks at once during `Agent` session initialization and within `HookRunner`.
*   **Beta API decorator and namespace**: Added `@beta` and `BetaNamespace` support to expose preview classes, methods, and properties under dedicated `.beta` accessors and `google.antigravity.beta`.
*   **Subagent skills management**: Added `SubagentSkillsConfig`, `SubagentInheritSkillsConfig`, `SubagentNoneSkillsConfig`, and `SubagentOverrideSkillsConfig` to `SubagentConfig` for declarative control over subagent skills.
*   **Session hook collections**: Updated `HookRunner` and `Agent` session initialization to accept collections of hooks in addition to individual registrations.
*   **Qualified typing in tool annotations**: Expanded `ToolRunner` string annotation inspection to resolve qualified typing wrappers (`typing.Optional`, `typing.Union`, and `typing.Annotated`) when injecting `ToolContext`.
*   **UsageMetadata arithmetic**: Harmonized `UsageMetadata.__sub__` typing and zero-value identity behavior to align with `UsageMetadata.__add__`.
*   **Tool inspection**: Added `__repr__` to `ToolWithSchema` for clearer terminal output and debugging inspection.

**Fixes:**

*   **Tool call deduplication**: Fixed an issue in `Conversation.receive_chunks()` where tool calls with empty string IDs (`id=''`) were treated as duplicate IDs and dropped; they are now treated as absent IDs and yielded correctly.

---

### [v0.1.18](/download#antigravity-sdk "View release 0.1.18")

September 21, 2026

### Local model support with LiteRT and LocalOpenAI, standardized evaluation presets, and custom subagent models

This release announces official Antigravity SDK local model support with first-class `LiteRTAgentConfig` and `LocalOpenAIAgentConfig` configurations, introduces a standardized evaluation preset (`AgentConfig.eval()`) for core coding evaluations, enables custom subagent model overrides, turns on the `schedule` tool by default across standard tool groups, and pairs background task management with command execution.

**Improvements:**

*   **Antigravity SDK and local models support**: Official local model support is now ready to use with first-class `LiteRTAgentConfig` and `LocalOpenAIAgentConfig` configurations. Developers can execute on-device models with automated lightweight presets or integrate with local OpenAI-compatible endpoints.
*   **Standardized Evaluation Preset (`AgentConfig.eval()`)**: Adds a standardized, benchmark-ready preset that configures autonomous permissions, benchmark retry behavior, daemon execution in commands, and strips image generation and subagents to focus on core coding evaluations.
*   **Custom subagent models**: Allows developers to assign specific model targets to subagents independently of the root agent configuration.
*   **Built-in schedule tool**: Enables the `schedule` tool by default across standard tool groups, permitting agents and subagents to set timers and cron-based background jobs alongside task management.
*   **Automatic lightweight presets for LiteRT**: Instantiating `LiteRTAgentConfig` now automatically applies optimized lightweight presets—including reduced prompt overhead and synchronous context compaction—without requiring an explicit call to `.lightweight()`.
*   **Task management pairing**: Automatically enables the `manage_task` tool whenever `run_command` or `schedule` is active, allowing background task lifecycle management.
*   **LiteRT and local model examples**: Added getting-started guides and end-to-end examples demonstrating on-device execution with `LiteRTAgentConfig` (Gemma 4 26B) and OpenAI-compatible local endpoints using `LocalOpenAIAgentConfig`.
*   **Sandbox availability warning**: Added a session startup warning when `enable_sandbox=True` is requested on an environment or OS backend where sandbox isolation cannot be enforced.
*   **Extended JSON Schema normalization**: Added schema normalization support for OpenAPI and JSON Schema Draft 7 / 2020-12 keywords (such as `multipleOf`, `prefixItems`, and `dependentSchemas`) and prevented accidental mutation of uppercase sample values.
*   **Optimized ToolRunner coercion**: Improved type resolution for closure-scoped tools and forward-referenced `ToolContext` parameters, and introduced TypeAdapter caching to accelerate tool call execution.
*   **Top-Level `ServiceTier` Export**: Re-exported `ServiceTier` at the root package namespace for easier import parity.
*   **Excluded `ASK_QUESTION` from Default Tools**: Excluded `BuiltinTools.ASK_QUESTION` from `BuiltinTools.default()`. Default configurations run autonomously; agents in headless workflows will no longer attempt interactive user prompts. To re-enable interactive questions, explicitly pass `BuiltinTools.ASK_QUESTION` in `enabled_tools`.
*   **Single compaction threshold dial**: Simplified `CompactionConfig` to a single `token_threshold` property, deprecating legacy context token limits and interval dials. To configure context compaction, specify `CompactionConfig(token_threshold=...)`.

**Fixes:**

*   **Service tier ingestion**: Fixed an unhandled `ValueError` when connecting using gateways reporting unlisted backend service tiers (such as Vertex AI `PROVISIONED_THROUGHPUT`) by safely ignoring unknown tier values while preserving token counts.

**Patches:**

*   **Removed Deprecated `modified_arguments_json`**: Removed the legacy JSON string fallback in tool hook interception in favor of `modified_args`.

---

### [v0.1.17](/download#antigravity-sdk "View release 0.1.17")

September 14, 2026

### Conversation compaction controls, forward-looking budget scopes, and tool output token truncation

This release introduces first-class conversation compaction controls using `CompactionConfig`, delta and forward-looking budget scopes for session resumption, tool output token truncation limits, and expanded arithmetic operations on `UsageMetadata`. It also delivers OS-level terminal sandboxing examples and automated tool wrapper reflection preservation.

**Improvements:**

*   **Compaction configuration**: Adds `CompactionConfig` on `AgentConfig` to govern sliding-window conversation history compaction through an explicit token ceiling dial (`token_threshold`), deprecating `CapabilitiesConfig.compaction_threshold`.
*   **Forward-looking budget scope**: Adds `BudgetScope.FORWARD_LOOKING` to `BudgetConfig` to enforce model call and token budgets across newly resumed execution turns without counting previous historical usage.
*   **Tool output token truncation**: Exposes `tool_output_truncation_config` across agent configurations to cap token output volume initially for `run_command` executions in localharness.
*   **UsageMetadata arithmetic**: Supports standard Python arithmetic protocols on `UsageMetadata`, enabling scalar multiplications, scaling, and accumulating token counts using built-in `sum()`.
*   **Tool wrapper metadata preservation**: Preserves function signature, module name, annotations, and original callable references using `__wrapped__` when registering tools with `ToolWithSchema`.
*   **Interactive REPL policy flattening**: Automatically flattens nested policy lists during interactive REPL upgrades so nested command authorization rules correctly upgrade to prompt the user.
*   **Terminal command sandboxing guide**: Added getting-started guide and references demonstrating OS-level command sandboxing using `RunCommandConfig(enable_sandbox=True)` paired with execution policies.

**Fixes:**

*   **Tool call deserialization**: Fixed dropped tool arguments during tool call handling when incoming payloads provide structured dictionary arguments rather than serialized JSON strings.
*   **Local step trajectory tracking**: Fixed missing provenance metadata by forwarding `trajectory_id` from incoming tool calls to local connection execution steps.
*   **Dynamic content proto resolution**: Fixed an `AttributeError` when importing `struct_converter` in external environments missing internal protobuf definitions by resolving descriptor types dynamically at runtime.

---

Model launch·September 2, 2026

### Gemini 3.8 Flash

Gemini 3.8 Flash builds on 3.7 Flash as an everyday model for agentic development, with thinking levels that trade reasoning depth for lower latency.

[ Read on the Antigravity blog](/blog/gemini-3-8-flash-in-google-antigravity)

---

### [v0.1.16](/download#antigravity-sdk "View release 0.1.16")

August 31, 2026

### Default Gemini 3.8 Flash model upgrade, lightweight agent configuration, and Vertex AI Express mode

The 0.1.16 release updates the default model for new agents to `gemini-3.8-flash` for enhanced reasoning capabilities, introduces a `.lightweight()` method on agent configs for small and local models, adds Vertex AI Express mode with API keys, and expands tool runner support for callable classes and dataclass functors.

**Improvements:**

*   **Default model update to Gemini 3.8 Flash**: The default model for new agents and configurations has been updated to `gemini-3.8-flash`, delivering higher reasoning quality and stronger task performance. Developers can override this default by specifying `model` in their configuration:
*   **Optimized lightweight agent configuration**: New `.lightweight()` method on agent configurations (including `LocalAgentConfig` and `LiteRTAgentConfig`) applies preset optimizations for smaller, local-running models by configuring minimal tool sets, minimal prompting, and disabling background subagents:
*   **Vertex AI Express Mode (API key support)**: Developers can now connect to Vertex AI using Express mode by providing an API key directly on `LocalAgentConfig(vertex=True, api_key="...")`, simplifying authentication without needing full GCP project/location ADC setup:
*   **Support for callable class and dataclass tools**: The SDK's `ToolRunner` now inspects and executes tools defined as callable class instances (functors) and dataclass methods, enhancing flexibility for custom tool implementations:
*   **OS sandbox opt-in for commands**: Added an `enable_sandbox` field to `RunCommandConfig` to allow developers to execute terminal commands within an OS-level sandbox environment:
*   **Tool invocation argument flexibility**: `ToolWithSchema` and public callable proxies now accept both positional (`*args`) and keyword arguments (`**kwargs`), matching standard Python function calling conventions.
*   **Support for `genai.Content` Media**: Introduced a structconverter to support media blocks from `genai.Content` objects within the SDK, enabling richer multimodal interactions.
*   **MCP dependency compatibility widening**: The SDK now supports both `mcp>=1.0` and `mcp<3.0` dependencies.

**Fixes:**

*   **Stop hook integration**: Agents now support the `StopHook` lifecycle hook, triggered when an agent's execution is externally stopped, enabling custom cleanup and resource logging actions:
*   **Interactive example agent behavior**: Fixed interactive SDK examples (`interactive_cli.py`, `human_in_the_loop.py`) to consistently configure `AgentBehavior.INTERACTIVE`.
*   **Tool runner stdio MCP environment**: Resolved an issue in exported SDK examples where `stdio` MCP servers failed by ensuring child processes use `sys.executable` within the active virtual environment.

**Patches:**

*   **Step token usage deprecation**: Deprecated `Step.usage_metadata` in favor of consolidated turn-level (`ChatResponse.usage_metadata`) and session-level (`agent.conversation.total_usage`) reporting.

---

### [v0.1.15](/download#antigravity-sdk "View release 0.1.15")

August 25, 2026

### Subagent-scoped custom tools, context compaction lifecycle hooks, and universal JSON schema normalization

The 0.1.15 release introduces subagent-exclusive tool scoping to reduce context overhead, adds an `on_compaction` lifecycle hook for observing context checkpointing, expands platform compatibility with Alpine Linux musl wheels, resolves workspace path normalization and custom Vertex endpoint routing, and adds universal JSON Schema normalization for custom Python tools when targeting local OpenAI-compatible LLM endpoints.

**Improvements:**

*   **Subagent-scoped custom tools**: Custom tools can now be registered directly on subagents without requiring registration on the root agent, strictly isolating them to the subagent's context and reducing root context tokens.
*   **Context compaction lifecycle hook**: Improved support for the `on_compaction` lifecycle hook to accurately capture compaction events and summaries when long-running conversations trigger checkpointing.
*   **Custom base URL and secure Vertex proxy support**: `VertexEndpoint` now supports routing requests to custom `base_url` reverse proxies or enterprise gateways without leaking ambient Google Cloud Application Default Credentials (ADC) OAuth tokens or conflicting with project/location configurations.
*   **Universal JSON Schema normalization for custom tools**: Custom Python tools now produce standard OpenAPI / JSON Schema compliant parameter definitions with lowercase types and camelCase combiners, eliminating schema errors when connecting to local OpenAI-compatible engines such as Ollama, LM Studio, or vLLM.
*   **`from_bytes` Helper Export**: Exported the `from_bytes` helper in top-level `google.antigravity` alongside `from_file` for creating binary and multimodal content payloads.
*   **PEP 656 musllinux wheel support**: Added `musllinux_1_1` wheel platform tags for x86\_64 and aarch64 architectures, enabling direct installation using pip on Alpine Linux containers.
*   **Isolated harness environment configuration**: Added per-connection environment dictionary resolution for `ANTIGRAVITY_HARNESS_PATH`, avoiding mutation of global `os.environ`.
*   **Tool call metadata preservation**: Preserved `id`, `step_id`, and `server_name` metadata across all `ToolResult` executions, including batch calls, errors, and unknown tools.
*   **Relative workspace path normalization**: `LocalAgentConfig(workspaces=...)` now resolves relative directory paths and tilde (`~`) expansions against the current working directory (`os.getcwd()`).

**Fixes:**

*   **Local OpenAI tool schema validation**: Fixed HTTP 400 "Invalid discriminator value" errors on local OpenAI endpoints by canonicalizing tool parameter schemas to standard JSON Schema.
*   **Vertex custom gateway token leaks**: Fixed host GCP OAuth bearer token leakage and environment variable collisions when using custom `base_url` endpoints with `VertexEndpoint`.
*   **Subagent custom tool routing**: Fixed tool dispatch failures when subagents defined tools not registered on the root agent.
*   **`UsageMetadata` Service Tier Loss**: Fixed `UsageMetadata.__sub__` dropping the `service_tier` field when calculating per-turn usage deltas.
*   **WebSocket deprecation warnings**: Resolved `DeprecationWarning` exceptions when reading WebSocket close codes across varying websockets library versions.
*   **OpenTelemetry optional dependency guard**: Fixed test collection failures on minimal environments lacking `opentelemetry.sdk`.

**Patches:**

*   **Deprecated `TriggerDelivery` Removal**: Removed the unused `TriggerDelivery` enum from `types.py`.

---

### [v0.1.14](/download#antigravity-sdk "View release 0.1.14")

August 21, 2026

### Workspace path resolution against current working directory, compaction event deduplication, and Vertex auth overrides

Resolves relative workspace paths against the current working directory, prevents duplicate compaction hook dispatches and compaction index inflation, and adds support for Vertex AI gateway authentication overrides.

**Improvements:**

*   **Vertex endpoint authentication overrides**: Enhanced `VertexEndpoint` to support custom authentication headers and token overrides when routing inference requests through API gateways or proxy servers.

**Fixes:**

*   **Workspace path resolution**: Fixed relative workspace paths in `LocalAgentConfig(workspaces=[...])` incorrectly resolving against `app_data_dir` instead of the process working directory.
*   **Compaction hook deduplication**: Fixed `on_compaction` hook dispatching multiple times per compaction event and resolved over-counting in `compaction_indices` by adding terminal state deduplication.

---

### [v0.1.13](/download#antigravity-sdk "View release 0.1.13")

August 18, 2026

### Pre-tool argument modification, synchronous lifecycle hooks, RunCommandConfig timeouts, and step correlation IDs

The 0.1.13 release introduces pre-tool argument modification capabilities in lifecycle hooks, adds native support for synchronous hook functions, and establishes structured command execution configuration with configurable execution timeouts. It also improves tool execution observability with step correlation IDs and enhances connection resilience during client disconnects.

**Improvements:**

*   **Pre-tool hook argument modification**: Pre-tool lifecycle hooks can now sanitize, transform, or override tool input arguments before tool execution begins.
*   **Synchronous hook function support**: Lifecycle hook decorators now accept standard synchronous functions alongside asynchronous coroutines without raising runtime await errors.
*   **Structured command execution configuration**: Command execution settings are now consolidated under `RunCommandConfig`, introducing configurable timeouts that default to 10 minutes (600 seconds) alongside daemon execution controls.
*   **Tool lifecycle step correlation**: `ToolResult` and `ToolExecutionError` event payloads now include `step_id`, enabling end-to-end tracking and correlation of tool invocations across trajectory steps.
*   **VS Code debugging configuration**: Updated `setup_vscode_debugging.sh` to target the canonical `getting_started/hello_world` starter example and explicitly configure Gemini Developer API defaults.

**Fixes:**

*   **Synchronous hook decorator execution**: Fixed a runtime `TypeError` when decorating synchronous functions with `@pre_turn`, `@post_tool_call`, and other lifecycle hooks by verifying awaitability before awaiting hook responses.
*   **LiteRT early client disconnects**: Suppressed unhandled `ConnectionResetError`, `ConnectionAbortedError`, and `BrokenPipeError` exceptions when clients disconnect early from local LiteRT server connections.

---

Model launch·August 13, 2026

### Gemini 3.7 Flash

Gemini 3.7 Flash plans multi-step work and tool calls more carefully than 3.6 Flash, with gains in first-pass code accuracy and web development.

[ Read on the Antigravity blog](/blog/gemini-3-7-flash-in-google-antigravity)

---

### [v0.1.12](/download#antigravity-sdk "View release 0.1.12")

August 13, 2026

### Fix proto deserialization regression for ActionGenerateImage output paths

The 0.1.12 release fixes a client-side proto deserialization regression in image generation result handling.

**Fixes:**

*   **ActionGenerateImage proto skew**: Resolved client-side deserialization errors where the bundled binary emitted `ActionGenerateImage.output_path` while the shipped Python proto lacked the corresponding field, ensuring robust protobuf parsing across image generation steps.

---

### [v0.1.11](/download#antigravity-sdk "View release 0.1.11")

August 11, 2026

### Default Gemini 3.7 Flash upgrade, session budget limits, Vertex AI Express Mode, and autonomous behavior modes

The 0.1.11 release updates the default model to `gemini-3.7-flash`, introduces session-level budget enforcement and turn termination stop reasons, Vertex AI Express Mode authentication, and an autonomous agent behavior setting. It also expands tool hook metadata, resolves string annotation coercion for postponed evaluation, and improves MCP server and subagent stability.

**Improvements:**

*   **Default model upgrade to Gemini 3.7 Flash**: Upgraded the default inference model to `gemini-3.7-flash`.
*   **Session budget enforcement and stop reasons**: Added `BudgetConfig` to define session-level usage limits (total tokens, turns, and cost) and `StopReason` enum (`BUDGET_EXCEEDED`, `TURN_LIMIT`, `USER_CANCELLED`, etc.) to inspect turn termination causes.
*   **Vertex AI Express Mode support**: Added native support for Express Mode authentication using `VertexEndpoint(api_key=...)` and `LocalAgentConfig(vertex=true, api_key=...)`, simplifying headless and non-GCP deployments.
*   **Autonomous agent behavior mode**: Control the agent's behavior with `AgentBehavior`. By default the SDK now has an `AgentBehavior.AUTONOMOUS` mode (previously `AgentBehavior.INTERACTIVE`) to streamline scripting, background, and headless interaction modes. Override by setting `CapabilitiesConfig(agent_behavior=AgentBehavior.INTERACTIVE)`.
*   **Multi-interface hook registration**: Enabled single-instance registration across multiple hook interfaces (`PreToolHook`, `PostToolHook`, `PreTurnHook`), allowing for cross-functional instrumentation without duplicate invocations.
*   **PreToolArgs metadata**: Exposed `trajectory_id` and `step_index` on tool hook payloads for chat thread context tracing.

**Fixes:**

*   **ToolRunner string annotation coercion**: When using `from __future__ import annotations`, tool argument coercion failed on stringified types; resolved by resolving type annotations using `typing.get_type_hints` before type adaptation.
*   **MCP server example port binding**: Ephemeral port race conditions in test and example server startup were resolved by binding directly to port 0.
*   **Subagent deadlock prevention**: Handled subagent fatal errors in the localagent executor to prevent deadlocks when subagents terminate abnormally.
*   **Empty input validation**: Added input validation to prevent SDK unresponsiveness on empty or whitespace-only prompts.

---

### [v0.1.10](/download#antigravity-sdk "View release 0.1.10")

August 4, 2026

### Prioritized inference tiers, real-time token usage streaming, and context-aware hook decorators

The 0.1.10 release introduces support for Gemini Prioritized Inference service tiers, real-time token usage event streaming, stateful context-aware hook decorators, and explicit tool call correlation IDs across hook callbacks. It also standardizes default system instruction merging behavior, fixes WebSocket compaction events, and expands local Gemma model documentation.

**Improvements:**

*   **Gemini prioritized inference service tier**: Configure agents to utilize Gemini Prioritized Inference service tiers for high-priority model execution with automated graceful fallback.
*   **Tool call ID correlation in lifecycle hooks**: Inspect `call_id` attributes on tool executions, errors, and hooks to correlate multi-step tool invocations across lifecycle callbacks.
*   **Context-aware hook decorators**: Decorate hook handlers (`@hooks.pre_turn`, `@hooks.post_tool_call`, etc.) that optionally accept `HookContext` as a parameter to maintain state and share data across lifecycle callbacks.
*   **ActionCompaction event emission and hook**: Track context window compaction notifications over WebSockets and intercept them using `@hooks.on_compaction`.
*   **Standardized system instructions strategy**: Plain string instructions default to appending to built-in instructions. To override and completely replace built-in instructions, pass `CustomSystemInstructions`.
*   **Live token usage reporting**: Introduced real-time `UsageUpdate` event streaming so token usage accumulates live during agent execution rather than delaying updates until state transitions.
*   **Interactive CLI spinner**: Updated CLI interactive loop spinner to list all active tool names when running concurrent tool calls (for example, `Running tools 'tool_a', 'tool_b'`).
*   **Module re-exports**: Re-exported `ReadUrlContentResult` and `SearchWebResult` in `connections.local` for uniform tool result access.
*   **Local Gemma model documentation**: Added guides and tutorials for running agents locally with Gemma models using LiteRT and OpenAI-compatible endpoints.
*   **LiteRT token output limit**: Increased `max_output_tokens` default in LiteRT local server configuration from 8,192 to 16,384 tokens to prevent truncation during complex reasoning and generation tasks.

**Fixes:**

*   **ActionCompaction event emission**: Fixed issue where compaction notifications were suppressed in external SDK releases, causing `@hooks.on_compaction` handlers and `conversation.compaction_indices` tracking to fail; compaction events now emit properly over WebSockets.
*   **MCP test server startup**: Fixed a race condition where the HTTP port was exposed before uvicorn server startup completed, which previously caused intermittent `ConnectionRefusedError` failures during test initialization.

---

### [v0.1.9](/download#antigravity-sdk "View release 0.1.9")

July 27, 2026

### Model-call retry/backoff configuration, LiteRT warm-up scaling, and tool execution error handling

Release 0.1.9 of the Google Antigravity Python SDK adds model-call retry/backoff configuration, improves tool registration for custom functions, adds missing `BuiltinTools` exports, fixes user audio payload processing, and adds connection `DebugConfig` support along with `ToolExecutionError` handling.

**Improvements:**

*   **Model-call retry and backoff configuration**: Exposes configurable retry and backoff parameters in `LocalAgentConfig` for model calls.
*   **LiteRT warm-up timeout scaling**: Dynamically scales LiteRT engine warm-up timeouts based on context size and synchronizes warm-up cleanup.
*   **Improved tool registration**: Enhances automatic tool registration and docstring parsing for custom Python functions.
*   **BuiltinTools typing exports**: Exports `BuiltinTools` at top-level package and typing boundaries for subagent tool configuration.
*   **Connection DebugConfig**: Adds base `DebugConfig` options for enhanced connection debugging and logging.

**Fixes:**

*   **Audio payload processing**: Fixes processing for user audio payloads in interactive agent sessions.
*   **ToolExecutionError handling**: Introduces `ToolExecutionError` to SDK error types for explicit tool failure handling.

---

Model launch·July 21, 2026

### Gemini 3.6 Flash

Gemini 3.6 Flash improves coding, knowledge work, and multimodal tasks over 3.5 Flash while using up to 17% fewer tokens at a lower cost per token.

[ Read on the Antigravity blog](/blog/gemini-3-6-flash-in-google-antigravity)

---

### [v0.1.8](/download#antigravity-sdk "View release 0.1.8")

July 21, 2026

### Gemini 3.6 Flash default model, custom subagent instructions, and Pydantic argument coercion

Release 0.1.8 of the Google Antigravity Python SDK updates the default text model to Gemini 3.6 Flash, adds support for custom subagent instructions, and implements automatic Pydantic argument coercion for tool calls. It also brings defensive prompt sanitization, configurable tool retries, and comprehensive stability improvements for local agent execution.

**Improvements:**

*   **Default model upgrade to Gemini 3.6 Flash**: Upgrades the default generative text model in the Python SDK to `gemini-3.6-flash`.
*   **Pydantic TypeAdapter tool argument coercion**: Automatically coerces stringified numbers, booleans, and nested models returned by LLMs into strict Python types declared in tool signatures.
*   **Custom subagent instructions**: Adds capability to specify custom system instructions and allowlisted tool configurations for spawned subagents in multi-agent workflows.
*   **Prompt sanitization**: Strips null bytes (`\x00`) and non-printable control characters (`DEL`, `BEL`, `C1`) from incoming user prompts at the wire boundary to prevent HTTP 400 errors and terminal corruption.
*   **Configurable tool retries**: Add `RetryConfig` definitions in local configuration to allow fine-tuned model and output retry policies.
*   **Operating system telemetry**: Populate client OS and version information in telemetry headers to improve diagnostic tracking.
*   **Native usage accumulation**: Enable native addition (`+` and `+=`) operations on `UsageMetadata` instances.

**Fixes:**

*   **Large tool output handling**: Dynamic output truncation and removal of WebSocket frame limits to resolve connection termination on large tool responses.
*   **Subagent idle synchronization**: Fix race conditions where multiple idle states could cause `receive_steps()` to hang indefinitely.
*   **Custom tool policy enforcement**: Ensure custom tools properly trigger pre-tool policy checks and cleanly report denials.
*   **Media MIME type inference**: Raise `ValueError` instead of Pydantic validation failures when media MIME types cannot be inferred from file extensions.
*   **LiteRT log noise**: Suppress verbose C++ LiteRT engine diagnostic output by default.
*   **Policy copy idempotency**: Prevent duplicate workspace policy prepending during deep copies of `BaseLocalAgentConfig`.
*   **Type safety**: Enforce typed `types.Step` arguments in `OnCompactionHook`.

---

### [v0.1.7](/download#antigravity-sdk "View release 0.1.7")

July 14, 2026

### Multi-threaded state handling, subprocess isolation, extra high thinking, and local model MCP

Release 0.1.7 of the Google Antigravity Python SDK expands end-user control over agent execution environments, strengthens concurrency safety for stateful tools, and introduces deeper reasoning capabilities. Key highlights include atomic multi-threaded state handling for tools and hooks, customizable subprocess environment variable isolation, support for an "extra\_high" thinking severity level, and full Model Context Protocol (MCP) and subagent support across local model backends. This release also resolves interactive console prompt clobbering and improves socket discovery under containerized setups.

**Improvements:**

*   **Multi-threaded hook and tool state handling**: Developers can now safely read and mutate shared context variables across multi-threaded tools (`asyncio.to_thread` or `ThreadPoolExecutor`) using atomic updates and thread locking:
*   **Custom subprocess environment variables**: Developers can now pass custom environment variables directly to isolated agent instances using `LocalAgentConfig`, avoiding pollution of the global parent environment:
*   **Extra high thinking severity support**: Developers can now configure an `"extra_high"` thinking severity level for complex reasoning tasks without needing to specify or override the model name:
*   **MCP and subagent support for local models (LiteRT and OpenAI)**: Developers using local Gemma (`LiteRTAgentConfig`) or local OpenAI-compatible endpoints (`LocalOpenAIAgentConfig`, such as Ollama or LM Studio) can now directly configure subagents and register Model Context Protocol (MCP) servers, enabling full local multi-agent and MCP tool workflows.
*   **Environment hydration**: Hydrates GCP/Vertex parameters (project, location, routing) dynamically from standard GOOGLE\_CLOUD environment variables when not explicitly passed during LocalAgentConfig initialization.
*   **Default image generation model optimization**: Updated the default image generation model (`DEFAULT_IMAGE_GENERATION_MODEL`) to `"gemini-3.1-flash-lite-image"`. Previous default image models often took too long to run on average during standard agent execution loops; this lightweight model ensures dependable, high-speed image generation by default while remaining fully replaceable using explicit model configuration if higher fidelity is required.
*   **Local WebSocket connections**: Retries socket connections by resolving to both "localhost" and "127.0.0.1", ensuring dependable harness discovery under containerized setups.
*   **Tool runner public asyncness**: Preserves original asynchronous and synchronous execution interfaces of tools when accessed using ToolRunner.get\_public\_callable.
*   **Config inheritance and gaps**: Cleaned up redundant base overrides in LocalAgentConfig and corrected Pydantic validation failures arising from None initialization variables.

**Fixes:**

*   **Interactive console spinner clobbering**: Fixed a bug in `run_interactive_loop` where background spinner animation frames (`⠼ Reasoning...`) continuously clobbered user confirmation prompts (`async_input` and `ASK_USER` policy checks) every 80ms. The active spinner is now explicitly cleared (`\r\033[K`) and paused when an interactive input prompt opens, keeping confirmation lines readable and resuming the spinner smoothly after input is submitted.
*   **Duplicate tool call events**: Fixed client rendering issues by filtering out custom tool events from StepUpdate payloads to prevent duplicate event dispatches.
*   **SDK idle transitions**: Corrected premature agent shutdown situations by properly checking and clearing idling flags once a TrajectoryStateUpdate signals transition to running.
*   **LiteRT connection engine**: Rectified local engine initialization bugs, including a missing protobuf import, a token constructor argument mismatch, and OpenAITool inheritance.
*   **Shutdown connection handshake**: Added extra execution buffer to local connections during agent shutdown, ensuring safe persistent state storage actions.

---

### [v0.1.6](/download#antigravity-sdk "View release 0.1.6")

July 9, 2026

### LiteRT model configurations, dynamic GCP environment hydration, and performance updates

This release expands local execution capabilities by broadening support for multimodal and web-connected tool workflows. Developers can now run Gemma models locally using LiteRT or integrate with local OpenAI-compatible APIs, natively return multimodal media from custom tools, and leverage a more robust, streamlined lifecycle hooks framework that is fully aligned with Model Context Protocol (MCP) workflows.

**Improvements:**

*   **Local model connectivity**: Introduced `LiteRTAgentConfig` and `LiteRTConnectionStrategy` for LiteRT-LM (supporting local Gemma execution), `LocalOpenAIAgentConfig` and `LocalOpenAIConnectionStrategy` for OpenAI-compatible APIs (supporting Ollama and LM Studio), and a background loopback HTTP translation server.
*   **Multimodal tool outputs**: Enabled custom tools to return media assets (`Image`, `Document`, `Audio`, `Video`) directly using a single tool response without needing separate follow-up turns (`supplemental_media`).
*   **Built-in web fetch tool**: Integrated the `read_url_content` tool end-to-end for fetching structured web content natively with the `ReadUrlContentResult` Pydantic model.
*   **MCP string prefix modernization**: Decoupled tool calls and safety policy engines from legacy `"mcp_"` string synthesis, resolving name mismatch issues by utilizing explicit `server_name` attributes in tool evaluation.

**Fixes:**

*   **Python 3.14 compatibility**: Resolved namespace class conflicts and typing normalization issues in `agent.py` and `public_api_test.py` under Python 3.14 deferred annotations evaluation.
*   **Vertex validation errors**: Cleared a misleading reference to API keys in `VertexEndpoint` validation error messages, limiting fields to project and location.
*   **OTel trace warnings**: Resolved detached `contextvars` warnings and set-status race conditions by removing `use_span` context managers from Turn/Session hooks and checking span recording readiness.
*   **Exception wrapping mapping**: Fixed `agent_middleware` integration check failures by making the example check for error message substrings instead of strict exception types.

---

### [v0.1.5](/download#antigravity-sdk "View release 0.1.5")

June 25, 2026

### Streaming tool calls, custom subagent delegates, and thread safety enhancements

This release introduces native OpenTelemetry tracing support, declarative subagent configurations, improved type safety, and critical robustness and compatibility updates.

**Improvements:**

*   **OpenTelemetry tracing support**: Integrates OpenTelemetry tracing into the SDK to translate session, turn, step, and tool lifecycle events into standard GenAI-compliant semantic spans for advanced monitoring and performance debugging, with custom task-safe active span propagation for tool execution.
*   **Declarative subagent configurations**: Added `SubagentConfig` and `SubagentCapabilities` in `types.py` to support constructing static subagents with declarative instructions and tools directly.
*   **Type safety in `AgentConfig`**: Type-annotated policies, hooks, and triggers parameters on `AgentConfig` and its subclasses to improve type safety and overall developer experience.
*   **Lifecycle hook routing**: Shifted core orchestration of `OnSessionStartHook`, turn-level hooks (`PRE_TURN` and `POST_TURN`), and `OnSessionEndHook` to the connection layer, implementing the Python-side `HookRouter` for event routing.
*   **Public API cleanup**: Hid internal validation methods on media and error classes by prefixing them with an underscore (`_validate_mime_type` and `_from_pydantic` on validation errors).

**Fixes:**

*   **Historical step absorption**: Ensured historical step absorption is properly drained during initialization to prevent persistence non-linearity issues in `Conversation`.
*   **Python 3.14 compatibility**: Resolved potential name shadowing in the `Conversation` class by renaming the top-level connection module import.

---

### [v0.1.4](/download#antigravity-sdk "View release 0.1.4")

June 18, 2026

### Async tool execution buffers, memory state persistence, and error handling improvements

This release introduces major architectural refactorings, public API standardizations, and key new capabilities centered on centralizing model configurations to natively support multi-model backends, exposing a new built-in Google Web Search capability, enabling environment variable passing for Model Context Protocol (MCP) servers, and simplifying the agent initialization flow by removing dynamic runtime registrations.

**Improvements:**

*   **Built-in web search tool**: Exposes the `SEARCH_WEB` tool directly within the SDK, enabling agents to leverage Google Search for grounded real-time information retrieval, complete with new developer examples (`web_tools.py`).
*   **MCP server environment variables**: Added support for configuring and passing custom environment variables to launched stdio servers using the new `env` field in `McpStdioServer`.
*   **Base URL and HTTP headers support**: Out-of-the-box support for setting custom base URLs and HTTP headers.
*   **Image generation aspect ratio**: Updated the SDK model config and wrapper to support specifying `aspect_ratio` within the image creation tool configuration.
*   **Centralized multi-model configuration**: Replaces legacy singular `gemini_config` options with a unified, repeated `models` collection on `AgentConfig` and `LocalAgentConfig` to support multi-model routing, fallback strategies, and automated selection helpers.
*   **Agent session lifecycle and API standardization**: Improves runtime safety by removing dynamic post-initialization hook and trigger registration in favor of session creation-time declarations.
*   **Top-level package exports**: Exposed core SDK constructs (including `Content`, `Image`, `Document`, `Audio`, `Video`, `from_file`, `BuiltinTools`, and `SystemInstructions`) directly under the `google.antigravity` root module for easier access.
*   **Hook base class exports**: Consolidated the base hooks implementation by exporting `DecideHook`, `InspectHook`, and `TransformHook` from the hooks package root.
*   **Top-level policy package**: Created a new top-level policy package to clean up hook and workspace path validation dependencies.
*   **Relocated trigger types**: Moved the `FileChange` model and `FileChangeKind` enum from `types.py` to the specialized triggers package.

---

### [v0.1.3](/download#antigravity-sdk "View release 0.1.3")

June 11, 2026

### Initial subagent orchestration and standard Google AI model targets

This release introduces per-server MCP timeout configurations and improves local connection error handling.

**Improvements:**

*   **Per-server MCP timeout**: Added configuration support to set custom timeouts (in seconds) for individual MCP servers (`BaseMcpServerConfig.timeout_seconds`).
*   **Terminal error propagation**: The local connection now propagates terminal trajectory errors from the `localharness` binary as structured `AntigravityExecutionError` exceptions in the Python SDK during step collection.

---

### [v0.1.2](/download#antigravity-sdk "View release 0.1.2")

June 4, 2026

### Google Antigravity SDK release 0.1.2 updates

This release adds Windows platform support, introduces programmatic turn-level stream cancellation, simplifies safety policy configurations for the Model Context Protocol (MCP), and removes the deprecated MCP SSE transport.

**Improvements:**

*   **Windows platform support**: Native compatibility added for Windows x86\_64 and ARM64 environments. Path and file URI resolution now correctly handles drive letters and directory separators under Windows.
*   **Programmatic turn-level cancellation**: Added programmatic stream cancellation using `ChatResponse.cancel()`. This programmatically aborts active generation turns directly from the client and raises `AntigravityCancelledError` (subclass of `asyncio.CancelledError`) to cleanly signal cancellation in the async flow (`examples/getting_started/cancellation.py`).
*   **Direct MCP safety policy configuration**: Overloaded `policy.allow`, `policy.deny`, and `policy.ask_user` to accept server configurations (`BaseMcpServerConfig`) directly instead of typing namespaced string paths. Policy evaluation follows a 9-level precedence model (Specific > Prefix Wildcard > Global Wildcard) with longest-match prefix validation to protect against collisions.

**Patches:**

*   **Deprecation of SSE transport**: Removed the legacy `McpSseServer` configuration and connection handlers in favor of standard Stdio and Streamable HTTP connection strategies.

---

### [v0.1.1](/download#antigravity-sdk "View release 0.1.1")

May 29, 2026

### Google Antigravity SDK release 0.1.1 updates

This release focuses on significant enhancements to the Model Context Protocol (MCP) integration, adds native Vertex AI authentication support, improves robustness with better error handling, and includes critical fixes for token usage tracking.

**Improvements:**

*   **MCP tool filtering and simplified policies**: Added support for `enabled_tools` (allowlist) and `disabled_tools` (denylist) in server configurations, and overloaded safety policy helpers (`policy.allow`, `policy.deny`, `policy.ask_user`) to accept the MCP server configuration object directly.
*   **Vertex AI authentication**: Integrated native support for Vertex AI authentication in the Python SDK.
*   **MCP tool prefixing and validation**: The SDK now automatically namespaces and prefixes MCP tools (`mcp_{server_name}_{tool_name}`) to prevent name collisions when connecting multiple MCP servers. The `name` field is now mandatory in MCP server configurations and validated as a proper Python identifier.
*   **Improved error handling**: The SDK now raises explicit, descriptive exceptions for terminal errors rather than failing silently.

**Fixes:**

*   **Structured output token tracking**: Fixed a bug where token `usage_metadata` was not correctly returned when structured output (`response.structured_output()`) was requested.
*   **Type checking warnings**: Fixed `pytype` warnings (including `wrong-keyword-args` in `LocalAgentConfig`) across several modules.

---

## Antigravity IDE

### [v2.9.0](/releases?tab=ide&version=2.9.0 "View release 2.9.0")

Latest

November 25, 2026

### Keybinding scheme selector, standardized shortcuts, voice dictation, file attachments, and inline diff fixes

This release adds a keybinding scheme selector in **Shortcuts** settings with standardized commands and shortcuts, microphone voice dictation in the Agent panel, and Explorer file attachment actions. It also resolves image download, inline diff, authentication, voice capture, and layout issues.

**Improvements:**

*   Keybinding Scheme Selector: Added a **Shortcuts** settings page with **VS Code Default** and **Antigravity (AGY) Style** schemes and a native shortcuts link.
*   Standardized Commands & Shortcuts: Added keyboard shortcuts for conversation search, settings, model selection, history navigation, and canceling generation under consistent command titles.
*   Voice Dictation Support: Added microphone capture support in the chat input for dictating prompts directly inside the Agent panel.
*   Context Menu Attachment: Added **Antigravity: Add to Antigravity Chat** to Explorer menus, editor tabs, and `Ctrl+L` / `Cmd+L` without a selection.
*   Proxy Certificate Fallback: Added fallback support for standard Node.js trusted certificate environment variables during sign-in and proxy connections.
*   Turn Navigation Shortcuts: Added keyboard shortcuts (`Ctrl+Alt+[` / `Ctrl+Alt+]` or `Cmd+Option+[` / `Cmd+Option+]`) to jump between conversation prompts.
*   Skill Pill Navigation: Updated skill pills so clicking a pill opens its definition file directly.

**Fixes:**

*   Chat File Drag-and-Drop: Fixed dragging and dropping local files, folders, and remote workspace items into chat.
*   Image & Diagram Downloads: Fixed downloading agent-generated images and diagrams from the chat preview modal.
*   Editor Find Shortcuts: Fixed `Alt+Enter` and `Option+Enter` shortcuts in the Find widget and terminal being intercepted during active chats.
*   Startup Connection Reliability: Fixed an issue where premature startup failure screens could appear while loading.
*   External File Reverts: Fixed inline diff reviews staying active and causing save conflicts after reverting files externally.
*   Background Inline Diffs: Fixed files with deletions opening as unsaved tabs when auto-opening edited files is disabled.
*   Auto-Open Edited Files: Fixed newly edited files not opening automatically when the auto-open files setting is enabled.
*   Integration Sign-In Links: Fixed authentication links for extensions and MCP servers failing to open in the system browser.
*   Subscription Selection Recovery: Fixed an issue where refreshing models could get stuck instead of reopening subscription selection.
*   Offline Sign-In Persistence: Fixed an issue where transient offline startups could sign out saved sessions.
*   Follow-Up Message Delivery: Fixed follow-up messages in new workspace conversations queuing instead of sending immediately.
*   Narrow Sidebar Layout: Fixed header controls, greeting text, and the chat input clipping in narrow sidebars.
*   Mention Menu Positioning: Fixed `@` and `/` suggestion menus clipping off-screen in top-docked new-conversation panels.
*   Question Input Drafts: Fixed custom text entered in single-select prompts clearing when switching between options.
*   Voice Permission Timeouts: Fixed voice capture freezing indefinitely when microphone permission prompts remain pending.
*   Voice Shortcut Focus: Fixed the voice dictation shortcut targeting the wrong input when comment boxes or side panes are open.
*   Screen Reader Accessibility: Fixed UI freezes on Markdown dividers and restored native link announcements for inline entities.
*   Addressed other minor user interface issues.

---

### [v2.8.0](/releases?tab=ide&version=2.8.0 "View release 2.8.0")

November 19, 2026

### Background update checks, instant startup, remote sign-in port forwarding, and Windows recovery fixes

This release adds recurring background update checks with instant backend startup, automatic port forwarding for remote sign-in, keyboard shortcuts to search within conversations, and custom certificate and proxy support during sign-in. It also fixes Windows logoff recovery loops, multi-window task notification routing, and unintended backend binary downgrades or re-downloads.

**Improvements:**

*   Increased the default backend startup readiness timeout from 30 to 60 seconds to improve startup reliability on Windows.
*   Added automatic port forwarding and authorization code fallback for sign-in across remote development environments.
*   Enabled immediate startup on installed backend binaries without blocking editor activation on release checks.
*   Added recurring background release checks and a notification prompt to restart when an update is ready.
*   Added keyboard shortcuts to search within conversations when the Agent panel is focused.
*   Added visually hidden semantic headings to conversation messages to improve turn-by-turn navigation for screen readers.
*   Added support for custom root certificate authorities and proxy configurations during sign-in.

**Fixes:**

*   Fixed background recovery loops attempting doomed restarts during Windows desktop logoff or system shutdown.
*   Fixed an issue where opening multiple editor windows on shared release channels could cause unintended backend binary downgrades.
*   Fixed an issue where transient recovery timeouts could wipe local metadata and trigger unnecessary binary re-downloads.
*   Fixed task completion notifications on Windows focusing the incorrect window across multi-window workspaces.
*   Addressed other minor user interface issues.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

### [v2.7.0](/releases?tab=ide&version=2.7.0 "View release 2.7.0")

November 12, 2026

### Clickable terminal context pills, quick-access menus, clearer diff review commands, and multi-window sign-in sync

Terminal selections now become clickable context pills in the Agent panel, new menus put Antigravity actions one click away, and diff review commands now say which changes they apply to. This release also fixes several diff review, Auto Save, and sign-in issues.

**Improvements:**

*   Added clickable terminal context pills: send a terminal selection or output to the chat (`Ctrl+L` on Windows and Linux, `Cmd+L` on macOS), see a snippet preview in the composer, and click the pill to jump back to the terminal it came from.
*   Added quick-access menus for Antigravity actions in the status bar, in the editor right-click menu, and in the Agent panel title bar (**New Conversation**, **Provide Feedback**, and **More Actions...**).
*   Renamed diff review commands to show what they apply to (**Focused Change**, **Current File**, or **All Files**) and hid commands that don't apply to the current editor.

**Fixes:**

*   Fixed diff review tracking when you queue a follow-up prompt while the agent is still editing files.
*   Fixed false "The content of the file is newer" save conflicts and stuck unsaved tab indicators when reviewing inline diffs with Auto Save or manual save.
*   Fixed inline diff reviews on new files stripping trailing newlines or changing `CRLF` line endings.
*   Fixed side-by-side diff reviews and the **Files With Changes** bar showing `+0 -0` for replaced lines.
*   Fixed signing in, signing out, or switching accounts in one window leaving other windows showing the old account until reload.
*   Fixed startup failures on Windows when the chosen port fell in a Hyper-V, WSL2, or system-reserved port range.

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v2.6.0](/releases?tab=ide&version=2.6.0 "View release 2.6.0")

October 26, 2026

### Gemini 4 Argon, Refreshed Agent Interface, and Inline Diff Shortcuts

Gemini 4 Argon is now available in the IDE, alongside a refreshed agent interface and architecture, keyboard shortcuts for inline diffs, inline editor comments, and faster multi-window startup.

**Improvements:**

*   Enabled Gemini 4 Argon in Antigravity IDE for eligible tiers, bringing Google's next-generation reasoning model directly into your development workflow.
*   Updated the agent interface and architecture powered by the built-in Antigravity extension, delivering faster startup, automatic background updates, and seamless feature parity.
*   Added keyboard shortcuts (`Alt+Enter` or `Option+Enter` to accept, `Alt+Shift+Enter` or `Option+Shift+Enter` to reject) to accept or reject focused inline diff changes.
*   Added inline code comments directly from the editor (`Ctrl+Alt+M` / `Cmd+Alt+M`) to queue feedback for your next prompt.
*   Added drag-and-drop support for files or screenshots directly onto the Agent panel.
*   Improved multi-window startup performance and reduced background network traffic.

**Fixes:**

*   Fixed file drops onto the chat panel failing or getting dropped on macOS and Linux.
*   Restored open conversations automatically by reconnecting if the background service is interrupted.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v2.5.5](/releases?tab=ide&version=2.5.5 "View release 2.5.5")

August 13, 2026

### Windows Media Attachments and Chat Responsiveness Improvements

Bug fixes addressing media attachment failures on Windows and improving message responsiveness when interacting with the agent.

**Fixes:**

*   Fixed an issue where the agent failed when attaching images or media files on Windows machines.
*   Improved responsiveness and reduced hanging issues when sending messages to the agent.

---

### [v2.5.2](/releases?tab=ide&version=2.5.2 "View release 2.5.2")

August 12, 2026

### Queued Messages, File Attachments, and Performance Improvements

Support for queued messages, plain text, PDF, and markdown file attachments, model thinking level selector, and major conversation performance improvements.

**Improvements:**

*   Improved the ask questions panel: clearer option selection, and continue now only activates once you've answered the current question.
*   Added support for queued messages, including settings to configure execution behavior, a "Send Now" option, and an improved input card layout.
*   Added support for attaching and rendering plain text (.txt), pdf (.pdf) and markdown (.md) files in conversations.
*   Added a new built-in Antigravity Guide skill to provide helpful guidance when users ask about Antigravity.
*   Improved the model selector dropdown to choose thinking levels per-model (Low, Medium, High).
*   Updated icons for built-in slash commands and redesigned mentions/slash commands menu alignment in the chat input box.

**Fixes:**

*   Opening long conversations is now dramatically faster.
*   Reduced typing lag while the agent streams responses.

---

### [v2.1.1](/releases?tab=ide&version=2.1.1 "View release 2.1.1")

June 22, 2026

### Model quota screen and agent security fixes

New model quota screen, agent permission and security fixes, and MCP stability improvements

**Improvements:**

*   Quota screen redesign: clearer, unambiguous view into “used” versus “remaining” credits in the Models tab of the Settings screen.

**Fixes:**

*   Fixed Agent Permission Issue: Fixed the bug where changes to the agent security mode were not persisted.
*   Improved MCP server stability: increased resilience to unresponsive MCP servers and improved browser agent self-troubleshooting abilities when using the Chrome DevTools MCP server.
*   MCP server schema compatibility: the mcp\_config.json schema now accepts url in addition to serverUrl as a field.
*   New entries in the sensitive paths list: .vscode and .cache are now recognized as sensitive paths that require explicit user confirmation before the agent can access them in strict mode.

---

### [v2.0.4](/releases?tab=ide&version=2.0.4 "View release 2.0.4")

June 2, 2026

### Enterprise Authentication Fix

Bug fixes

**Fixes:**

*   Fixed the blank screen issue for Enterprise account authentication.

---

### [v2.0.3](/releases?tab=ide&version=2.0.3 "View release 2.0.3")

May 21, 2026

### Migration flow from Antigravity 1.0

Added a migration flow that allows users to import customizations from Antigravity 1.0.

**Improvements:**

*   Added a migration flow that allows users to import settings, extensions, and keybindings from Antigravity 1.0.

---

### [v2.0.2](/releases?tab=ide&version=2.0.2 "View release 2.0.2")

May 21, 2026

### Fix installation location

Fixed installation location when installed using Antigravity 1.0.

**Fixes:**

*   Fixed installation location when installed using Antigravity 1.0.

---

Model launch·May 19, 2026

### Gemini 3.5 Flash

Gemini 3.5 Flash launched at Google I/O 2026 as the default Gemini Flash model in Antigravity, built for agentic coding and long-horizon tasks.

[ Read on the Antigravity blog](/blog/gemini-3-5-flash-in-google-antigravity)

---

### [v2.0.1](/releases?tab=ide&version=2.0.1 "View release 2.0.1")

May 19, 2026

### First Release

The first release of the Antigravity IDE.

**Improvements:**

*   First release of the Antigravity IDE.

---

### [v1.23.2](/releases?tab=ide&version=1.23.2 "View release 1.23.2")

April 16, 2026

### Bug Fixes

Fixed bug that prevented MCP servers from loading and bug that prevented accessing workspace-specific settings.

**Fixes:**

*   Fixed bug that prevented MCP servers from loading
*   Fixed bug that prevented accessing workspace-specific settings

---

### [v1.22.2](/releases?tab=ide&version=1.22.2 "View release 1.22.2")

April 7, 2026

### Agent Permissions

New unified [permissions system](/docs/cli/permissions) to control agent actions.

**Improvements:**

*   New agent permissions system accessible in settings.

---

### [v1.21.9](/releases?tab=ide&version=1.21.9 "View release 1.21.9")

March 30, 2026

### Onboarding Fix

Fixed bug that prevented new users from completing onboarding.

**Fixes:**

*   Fixed bug that prevented new users from completing onboarding.

---

### [v1.21.6](/releases?tab=ide&version=1.21.6 "View release 1.21.6")

March 25, 2026

### Linux Sandboxing and MCP Improvements

Linux support for sandboxing, improved MCP authentication, and deprecations in Manager.

**Improvements:**

*   Linux support for sandboxing
*   Simplified, condensed chat UI
*   Added support for reading rules from AGENTS.md in addition to GEMINI.md
*   One-click chat archival
*   Improved sidebar design

**Fixes:**

*   Improved MCP authentication
*   Various layout and UX improvements in the agent manager

**Patches:**

*   Deprecate follow along mode in Manager
*   Deprecate playground feature in Manager

---

### [v1.20.6](/releases?tab=ide&version=1.20.6 "View release 1.20.6")

March 17, 2026

### Fix for customizations creation

Fix for customizations creation.

**Fixes:**

*   Fixed an issue where rules and workflows could not be created.

---

### [v1.20.5](/releases?tab=ide&version=1.20.5 "View release 1.20.5")

March 9, 2026

### Stability and UI improvements

Stability and UI improvements.

**Improvements:**

*   Added support for reading rules from AGENTS.md in addition to GEMINI.md.
*   Deprecated the Auto-continue setting, which is now enabled by default.
*   Improved conversation load times, especially for long conversations.

**Fixes:**

*   Fixed color contrast in Agent Manager terminals.
*   Fixed an issue with cleaning up old SSH server instances.
*   Fixed a bug in token accounting that could cause conversations to prematurely reach the maximum token limit.

**Patches:**

*   Removed Command support.

---

Model launch·February 26, 2026

### Nano Banana 2

The agent's image generation tool now uses Nano Banana 2 to create UI mockups, images for web pages and apps, and system or architecture diagrams.

[ Read on the Google blog](https://blog.google/innovation-and-ai/technology/ai/nano-banana-2/)

---

### [v1.19.6](/releases?tab=ide&version=1.19.6 "View release 1.19.6")

February 26, 2026

### Account Remediation Pathway

Introduced a formal remediation process for accounts suspended due to Terms of Service violations. See our [official announcement](https://x.com/antigravity/status/2027435365275967591).

**Improvements:**

*   Account remediation UI for suspended users.

---

### [v1.19.5](/releases?tab=ide&version=1.19.5 "View release 1.19.5")

February 26, 2026

### Browser Fix

Stability and UI improvements.

**Fixes:**

*   Fixed an issue from 1.19.4 that prevented the browser from launching.

---

### [v1.19.4](/releases?tab=ide&version=1.19.4 "View release 1.19.4")

February 25, 2026

### Stability and UI Improvements

Stability and UI improvements.

**Improvements:**

*   Allow users to include screenshots in feedback reports.
*   Nano Banana Pro 2 availability.

---

### [v1.18.4](/releases?tab=ide&version=1.18.4 "View release 1.18.4")

February 21, 2026

### Fix for Windows Auto-updater

Bug fixes and stability improvements.

**Fixes:**

*   Fixed an issue where the Windows auto-updater fails to detect new releases. Manually install the latest update if you are on version 1.16.5 or 1.18.3.

---

Model launch·February 19, 2026

### Gemini 3.1 Pro

Gemini 3.1 Pro reasons more deeply about complex coding problems. It plans a complete architecture before it edits code and handles long-horizon tasks across whole codebases.

[ Read on the Antigravity blog](/blog/gemini-3-1-pro-in-google-antigravity)

---

### [v1.18.3](/releases?tab=ide&version=1.18.3 "View release 1.18.3")

February 19, 2026

### Settings, Artifacts, and Stability

New settings screens for models and terminal integration, artifact download support, and various stability and UI fixes across platforms.

**Improvements:**

*   Gemini 3.1 Pro availability.
*   Added Models screen to settings, providing more visibility into quota usage.
*   Added a setting to enable or disable terminal integration.
*   Support for downloading artifacts from the chat UI.
*   Up/down arrow key navigation for input box history.
*   Improved UI responsiveness for chat interactions, including creating conversations, sending messages, and reverting changes.

**Fixes:**

*   Resolved an issue where external plugins could fail to load on macOS due to signing problems.
*   Fixed certain artifact files not being recognized as artifacts and missing the 'Proceed' button in the chat UI on Windows.
*   Fixed an issue where reverting could occasionally delete files edited by the agent.

---

### [v1.16.5](/releases?tab=ide&version=1.16.5 "View release 1.16.5")

February 3, 2026

### Bug Fixes

Various bug fixes and performance improvements.

**Improvements:**

*   Speed up population of @-mention search results in the Agent Manager

**Patches:**

*   Renamed Secure Mode to strict mode

---

### [v1.15.8](/releases?tab=ide&version=1.15.8 "View release 1.15.8")

January 24, 2026

### Performance Improvements

Performance improvements for long conversations.

**Patches:**

*   Fixes a bug with long conversations with the agent that caused performance issues.

---

### [v1.15.6](/releases?tab=ide&version=1.15.6 "View release 1.15.6")

January 23, 2026

### Terminal Sandboxing

MacOS users can now execute agent terminal commands within [a sandbox](/docs/cli/sandbox) to prevent damage to files outside the workspace.

**Improvements:**

*   Terminal commands can now be executed within a sandbox for MacOS users.

---

### [v1.14.2](/releases?tab=ide&version=1.14.2 "View release 1.14.2")

January 13, 2026

### Agent Skills

Introducing agent skills to Antigravity for enhanced customizability, alongside tab model updates and new conversation settings.

**Improvements:**

*   Agent Skills now available in Antigravity
*   Updated tab model architecture.
*   New Settings to allow disabling conversation history and knowledge.

**Fixes:**

*   Resolved transparency issues across various UI components.
*   Corrected overactive jump-to-bottom and autoscroll behavior in the chat client.

---

### [v1.13.3](/releases?tab=ide&version=1.13.3 "View release 1.13.3")

December 19, 2025

### Google Workspace Support

Higher, more frequently refreshed rate limits for Google Workspace AI Ultra for Business subscribers.

**Improvements:**

*   Higher, more frequently refreshed rate limits for Google Workspace AI Ultra for Business subscribers.

---

### [v1.12.4](/releases?tab=ide&version=1.12.4 "View release 1.12.4")

December 17, 2025

### Gemini 3 Flash

Support for Gemini 3 Flash in Antigravity.

**Improvements:**

*   Support for Gemini 3 Flash.
*   Native audio support for the agent.
*   Performance improvements for Agent Manager and for long conversations in editor windows.

**Patches:**

*   Switched default browser use model to Gemini 3 Flash.

---

### [v1.11.17](/releases?tab=ide&version=1.11.17 "View release 1.11.17")

December 8, 2025

### Secure Mode and Security Fixes

Adding the [secure mode](/docs/cli/permissions) option, which enforces certain settings to prevent the agent from autonomously running targeted exploits and requires human review for all agent actions. Various security fixes.

**Improvements:**

*   Secure mode option.

**Fixes:**

*   Various security fixes.

---

### [v1.11.14](/releases?tab=ide&version=1.11.14 "View release 1.11.14")

December 4, 2025

### Google One Support

Higher, more frequently refreshed rate limits for Google AI Pro and Ultra subscribers.

**Improvements:**

*   Google One integration.

---

### [v1.11.9](/releases?tab=ide&version=1.11.9 "View release 1.11.9")

November 26, 2025

### Stability and Bug Fixes

Bug fixes in the authentication flow.

**Improvements:**

*   Added better error states for onboarding users during authentication flow.

---

### [v1.11.5](/releases?tab=ide&version=1.11.5 "View release 1.11.5")

November 20, 2025

### Nano Banana Pro

With Nano Banana Pro, our agents have gotten even better at generating UI mockups, system diagrams, or relevant embeddable assets, all grounded in your existing codebase and knowledge.

**Improvements:**

*   Nano Banana Pro (incrementally rolling out)

**Fixes:**

*   Agent can now create scratch directories if no workspaces are open.

**Patches:**

*   Fixed an issue with the telemetry settings toggle on the settings page.

---

### [v1.11.3](/releases?tab=ide&version=1.11.3 "View release 1.11.3")

November 18, 2025

### Launch Day Feedback

Fast hotfixes to address day one issues.

**Fixes:**

*   Support for individuals with non-Latin alphabetic characters in their names.

**Patches:**

*   Messaging to distinguish particular users hitting their user quota limit from all users hitting the global capacity limits.

---

### [v1.11.2](/releases?tab=ide&version=1.11.2 "View release 1.11.2")

November 18, 2025

### Google Antigravity

The original launch of Google Antigravity, with a fully-featured AI-powered IDE, new Agent Manager view, an integrated experience with Chrome, broad variety of rich Artifacts, user feedback flows, knowledge management, and much more. The vision for what development looks like in an agent-first paradigm.

**Improvements:**

*   Google Antigravity

---
