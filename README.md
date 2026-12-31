# local-ai-lab

**An empirical, bottom-up engineering lab for making small local LLMs faster, leaner, and verifiably trustworthy on a 24 GB Apple Silicon M4 MacBook Air + Google Colab Tesla T4.**

Every project in this collection follows the same rules: **100% local-first privacy, zero bloated dependencies, reproducible experiments, and brutally honest scoreboards** (including negative results when a tempting idea hits a real hardware or reasoning wall).

```mermaid
flowchart LR
    L1["1. Bare Silicon & Bits (m4-metal-lab, bit-cliff)"] --> L2["2. Faster Decoding (token-boost)"]
    L2 --> L3["3. Test-Time Compute (sleep-scale, bug-coach, think-trim)"]
    L3 --> L4["4. Grounded Verification (cite-or-die, diff-cite, mcp-diet)"]
    L4 --> L5["5. Local Agent Ops (shed, agent-friction, agentignore)"]
```

---

## The Collection (12 Open-Source Repositories)

### 1. Bare Silicon, Compression & Speed
| Repository | Focus | Verified Headline Result |
| :--- | :--- | :--- |
| **[m4-metal-lab](https://github.com/ro-rbl/m4-metal-lab)** | Raw Apple M4 Metal GPU shaders (zero PyTorch/Ollama) | Mapped M4's **199 GB/s** on-chip cache cliff; hand-written packed 4-bit **`Q4_0`** matvec ran **3.50×–3.90× faster than `fp16` SIMD** (`0.42 ms` vs `1.47 ms` on an 8B MLP layer, `2.7e-6` exact error). |
| **[bit-cliff](https://github.com/ro-rbl/bit-cliff)** | 5-sweep LLM weight-compression lab (`16b → 1.58b`, pruning, SVD, layer heatmap) | **`int8` was 100% free** (`9/12` code tests, `1.70×` smaller); discovered the **"Silent Cliff"** where real Python accuracy drops (`9/12 → 5/12` at `int4`, `0/12` at `prune 50%`) long before perplexity warns you. |
| **[token-boost](https://github.com/ro-rbl/token-boost)** | Custom zero-attention multi-token heads (`Hydra-Parallel V2` & `Medusa V2`) + 4D tree attention | **100% SHA-256 bit-exact** acceleration on `Qwen2.5-3B`: up to **`1.525×`** live (`43.7 → 66.6 tok/s`) on Apple M4 MLX and **`1.42×` peak** (`1.28×` coding avg, 60/60 exact) on Tesla T4. |

### 2. Test-Time Compute, Reasoning & Small-Model Training
| Repository | Focus | Verified Headline Result |
| :--- | :--- | :--- |
| **[sleep-scale](https://github.com/ro-rbl/sleep-scale)** | Zero-dep Ollama test-time compute harness (20 Python tasks, 6 strategies) | **`gemma4:12b --no-think`** went from `0/2` (thinking starved) to **6/6 (100%) in 21.4m**; **`gpt-oss:20b` at `num_predict=8192`** hit **12/20 (60.0%, 73.7% Best%)** with two `hard` Try-#1 solves. |
| **[bug-coach](https://github.com/ro-rbl/bug-coach)** | Fine-tuning a 1.5B Python code critic (`pebble:1.5b`) via Colab T4 QLoRA | **Honest negative result:** real teacher critiques slashed duplicate loops **80% (`10–11 → 2`)**, yet all 1.5B critics solved `0/6` vs. `qwen3:8b` (`3/6`, `84.7%` in only +4.4m) — proving a 1.5B code-reasoning floor. |
| **[think-trim](https://github.com/ro-rbl/think-trim)** | Local `<think>` / reasoning trace waste quantifier & cutoff calculator | Measured **52.6% wasted thinking tokens** across 4 local reasoning models (`Qwen3-4B`, `Qwen3-8B`, `Gemma4-12B`, `GPT-OSS-20B`), peaking at **86.6% waste** on a single prompt. |

### 3. Deterministic Grounding & Context Diet
| Repository | Focus | Verified Headline Result |
| :--- | :--- | :--- |
| **[cite-or-die](https://github.com/ro-rbl/cite-or-die)** | Zero-dep private PDF/records deep researcher with verbatim quote enforcement | Hardened 3-tier pure-Python/PDFKit extractor + deterministic verifier achieved **100% verbatim-verified citations** (`4/4` Try #1, `6/6` Try #5) on real multi-page PDFs offline. |
| **[diff-cite](https://github.com/ro-rbl/diff-cite)** | Zero-dep local git diff / PR reviewer with static checks + hunk-line verifier | Drops every unverified LLM claim deterministically; `gemma4:12b --no-think` (`2/2`) and `qwen3:4b` (`3/3`) hit **100% verbatim grounding** on Try #1. |
| **[mcp-diet](https://github.com/ro-rbl/mcp-diet)** | Local MCP server token-tax receipt & tool-bloat auditor | Live Mac audit caught **5 stdio servers / 106 tools costing ~16,111 hidden tokens** before a single user message (`Grade F`). |

### 4. Local Agent Scheduling & Hygiene
| Repository | Focus | Verified Headline Result |
| :--- | :--- | :--- |
| **[shed](https://github.com/ro-rbl/shed)** | Local GPU/RAM resource scheduler, crash-safe lease broker, Colab T4 offload & TUI | Coordinates concurrent AI agent sessions on 24 GB unified memory without RAM thrashing or GPU contention. |
| **[agent-friction](https://github.com/ro-rbl/agent-friction)** | Zero-config CLI ranking repo files that confuse coding agents most | Surfaces high-retry, high-churn hotspots from local agent logs. |
| **[agentignore](https://github.com/ro-rbl/agentignore)** | Zero-config CLI scanning transcripts for wasted file reads & noisy commands | Generates actionable `.agentignore` diffs directly from real session traces. |

---

## 7 Core Lessons Proved Across All 12 Projects

1. **Local LLM speed is memory-bandwidth physics, not math:** Packing an 8B MLP weight matrix `3.56×` smaller (`117.4 MB fp16 → 33.0 MB Q4_0`) yielded an almost 1:1 **`3.50×–3.90×`** real speedup in raw Apple M4 Metal (`m4-metal-lab`).
2. **Off-the-shelf tiny draft models lose on Apple Silicon, but zero-attention heads win:** A 28-layer `0.6B` draft model triggered 140 sequential Metal sweeps and ran *slower* (`0.73×–0.78×`), whereas 76 MB zero-attention `Hydra-Parallel V2` heads hit **`1.525×`** bit-exact speedup (`token-boost`).
3. **Perplexity hides the real "Silent Cliff" on coding tasks:** In `bit-cliff`, `int4` barely moved perplexity (`1.78 → 1.82`) while cutting real Python unit-test pass rate nearly in half (`9/12 → 5/12`), and `int8` was 100% lossless (`9/12`).
4. **Unbounded thinking destroys local throughput — while un-starving strong thinkers unlocks `hard` tasks:** Turning off runaway `<think>` took `gemma4:12b` from `0/2 → 6/6`, while doubling `gpt-oss:20b`'s budget (`4096 → 8192`) cut truncations `10 → 1` and jumped 20-task solves from `9/20 → 12/20` (`sleep-scale`, `think-trim`).
5. **Fine-tuning `1.5B` fixes format and stops loops, not deep logic:** `pebble:1.5b` cut duplicate retries by **80%** (`10 → 2`), yet `qwen3:8b` (`84.7%`) beat every `1.5B` variant decisively in just +4.4 minutes (`bug-coach`).
6. **Deterministic verifiers turn small local models into reliable tools:** Enforcing real Python unit tests (`sleep-scale`), exact PDF quotes (`cite-or-die`), or exact diff hunk lines (`diff-cite`) eliminates hallucinations without cloud APIs.
7. **Hidden prompt taxes quietly wreck small-model context:** MCP tool schemas alone burned **16k+ tokens** before prompt #1 (`mcp-diet`), and reasoning traces wasted **52.6%** of generated tokens (`think-trim`).

---

## Selected Visual Evidence

### Bare-Metal Apple M4 4-Bit Speedup (`m4-metal-lab`)
![Apple M4 Metal 8B-LLM MLP Layer Speedup](charts/m4_matvec_speedup.svg)

### The Intelligence Cliff & Layer Fragility (`bit-cliff`)
![The Intelligence Cliff — Qwen2.5-Coder-1.5B-Instruct](charts/bit_cliff_overview.svg)

![Layer-by-Layer 2-Bit Fragility Heat Map](charts/bit_cliff_heatmap.svg)

### Full 20-Task Local Test-Time Scaling (`sleep-scale`)
![Exp 21 Full 20-Task GPT-OSS-20B (8k Predict)](charts/sleep_scale_exp21.svg)

---

## Hardware Baseline
- **Local:** Apple M4 MacBook Air (10-Core CPU, 10-Core GPU, 24 GB Unified Memory, 120 GB/s theoretical DRAM bandwidth)
- **Cloud Training / Sweeps:** Google Colab Tesla T4 (14.6 GB VRAM, `fp16` compute)
- **License:** [MIT](LICENSE)
