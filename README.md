# GTOSolve Bench v0.1

**Initial release · December 2026**

A benchmark of poker solvers and AI agents' ability to develop them. Agents had up to five hours (or one subscription window), internet access and permission to use public code. Each entrant represents one submitted development attempt. The original six entrants finished voluntarily within their development allowance.

Development: i7-14700F (8 P-cores / 16 threads allocated), 16 GiB RAM, RTX 5060 Ti 16 GB, Ubuntu 24.04. Solve limit: 30 minutes. Selected GPU implementations were also tested on a separate RTX 5090 32 GB system (Ryzen 9 7900, 8 cores / 16 threads, ~59 GiB RAM available).

## SB001 — single-raised pot

BTN vs BB · K♠5♦2♣ · 5 BB pot · 97.5 BB effective stack remaining · 1 bet/raise size: 50% of pot

| Solver/model | Type | Harness | Reasoning | Hardware | 1% (s) | 0.5% (s) | 0.3% (s) | 0.1% (s) | Peak RAM (GiB) | Peak VRAM (GiB) | Agent runtime | Est. development/API cost (USD) | 5h quota used (%) |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5090 | 1.950 | 2.515 | 3.079 | 6.173 | 0.35 | 9.22 | 1h 14m | $5.90 | 77 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5090 | 3.713 | 4.633 | 5.549 | 9.757 | 2.68 | 6.26 | 1h 50m | $15.33 | 53 |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5090 | 3.271 | 4.150 | 5.410 | 10.548 | 0.20 | 6.64 | 1h 38m | $22.73 | 63 |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5060 Ti | 8.524 | 10.986 | 13.445 | 26.912 | 0.35 | 8.87 | 1h 14m | $5.90 | 77 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5060 Ti | 12.564 | 15.056 | 18.984 | 33.713 | 2.68 | 5.81 | 1h 50m | $15.33 | 53 |
| GTOpen | Open source | — | — | RTX 5090 | 11.5 | 16.3 | 21.1 | 38.3 | 15.43 | 24.22 | — | — | — |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5060 Ti | 12.882 | 16.343 | 21.317 | 41.612 | 0.20 | 6.29 | 1h 38m | $22.73 | 63 |
| GPT-6.2 Astra | AI | Codex CLI | Max | RTX 5060 Ti | 15.107 | 21.126 | 27.129 | 50.077 | 0.74 | 8.37 | 0h 45m | $6.24 | 100 |
| Amazon Ergo 1.0 | AI | Pi | Max | RTX 5060 Ti | 35.2 | 49.3 | 63.4 | 112.9 | 4.32 | 14.81 | 2h 21m | $4.25 | N/A |
| Kimi K3.1 Pro | AI | Pi | Max | RTX 5060 Ti | 38.400 | 51.200 | 68.300 | 166.500 | 9.97 | 13.75 | 1h 13m | $11.13 | N/A |
| Muse Ember 1.1 | AI | Muse Code | Max | RTX 5060 Ti | 71.600 | 97.600 | 130.000 | 247.000 | 10.36 | 14.55 | 0h 50m | $0.13 | N/A |
| b-inary/postflop-solver | Open source | — | — | i7 8C | 118.267 | 162.930 | 207.831 | 463.214 | 5.76 | N/A | — | — | — |
| MiniMax M4* | AI | Pi | Max | RTX 5060 Ti | 113.367 | 178.038 | 253.510 | 598.496 | 0.18 | 11.75 | 2h 47m | $4.27 | N/A |
| GTOpen | Open source | — | — | i7 8C | 396.4 | 563.3 | 729.5 | 1318.8 | 9.39 | N/A | — | — | — |
| DeepSeek V4.1 Flash | AI | Pi | Max | RTX 5090 | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
| GTOpen | Open source | — | — | RTX 5060 Ti | OOM | OOM | OOM | OOM | — | — | — | — | — |
| DeepSeek V4.1 Flash | AI | Pi | Max | RTX 5060 Ti | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
| DeepSeek V4.1 Flash | AI | Pi | Max | i7 8C | 205.390 | 266.986 | 328.934 | DNF | 10.24 | N/A | 1h 04m | $0.29 | — |
| TexasSolver | Open source | — | — | i7 4T | 610.807 | 841.170 | 1149.810 | DNF | 13.61 | N/A | — | — | — |
| TexasSolver | Open source | — | — | i7 8T | OOM | OOM | OOM | OOM | 14.61 | N/A | — | — | — |
## SB003 — three-bet pot

