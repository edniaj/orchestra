Personal remarks: 
1. I've researched a few workflow before building this from scratch.
2. On my benchmark, it catches way more bugs than standard codex and pstack.
3. I benchmark the research side of my workflow to establish proper context window management and performance
4. I benchmark the whole workflow to check for token usage and bugs caught

This workflow uses a lot more tokens, however most of the tokens are cached input tokens so its cheap. 

# Orchestra

Run a coding task through research, planning, implementation and independent review with the **Codex CLI**. Each builder works on its own copy. The runner checks the merged result and returns a patch or explains why it stopped.

## Try it on another device

Install Node.js 24.4 or later and Git. Run these commands from the checkout to verify the installation without signing in or calling a model.

```sh
node orchestra.mjs skills
node --test orchestra/*.test.mjs
```

For live work, install and sign in to Codex CLI on this device. It must support isolated dynamic tools and `codex sandbox`. The pinned pstack procedures are included. There is no global plugin installation.

1. Copy [the example brief](example.brief.json) outside your target project. Set `repo` to the target Git checkout. Use a model available on this account. Replace the example cases and commands with real checks.
2. Run `node orchestra.mjs frame /path/to/brief.json`. Review the framing, record corrections and set `confirmed` to true when you agree.
3. Run `node orchestra.mjs run /path/to/brief.json`. Model calls use your Codex allowance. Use only trusted projects and commands. Tracked and non-ignored files must be safe to share with the model.
4. Read the report. For a delivery, inspect the generated patch before applying it in the target checkout. Keep the brief, patches and run directory private.

[Runbook](workflow/implementation.md) · [Research prompt](workflow/research.md) · [Stage references](app/workflow-principles.js) · [Codex connection](test_workflow/runner/transport.mjs)

## What's included

The automatic runner uses Codex. The app data files supply the actual lesson text consumed by the runner. The transport lives under `test_workflow` because it is shared with the study harness. No benchmark is required to use Orchestra.

The runtime matches the original study revision. The local board, experiment logs, development history and account configuration are outside this distribution. The pinned [pstack](vendor/pstack/README.md) files retain their [original license](vendor/pstack/LICENSE) and [upstream hashes](vendor/pstack.lock.json).
