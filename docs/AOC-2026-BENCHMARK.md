# AoC 2026 Multi-Model Benchmark Report

Puzzle- and input-free comparison of **12 models** on all **12 days of Advent of Code 2026** (23 model-solved parts + Day 12 Part 2's model-free final button = 24 stars), run on BoC's production Raspberry Pi 5 (`boc@boc.local`, Node 26.11.1, Docker solver image `sha256:7e4e65ecaffd…`) using the **GitHub Copilot** subscription.

- **Machine-readable dataset:** [`aoc-2026-benchmark.json`](aoc-2026-benchmark.json) (`schemaVersion: 1`, 12 model summaries, 144 model×day rollups, and 288 model×part records).
- **Baseline (`gpt-6.1-sol`, `low`):** Recorded during the unattended live AoC 2026 event (`2026-12-01` to `2026-12-12`, Pi SDK `1.3.0`).
- **Replay candidates (11 models):** Executed sequentially on `2026-12-12` via `boc replay` (Pi SDK `1.10.0`) from cheapest to most expensive against cached AoC 2026 statements, inputs, and accepted answers, with **zero AoC network requests**.
- **Privacy:** Per BoC's boundaries, no puzzle statements, personal inputs, or accepted answers appear in this report or in `aoc-2026-benchmark.json`. Full transcripts and generated solver code are archived privately on the Pi under `~boc/boc/var/bench/aoc2026-*/`.

---

## 1. Headline Findings

1. **`gpt-6.1-sol` (`low`) remains #1 in end-to-end speed and turn efficiency among full-event finishers:** It solved all **23/23** parts (**24/24 stars**) on the first submission in **339.1 s (5m 39s)** of pure solve time (**164.3 s** on the 17-part common subset — fastest of all models), averaging **2.43 turns/part** for **32.38 Copilot AI credits ($0.32)**.
2. **`gpt-6.1-terra` (`medium`) is the strongest mid-tier all-rounder:** It solved **23/23** parts first-try in **478.7 s (7m 59s)** with a **9.1 s median part time** (faster median than `gpt-6.1-sol`'s 10.3 s) for **25.88 credits ($0.26)** — **20% cheaper** than `gpt-6.1-sol`.
3. **Lightweight models with `high` reasoning punched far above their weight:**
   - **`claude-haiku-5.5` (`high`)** solved **23/23 parts (24/24 stars) with 100% first-submission accuracy (0 wrong answers)**, an **8.5 s median part time**, and **8.81 credits ($0.09)** — **3.7× cheaper** than `gpt-6.1-sol`.
   - **`gpt-6-luna` (`high`)** solved **23/23 parts (24/24 stars)** for **8.27 credits ($0.08)** — **3.9× cheaper** than `gpt-6.1-sol` — needing a second attempt only on Day 12 Part 1.
   - **`mai-code-2-flash` (`high`)**, at **$0.05/$0.25 per 1M tokens** (40× cheaper than Sol), solved **22/23 parts (all of Days 1–11) with zero wrong submissions** for **11.73 credits ($0.12)** total (**5.01 credits / $0.05** across Days 1–11), failing only Day 12 Part 1 via 10-minute attempt timeouts.
4. **`mai-code-2` (`medium`), `claude-sonnet-5.5` (`low`), and `gemini-4-neon` (`low`) also achieved flawless 23/23 first-try sweeps:**
   - **`mai-code-2` (`medium`):** 23/23 first-try in **1058.1 s** for **23.77 credits ($0.24)**.
   - **`claude-sonnet-5.5` (`low`):** 23/23 first-try with the **fastest median part time in the entire benchmark (6.3 s/part)**, spending **75.11 credits ($0.75)** (one 543 s outlier on Day 9 Part 2).
   - **`gemini-4-neon` (`low`):** 23/23 first-try in **650.8 s (2.52 turns/part)**, spending **131.79 credits ($1.32)**.
5. **Extraordinary precision across the board:** Across all 11 executed models and **227 completed scored parts**, **226 were solved (99.6%)**, **224 were solved on the first submission (98.7%)**, and **only 1 wrong answer was submitted in the entire benchmark** (`gpt-6-luna`, Day 12 Part 1 Attempt 1). BoC's `proposeOnSuccess` + example-verification prompt prevented guessing even when smaller models timed out.
6. **Budget & reservation dynamics (`668.81 / 767.62` replay credits spent, 0 held reservations):**
   - Running cheapest-first ensured all lightweight and mid-price models completed all 12 days first.
   - Three pricier models with weaker Copilot prompt-cache economics or large worst-tier reservations — `gemini-4-hydrogen` (**19/19** completed parts first-try), `grok-4.7` (**18/18** first-try), and `gemini-4-carbon` (**17/17** first-try, **2.06 turns/part**) — hit per-model or global reservation headroom caps (`assumedMaxOutputTokens: 32000`, `safetyFactor: 1.5`) without a single wrong answer.
   - After `gemini-4-carbon` finished with **98.82 credits** remaining in the `767.62`-credit global replay pool, the driver cleanly skipped `claude-opus-5.5` (`minimumAttemptCredits = 102.0`) rather than risking an over-budget call.

---

## 2. Overall Leaderboard

*Sorted by solved parts, first-try accuracy, total solve time, and credits. `Solve Time` sums pure attempt start-to-proposal/end durations (excluding AoC HTTP latency and simulated replay cooldowns).*

| Rank | Model | Mode | Effort | Status | Solved / Completed (of 23) | Stars | 1st-Try | Wrong Subs | Solve Time (Solved) | Median / Part | Avg Turns | Credits (`$0.01`) | Credits / Solved |
| ---: | --- | :---: | :---: | --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | `gpt-6.1-sol` | live | `low` | complete | **23/23** (23/23) | 24 | 23/23 | 0 | 339.1 s | 10.3 s | 2.43 | 32.38 | 1.41 |
| 2 | `gpt-6.1-terra` | replay | `medium` | complete | **23/23** (23/23) | 24 | 23/23 | 0 | 478.7 s | 9.1 s | 3.61 | 25.88 | 1.13 |
| 3 | `gemini-4-neon` | replay | `low` | complete | **23/23** (23/23) | 24 | 23/23 | 0 | 650.8 s | 18.9 s | 2.52 | 131.79 | 5.73 |
| 4 | `claude-haiku-5.5` | replay | `high` | complete | **23/23** (23/23) | 24 | 23/23 | 0 | 912.1 s | 8.5 s | 3.87 | 8.81 | 0.38 |
| 5 | `mai-code-2` | replay | `medium` | complete | **23/23** (23/23) | 24 | 23/23 | 0 | 1058.1 s | 21.4 s | 5.61 | 23.77 | 1.03 |
| 6 | `claude-sonnet-5.5` | replay | `low` | complete | **23/23** (23/23) | 24 | 23/23 | 0 | 1157.2 s | 6.3 s | 4 | 75.11 | 3.27 |
| 7 | `gpt-6-luna` | replay | `high` | complete | **23/23** (23/23) | 24 | 22/23 | 1 | 1467.6 s | 14.9 s | 6.57 | 8.27 | 0.36 |
| 8 | `mai-code-2-flash` | replay | `high` | complete | **22/23** (22/23) | 22 | 22/23 | 0 | 2035.4 s | 40.6 s | 10 | 11.73 | 0.53 |
| 9 | `gemini-4-hydrogen` | replay | `medium` | cap-stopped | **19/19** (19/23) | 19 | 19/19 | 0 | 1179.1 s | 15.3 s | 5.16 | 113.98 | 6.00 |
| 10 | `grok-4.7` | replay | `medium` | cap-stopped | **18/18** (18/23) | 18 | 18/18 | 0 | 551.6 s | 17.5 s | 4.83 | 136.20 | 7.57 |
| 11 | `gemini-4-carbon` | replay | `low` | cap-stopped | **17/17** (17/23) | 17 | 17/17 | 0 | 419.0 s | 15.5 s | 2.06 | 133.28 | 7.84 |
| 12 | `claude-opus-5.5` | replay | `low` | skipped (cap) | — (0/23) | — | — | — | — | — | — | 0.00 | — |

**Total replay benchmark spend:** **668.80931** `copilot-ai-credit` (**$6.69 USD**) out of **767.62444** authorized (**98.81513** unspent; **0** held/uncertain reservations). Combined with the live event (**32.37556**), cumulative AoC 2026 Copilot spend is **701.18487** credits (**$7.01 USD**).

---

## 3. Apples-to-Apples Common-Subset Comparisons

Because 3 models stopped at reservation caps on later days and `mai-code-2-flash` timed out on Day 12 Part 1, comparing raw totals across unequal part counts would be misleading. Two exact common subsets isolate speed and cost on identical tasks:

- **17-Part Common Subset (all 11 executed models):** Days 1–8 (both parts) + Day 10 Part 1.
- **22-Part Common Subset (all 8 full-event models):** Days 1–11 (all parts).

| Model | Effort | 17-Part Solve Total | 17-Part Median | 17-Part Credits | Rel. Cost vs Sol (17p) | 22-Part Solve Total | 22-Part Median |
| --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `gpt-6.1-sol` | `low` | **164.3 s** | 9.5 s | 17.69 | 1.00× | 282.9 s | 10.2 s |
| `claude-haiku-5.5` | `high` | **205.3 s** | 6.9 s | 3.25 | 0.18× | 702.4 s | 8.1 s |
| `gpt-6.1-terra` | `medium` | **250.2 s** | 8.1 s | 14.25 | 0.81× | 393.3 s | 8.9 s |
| `gemini-4-neon` | `low` | **310.3 s** | 14.0 s | 62.72 | 3.55× | 557.8 s | 17.3 s |
| `claude-sonnet-5.5` | `low` | **354.4 s** | 5.9 s | 29.76 | 1.68× | 1090.1 s | 6.3 s |
| `gpt-6-luna` | `high` | **360.3 s** | 11.0 s | 2.77 | 0.16× | 1081.4 s | 14.8 s |
| `gemini-4-carbon` | `low` | **419.0 s** | 15.5 s | 84.19 | 4.76× | — | — |
| `grok-4.7` | `medium` | **519.0 s** | 17.3 s | 80.00 | 4.52× | — | — |
| `mai-code-2` | `medium` | **519.3 s** | 17.9 s | 13.97 | 0.79× | 967.7 s | 20.5 s |
| `gemini-4-hydrogen` | `medium` | **589.5 s** | 13.7 s | 64.67 | 3.66× | — | — |
| `mai-code-2-flash` | `high` | **1301.4 s** | 31.6 s | 2.75 | 0.16× | 2035.4 s | 40.6 s |

### Efficiency Frontier (Cost vs Speed on the 17-Part Common Subset)

- **Pareto-optimal frontier (fastest at a given cost ceiling):**
  1. **`mai-code-2-flash` (`high`):** **2.75 credits** ($0.03), 1301.4 s — absolute lowest cost (`0.16×` Sol).
  2. **`gpt-6-luna` (`high`):** **2.77 credits** ($0.03), 360.3 s — **3.6× faster** than `mai-code-2-flash` for essentially the same $0.03 cost (`0.16×` Sol).
  3. **`claude-haiku-5.5` (`high`):** **3.25 credits** ($0.03), **205.3 s** (`6.9 s` median!) — within **25% of `gpt-6.1-sol`'s total solve time** on the 17-part set at **`0.18×` the cost**!
  4. **`gpt-6.1-sol` (`low`):** **17.69 credits** ($0.18), **164.3 s** — fastest overall.
- **Strong runner-up near the frontier:** **`gpt-6.1-terra` (`medium`)** at **14.25 credits** (`0.81×` Sol) and **250.2 s** (`8.1 s` median), plus full 24/24 completion in **478.7 s**.

---

## 4. Token, Caching, Reasoning & Tool Behavior

| Model | Effort | LLM Calls | Uncached In | Cache Read | Cache Write | Cache Hit % | Output Tokens | Reasoning Tokens (% Out) | `write_file` / `run` / `proposeOnSuccess` | Languages |
| --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | --- |
| `gpt-6.1-sol` | `low` | 56 | 168 | 112,021 | 74,359 | 60.0% | 12,632 | 1,138 (9%) | 25 / 26 / 21 | python (23) |
| `gpt-6.1-terra` | `medium` | 83 | 249 | 305,405 | 94,119 | 76.4% | 25,135 | 7,049 (28%) | 31 / 48 / 21 | python (23) |
| `gemini-4-neon` | `low` | 58 | 161,294 | 144,513 | 0 | 47.3% | 54,153 | 22,755 (42%) | 33 / 35 / 21 | python (23) |
| `claude-haiku-5.5` | `high` | 89 | 224 | 985,662 | 180,655 | 84.5% | 111,335 | 71,554 (64%) | 46 / 56 / 16 | python (23) |
| `mai-code-2` | `medium` | 129 | 200,624 | 647,168 | 0 | 76.3% | 48,486 | 16,287 (34%) | 47 / 70 / 25 | python (23), c/c++ (1) |
| `claude-sonnet-5.5` | `low` | 92 | 230 | 490,856 | 100,982 | 82.9% | 44,910 | 13,128 (29%) | 35 / 73 / 9 | python (23) |
| `gpt-6-luna` | `high` | 151 | 453 | 1,176,967 | 183,563 | 86.5% | 95,828 | 59,285 (62%) | 49 / 78 / 13 | python (23) |
| `mai-code-2-flash` | `high` | 367 | 812,109 | 5,446,656 | 0 | 87.0% | 197,675 | 113,095 (57%) | 76 / 271 / 11 | python (23), c/c++ (1) |
| `gemini-4-hydrogen` | `medium` | 105 | 284,430 | 969,126 | 0 | 77.3% | 85,395 | 42,217 (49%) | 43 / 67 / 16 | python (21) |
| `grok-4.7` | `medium` | 114 | 286,586 | 628,096 | 0 | 68.7% | 79,122 | 44,532 (56%) | 45 / 61 / 8 | python (21) |
| `gemini-4-carbon` | `low` | 49 | 136,585 | 160,326 | 0 | 54.0% | 37,719 | 8,100 (21%) | 32 / 32 / 16 | python (20) |
| `claude-opus-5.5` | `low` | 0 | — | — | — | — | — | — | — | — |

### Key Architectural & Billing Insights

- **Prompt-cache billing mechanics drive dramatic cost differences across providers on Copilot:**
  - OpenAI GPT-6/6.1 (`openai-responses`) and Anthropic Claude 5.5 (`anthropic-messages`) write the prompt prefix into cache on Turn 1 (`input` is just **168–453 tokens** across the entire 12-day event!) and read it back at **5%–10% of the input rate** on subsequent turns.
  - Google Gemini 4 (`openai-completions`), xAI Grok 4.7, and Microsoft MAI Code 2 have `cacheWrite = 0` on Copilot, billing uncached prefix segments at the full `1.0×` input rate (`136k–812k` uncached input tokens). For inexpensive models (`mai-code-2-flash` at 5 credits/M, `mai-code-2` at 50 credits/M) this is negligible, whereas on `$3–$4/M` models (`gemini-4-neon`, `gemini-4-carbon`) uncached input + `$15–$20/M` output accounts for ~130+ credits.
- **Turn efficiency (`proposeOnSuccess` adoption):**
  - `gemini-4-carbon` (`2.06` turns/solved part), `gpt-6.1-sol` (`2.43`), and `gemini-4-neon` (`2.52`) nearly always wrote a complete solution with built-in sample assertions on Turn 1 and proposed directly via `run(proposeOnSuccess: true)` on Turn 2.
  - `claude-sonnet-5.5` often ran tests first (`proposeOnSuccess: false`) and called `propose_answer` explicitly (19 explicit `propose_answer` calls, 4.00 turns/part), which still yielded a blazing **6.29 s** median part solve time.
  - Smaller models at `high` reasoning (`mai-code-2-flash` at 10.0 turns/part, `gpt-6-luna` at 6.57 turns/part) iterated more in the sandbox when debugging edge cases, and `mai-code-2` / `mai-code-2-flash` each wrote a C/C++ helper alongside Python on one computationally heavy part.
- **Reservation sizing (`assumedMaxOutputTokens: 32000`):**
  - Across all **1,293 settled LLM calls** in this benchmark, **zero calls hit the 32,000-token output cap** and **zero calls crossed any long-context threshold**. Yet reserving for 32,000 worst-tier output tokens × `1.5` safety factor requires `100.8–102.0` credits of headroom before each attempt on `$4/$20` models (`gemini-4-carbon`, `claude-opus-5.5`) and `62.4` on `grok-4.7`. Lowering `assumedMaxOutputTokens` to `16000` (still far above any observed turn) would halve `minimumAttemptCredits` (`~51–54` credits) without affecting solver behavior.

---

## 5. Day-by-Day Solve Time Comparison (Seconds, Part 1 + Part 2)

*Pure solve time (`attempt started` → `proposed`/`ended`) summed across scored parts of each day. `*` marks a 2-attempt solve; `FAIL` marks a 4-attempt timeout (`mai-code-2-flash` Day 12 Part 1); `cap` marks a day with an unfinished part due to budget-cap stop.*

| Day | `6.1-sol` | `6.1-terra` | `gem-neon` | `haiku-5.5` | `mai-2` | `sonnet-5.5` | `6-luna` | `mai-flash` | `gem-hydro` | `grok-4.7` | `gem-carbon` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `day-01` | 12.9 | 10.8 | 15.4 | 12.3 | 16.2 | 10.5 | 11.0 | 38.4 | 15.4 | 10.5 | 14.4 |
| `day-02` | 13.2 | 10.8 | 17.7 | 11.3 | 13.8 | 10.7 | 13.9 | 50.3 | 23.9 | 21.9 | 20.5 |
| `day-03` | 22.3 | 21.8 | 41.7 | 18.7 | 32.8 | 21.4 | 35.5 | 68.8 | 30.7 | 86.5 | 46.9 |
| `day-04` | 19.2 | 27.8 | 34.5 | 12.3 | 39.6 | 10.1 | 22.4 | 80.2 | 33.7 | 30.4 | 29.7 |
| `day-05` | 14.0 | 15.0 | 21.9 | 17.1 | 40.3 | 9.7 | 22.6 | 40.4 | 25.3 | 39.4 | 51.1 |
| `day-06` | 20.3 | 20.7 | 39.6 | 46.0 | 63.4 | 19.7 | 109.0 | 160.2 | 35.5 | 133.8 | 41.6 |
| `day-07` | 26.4 | 109.2 | 73.5 | 64.0 | 218.8 | 251.8 | 101.0 | 79.2 | 335.6 | 105.5 | 123.0 |
| `day-08` | 17.8 | 16.2 | 27.1 | 15.8 | 32.7 | 14.2 | 19.8 | 96.1 | 28.2 | 36.6 | 26.6 |
| `day-09` | 28.5 | 35.4 | 90.1 | 76.4 | 175.1 | 556.1 | 466.6 | 238.7 | 589.6 | 1/2 cap | cap |
| `day-10` | 73.1 | 63.4 | 79.4 | 171.3 | 117.0 | 141.6 | 149.5 | 866.4* | 1/2 cap | 1/2 cap | 1/2 cap |
| `day-11` | 35.3 | 62.2 | 116.9 | 257.1 | 218.0 | 44.2 | 130.2 | 316.7 | cap | cap | cap |
| `day-12` *(P1)* | 56.2 | 85.4 | 93.0 | 209.7 | 90.4 | 67.1 | 386.1* | FAIL (2475s) | cap | cap | cap |
| **Solved Total** | **339.1** | **478.7** | **650.8** | **912.1** | **1058.1** | **1157.2** | **1467.6** | **2035.4** (22p) | **1179.1** (19p) | **551.6** (18p) | **419.0** (17p) |

---

## 6. Day-by-Day Credit Spend (`copilot-ai-credit`, `1 = $0.01`)

| Day | `6.1-sol` | `6.1-terra` | `gem-neon` | `haiku-5.5` | `mai-2` | `sonnet-5.5` | `6-luna` | `mai-flash` | `gem-hydro` | `grok-4.7` | `gem-carbon` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `day-01` | 1.40 | 0.78 | 3.64 | 0.19 | 0.43 | 3.10 | 0.09 | 0.12 | 1.50 | 1.90 | 3.13 |
| `day-02` | 1.61 | 0.92 | 3.70 | 0.18 | 0.47 | 2.86 | 0.12 | 0.17 | 2.55 | 3.54 | 3.44 |
| `day-03` | 2.20 | 1.35 | 8.16 | 0.27 | 0.86 | 4.18 | 0.28 | 0.23 | 3.65 | 9.32 | 8.69 |
| `day-04` | 1.83 | 1.41 | 6.87 | 0.19 | 0.89 | 2.60 | 0.17 | 0.24 | 3.75 | 3.30 | 5.74 |
| `day-05` | 1.92 | 1.16 | 4.50 | 0.25 | 0.96 | 2.77 | 0.17 | 0.14 | 3.47 | 5.92 | 10.61 |
| `day-06` | 2.21 | 1.39 | 7.28 | 0.73 | 1.72 | 3.94 | 0.68 | 0.53 | 4.47 | 20.04 | 7.96 |
| `day-07` | 2.47 | 4.91 | 16.32 | 1.04 | 6.60 | 5.24 | 0.83 | 0.30 | 34.48 | 14.05 | 27.48 |
| `day-08` | 1.93 | 1.10 | 5.06 | 0.27 | 0.77 | 3.59 | 0.19 | 0.32 | 3.88 | 4.89 | 7.22 |
| `day-09` | 3.70 | 2.46 | 17.19 | 1.01 | 2.91 | 21.48 | 1.12 | 0.84 | 40.83 | 37.71 | 40.91 |
| `day-10` | 5.56 | 3.80 | 15.46 | 0.69 | 2.59 | 8.85 | 0.79 | 1.33 | 11.71 | 27.97 | 13.97 |
| `day-11` | 2.85 | 3.15 | 25.42 | 0.83 | 3.66 | 4.34 | 0.88 | 0.80 | 3.70 | 5.14 | 4.11 |
| `day-12` | 4.71 | 3.44 | 18.18 | 3.17 | 1.91 | 12.14 | 2.94 | 6.72 | — | 2.41 | — |
| **Event Total** | **32.38** | **25.88** | **131.79** | **8.81** | **23.77** | **75.11** | **8.27** | **11.73** | **113.98** | **136.20** | **133.28** |

---

## 7. Non-Trivial Events & Failure Analysis

Out of all 11 executed models, only two completed models had any multi-attempt or failed part, and three models stopped at credit reservation boundaries:

- **`mai-code-2-flash` (`high`):**
  - `day-10` Part 1: Attempt 1 hit the 10-minute attempt deadline without guessing; Attempt 2 solved it cleanly in 74.7 s (**0 wrong submissions**).
  - `day-12` Part 1: All 4 attempts hit the 10-minute attempt deadline (147 assistant turns total, **6.72 credits**, **0 wrong submissions**), ending `gave-up`.
- **`gpt-6-luna` (`high`):**
  - `day-12` Part 1: Attempt 1 submitted one incorrect answer (the **only wrong submission** across all 11 models in the benchmark); after the simulated 60 s embargo, Attempt 2 solved it cleanly (**386.1 s** total across both attempts, **2.94 credits**).
- **Budget-cap stops (all journals intact and resumable under `~boc/boc/var/bench/aoc2026-*/`):**
  - **`gemini-4-hydrogen` (`medium`):** Solved 19/19 completed parts first-try (`day-01` through `day-10` Part 1); stopped at `113.98 / 150` per-model cap (`36.02 < 37.8` `minimumAttemptCredits`), after multi-turn sandbox debugging on `day-07` Part 2 (34.5 credits) and `day-09` Part 1 (40.8 credits).
  - **`grok-4.7` (`medium`):** Solved 18/18 completed parts first-try (`day-01` through `day-09` Part 1 + `day-10` Part 1); stopped at `136.20 / 200` per-model cap (`63.80` remaining vs `62.4` worst-tier reservation).
  - **`gemini-4-carbon` (`low`):** Solved 17/17 completed parts first-try (`day-01` through `day-08` + `day-10` Part 1) at **2.06 turns/part**; stopped when global benchmark spend reached `668.81 / 767.62`, leaving `98.82` global credits (`< 100.8` `minimumAttemptCredits`).
  - **`claude-opus-5.5` (`low`):** Skipped before Day 1 (`0` spend) because `98.82` remaining global credits was just below its `102.0`-credit worst-case reservation requirement.