BTN vs BB · A♠K♦7♠ · 20 BB pot · 90 BB effective stack remaining · 1 bet/raise size: 50% of pot

| Solver/model | Type | Harness | Reasoning | Hardware | 1% (s) | 0.5% (s) | 0.3% (s) | 0.1% (s) | Peak RAM (GiB) | Peak VRAM (GiB) | Agent runtime | Est. development/API cost (USD) | 5h quota used (%) |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5090 | 0.105 | 0.105 | 0.137 | 0.262 | 0.28 | 0.86 | 1h 14m | $5.90 | 77 |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5090 | 0.087 | 0.129 | 0.159 | 0.286 | 0.18 | 0.88 | 1h 38m | $22.73 | 63 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5090 | 0.144 | 0.193 | 0.291 | 0.471 | 0.31 | 0.73 | 1h 50m | $15.33 | 53 |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5060 Ti | 0.221 | 0.220 | 0.288 | 0.556 | 0.28 | 0.51 | 1h 14m | $5.90 | 77 |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5060 Ti | 0.241 | 0.355 | 0.440 | 0.789 | 0.18 | 0.53 | 1h 38m | $22.73 | 63 |
| GTOpen | Open source | — | — | RTX 5090 | 0.3 | 0.4 | 0.5 | 1.0 | 1.17 | 1.56 | — | — | — |
| GPT-6.2 Astra | AI | Codex CLI | Max | RTX 5060 Ti | 0.344 | 0.472 | 0.574 | 1.037 | 0.48 | 0.66 | 0h 45m | $6.24 | 100 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5060 Ti | 0.505 | 0.692 | 0.907 | 1.607 | 0.31 | 0.34 | 1h 50m | $15.33 | 53 |
| Amazon Ergo 1.0 | AI | Pi | Max | RTX 5060 Ti | 1.0 | 1.3 | 1.7 | 3.2 | 0.55 | 0.68 | 2h 21m | $4.25 | N/A |
| Muse Ember 1.1 | AI | Muse Code | Max | RTX 5060 Ti | 0.800 | 1.200 | 1.500 | 3.000 | 1.18 | 0.96 | 0h 50m | $0.13 | N/A |
| Kimi K3.1 Pro | AI | Pi | Max | RTX 5060 Ti | 1.000 | 1.800 | 2.200 | 3.200 | 0.88 | 0.93 | 1h 13m | $11.13 | N/A |
| GTOpen | Open source | — | — | RTX 5060 Ti | 1.0 | 1.5 | 2.0 | 3.8 | 1.18 | 1.21 | — | — | — |
| b-inary/postflop-solver | Open source | — | — | i7 8C | 4.132 | 4.719 | 6.491 | 12.423 | 0.22 | N/A | — | — | — |
| DeepSeek V4.1 Flash (isolated) | AI | Pi | Max | i7 8C | — | — | — | 21.900 | — | N/A | 1h 04m | $0.29 | — |
| GTOpen | Open source | — | — | i7 8C | 8.4 | 12.4 | 15.1 | 29.6 | 0.58 | N/A | — | — | — |
| MiniMax M4* | AI | Pi | Max | RTX 5060 Ti | 5.344 | 8.539 | 12.536 | 32.525 | 0.18 | 0.79 | 2h 47m | $4.27 | N/A |
| TexasSolver | Open source | — | — | i7 8C | 12.573 | 19.393 | 28.551 | 72.131 | 0.58 | N/A | — | — | — |
| DeepSeek V4.1 Flash | AI | Pi | Max | RTX 5090 | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
| DeepSeek V4.1 Flash | AI | Pi | Max | RTX 5060 Ti | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
\* MiniMax M4: provisional solver-reported results; checkpoint times include setup. Final policies were not verified and root EVs differ from reference values.

