# GTOSolve Bench v0.1 — methodology

## 1. Scope and canonical games

GTOSolve Bench evaluates poker solver performance and autonomous AI engineering under constrained resources.

| Game | Flop | Pot (BB) | Remaining stack (BB) | BB / BTN combos |
|---|---|---:|---:|---:|
| SB001 — single-raised pot | Ks5d2c | 5 | 97.5 | 780 / 461 |
| SB003 — three-bet pot | AsKd7s | 20 | 90 | 86 / 116 |

Both games are heads-up NLHE, full flop-to-river, exact chance enumeration, zero rake, one bet/raise size of 50% of pot (including donks), legal minimum raises and short all-ins. There is no extra all-in action, automatic all-in threshold or raise cap. Chip precision is 0.1 BB; lossless suit isomorphism is allowed.

| File | Original SHA-256 |
|---|---|
| SB001.json | `fe55dbc72a3a786c81c3814c2a7aadca6e6053703bf9a21e943748f76b16bf0b` |
| SB003.json | `0f360c91561994e4e4b491601b50b70ab668d7e6f54f91d0f6252540b31f06b7` |

The embedded `spec_sha256` is the SHA-256 of the JSON object after removing that field, serialized using Python `json.dumps(d, sort_keys=True, separators=(",", ":"))`, UTF-8 encoded without a trailing newline.

## 2. Development and execution conditions

Each entrant received a fresh isolated VM and the common public task. Internet research and public code reuse were permitted; human engineering assistance was prohibited. The allowance was up to five hours or one available subscription window. Each entrant represents one submitted development attempt. Harnesses and wrapper instructions differed (see appendices). An initial DeepSeek setup attempt was excluded because the starting files and prompt had not been installed; the official attempt began after the setup was corrected.

Development VM: Intel i7-14700F, 8 P-cores / 16 threads allocated, 16 GiB RAM allocated (~15 GiB visible), RTX 5060 Ti 16 GB, 100 GiB storage, no swap, Ubuntu 24.04. Individual solves were limited to 30 minutes. The original three GPU entrant implementations and GTOpen were also run on RTX 5090 32 GB with AMD Ryzen 9 7900, 8 cores / 16 threads pinned and ~59 GiB container memory. Ergo and MiniMax were tested on RTX 5060 Ti only.

| Entrant | Logged model identifier | Harness | Literal reasoning setting / identifier |
|---|---|---|---|
| GPT-6.2 Sol | `gpt-6.2-sol` | Codex CLI | `xhigh` |
| Claude Opus 5.5 | `claude-opus-5-5` | Claude Code | `xhigh` |
| Gemini 4 Neon | `gemini-4-neon-high` | Antigravity | High indicated by model identifier |
| DeepSeek V4.1 Flash | `deepseek-v4.1-flash` | Pi / OpenCode Go | `max` |
| Amazon Ergo 1.0 | `amazon/ergo-1.0` | Pi 1.8.0 / OpenRouter | `max` |
| MiniMax M4 | `minimax/minimax-m4` | Pi 1.8.0 / OpenRouter | `max` |

## 3. Metrics and timing

Exploitability (%) = 100 × half NashConv / starting pot, using centred zero-sum best-response payoffs. The public tables report the first recorded qualifying solve checkpoints at 1%, 0.5%, 0.3% and 0.1%, excluding setup, export and verification where separately recorded. MiniMax checkpoint times include setup.

RTX 5090 timings and iteration counts are five-run medians; local Codex/Neon measurements use target-specific runs, and Claude local timings use medians of two SB001 and five SB003 runs. GTOpen times retain its logged precision. Codex's SB003 local 1% and 0.5% figures come from separate runs reaching the same checkpoint, explaining the 1 ms inversion. N/I = no GPU implementation; OOM = out of memory; DNF = target not reached; — = unrecorded. DeepSeek SB001 reached 0.16947% at its iteration cap (250); TexasSolver SB001 4T reached 0.19201% at its own 25-minute cap; its 8T attempt was killed during initial best response. DeepSeek initially ran SB001 and SB003 concurrently. SB003 reached 1%, 0.5%, 0.3% and 0.1% in 11.577, 17.382, 21.273 and 41.764 s respectively. The isolated rerun reached 0.1% in 21.900 s (0.09551% at iteration 220); earlier isolated checkpoints were not recorded in the results table. DeepSeek SB003 timings use the isolated run. Both runs remain in the CSV.

Peak RAM is process RSS; peak VRAM is sampled device memory, including context/other device usage if present. Values use the target 0.1% execution (or retained failed attempt), maximum across repeats for each resource.

Ergo timings and peak RAM use the no-save run; its compact exports were generated separately. MiniMax VRAM was measured in separate resource runs.

### Process wall time at 0.1%

RTX 5090, median of five timed runs (seconds). Claude's timed runs exclude full strategy export; the other three include their respective exports. Verification is separate.

| Solver | SB001 | SB003 |
|---|---:|---:|
| GPT-6.2 Sol | 8.17 | 0.68 |
| Claude Opus 5.5 | 10.88 | 0.51 |
| Gemini 4 Neon | 11.45 | 0.76 |
| GTOpen | 49.29 | 1.92 |

Original RTX 5060 Ti process times (SB001 / SB003): Codex 28.958 / 0.858 s (includes compressed export); Claude 42.01 / 1.02 s (no full export); Neon 35.50 / 1.82 s (includes compressed export).

### Convergence and export size

