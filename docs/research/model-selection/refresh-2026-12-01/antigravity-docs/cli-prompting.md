<!-- source: https://antigravity.google/docs/cli/prompting.md · scraped 2026-12-01 -->
# Prompting and interaction

Available on: Antigravity CLI

Master primary interaction patterns, multiline composition workflows, session interruption controls, and terminal media pasting.

## The prompt box

Antigravity CLI features a sticky prompt panel positioned at the bottom of your terminal screen. This panel handles standard user entries, multiline scripts, and direct media pasting.

```text
───────────────────────────────────────────────────────────────────────────
> Describe your next engineering task here...
───────────────────────────────────────────────────────────────────────────
```

### Submitting prompts

To initiate an agent turn, type your instruction into the prompt panel and press Enter. The agent immediately analyzes your current directory workspace, reads required configurations, and begins formulating an execution plan.

### Interrupting active sessions

If the agent initiates an undesired task or loops during command execution, press Esc to immediately halt the session.

Note

**Universal escape**: The Esc key acts as a global escape hatch. Pressing Esc instantly cancels any active agent turn, closes overlay panels, and returns focus to a clean prompt box.

## Multiline composition

For complex directives, structured test scenarios, or multi-paragraph instructions, use the built-in multiline features.

### Shorthand newline insertions

You can insert newlines using any of the following shortcuts:

*   **Standard**: Press Shift + Enter or Ctrl + J to insert a clean newline within your active prompt window without submitting.
*   **macOS Terminal fallback**: If you’re using Apple Terminal (which doesn’t forward Shift + Enter by default), press Option + Enter. Ensure you check **Use Option as Meta key** in your Terminal Preferences profile.
*   **Universal slash escape**: Type a trailing backslash `\` at the end of your active line and press Enter. The CLI automatically removes the backslash and inserts a newline.

### Editing prompts in `$EDITOR`

To draft or edit extensive prompt structures in your primary development editor, follow these steps:

1.  Press Ctrl + G inside the empty prompt panel.
2.  The CLI launches your system’s default text editor (such as `vim`, `nano`, or `code`, configured using `/config` or your environment’s `$EDITOR` variable).
3.  Draft your multi-line instruction inside the temporary editor buffer.
4.  Save and exit the editor. The CLI automatically imports the edited buffer directly back into the terminal prompt.

## Mentioning files and subagents

Type `@` in the prompt box to add a file or directory to your prompt, or start your prompt with `@` and a subagent’s name to send that subagent a message directly. For details, see [Mentions and quoting](/docs/at-mentions?tab=cli).

## Attaching media

Antigravity CLI supports pasting rich media formats directly from your system clipboard. Press Ctrl + V (or native terminal paste) inside the prompt panel to attach screenshot mockups or video recordings.

### Supported file types

The prompt box supports the following media file formats:

*   **Images**: PNG, JPEG, GIF, WebP, BMP, TIFF, and SVG.
*   **Videos**: MP4, MOV, WebM, and AVI.

## Next steps

After mastering interaction patterns, explore prompting fundamentals and verification workflows:

*   **[Prompting and instructions](/docs/learn/prompting)**: Turn broad requests into clear specifications with goals, constraints, and checks.
*   **[Context windows and tokens](/docs/learn/context-and-tokens)**: Keep active context lean with `@`\-mentions and `/compact`.
*   **[Verification and guardrails](/docs/learn/verification-and-guardrails)**: Pair fast tests, browser checks, and sandbox rules before accepting diffs.
*   **[Reviewing artifacts](/docs/cli/artifacts)**: Learn to inspect and manage file edits, plans, and test executions.
*   **[Managing conversations](/docs/cli/conversations)**: Resume prior threads and fork active sessions.
*   **[Background tasks and subagents](/docs/cli/subagents)**: Monitor asynchronous background agents.
