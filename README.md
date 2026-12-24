Personal remarks: 
1. I've researched a few workflow before building this from scratch.
2. On my benchmark, it catches way more bugs than standard codex and pstack.
3. I benchmark the research side of my workflow to establish proper context window management and performance
4. I benchmark the whole workflow to check for token usage and bugs caught
<img width="1509" height="735" alt="image" src="https://github.com/user-attachments/assets/9effd28d-3f95-49b4-92ed-f6e8eff19bbd" />
<img width="1195" height="730" alt="image" src="https://github.com/user-attachments/assets/57ee8a23-d9f7-4f47-b2ab-7df51db9efbf" />

This workflow uses a lot more tokens, however most of the tokens are cached input tokens so its cheap. 

## Benchmark results

**Orchestra passed all six missions.** Its regression tests caught 91 of 100 deliberately introduced faults, 33 more than plain Codex. Orchestra used 41% more total tokens than plain Codex.

| Workflow | Model | Faults caught | Total tokens | Uncached input | Output | Passed |
|:--|:--|--:|--:|--:|--:|--:|
| Orchestra | GPT-6.3 Astra | 91/100 | 16.51M | 963,651 | 153,269 | 6/6 |
| Native pstack | Claude Opus 5.6 | 77/100 | 11.04M | 1,148,051 | 362,352 | 5/6 |
| Plain Codex | GPT-6.3 Astra | 58/100 | 11.72M | 225,246 | 67,999 | 5/6 |

Totals include all six attempts per workflow and all reported agent usage. Cached input accounted for 94.1% of Orchestra's input. These counts measure usage across calls. They do not tell us the bill or how much context was in use at once.

<details>
<summary>Faults caught by mission</summary>

| Mission | Orchestra | Native pstack | Plain Codex |
|:--|--:|--:|--:|
| Stock assignments | 16/16 | 13/16 | 10/16 |
| Sales returns | 15/17 | 14/17 | 12/17 |
| Project billing | 15/16 | 10/16 | 4/16 (failed) |
| Cycle counting | 13/17 | 13/17 (failed) | 9/17 |
| Campaign funding | 16/17 | 13/17 | 12/17 |
| Project forecasting | 16/17 | 14/17 | 11/17 |

A delivery had to pass the visible and hidden checks and include an effective regression test. The grader scored fault detection separately, so a failed delivery can still earn credit for the faults its tests exposed.

</details>

We ran each setup once per mission with the same starting files, requests and grader. Orchestra and plain Codex used the same model. Native pstack ran on Claude Code and launched no helpers in these runs. With only 18 attempts and different hosts and models, these results describe this workload.

**Why this version?** On a three-mission subset, a lower-token variant caught 39 of 49 faults. The original caught 44 of 49. Both passed all three missions, so we kept the original for its stronger fault detection.

[Method and limitations](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/full_stack/findings.md) · [All 18 scores](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/full_stack/results/scorecard.csv) · [Token totals](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/full_stack/results/by_arm.csv) · [Three-mission comparison](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/context_cost/rerun/by_arm.csv)

## Credits & Acknowledgements

Orchestra builds on the work of several engineers whose ideas, research and open-source contributions shaped its design.

- **[Lauren Tan / poteto](https://github.com/poteto)** — [pstack](https://github.com/cursor/plugins/tree/main/pstack), research methodology, context management, engineering skills, architecture and verification. A significant influence on Orchestra.
- **[Ryan Lopopolo](https://github.com/lopopolo/harness-engineering)** — Harness engineering, behavioral specifications, repository guidance and evidence-driven verification.
- **[Dex Horthy / HumanLayer](https://github.com/humanlayer/humanlayer)** — Context engineering, research isolation and the Research → Plan → Implement methodology.
- **[YK / CS Dojo](https://agenticcoding.substack.com/)** — Agent orchestration patterns, parallel execution and independent verification.
- **Boris Cherny** — Parallel development, isolated working trees and execution practices.
- **Simon Willison** — Testing discipline and establishing reliable baselines.
- **Barry Zhang & Mahesh Murag** — Agent skills and progressive disclosure.
- **Hamel Husain & Shreya Shankar** — Evaluation methodology and trace-based analysis.

Orchestra was developed by studying, adapting, integrating and benchmarking these approaches to determine which combinations worked best for our use cases.

Special thanks to everyone who openly shares their engineering knowledge and makes projects like this possible.

### Third-party software

Orchestra includes [pstack v0.15.51](vendor/pstack/README.md), copyright © 2026 Lauren Tan, distributed under its original [MIT License](vendor/pstack/LICENSE).

All third-party materials remain subject to their respective licenses.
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

## Starting in a new Codex chat

Keep one checkout of Orchestra on each device. Open a separate target project in Codex. Replace `<orchestra-folder>` with the path to this checkout. Here is a prompt you can reuse.

> Use the native runner at `<orchestra-folder>/orchestra.mjs` on the current project. Build a simple financial tracker with manual income and expense entries, a monthly balance and local storage. Use synthetic examples only. Prepare a local Git project if needed and keep the brief outside it. Show me the scope, acceptance examples and test commands for confirmation. After I confirm, run Orchestra, report the checks and show me the patch before applying it.

This is a chat prompt. The CLI accepts a JSON brief. The chat can write it for you. For a new project, establish a runnable starter and real checks before starting the automated build. If the scope and checks are already confirmed, the chat can use `run` directly.

A run prints its local directory. Keep that path to check progress with `node orchestra.mjs status RUN_DIR` or continue interrupted work with `node orchestra.mjs resume RUN_DIR`. A new chat needs the path. Run records stay on the original device.