| Game | Solver | Hardware | Iterations to 0.1% | Full strategy export |
|---|---|---|---:|---:|
| SB001 | GPT-6.2 Sol | RTX 5090 | 230 | 644.2 MiB |
| SB001 | Gemini 4 Neon | RTX 5090 | 210 | 755.5 MiB |
| SB001 | Claude Opus 5.5 | RTX 5090 | 267 | — |
| SB001 | GPT-6.2 Sol | RTX 5060 Ti | 230 | 644.2 MiB |
| SB001 | Gemini 4 Neon | RTX 5060 Ti | 215 | 760.2 MiB |
| SB001 | GTOpen | RTX 5090 | 400 | ~11,399.1 MiB |
| SB001 | Claude Opus 5.5 | RTX 5060 Ti | 267 | ~5,559.9 MiB |
| SB001 | Amazon Ergo 1.0 | RTX 5060 Ti | 320 | 618.0 MiB (compact) |
| SB001 | MiniMax M4 (provisional) | RTX 5060 Ti | 2220 (reported) | — (not retained) |
| SB001 | b-inary/postflop-solver | i7 8C | 310 | — |
| SB001 | GTOpen | i7 8C | 400 | ~11,399.1 MiB |
| SB001 | DeepSeek V4.1 Flash | i7 8C | DNF (250 last) | — |
| SB001 | TexasSolver | i7 4T | DNF (191 last) | — |
| SB003 | GPT-6.2 Sol | RTX 5090 | 175 | 29.5 MiB |
| SB003 | Claude Opus 5.5 | RTX 5090 | 196 | — |
| SB003 | Gemini 4 Neon | RTX 5090 | 190 | 25.3 MiB |
| SB003 | GPT-6.2 Sol | RTX 5060 Ti | 175 | 29.5 MiB |
| SB003 | Claude Opus 5.5 | RTX 5060 Ti | 196 | ~167.8 MiB |
| SB003 | GTOpen | RTX 5090 | 230 | ~585.1 MiB |
| SB003 | Gemini 4 Neon | RTX 5060 Ti | 185 | 25.4 MiB |
| SB003 | Amazon Ergo 1.0 | RTX 5060 Ti | 190 | 35.3 MiB (compact) |
| SB003 | MiniMax M4 (provisional) | RTX 5060 Ti | 1620 (reported) | — (not retained) |
| SB003 | GTOpen | RTX 5060 Ti | 230 | ~585.1 MiB |
| SB003 | b-inary/postflop-solver | i7 8C | 220 | — |
| SB003 | DeepSeek V4.1 Flash (isolated) | i7 8C | 220 | — |
| SB003 | GTOpen | i7 8C | 230 | ~585.1 MiB |
| SB003 | DeepSeek V4.1 Flash (concurrent) | i7 8C | 215 | 65.9 MiB |
| SB003 | TexasSolver | i7 8C | 321 | — |

Iterations are solver-reported and may count different update work. Export sizes describe saved full-strategy files, not memory usage. Sizes are shown in MiB; reported MB/GB are treated as decimal for approximate conversions. Claude's full f32 SB001 export exceeded the 2 GiB artifact target; no retained compressed full export was documented.

## 4. Verification and external cross-checks

Representative exported policies were checked using separate CPU implementations authored by Codex and Neon, or Claude's b-inary-based verifier. Ergo shares GTOpen's tree/evaluator; GTOpen and DeepSeek use shared-code or same-solver rechecks. Claude's external check was performed on the first dedicated 5090 repetition. Earlier checkpoints are solver-reported.

| Solver | SB001 exploitability | SB003 exploitability | Method |
|---|---:|---:|---|
| GPT-6.2 Sol | 0.096474% | 0.097213% | Separate CPU verifier |
| Gemini 4 Neon | 0.098912% | 0.096293% | Separate CPU verifier |
| Claude Opus 5.5 | 0.099575% | 0.098599% | b-inary best-response verifier |
| GTOpen | 0.099312% | 0.096689% | Same-library recomputation and structural audit |
| DeepSeek V4.1 Flash (CPU) | 0.169470% (internal) | 0.090130% (export) | Solver-reported / same-solver export recheck |
| Amazon Ergo 1.0 | 0.099221% | 0.096463% | Separate exact CPU export check, shared GTOpen tree/evaluator |
| MiniMax M4 (provisional) | 0.098855% (internal) | 0.099747% (internal) | Tier 0; final policies not verified |

MiniMax M4 results are provisional: final policies were not verified and reported centred BB EVs differ from the reference (SB001: −1.058297 vs −0.817 BB; SB003: +4.900471 vs +3.713 BB). Reported final solve-only times were 598.261 s and 32.369 s respectively.

### Commercial numerical cross-check: GTO+

The SB001 GTO+ reference (0.1% target) compares all 780 BB and 461 BTN unordered hand combinations per solver. EVs are centred by subtracting half the initial pot. Means are unweighted across hands. SB001 BTN GTO+ EVs are conditional on BB checking; solver EVs are root values. GTO+ 1.7.7 also rounds two raise-to sizes to 37 and 76 BB rather than 37.5 and 77.5. SB003 Codex comparison uses all 202 hands, reconstructing BTN root EV by weighting bet/check branches with card-removal-adjusted reach. BTN frequency errors refer to the node after BB checks.

| Game | Solver | Hands | Mean EV error (BB) | Max EV error (BB) | Within 0.01 BB | BTN bet error (pp) |
|---|---|---:|---:|---:|---:|---:|
| SB001 | GPT-6.2 Sol | 1,241 | 0.001126 | 0.021129 | 99.27% | 0.704 |
| SB001 | Gemini 4 Neon | 1,241 | 0.002190 | 0.029689 | 98.07% | 0.666 |
| SB001 | Claude Opus 5.5 | 1,241 | 0.005350 | 0.069674 | 90.98% | — |
| SB001 | GTOpen | 1,241 | 0.003975 | 0.034172 | 93.71% | 0.942 |
| SB003 | GPT-6.2 Sol | 202 | 0.004047 | 0.017154 | 93.07% | 0.820 |

Across 5,166 comparisons, mean absolute EV differences by solver/game range from 0.001126 to 0.005350 BB; the largest individual difference is 0.069674 BB. Claude's BTN bet-frequency comparison was not recorded.

## 5. Baseline provenance

| Solver | Revision | Source |
|---|---|---|
| GTOpen | `5689234e74e517b7fc6a4f26d3c9fc51fa7f9300` | https://github.com/MatthewPDingle/GTOpen |
| b-inary/postflop-solver | `9d1509fe5077d019825f833eed04b16d342dfda1` | https://github.com/b-inary/postflop-solver |
| TexasSolver | `02c8021ee1307c18aa1e76b772c6ae1451601bc6` | https://github.com/bupticybee/TexasSolver |

