# local-ai-lab

**Twelve small, local-first AI systems projects and benchmarks on an M4 MacBook Air (24 GB) and Colab T4.**

Every repo here follows the same rules: zero bloated dependencies, reproducible benchmarks, and honest scoreboards—including negative results when an idea hits a real hardware or reasoning wall.

```mermaid
flowchart LR
    L1["1. Silicon & Bits"] --> L2["2. Faster Decoding"]
    L2 --> L3["3. Test-Time Compute"]
    L3 --> L4["4. Grounded Verification"]
    L4 --> L5["5. Local Agent Ops"]
```

## Key Lessons Proved

- **Local LLM speed is memory bandwidth, not math** — Packing 8B weights 3.56× smaller (`fp16 → Q4_0`) ran **3.50×–3.90× faster** in raw M4 Metal ([m4-metal-lab](https://github.com/ro-rbl/m4-metal-lab)).
- **Zero-attention draft heads beat tiny draft models on Apple Silicon** — A 28-layer `0.6B` draft ran *slower* (`0.73×–0.78×`), while 76 MB `Hydra-Parallel V2` heads hit **1.525×** bit-exact speedup ([token-boost](https://github.com/ro-rbl/token-boost)).
- **Perplexity hides a "Silent Cliff"** — `int8` was 100% lossless (`9/12` code tests), while `int4` barely moved perplexity (`1.78 → 1.82`) yet cut Python pass rate nearly in half (`9/12 → 5/12`) ([bit-cliff](https://github.com/ro-rbl/bit-cliff)).
- **Unbounded `<think>` wastes half your tokens** — Local reasoning models wasted **52.6%** of thinking tokens overall ([think-trim](https://github.com/ro-rbl/think-trim)); tuning budgets lifted `gemma4:12b` from `0/2 → 6/6` and `gpt-oss:20b` from `9/20 → 12/20` ([sleep-scale](https://github.com/ro-rbl/sleep-scale)).
- **Fine-tuning `1.5B` fixes loops, not reasoning** — A fine-tuned `1.5B` critic cut duplicate retries 80% (`10 → 2`) yet still solved `0/6`, losing to untrained `qwen3:8b` (`3/6`) ([bug-coach](https://github.com/ro-rbl/bug-coach)).
- **Deterministic verifiers stop hallucinations offline** — Checking real unit tests, verbatim PDF quotes ([cite-or-die](https://github.com/ro-rbl/cite-or-die)), or exact diff hunk lines ([diff-cite](https://github.com/ro-rbl/diff-cite)) turns small local models into reliable tools.

## The 12 Repositories

### Silicon, Compression & Speed

| Repo | What it does | Headline result |
| :--- | :--- | :--- |
| **[m4-metal-lab](https://github.com/ro-rbl/m4-metal-lab)** | Raw Apple M4 Metal GPU shaders | Packed 4-bit `Q4_0` matvec ran **3.50×–3.90× faster** than `fp16` SIMD (`0.42 ms` vs `1.47 ms`). |
| **[bit-cliff](https://github.com/ro-rbl/bit-cliff)** | 5-sweep LLM compression lab (`16b → 1.58b`, pruning, SVD) | `int8` was 100% lossless (`9/12`, `1.70×` smaller); `int4` dropped to `5/12` despite flat perplexity. |
| **[token-boost](https://github.com/ro-rbl/token-boost)** | Zero-attention multi-token heads + 4D tree attention | **100% bit-exact** speedup on `Qwen2.5-3B`: up to **1.525×** on M4 MLX and **1.42×** peak on T4. |

### Test-Time Compute & Training

| Repo | What it does | Headline result |
| :--- | :--- | :--- |
| **[sleep-scale](https://github.com/ro-rbl/sleep-scale)** | Zero-dep Ollama test-time compute harness (20 Python tasks) | `gemma4:12b --no-think` hit **6/6 (100%)** in 21.4m; `gpt-oss:20b` (`8k` budget) hit **12/20 (60%)**. |
| **[bug-coach](https://github.com/ro-rbl/bug-coach)** | QLoRA fine-tuning a `1.5B` Python code critic on Colab T4 | Honest negative result: cut duplicate loops 80%, still solved **0/6** vs `qwen3:8b` (**3/6**). |
| **[think-trim](https://github.com/ro-rbl/think-trim)** | Local `<think>` trace waste analyzer & cutoff calculator | Measured **52.6% wasted thinking tokens** across 4 models (peaking at **86.6%** on one prompt). |

### Grounded Verification & Context Diet

| Repo | What it does | Headline result |
| :--- | :--- | :--- |
| **[cite-or-die](https://github.com/ro-rbl/cite-or-die)** | Offline PDF/records researcher with verbatim quote checks | **100% verbatim-verified citations** (`4/4` Try #1) on real multi-page PDFs offline. |
| **[diff-cite](https://github.com/ro-rbl/diff-cite)** | Local git diff / PR reviewer with hunk-line verifier | Drops unverified claims; `gemma4:12b --no-think` (`2/2`) and `qwen3:4b` (`3/3`) hit **100%** Try #1. |
| **[mcp-diet](https://github.com/ro-rbl/mcp-diet)** | Local MCP server token-tax receipt & bloat auditor | Live Mac audit caught **5 servers / 106 tools burning ~16,111 hidden tokens** per turn. |

### Local Agent Ops

| Repo | What it does | Headline result |
| :--- | :--- | :--- |
| **[shed](https://github.com/ro-rbl/shed)** | Local RAM/GPU scheduler, lease broker & Colab T4 offloader | Coordinates concurrent AI agent sessions on 24 GB unified memory without thrashing. |
| **[agent-friction](https://github.com/ro-rbl/agent-friction)** | Zero-config CLI ranking repo files that confuse coding agents | Surfaces high-retry, high-churn hotspots from local agent logs. |
| **[agentignore](https://github.com/ro-rbl/agentignore)** | Zero-config CLI scanning transcripts for wasted file reads | Generates actionable `.claudeignore` / `.cursorignore` diffs from real traces. |

## Selected Charts

![Apple M4 Metal 8B-LLM MLP Layer Speedup](charts/m4_matvec_speedup.svg)

![The Intelligence Cliff — Qwen2.5-Coder-1.5B-Instruct](charts/bit_cliff_overview.svg)

<details>
<summary><strong>More charts & hardware baseline</strong></summary>

![Layer-by-Layer 2-Bit Fragility Heat Map](charts/bit_cliff_heatmap.svg)

![Exp 21 Full 20-Task GPT-OSS-20B (8k Predict)](charts/sleep_scale_exp21.svg)

- **Local:** Apple M4 MacBook Air (10-core CPU, 10-core GPU, 24 GB unified memory)
- **Cloud:** Google Colab Tesla T4 (14.6 GB VRAM)

</details>

## License

[MIT](LICENSE)
