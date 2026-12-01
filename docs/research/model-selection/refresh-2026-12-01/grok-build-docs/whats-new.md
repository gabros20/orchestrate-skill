<!-- source: https://docs.grok.com/build/whats-new · fetched 2026-12-01 -->
#### Getting started

# The new Grok Build CLI

The new Grok Build CLI combines the best of the two CLIs, the Grok CLI and the Cursor CLI. It keeps the Grok terminal interface and runs a new, improved version of Cursor's agent harness underneath, with features like third-party models, agent messaging, dynamic workflows, Remote Control, and cloud send.

## How to update

Install the new CLI on macOS or Linux:

```bash customLanguage="bash"
curl -fsSL https://x.ai/cli/unified/install.sh | bash
```

If you already use one of the two CLIs, update it instead:

| You use | Run |
| --- | --- |
| The legacy Grok CLI | `grok update --channel unified` |
| The legacy Cursor CLI (`agent`) | `cursor-agent update --channel grok` |

Note: for organization-managed teams, an admin has to [unify your plans](/x-subscription/unify-accounts#team-plans) first.

## Agent messaging

Agents in one session can now message each other while they work. The main agent can correct a subagent without stopping it, and subagents can pass each other what they found. Each message shows as a row in the transcript, and you can open a running subagent and send it a message yourself.

## Dynamic workflows

A workflow is a JavaScript module that runs many [subagents](/build/features/subagents) in the background and returns one result. Save it as `.grok/workflows/<name>.js`, or in `~/.grok/workflows/` for every project, and start it with `/<name>`. `/workflow runs` shows each phase and its agents.

When you start a Rhai workflow by name, Grok converts it to a `.js` file beside it and starts the new one.

## Remote control

Remote Control lets you follow and steer a session on this computer from another device, such as Grok Build for iOS. Commands, file edits, and tests still run on this computer. Run `/remote`, press `Enter` on the **Remote Control** row to turn it on, then approve each device you pair.

## Cloud send

Cloud send hands the session you're in to a cloud agent, so the work carries on after you close the terminal. Type `&` on an empty prompt, add a message if you want one, and press `Enter`. From a shell, `grok cloud send -m "<task>"` starts a cloud agent with a new prompt. Both need a git repository with an `origin` remote. Grok pushes your local changes there on a new branch, including unpushed commits and uncommitted files, so check that none of them hold secrets.

## Third-party models

`/model` now lists third-party and open models next to Grok, depending on your plan. Pick one from the list, or name it: `/model example-large` moves the current session to Example Large, and the conversation carries over. Example Large is a placeholder name.

## FAQ

### How do I know if I'm on the unified CLI?

```bash customLanguage="bash"
grok --version
```

If the version starts with `2.`, you're on the new CLI.

### How do I go back to an earlier version?

To go back to the legacy Grok CLI:

1. In `~/.grok/config.toml`, under `[cli]`, set `channel = "stable"` and add `build = "legacy"`.
2. Run `grok update`. If the version still starts with `2.`, reinstall the legacy Grok CLI with the command under [Install](/build/overview#install).

To go back to the legacy Cursor CLI (`agent`), run `cursor-agent update --channel cursor`.

Either way, your settings, sessions, and sign-ins stay on disk.