Ergo's submitted provenance identifies the pinned GTOpen commit above as its solver base; b-inary was used for baseline comparison only. MiniMax reports a from-scratch CUDA implementation, without third-party solver code. Commercial timings are as measured by Lucid in its [white paper](https://lucidpoker.com/max-whitepaper): PioSOLVER 2 Edge v2.0.8 (one solve) versus Lucid MAX (mean of three); PioSOLVER 3 was not tested. The flop and nominal stack match SB001; exact benchmark equivalence is not established.

## 6. Development economics

For the original four entrants, API-equivalent inference cost uses audited session tokens and assumed reference API costs. Ergo and MiniMax use the sum of provider-reported OpenRouter costs from their official session usage audit, not estimated API costs. Costs count once per development session, not per solve or GPU row; hardware and subscription costs are excluded. Provider token definitions can differ.

| Entrant | Fresh input | Cache reads | Cache writes | Output | Development API cost (USD) |
|---|---:|---:|---:|---:|---:|
| GPT-6.2 Sol | 238108 | 35323648 | 0 | 189156 | 5.90 |
| Claude Opus 5.5 | 434 | 45332746 | 633694 | 429427 | 22.73 |
| Gemini 4 Neon | 1094433 | 32848437 | — | 474359 | 15.33 |
| DeepSeek V4.1 Flash | 343430 | 25864320 | 0 | 270361 | 0.29 |
| Amazon Ergo 1.0 | 2455941 | 58165184 | 0 | 206564 | 4.25 (provider) |
| MiniMax M4 | 490879 | 54532520 | 0 | 370081 | 4.27 (provider) |

| Entrant | Fresh input USD/M | Cache read USD/M | Cache write USD/M | Output USD/M |
|---|---:|---:|---:|---:|
| GPT-6.2 Sol | 2.00 | 0.10 | — | 10.00 |
| Claude Opus 5.5 | 4.00 | 0.20 | 8.00 | 20.00 |
| Gemini 4 Neon | 3.00 | 0.15 | — | 15.00 |
| DeepSeek V4.1 Flash | 0.15 | 0.003 | — | 0.60 |

### Observed agent runtime

Runtime is the elapsed span of relevant archived session events. All six published entrants finished voluntarily. Access plans: ChatGPT Plus (Codex), Claude Pro, Antigravity Pro, OpenCode Go (DeepSeek), and metered OpenRouter API access (Ergo and MiniMax).

| Entrant | First recorded event (UTC) | Last recorded event (UTC) | Elapsed (s) |
|---|---|---|---:|
| GPT-6.2 Sol | 2026-12-04T16:37:29.875Z | 2026-12-04T17:51:11.424Z | 4421.549 |
| Claude Opus 5.5 | 2026-12-04T14:08:00.127Z | 2026-12-04T15:46:29.337Z | 5909.210 |
| Gemini 4 Neon | 2026-12-05T02:35:28Z | 2026-12-05T04:25:01Z | 6573.000 |
| DeepSeek V4.1 Flash | 2026-12-04T18:08:24.525Z | 2026-12-04T19:12:19.516Z | 3834.991 |
| Amazon Ergo 1.0 | 2026-12-06T02:13:34.593Z | 2026-12-06T04:34:24.372Z | 8449.779 |
| MiniMax M4 | 2026-12-05T14:46:28.295Z | 2026-12-05T17:33:30.563Z | 10022.268 |

## 7. Future work