Times are seconds to the first recorded exploitability checkpoint. Verification methods and process wall times are in the methodology. RTX 5090 times are five-run medians. DNF = target not reached; OOM = out of memory; N/I = no GPU implementation; N/A = not applicable; — = not recorded. 8C = allocated CPU cores; T = solver threads.

Peak RAM is process RSS; peak VRAM is sampled device memory. Agent runtime is the elapsed span of relevant archived session events. Development/API cost is per session: estimated for the original four entrants and provider-reported for Ergo and MiniMax.

DeepSeek SB003 timings use the isolated run. Ergo and MiniMax were tested on RTX 5060 Ti only.

Kimi and Astra were tested on RTX 5060 Ti only. Astra's 1%, 0.5% and 0.3% timings are target-specific reproductions of its frozen original implementation.

Kimi reached its API spending limit after approximately $11.13 in session-recorded costs. Astra reached 100% of its five-hour subscription quota. Quota percentages measure provider-reported consumption, not elapsed time. N/A = not applicable; — = not recorded. Astra's API-equivalent cost uses standard short-context tariffs, excluding potential long-context surcharges.

## External commercial reference (as measured by Lucid)

| Solver | Hardware | 0.5% (s) | 0.3% (s) | 0.1% (s) |
| --- | --- | ---: | ---: | ---: |
| Lucid MAX | Consumer GPU, exact model undisclosed | 0.73 | 1.0 | 2.2 |
| PioSOLVER 2 Edge v2.0.8 | AMD EPYC 9454P | 69 | 80 | 137 |

Source: [Lucid white paper](https://lucidpoker.com/max-whitepaper), SB001 flop and nominal stack depth. Pio v2.0.8: one solve; Lucid: three-run mean. Pio v3 was not tested. Exact benchmark equivalence has not been established.

## Validation

Across 5,166 matched hand EV comparisons against GTO+, mean absolute differences by solver/game ranged from 0.0011 to 0.0054 BB; the largest individual difference was 0.0697 BB. The comparison is approximate: GTO+ rounds two SB001 raises to 37 and 76 BB, and SB001 BTN reference EVs are conditional on a BB check.

[Methodology](METHODOLOGY.md) includes verification methods, iteration counts, export sizes, agent prompts and development costs.



## Further information

[Methodology](METHODOLOGY.md) · [SB001 specification](SB001.json) · [SB003 specification](SB003.json) · [Machine-readable results](results.csv) · [Changelog](CHANGELOG.md)

Feedback, comparable submissions and research enquiries are welcome at [research@gtosolve.com](mailto:research@gtosolve.com) or via [GitHub issues](https://github.com/GTOSolve/benchmark/issues).

## Licence

The original game specifications, published aggregate benchmark data and original methodology text are licensed under the [Creative Commons Attribution 4.0 International Licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), to the extent GTOSolve holds the relevant rights. Third-party material, GTOSolve branding, website software, solver implementations and unpublished research are excluded.

Suggested attribution: **GTOSolve Bench v0.1 (2026)** — https://gtosolve.com. Include the licence link and indicate any changes when reusing the material.


Muse Ember 1.1 (META-001) was tested on RTX 5060 Ti using Muse Code 1.4.28 at maximum reasoning effort. It finished voluntarily after 50m 17s. Actual inference cost was $0.00 under the Meta API promotion; estimated normal API-equivalent cost was $0.13453 for the entire development session. Results are provisional pending external audit. The agent reported CPU reference validation on both games; the SB001 export requires regeneration.
