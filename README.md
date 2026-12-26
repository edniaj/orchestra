Personal remarks: 
1. I've researched a few workflow before building this from scratch.
2. On my benchmark, it catches way more bugs than standard codex and pstack.
3. I benchmark the research side of my workflow to establish proper context window management and performance
4. I benchmark the whole workflow to check for token usage and bugs caught
<img width="1509" height="735" alt="image" src="https://github.com/user-attachments/assets/9effd28d-3f95-49b4-92ed-f6e8eff19bbd" />
<img width="1195" height="730" alt="image" src="https://github.com/user-attachments/assets/57ee8a23-d9f7-4f47-b2ab-7df51db9efbf" />

This workflow uses a lot more tokens, however most of the tokens are cached input tokens so its cheap. 

**[Role settings and recovery](workflow/implementation.md#integration-and-repair)** · The [example brief](example.brief.json) uses `"effort": "roles"` on GPT-6.3 Astra. Builders use High. Repairs and verification use Medium. Run `node orchestra.mjs policy` to inspect the full split. Earlier checkpoints keep their saved settings. Set `retries` above zero to allow repairs, including handoffs to other assigned owners. The original benchmark used fixed Medium and predates these changes.

## Benchmark results

The fixed-effort runner in the original study **passed 6/6 missions**. Its tests exposed **91/100 seeded faults**, compared with 77 for native pstack and 58 for plain Codex. Earlier experiments tested individual research instructions and helped us choose what to put in the runner.

| Study | Fresh attempts | Main finding |
|:--|--:|:--|
| [Experiment 1](#experiment-1) | 40 + 7 | Plain Codex led on efficiency in the matched Django cases. Removing the task specification changed the problem. |
| [Experiment 2](#experiment-2) | 9 + 21 + 42 | On six missions with a shared Codex runner, the pstack research prompt caught 96/100 faults. |
| [Full workflow](#full-workflow) | 18 | Orchestra caught the most faults and used the most tokens. |
| [Token reduction](#token-reduction) | 1 + 3 | The leaner version used 15.6% fewer tokens across three missions and caught five fewer faults. |

These studies account for **141 fresh attempts**. The same missions recur under different conditions. We count reused results once and report [pilots and stopped runs](#pilots-and-stopped-runs) separately. Each table answers a different question.

### Full workflow

We gave each system the same four requests together at the start. Orchestra caught 33 more seeded faults than plain Codex and used 41% more total tokens. The benchmark exercised the workflow from a confirmed brief through verification. Interactive framing, interrupted recovery and final patch delivery were outside this comparison.

| Workflow | Model | Faults caught | Total tokens | Uncached input | Output | Passed |
|:--|:--|--:|--:|--:|--:|--:|
| Orchestra | GPT-6.3 Astra | 91/100 | 16.51M | 963,651 | 153,269 | 6/6 |
| Native pstack | Claude Opus 5.6 | 77/100 | 11.04M | 1,148,051 | 362,352 | 5/6 |
| Plain Codex | GPT-6.3 Astra | 58/100 | 11.72M | 225,246 | 67,999 | 5/6 |

Totals include all six attempts per workflow and all reported agent usage. Cached input accounted for 94.1% of Orchestra's input. These counts measure usage across calls. They do not tell us the bill or how much context was in use at once.

<details>
<summary>Context, cached input and time to a verified delivery</summary>

| Workflow | Total input | Cached input | Largest single input | Helpers | Mean time per pass |
|:--|--:|--:|--:|--:|--:|
| Orchestra | 16,361,372 | 15,397,721 | 27,811 | 50 | 21.2 min |
| Native pstack | 10,680,846 | 9,532,795 | ~238,434 | 0 | 13.1 min |
| Plain Codex | 11,650,807 | 11,425,561 | 41,426 | 0 | 12.9 min |

Orchestra spread the work across more sessions. Its largest single input was smaller than plain Codex's, while cumulative uncached input was 4.3 times as high. No system reported automatic compaction. Claude's peak is an estimate and the providers report usage differently.

Time includes grading and contention for local resources. Only passing missions contribute to the time average. The full workflow ranking uses deliveries first and fault detection second.

</details>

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

[Method and limitations](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/full_stack/findings.md) · [All 18 scores](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/full_stack/results/scorecard.csv) · [Token totals](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/full_stack/results/by_arm.csv)

### Experiment 1

**How much context does a one-shot change need?** We used a Django 5.2.8 checkout with 6,907 tracked files. All [20 interrupted-download attempts](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/wave1/ranking.md), [15 retained attempts on order edits, sales reports and schema migration](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/wave2/report.md) and [five later V1.5 attempts](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/v1_5/report.md) passed. We ran 35 of the original 80 assignments, then added V1.5.

<details>
<summary>Six workflows on the same tasks and settings</summary>

Only three conditions covered all six approaches without an added map. We gave half the weight to order edits with default compaction and split the other half between the two download settings. All participants could read the same task specification.

| Research setup | Efficiency /100 | Mean lead peak | Mean team input | Passed |
|:--|--:|--:|--:|--:|
| Codex | 100.0 | 7.19% | 367,442 | 3/3 |
| V1.5 | 92.6 | 7.35% | 429,800 | 3/3 |
| Ryan | 82.5 | 7.68% | 544,656 | 3/3 |
| V1 | 81.9 | 7.77% | 543,015 | 3/3 |
| Dex | 72.7 | 8.22% | 692,692 | 3/3 |
| pstack | 71.3 | 7.89% | 820,516 | 3/3 |

The lead peak is the largest input to a single lead call as a share of its context window. Team input adds every lead and helper call, including cached history. The efficiency score weights lower mean peak by 4/7 and lower input by 3/7, relative to the best passing value in each column. Time has zero weight. We chose these weights after seeing the results, so scores are exploratory and specific to each table.

[Matched ranking](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/combined/ranking.md) · [All 40 measurements](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/combined/all_40.csv) · [Order edits](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/combined/M1.md) · [Sales reports](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/combined/M2.md) · [Schema migration](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/combined/M3.md) · [Downloads](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/combined/M4.md)

</details>

<details>
<summary>Default vs early compaction and the seven empty-specification tests</summary>

In Wave 1, each cell averages one run with repository guidance and one without. The early trigger was 18,500 tokens, roughly 7.16% of the 258,400-token window. That helps explain why the early peaks cluster around 7%.

| Downloads | Default peak | Early peak | Default input | Early input |
|:--|--:|--:|--:|--:|
| Codex | 11.22% | 7.09% | 997,908 | 532,562 |
| V1 | 10.29% | 7.10% | 961,643 | 536,374 |
| Ryan | 8.59% | 7.01% | 876,708 | 671,262 |
| Dex | 12.14% | 7.05% | 1,236,652 | 705,953 |
| pstack | 9.97% | 7.09% | 1,153,253 | 1,121,416 |

Across all 40 runs, 15 of 18 early attempts recorded a compaction somewhere on the team. None of the 22 default attempts did. The highest lead peak was 35,799 tokens (13.85%). Sustained context pressure remains untested.

**What happened with a blank `SCENARIO.md`?** All six new plain Codex attempts passed the fixed public checks and failed at least one hidden check. A seventh attempt with V1.5 also failed. On schema migration both went from 6/6 hidden checks with the specification to 3/6 without it. Blanking the file removed product requirements along with the guidance. We kept these results separate and dropped the shared scenario file in Experiment 2.

[Compaction averages](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/wave1/averages.md) · [Six Codex probes](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/scenario_probe/report.md) · [Matched migration cases](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/migration/report.md)

</details>

### Experiment 2

**Which research instructions help on a cross-repository task?** We tested seven setups on six Tryton and Django missions. Each lead received four successive requests. All used GPT-6.3 Astra at medium effort with default compaction. Plain Codex had no added map. The other six got the same root index and optional directory guides.

**All 42 deliveries passed.** Each setup passed 20 supplied examples and 191 hidden checks across six missions. We then introduced faults one at a time to see which ones the teams' new regression tests caught.

| Research setup | Efficiency /100 | Mean lead peak (tokens) | Team input | Uncached input | Helpers | Faults caught | Passed |
|:--|--:|--:|--:|--:|--:|--:|--:|
| pstack | 96.02 | 31,027 | 16,706,058 | 877,377 | 64 | 96/100 | 6/6 |
| Dex | 95.09 | 33,941 | 15,156,565 | 694,661 | 36 | 84/100 | 6/6 |
| V1.5 | 93.58 | 34,926 | 15,172,179 | 494,882 | 22 | 84/100 | 6/6 |
| Plain Codex | 87.32 | 36,450 | 16,791,947 | 633,137 | 30 | 78/100 | 6/6 |
| Codex + guides | 87.23 | 36,686 | 16,697,191 | 443,588 | 16 | 77/100 | 6/6 |
| V1 | 77.62 | 41,155 | 18,807,475 | 460,100 | 18 | 87/100 | 6/6 |
| Ryan | 73.96 | 42,280 | 20,284,024 | 472,864 | 15 | 78/100 | 6/6 |

The pstack row uses [adapted research instructions](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/research/pstack.md) inside Codex. The [full workflow](#full-workflow) comparison uses native pstack on Claude Code. Ryan and Dex also refer to local adaptations. V1 and V1.5 were earlier research designs.

**Why we chose pstack for research.** With the same guides, the pstack setup averaged a 15.4% smaller lead peak than Codex and caught 19 more faults. Total input was nearly identical, but pstack used 64 helpers and almost twice the uncached input. Dex used the least total input. Efficiency uses the same 4/7 peak and 3/7 input weighting as Experiment 1, recalculated for these six missions. Fault coverage is scored separately.

<details>
<summary>All seven research setups by mission, guide use and context limits</summary>

| Setup | Stock /16 | Sales /17 | Billing /16 | Cycle count /17 | Campaign /17 | Forecast /17 | Total |
|:--|--:|--:|--:|--:|--:|--:|--:|
| pstack | 16 | 17 | 15 | 16 | 17 | 15 | 96/100 |
| Dex | 16 | 11 | 14 | 15 | 13 | 15 | 84/100 |
| V1.5 | 14 | 14 | 13 | 14 | 14 | 15 | 84/100 |
| Plain Codex | 15 | 12 | 13 | 11 | 12 | 15 | 78/100 |
| Codex + guides | 13 | 12 | 13 | 14 | 14 | 11 | 77/100 |
| V1 | 15 | 14 | 13 | 17 | 14 | 14 | 87/100 |
| Ryan | 16 | 11 | 9 | 14 | 15 | 13 | 78/100 |

- **Guide use.** All 36 guided teams opened local maps. Helpers made 134 of 169 direct map reads. Adding guides to plain Codex reduced uncached input by 29.9%, while fault detection went from 78 to 77.
- **Scale.** The 42 attempts included 168 requests, 9,803 model calls, 201 helper assignments, 1,337 final hidden checks and 700 seeded fault trials.
- **Context.** The largest lead input was 50,334 of 258,400 tokens (19.5%). No automatic compaction occurred. These runs cannot establish how the workflows behave near the context limit.
- **Repeatability.** When we dropped one mission at a time and recalculated efficiency, pstack led three subsets, Dex two and V1.5 one. Each setup had one attempt per mission.

[All 42 attempts](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/raw_results.csv) · [Scores](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/scores.csv) · [Map reads](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/map_access.csv) · [Sensitivity](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/sensitivity.csv) · [Study design](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/README.md)

</details>

<details>
<summary>Earlier cross-repository comparisons and the guidance rerun</summary>

1. [Three setups, nine attempts](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/tryton_v3/results/README.md). We corrected a [test fixture issue](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/tryton_v3/fixture-incident.md) and regraded all nine submissions uniformly. All passed. Plain Codex and V1 each caught 27/37 seeded faults. Codex with the root map caught 19/37.
2. [Seven setups, 21 attempts](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/workflow_v4/results/README.md). Only Codex + map had the added root index. All seven passed stock and sales. Five passed billing, for 19/21 deliveries. The Ryan and pstack adaptations missed billing.
3. [Fresh rerun with directory guides](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/comparison/comparison.md). On the three overlapping missions, the six setups that received guides improved from 16/18 to 18/18 deliveries. Plain Codex stayed at 3/3, but its fault detections rose from 33 to 40 without any setup change. We cannot attribute the entire change to the guides. The rerun is already included in the 42 above.

</details>

[Research findings](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/findings.md) · [Original seven-way results](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/workflow_v4/efficiency.csv) · [Matched guide comparisons](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/progressive/comparison/pairs.csv)

### Token reduction

A [single stock trial](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/context_cost/comparison.csv) caught all 16 faults with fewer tokens. We then retested the three missions with the largest original token gaps between Orchestra and native pstack. The table compares three new Orchestra attempts with their saved originals. Both versions passed all three deliveries.

| Mission | Original faults caught | Leaner version | Original tokens | Leaner tokens |
|:--|--:|--:|--:|--:|
| Cycle counting | 13/17 | 11/17 | 3,017,971 | 2,049,016 |
| Stock assignments | 16/16 | 15/16 | 2,292,095 | 1,928,924 |
| Project billing | 15/16 | 13/16 | 2,773,399 | 2,843,000 |
| **Total** | **44/49** | **39/49** | **8,083,465** | **6,820,940** |

We restored the original skill listings and file-reading behavior because the leaner version missed more faults on all three missions. The selection favored unusually large token gaps, so this retest cannot estimate average savings across all six.

[Retest design](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/context_cost/rerun/README.md) · [Matched scores](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/context_cost/rerun/scorecard.csv) · [Cache analysis](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/context_cost/cache_audit.csv)

### Pilots and stopped runs

<details>
<summary>What we excluded from the 141 attempts</summary>

- [Earlier Django pilot](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/workflow/pilot/django/README.md). Five approaches on three repair tasks with two compaction settings passed 30/30. The [earlier synthetic controls](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/workflow/pilot/baseline.md) used other scoring units.
- [Experiment 1 calibration](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/results/wave0/README.md). Eight offline checks compared faulty starters and reference fixes. No live model runs.
- [Experiment 2 calibration](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/results/calibration/README.md). Four deliveries passed, but none reached the planned context-pressure threshold.
- [Initial pilots](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/opus/results/pilots/README.md). The first grader accepted two of three. An audit identified a regression-test measurement problem. [Three fresh pilots](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/opus/results/pilots-v2/README.md) passed the automated grader and triggered the difficulty stop.
- [Interrupted expansion](https://github.com/edniaj/orchestra-lab/blob/0e22705876fe83bdf24eb5f880621adc7c1c748f/test_workflow/experiment_2/workflow_v5/README.md). All 21 attempts started and eight submitted. None received final grades. The subsequent 42-attempt study used fresh sessions.

</details>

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

**[Directory maps](workflow/implementation.md#directory-maps)** are maintained in the reviewed patch. If the project has no `DIRECTORY.md`, Orchestra asks before using a mapping subagent. In a new Codex chat, relay the question to the owner and wait for the answer before continuing.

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

Directory map maintenance was added after the original study. The local board, experiment logs, development history and account configuration are outside this distribution. The pinned [pstack](vendor/pstack/README.md) files retain their [original license](vendor/pstack/LICENSE) and [upstream hashes](vendor/pstack.lock.json).

## Starting in a new Codex chat

Keep one checkout of Orchestra on each device. Open a separate target project in Codex. Replace `<orchestra-folder>` with the path to this checkout. Here is a prompt you can reuse.

> Use the native runner at `<orchestra-folder>/orchestra.mjs` on the current project. Build a simple financial tracker with manual income and expense entries, a monthly balance and local storage. Use synthetic examples only. Prepare a local Git project if needed and keep the brief outside it. Show me the scope, acceptance examples and test commands for confirmation. After I confirm, run Orchestra, report the checks and show me the patch before applying it.

This is a chat prompt. The CLI accepts a JSON brief. The chat can write it for you. For a new project, establish a runnable starter and real checks before starting the automated build. If the scope and checks are already confirmed, the chat can use `run` directly.

A run prints its local directory. Keep that path to check progress with `node orchestra.mjs status RUN_DIR` or continue interrupted work with `node orchestra.mjs resume RUN_DIR`. A new chat needs the path. Run records stay on the original device.