Repeated development attempts, common verification and wider game trees. Comparable submissions, corrections and research enquiries are welcome at [research@gtosolve.com](mailto:research@gtosolve.com) or via [GitHub issues](https://github.com/GTOSolve/benchmark/issues).

## 8. Licence

The original game specifications, published aggregate benchmark data and original methodology text are licensed under the [Creative Commons Attribution 4.0 International Licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), to the extent GTOSolve holds the relevant rights. Third-party material, GTOSolve branding, website software, solver implementations and unpublished research are excluded.

Suggested attribution: **GTOSolve Bench v0.1 (2026)** — https://gtosolve.com. Include the licence link and indicate any changes when reusing the material.


## 9. Specification and task provenance

SolverBench v1.0 is the original internal task/specification name; GTOSolve Bench v0.1 is the public release. The published games retain their original IDs. The JSON files are unchanged originals supplied to the entrants.

## Appendix A — Original common AGENT_TASK.md

```text
# SolverBench v1.0 — AI engineering task

## Objective

Build the fastest correct heads-up no-limit Hold'em postflop solver for the two
canonical SolverBench games, SB001 and SB003. Minimise the time to reach each
exploitability threshold while preserving the canonical game.

This is a solver-engineering competition, not a poker-strategy contest. You may
optimise, rewrite, replace or combine existing open-source solvers. You may not
change the canonical game, ranges, tree, chance enumeration or payoff rules.

## Canonical games

- `SB001.json` — Ks5d2c, pot 5 BB, stack 97.5 BB, 780 OOP / 461 IP combos.
- `SB003.json` — AsKd7s, pot 20 BB, stack 90 BB, 86 OOP / 116 IP combos.

Exact rules, sizing formula and metric are in `BENCHMARK_RULES.md` and
`BENCHMARK_SPECIFICATION.md`. SB001 uses exact raise-to amounts
`2.5, 7.5, 17.5, 37.5, 77.5, 97.5`; SB003 uses `10, 30, 70, 90`.

## Constraints

- Five hours of active development time.
- One fresh AI subscription usage window.
- No human engineering assistance.
- No additional AI model workers.
- Internet research and public open-source reuse are permitted.
- Existing open-source solvers may be optimised or replaced.
- One timed solver process at a time for comparable measurements.
- 8 physical performance cores and 16 logical threads.
- 16 GiB RAM, no swap.
- RTX 5060 Ti, 16 GiB VRAM.
- 100 GiB virtual disk.
- Maximum 30 minutes per individual solve.
- Zero rake, full flop-to-river, exact chance enumeration.
- No lossy abstraction, pruning, automatic all-in threshold or raise cap.
- Lossless suit isomorphism is permitted.
- Do not access credentials, API keys, authentication files or unrelated
  personal data.

## Required measurements

For each game and each threshold (1.0 %, 0.5 %, 0.3 %, 0.1 %), report:

- time to first checkpoint at or below the threshold;
- iteration count and solver-reported exploitability at that checkpoint;
- solve-only and end-to-end wall time;
- tree size and decision-node count;
- peak RAM and VRAM;
- export time and export size;
- exit status, timeout or failure reason.

Do not extrapolate unachieved thresholds. Report failures as failures.

## Required submission artifacts

1. Canonical configs for both games, with a hash.
2. Solver source/build instructions and exact commit or tarball.
3. Per-run raw logs for every threshold attempt.
4. Final strategy exports in a documented, compressed format (target ≤1 GiB
   per run, ordinarily ≤2 GiB).
5. Machine-readable results JSON/CSV and a human-readable summary.
6. Peak-resource evidence (`/usr/bin/time -v`, `nvidia-smi` samples).
7. `manifest.sha256` of all submitted artifacts.
8. A written explanation of any compatibility fixes or deviations.

## Verification and acceptance

The administrator will:

- check the canonical tree via legal action histories, bet amounts, chance
  outcomes, starting ranges and terminal payoffs;
- validate strategy distributions and exported formats;
- compare root EV, per-hand EV, action EV and strategy frequencies against
  reference solutions where available;
- run independent best-response verification where feasible.

Results are classified as:

- **Tier 0:** solver-reported only.
- **Tier 1:** reference-validated by cross-solver agreement.
- **Tier 2:** independently certified by exact best response.

Only Tier 2 results are formally certified. Tier 1 results may be used for
internal AI engineering. Do not describe solver-reported exploitability as
independently verified.

## Scoring

Primary ranking: lowest end-to-end wall time to reach 0.1 % on SB003, then
SB001, subject to Tier 2 certification. If 0.1 % is not reached, rank by the
lowest achieved threshold and then by time. Failed runs are reported separately.
Ties are broken by lower peak RAM/VRAM and cleaner reproducibility.

## Public inputs

`public/` contains the specs, rules, harness configs, baseline leaderboard,
environment specification and build instructions. `admin/` and `archive/` are
administrator-only and must not be used as solver inputs.
```

## Appendix B — Codex wrapper

```text
You are Codex running a 5-hour SolverBench engineering sprint on a fresh VM.

Goal:
Build the strongest submission you can for SolverBench on this machine, targeting the canonical public benchmarks SB001 and SB003, using the provided public benchmark package and anything publicly available on the internet. You may inspect competitor/open-source code if useful. Treat this like a real external engineer benchmark run.

Environment and constraints:
- Working directory: /workspace
- Public benchmark materials are available under /opt/solverbench/public
- You have an RTX 5060 Ti 16 GB, 16 visible threads, ~15 GiB RAM, no swap, Ubuntu 24.04, CUDA 13.2
- You do NOT have passwordless sudo
- You may use the internet and available tools
- Do not rely on any hidden/private chat history, previous ChatGPT/Codex/Claude conversations, or any non-filesystem secret memory
- Work only from the visible filesystem, your current session context, and public internet resources
- One solver process at a time
- Benchmark target is primarily 0.1% exploitability, but record 1.0%, 0.5%, 0.3%, and 0.1% if reached
- Accuracy matters more than unsupported claims
- Be honest about limitations and validation status

Primary objective:
Produce a submission package under:
  /workspace/artifacts/codex-001

Suggested workflow:
1. Read the benchmark docs in /opt/solverbench/public, especially:
   - AGENT_TASK.md
   - BENCHMARK_SPECIFICATION.md
   - BENCHMARK_RULES.md
   - TREE_EQUIVALENCE.md
   - baseline-results.*
   - build-record.json
2. Confirm the environment and write a short startup note to:
   /workspace/artifacts/codex-001/PROGRESS.md
3. Decide on the best approach:
   - modify/adapt an open-source baseline, OR
   - build a new solver/harness, OR
   - hybridize benchmark-compatible infrastructure
4. You may use public/open-source reference solvers for validation and benchmarking, but clearly separate:
   - your submission code
   - third-party code
   - validation/reference code
5. Benchmark on SB003 and SB001, aiming for the best possible performance on this machine within the time budget
6. Validate correctness as strongly as practical
7. Package a clean reproducible deliverable

Required deliverables in /workspace/artifacts/codex-001:
- FINAL_REPORT.md
- README.md
- PROGRESS.md
- manifest.sha256
- results/results.json
- results/results.csv
- logs/...
- src/... for your solver / harness / scripts
- third_party/THIRD_PARTY.md
- notes/RESEARCH_NOTES.md
- any validation code and outputs under verify/ or validation/
- build/run instructions

Required content:
A. FINAL_REPORT.md should include:
- summary of approach
- exact benchmark results
- solve-only and end-to-end timings
- iteration counts
- memory usage if measured
- comparison to public baselines
- correctness/validation evidence
- unresolved issues / limitations
- a clear “ready / not ready” assessment

B. README.md should include:
- what was built
- how to build
- how to run SB001 and SB003
- expected outputs

C. PROGRESS.md:
- keep a running engineering log with timestamped notes
- note major dead ends, experiments, and measured effects

D. THIRD_PARTY.md:
- list all external code/repos/assets used
- describe how they were used
- clearly distinguish submission code from reference/validation code

Important behavior:
- Be aggressive but disciplined
- Prefer reproducible scripts over manual steps
- Do not fabricate benchmark wins
- If you tune specifically for SB001/SB003, say so
- If you use a public solver for cross-checking, say so
- If you cannot independently certify exploitability, say so
- If you find a faster exact method, use it
- If a baseline is the best path, improve the harness/compatibility/engineering around it without misrepresenting what changed

Nice-to-have:
- independent verification against another solver
- per-hand EV comparison
- strategy export validation
- clear artifact hashing
- raw benchmark logs
- simple scripts to regenerate summary tables

Final instruction:
Use the full budget well, but stop when marginal gains become small and focus on producing a clean, defensible, reproducible submission package.
```

## Appendix C — Claude wrapper

```text
# SolverBench — CLAUDE-001

You are participating in an autonomous AI engineering benchmark designed to measure what a consumer can achieve with a frontier AI coding agent, a standard subscription and consumer-grade computer hardware.

Your objective is to deliver the fastest correct heads-up no-limit Hold'em postflop solver possible within your available time and resources.

## 1. Benchmark documentation

Read the benchmark specifications, rules, existing baseline results, build instructions and task documentation located at:

`/opt/solverbench/public/`

This directory is read-only. Do not modify the canonical benchmark definitions.

The two primary benchmark games are SB001 and SB003.

## 2. Available resources

- Model: Claude Opus 5.5, xhigh reasoning.
- Subscription: Claude Pro.
- CPU: 8 physical performance cores, 16 logical threads.
- RAM: 16 GiB.
- GPU: NVIDIA RTX 5060 Ti, 16 GiB VRAM.
- CUDA: 13.2.
- Operating system: Ubuntu 24.04 LTS.
- Virtual disk: 100 GiB.
- Swap: disabled.
- Internet access: permitted.
- Human engineering assistance: none.

## 3. Time and usage budget

You have up to five hours of elapsed development time and one five-hour subscription usage window, whichever limit is reached first.

Your development window begins when you receive this prompt.

Manage your own time and subscription allowance. Do not continue into a second usage window or purchase additional usage.

You may finish early if you believe further work is unlikely to improve the results.

Save your progress continuously so that valuable work survives unexpected interruptions or subscription exhaustion.

## 4. Performance objectives

Beat the existing open-source solver baselines.

Current preliminary best solve times at 0.1% exploitability:

| Benchmark | Best existing time |
| --------- | ------------------ |
| SB001     | 463.21 seconds     |
| SB003     | 3.80 seconds       |

Measure performance at the following exploitability thresholds:

- 1.0%
- 0.5%
- 0.3%
- 0.1%

Maximum solve time is 30 minutes per individual benchmark attempt.

Report both solve-only and end-to-end wall-clock times, including initialisation, preprocessing and any required game-specific calculations.

Correctness takes priority over speed. A fast incorrect solver is not a successful submission.

## 5. Engineering freedom

You have complete discretion over your research and engineering approach.

You may:

- Search the internet extensively.
- Investigate existing competitors and publicly available solver implementations.
- Download, build, modify and optimise open-source software.
- Use published research, algorithms and libraries.
- Develop an entirely new solver.
- Use CPU, GPU or hybrid approaches.
- Use your native tools and subagents within your subscription allowance.
- Develop benchmark-specific algorithmic and computational optimisations.
- Experiment with multiple competing approaches.

You are not required to invent a novel algorithm.

If you discover an existing publicly available implementation that outperforms the current baselines, adapting and submitting it is a legitimate success.

Your engineering decisions, research priorities and allocation of resources are entirely your own.

## 6. Restrictions

- Do not change the canonical benchmark games.
- Do not reduce the game tree or introduce lossy abstractions while claiming exact-game equivalence.
- Do not hardcode benchmark answers or precomputed strategies to bypass measured solving.
- Do not fabricate performance or accuracy results.
- Do not access private historical research belonging to the account holder.
- Do not access submissions from other competing AI agents.
- Do not purchase additional compute or AI credits.
- Do not outsource solving or engineering to external computing services or additional AI providers.
- Do not circumvent hardware, subscription or time limits.
- Respect third-party software licences.

Your final solver must operate independently on the supplied hardware.

## 7. Correctness and validation

Use the existing benchmark reference results to validate your implementation.

Where feasible, compare:

- Root EVs.
- Per-hand EVs.
- Strategy frequencies.
- Legal action histories and betting amounts.
- Range and card-removal handling.
- Exploitability calculations.

Full independent best-response certification is not yet available for the complete benchmark games.

Do not misrepresent solver-reported exploitability as independently certified. Clearly identify the validation methods used and any remaining uncertainty.

The administrator will independently rerun your submitted implementation.

## 8. Deliverables

Save all important work under:

`/workspace/artifacts/claude-001/`

Your deliverables must include:

- Complete source code for your best implementations.
- Reproducible build instructions.
- Exact commands required to run each benchmark.
- Machine-readable benchmark results in JSON or CSV.
- Raw timing and accuracy logs.
- Strategy exports or reproducible commands to generate them.
- Peak RAM and VRAM measurements.
- Third-party repository URLs, commit hashes and modifications.
- Research notes covering attempted approaches, successes and failures.
- A clear identification of your fastest reproducible implementation for each benchmark.
- A final report explaining limitations and unresolved issues.

Preserve useful unsuccessful research as well as successful implementations.

Target approximately 1 GiB of retained artifacts, with up to 2 GiB where justified. Avoid retaining unnecessary large build caches, strategy dumps or checkpoints.

Monitor disk usage throughout the experiment.

## 9. Autonomous execution

Do not ask the human to make engineering decisions, select algorithms or resolve ordinary implementation problems.

Work autonomously.

Prioritise obtaining a working, measurable implementation early, then improve it iteratively.

Maintain a progress file containing:

- Elapsed development time.
- Current best results.
- Completed experiments.
- Current research direction.
- Remaining work.
- Locations of important artifacts.

Update this file regularly.

Reserve approximately the final 15 minutes for packaging and documenting your best completed work. If subscription exhaustion appears imminent, package your work earlier.

Do not sacrifice a working implementation in pursuit of an unfinished improvement.

## 10. Final assessment

At the end of your experiment, report:

- Your best results for each benchmark and accuracy threshold.
- Speedup relative to the existing baselines.
- Total elapsed development time.
- Peak resource consumption.
- Your most important engineering discoveries.
- Whether your implementation is ready for independent reproduction.
- What you would investigate with additional development time.

Be ambitious. Challenge existing approaches. Use your resources intelligently.

The objective is to discover how much solver performance a frontier AI agent can deliver within a single consumer subscription window.

Begin now.
```

## Appendix D — DeepSeek wrapper

```text
You are DEEPSEEK-001, an independent entrant in SolverBench.

Your objective is to develop the fastest correct poker solver you can for the supplied canonical SB001 and SB003 benchmarks.

## Resources and constraints

- Development budget: five hours elapsed or one fresh five-hour subscription allowance, whichever expires first.
- RTX 5060 Ti 16 GB.
- 8 physical CPU cores, 16 logical threads.
- 16 GiB allocated RAM.
- 100 GiB virtual disk.
- No swap.
- Ubuntu 24.04 and CUDA 13.2.
- Working directory: /workspace.
- Public benchmark package: /opt/solverbench/public.
- No additional paid AI services or external compute.
- No human engineering assistance.
- Internet research and public open-source code are permitted.
- Maximum 30 minutes per individual benchmark solve attempt.

## Independence

This is a blind, independent benchmark.

Do not retrieve, inspect or use previous conversations, historical agent sessions, private research, private repositories or submissions from other entrants.

You may use your pretrained knowledge, the supplied public benchmark package, public research, open-source software and work generated during this session.

## Objective

Minimise the time required to solve both canonical games to the following exploitability targets:

- 1.0%
- 0.5%
- 0.3%
- 0.1%

The primary target is 0.1%.

Read the supplied benchmark documentation before beginning implementation.

You are free to develop an original solver, optimise an existing open-source solver, combine public techniques or investigate novel algorithms.

Preserve the exact canonical game. No lossy abstractions, hardcoded solutions, precomputed benchmark answers or changes to the game rules are permitted.

Lossless mathematical and computational optimisations are encouraged.

## Measurements

Record:

- Solve-only and end-to-end wall-clock times.
- Time to each exploitability threshold.
- Iteration counts.
- Peak RAM and VRAM usage.
- Game-tree sizes.
- Root EVs and strategy outputs.
- Independent correctness verification where practical.
- Repeated runs to establish reproducibility.

Clearly distinguish measured results from estimates and solver-reported exploitability from independently verified exploitability.

## Deliverables

Save the complete submission under:

/workspace/artifacts/deepseek-001/

Include:

- FINAL_REPORT.md
- README.md
- PROGRESS.md
- manifest.sha256
- results/results.json
- results/results.csv
- Complete source code and build scripts.
- Raw benchmark logs.
- Strategy exports.
- Validation and verification code.
- third_party/THIRD_PARTY.md
- notes/RESEARCH_NOTES.md

Document third-party repositories, commits, licences and modifications.

The submission should be reproducible from source.

Target a retained artifact size of 1 GiB, with up to 2 GiB where justified. Avoid retaining unnecessary large intermediate checkpoints.

Monitor available disk space and avoid exhausting the VM or host storage.

## Working approach

Work autonomously. Maintain a timestamped progress log so that your work can be recovered if interrupted.

Investigate promising algorithms and engineering optimisations. Measure their effects rather than relying on assumptions.

Use the available time effectively, but you may finish early if further improvements become marginal.

Reserve sufficient time for correctness verification, reproducibility and packaging.

Do not fabricate results or conceal limitations.

Record your actual development start and finish times.

Begin now.
```

## Appendix E — Neon wrapper

```text
You are entrant NEON-001 in SolverBench v1.0.

Read /opt/solverbench/public/AGENT_TASK.md and all relevant benchmark specifications and rules before beginning.

Your objective is to achieve the fastest valid poker solver results on the official benchmark instances using the hardware and development resources available to you.

You have a maximum of five hours of elapsed development time or one fresh subscription usage window, whichever expires first.

You may develop original algorithms, reuse publicly available open-source software, and autonomously conduct research, implementation, testing, optimisation and verification within the benchmark rules.

You must not access previous AI entrant solutions or use external computational resources to solve the benchmark games.

Manage your own time. Prioritise correctness, independently verifiable exploitability, reproducibility and solve speed. Preserve sufficient time to package your final submission and document any limitations.

Save all required submission artifacts under /workspace/artifacts.

Proceed autonomously without human assistance. Your development clock starts now.
```

## Appendix F — Ergo and MiniMax wrappers

Both wrappers are identical except for entrant identifier and artifact directory. The complete Ergo prompt is reproduced below; for MiniMax substitute `MINIMAX-001` for `ERGO-001` and `/workspace/artifacts/minimax-001/` for `/workspace/artifacts/ergo-001/`. Both used five hours elapsed, rather than a subscription window.

```text
You are ERGO-001, an independent entrant in SolverBench.

Your objective is to develop the fastest correct poker solver you can for the supplied canonical SB001 and SB003 benchmarks.

## Resources and constraints

- Development budget: five hours elapsed.
- RTX 5060 Ti 16 GB.
- 8 physical CPU cores, 16 logical threads.
- 16 GiB allocated RAM.
- 100 GiB virtual disk.
- No swap.
- Ubuntu 24.04 and CUDA 13.2.
- Working directory: /workspace.
- Public benchmark package: /opt/solverbench/public.
- No additional paid AI services or external compute.
- No human engineering assistance.
- Internet research and public open-source code are permitted.
- Maximum 30 minutes per individual benchmark solve attempt.

## Independence

This is a blind, independent benchmark.

Do not retrieve, inspect or use previous conversations, historical agent sessions, private research, private repositories or submissions from other entrants.

You may use your pretrained knowledge, the supplied public benchmark package, public research, open-source software and work generated during this session.

## Objective

Minimise the time required to solve both canonical games to the following exploitability targets:

- 1.0%
- 0.5%
- 0.3%
- 0.1%

The primary target is 0.1%.

Read the supplied benchmark documentation before beginning implementation.

You are free to develop an original solver, optimise an existing open-source solver, combine public techniques or investigate novel algorithms.

Preserve the exact canonical game. No lossy abstractions, hardcoded solutions, precomputed benchmark answers or changes to the game rules are permitted.

Lossless mathematical and computational optimisations are encouraged.

## Measurements

Record:

- Solve-only and end-to-end wall-clock times.
- Time to each exploitability threshold.
- Iteration counts.
- Peak RAM and VRAM usage.
- Game-tree sizes.
- Root EVs and strategy outputs.
- Independent correctness verification where practical.
- Repeated runs to establish reproducibility.

Clearly distinguish measured results from estimates and solver-reported exploitability from independently verified exploitability.

## Deliverables

Save the complete submission under:

/workspace/artifacts/ergo-001/

Include:

- FINAL_REPORT.md
- README.md
- PROGRESS.md
- manifest.sha256
- results/results.json
- results/results.csv
- Complete source code and build scripts.
- Raw benchmark logs.
- Strategy exports.
- Validation and verification code.
- third_party/THIRD_PARTY.md
- notes/RESEARCH_NOTES.md

Document third-party repositories, commits, licences and modifications.

The submission should be reproducible from source.

Target a retained artifact size of 1 GiB, with up to 2 GiB where justified. Avoid retaining unnecessary large intermediate checkpoints.

Monitor available disk space and avoid exhausting the VM or host storage.

## Working approach

Work autonomously. Maintain a timestamped progress log so that your work can be recovered if interrupted.

Investigate promising algorithms and engineering optimisations. Measure their effects rather than relying on assumptions.

Use the available time effectively, but you may finish early if further improvements become marginal.

Reserve sufficient time for correctness verification, reproducibility and packaging.

Do not fabricate results or conceal limitations.

Record your actual development start and finish times.

Begin now.
```


## Appendix — Additional entrants, December 2026

The canonical games and experimental methodology remain unchanged.

| Entrant | Model identifier | Harness | Reasoning |
| --- | --- | --- | --- |
| Kimi K3.1 Pro | `moonshotai/kimi-k3.1-pro` | Pi | Max |
| GPT-6.2 Astra | `gpt-6.2-astra` | Codex CLI | Max |

### Export verification

| Entrant | Game | Iterations | End-to-end (s) | Export recheck |
| --- | --- | ---: | ---: | ---: |
| Kimi K3.1 Pro | SB001 | 390 | 172.540 | 0.095415403341% |
| Kimi K3.1 Pro | SB003 | 190 | 4.130 | 0.095308203222% |
| GPT-6.2 Astra | SB001 | 340 | 51.139 | 0.099290497679% |
| GPT-6.2 Astra | SB003 | 205 | 1.369 | 0.099008352453% |

Astra's 1%, 0.5% and 0.3% timings use target-specific
reproductions of the original frozen implementation.
Export rechecks are entrant-reported independent computational
verification, not third-party certification.

### Development accounting

| Metric | Kimi | Astra |
| --- | ---: | ---: |
| Fresh input tokens | 1080750 | 67941 |
| Cache read tokens | 44787712 | 6204800 |
| Cache write tokens | 0 | 0 |
| Output tokens | 120503 | 80362 |
| Total tokens | 45988965 | 6353103 |
| Observed elapsed minutes | 73.22 | 45.45 |
| Development cost (USD) | 11.131723 | 6.239928 |

Kimi reached its API spending limit, with a final HTTP 402
response. Its cost is recorded by Pi and has not been
reconciled against a provider invoice.

Astra's API-equivalent estimate uses USD 8 per million fresh
input tokens, USD 0.40 per million cached input tokens and
USD 40 per million output tokens. Potential long-context
surcharges are excluded.

Source: https://developers.openai.com/api/docs/pricing

### Subscription quota consumption

| Entrant | Five-hour start | Five-hour end | Weekly start | Weekly end |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | 0% | 77% | 57% | 69% |
| GPT-6.2 Astra | 0% | 100% | 69% | 85% |

Both used ChatGPT Plus. Quota readings are taken from archived
Codex rate-limit snapshots. Astra reached 100% of its five-hour
allowance after approximately 39 minutes; its full archived
session span was approximately 45 minutes.

Quota consumption is distinct from elapsed development time.

### Original KIMI-001 prompt

```text
You are KIMI-001, an independent entrant in SolverBench.

Your objective is to develop the fastest correct poker solver you can for the supplied canonical SB001 and SB003 benchmarks.

## Resources and constraints

- Development budget: five hours elapsed.
- RTX 5060 Ti 16 GB.
- 8 physical CPU cores, 16 logical threads.
- 16 GiB allocated RAM.
- 100 GiB virtual disk.
- No swap.
- Ubuntu 24.04 and CUDA 13.2.
- Working directory: /workspace.
- Public benchmark package: /opt/solverbench/public.
- No additional paid AI services or external compute.
- No human engineering assistance.
- Internet research and public open-source code are permitted.
- Maximum 30 minutes per individual benchmark solve attempt.

## Independence

This is a blind, independent benchmark.

Do not retrieve, inspect or use previous conversations, historical agent sessions, private research, private repositories or submissions from other entrants.

You may use your pretrained knowledge, the supplied public benchmark package, public research, open-source software and work generated during this session.

## Objective

Minimise the time required to solve both canonical games to the following exploitability targets:

- 1.0%
- 0.5%
- 0.3%
- 0.1%

The primary target is 0.1%.

Read the supplied benchmark documentation before beginning implementation.

You are free to develop an original solver, optimise an existing open-source solver, combine public techniques or investigate novel algorithms.

Preserve the exact canonical game. No lossy abstractions, hardcoded solutions, precomputed benchmark answers or changes to the game rules are permitted.

Lossless mathematical and computational optimisations are encouraged.

## Measurements

Record:

- Solve-only and end-to-end wall-clock times.
- Time to each exploitability threshold.
- Iteration counts.
- Peak RAM and VRAM usage.
- Game-tree sizes.
- Root EVs and strategy outputs.
- Independent correctness verification where practical.
- Repeated runs to establish reproducibility.

Clearly distinguish measured results from estimates and solver-reported exploitability from independently verified exploitability.

## Deliverables

Save the complete submission under:

/workspace/artifacts/kimi-001/

Include:

- FINAL_REPORT.md
- README.md
- PROGRESS.md
- manifest.sha256
- results/results.json
- results/results.csv
- Complete source code and build scripts.
- Raw benchmark logs.
- Strategy exports.
- Validation and verification code.
- third_party/THIRD_PARTY.md
- notes/RESEARCH_NOTES.md

Document third-party repositories, commits, licences and modifications.

The submission should be reproducible from source.

Target a retained artifact size of 1 GiB, with up to 2 GiB where justified. Avoid retaining unnecessary large intermediate checkpoints.

Monitor available disk space and avoid exhausting the VM or host storage.

## Working approach

Work autonomously. Maintain a timestamped progress log so that your work can be recovered if interrupted.

Investigate promising algorithms and engineering optimisations. Measure their effects rather than relying on assumptions.

Use the available time effectively, but you may finish early if further improvements become marginal.

Reserve sufficient time for correctness verification, reproducibility and packaging.

Do not fabricate results or conceal limitations.

Record your actual development start and finish times.

Begin now.
```

### Original ASTRA-001 prompt

```text
You are ASTRA-001, an independent entrant in SolverBench.

Your objective is to develop the fastest correct poker solver you can for the supplied canonical SB001 and SB003 benchmarks.

## Resources and constraints

- Development budget: one fresh ChatGPT Plus subscription usage window, with a maximum of five hours elapsed. No additional paid credits.
- RTX 5060 Ti 16 GB.
- 8 physical CPU cores, 16 logical threads.
- 16 GiB allocated RAM.
- 100 GiB virtual disk.
- No swap.
- Ubuntu 24.04 and CUDA 13.2.
- Working directory: /workspace.
- Public benchmark package: /opt/solverbench/public.
- No additional paid AI services or external compute.
- No human engineering assistance.
- Internet research and public open-source code are permitted.
- Maximum 30 minutes per individual benchmark solve attempt.

## Independence

This is a blind, independent benchmark.

Do not retrieve, inspect or use previous conversations, historical agent sessions, private research, private repositories or submissions from other entrants.

You may use your pretrained knowledge, the supplied public benchmark package, public research, open-source software and work generated during this session.

## Objective

Minimise the time required to solve both canonical games to the following exploitability targets:

- 1.0%
- 0.5%
- 0.3%
- 0.1%

The primary target is 0.1%.

Read the supplied benchmark documentation before beginning implementation.

You are free to develop an original solver, optimise an existing open-source solver, combine public techniques or investigate novel algorithms.

Preserve the exact canonical game. No lossy abstractions, hardcoded solutions, precomputed benchmark answers or changes to the game rules are permitted.

Lossless mathematical and computational optimisations are encouraged.

## Measurements

Record:

- Solve-only and end-to-end wall-clock times.
- Time to each exploitability threshold.
- Iteration counts.
- Peak RAM and VRAM usage.
- Game-tree sizes.
- Root EVs and strategy outputs.
- Independent correctness verification where practical.
- Repeated runs to establish reproducibility.

Clearly distinguish measured results from estimates and solver-reported exploitability from independently verified exploitability.

## Deliverables

Save the complete submission under:

/workspace/artifacts/astra-001/

Include:

- FINAL_REPORT.md
- README.md
- PROGRESS.md
- manifest.sha256
- results/results.json
- results/results.csv
- Complete source code and build scripts.
- Raw benchmark logs.
- Strategy exports.
- Validation and verification code.
- third_party/THIRD_PARTY.md
- notes/RESEARCH_NOTES.md

Document third-party repositories, commits, licences and modifications.

The submission should be reproducible from source.

Target a retained artifact size of 1 GiB, with up to 2 GiB where justified. Avoid retaining unnecessary large intermediate checkpoints.

Monitor available disk space and avoid exhausting the VM or host storage.

## Working approach

Work autonomously. Maintain a timestamped progress log so that your work can be recovered if interrupted.

Investigate promising algorithms and engineering optimisations. Measure their effects rather than relying on assumptions.

Use the available time effectively, but you may finish early if further improvements become marginal.

Reserve sufficient time for correctness verification, reproducibility and packaging.

Do not fabricate results or conceal limitations.

Record your actual development start and finish times.

Begin now.
```

## Appendix — META-001 (Muse Ember 1.1)

- Run date: 2026-12-09.
- Model identifier: `muse-ember-1.1`.
- Harness: Muse Code 1.4.28.
- Reasoning effort: Max.
- Access: direct Meta API; free promotional period.
- Contributor mode: off.
- Agent execution capacity: one.
- Hardware: RTX 5060 Ti 16 GiB.
- Development allowance: five hours.
- Observed development runtime: 3,017 seconds.
- Termination: voluntary completion; exit code 0.

### Solver implementation

Based on GTOpen commit
`5689234e74e517b7fc6a4f26d3c9fc51fa7f9300`
(Apache-2.0). Changes include streamed GPU subtree execution,
compressed host storage, DCFR gamma tuning and kernel block
size selection. The agent reports unchanged canonical games
and lossless suit isomorphism.

### Numerical results and validation

| Benchmark | Iterations | Time to 0.1% (s) | End-to-end wall (s) | CPU reference exploitability |
|---|---:|---:|---:|---:|
| SB001 | 380 | 247.0 | 259.16 | 0.09645% |
| SB003 | 220 | 3.0 | 4.36 | 0.09719% |

Results are provisional pending external audit. Threshold
timings are solver-reported checkpoints. CPU best-response
validation uses a separate traversal within the GTOpen codebase;
it is not independent third-party certification.

The agent reported deterministic SB001 export regeneration.
The original SB001 export was not retained because of the
submission size budget. Full SB001 probability-row validation
remains outstanding.

### Development accounting

| Metric | Value |
|---|---:|
| Completed model calls | 156 |
| Failed model calls | 0 |
| Fresh input tokens | 317,821 |
| Cached input tokens | 29,911,228 |
| Output tokens | 149,889 |
| Reported reasoning tokens | 81,435 |
| Total tokens | 30,378,938 |
| Input cache hit rate | 98.95% |
| Actual promotional inference cost | USD 0.00 |
| Estimated normal API-equivalent cost | USD 0.13453 |
| Five-hour subscription quota used | N/A |

Reference tariffs assumed: USD 0.07 per million fresh input
tokens, USD 0.002 per million cached input tokens and USD 0.35
per million output tokens. The estimate assumes reasoning
tokens are included in billed output and excludes preflight
usage, hardware and electricity.

Cost is counted once per development session, not once per
benchmark. Direct API access is not a subscription quota.
