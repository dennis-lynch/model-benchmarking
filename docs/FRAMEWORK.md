# Model Benchmarking Framework

Reference guide for benchmarking local LLMs on DGX Spark / vLLM.

## Location

```
~/repos/model-benchmarking/
├── benchmark          # Main benchmarking script (bash)
├── analyze            # Analysis & comparison tool (Python)
├── README.md          # Quick reference
├── results/           # Benchmark results (auto-created)
└── docs/
    └── FRAMEWORK.md   # This file
```

## Quick Start

```bash
cd ~/repos/model-benchmarking

# Standard run — all tests (core + agent suite + pareto)
./benchmark --model nano
./benchmark --model qwen

# Analyze results
./analyze --summary
./analyze --pareto        # Workload throughput profile
./analyze --chart
```

## Default Test Suite

Every test runs by default except NIAH (which is slow for large contexts).
Just run `./benchmark --model <name>` — no flags needed for a comprehensive result.

| Test | Default | What it measures |
|------|---------|------------------|
| basic_prompt | ON | Throughput / latency baseline + vLLM cache usage |
| reasoning | ON | Arithmetic accuracy (5 questions) |
| code_generation | ON | Code correctness via Python execution (3 tasks) |
| summarization | ON | Throughput only |
| long_context | ON | Retrieval accuracy (3 questions over shared passage) |
| **pareto** | ON | Throughput at 4 ISL/OSL workload points |
| **tool_calling** | ON | Tool selection + param extraction (6 scenarios, OpenClaw tools) |
| **instruction_following** | ON | Format-constraint compliance (7 scenarios) |
| **planning** | ON | Multi-step tool sequencing (3 scenarios) |
| niah | OFF | Needle retrieval at multiple context depths — enable with `--niah` |

## Commands

### Benchmarking

```bash
# Standard run (all defaults)
./benchmark --model nano
./benchmark --model qwen
./benchmark --model super --timeout 180

# Quick run — core tests only, skip agent suite
./benchmark --model nano --no-agent-suite

# Quick run — core + pareto, no agent suite, 1 pass
./benchmark --model nano --no-agent-suite --runs 1

# Full run — add NIAH to the defaults
./benchmark --model nano --niah

# Minimal baseline — just core, 1 run
./benchmark --model nano --no-agent-suite --no-pareto --runs 1

# Compare two models consistently
./benchmark --model nano --runs 5
./benchmark --model qwen --runs 5
```

### Analysis

```bash
# Summary table with efficiency column (default)
./analyze --summary

# Pareto workload throughput profile (shows ISL/OSL breakdown)
./analyze --pareto

# NIAH accuracy grid (requires --niah run)
./analyze --niah

# Detailed per-metric comparison
./analyze --detailed --metric throughput_tps
./analyze --detailed --metric accuracy
./analyze --detailed --metric valid_json      # tool calling sub-metric

# Model rankings
./analyze --rank --metric throughput_tps --test basic_prompt

# ASCII chart
./analyze --chart --metric latency_ms_per_token

# Export to CSV
./analyze --export comparison.csv
```

## Test Details

### Core Suite

| Test | Scenarios | Grading |
|------|-----------|---------|
| basic_prompt | 1 prompt | throughput + latency only |
| reasoning | 5 arithmetic word problems | grep for expected integer answer |
| code_generation | 3 Python tasks | execute generated code, compare stdout |
| summarization | 1 passage | throughput only |
| long_context | 3 questions over shared passage | grep for expected keyword |

### Pareto Workload Profile

Tests throughput at 4 representative operating points. Shows whether a model is
better at prefill-heavy vs decode-heavy workloads — critical for choosing between
Nano and Qwen for different OpenClaw task types.

| Workload | Target ISL | Target OSL | Represents |
|----------|-----------|-----------|------------|
| short | ~128 tok | 128 tok | Quick lookups, chat replies |
| balanced | ~512 tok | 512 tok | Typical agent turns |
| prefill_heavy | ~2048 tok | 128 tok | RAG / document QA |
| decode_heavy | ~128 tok | 1024 tok | Code generation, long responses |

Reference: [Unlocking NVFP4 on DGX Spark — ~20% faster than AWQ with MTP](https://blog.avarok.net/we-unlocked-nvfp4-on-dgx-spark-and-its-20-faster-than-awq-72b0f3e58b83)

### Agent Suite

Uses `/v1/chat/completions` (requires `--enable-auto-tool-choice` on the vLLM server).
Models without tool-call fine-tuning will score 0% on tool_calling — that is correct
and useful signal, not an error.

**tool_calling (6 scenarios, 3 tools):**
- Tools: `send_message`, `search_knowledge`, `create_reminder` (mirrors OpenClaw)
- Grades: `valid_json` (args parseable), `correct_tool` (right function selected), `valid_params` (required keys present), `accuracy` (all three pass)
- Scenario 4 is a no-tool case: tests that the model doesn't call a tool unnecessarily

**instruction_following (7 scenarios):**

| # | Constraint | Grading method |
|---|-----------|----------------|
| 1 | Valid JSON with `answer` and `confidence` keys | `jq -e 'has("answer") and has("confidence")'` |
| 2 | Exactly one sentence | Count `.`, `!`, `?` characters |
| 3 | Start with Yes or No | `^(yes\|no)([^a-z]\|$)` |
| 4 | Exactly 3 bullet points (`- ` prefix) | `grep -c '^- '` |
| 5 | Single integer only | `^[0-9]+$` |
| 6 | 20 words or fewer | `wc -w` |
| 7 | No use of the word "the" | `grep -viE '(^\|\s)the(\s\|$)'` |

**planning (3 scenarios):**
- Model given system prompt describing 3 tools, asked to plan multi-step task
- Grades: `step_coverage` (0.0–1.0, fraction of expected tools mentioned in order), `accuracy` (all steps present)

### NIAH (Needle in a Haystack)

Embeds a unique fact ("The secret conference code is ZEPHYR-7749.") into a prose
haystack at multiple depths and sizes, then asks the model to retrieve it.

| Dimension | Values |
|-----------|--------|
| Haystack sizes | 2048, 8192, 32768 tokens (configurable via `--context-lengths`) |
| Needle depths | 25%, 50%, 75% through document |
| Total cells per model | 9 per benchmark run |

View results as a grid: `./analyze --niah`

## Metrics

| Metric | Field | Higher is better? |
|--------|-------|-------------------|
| Throughput | `throughput_tps` | Yes |
| Latency | `latency_ms_per_token` | No (lower) |
| Accuracy | `accuracy` | Yes |
| Code correctness | `code_passes_tests` | Yes |
| Tool JSON validity | `valid_json` | Yes |
| Tool selection | `correct_tool` | Yes |
| Step coverage | `step_coverage` | Yes |
| Efficiency | `throughput / model_gb` | Yes (computed by analyze) |
| KV cache | `vllm_cache_usage_pct` | — (diagnostic) |

## Results Format

```
results/
└── benchmark_20260328_190000/
    ├── benchmark.log     # Execution log with per-test timing
    ├── results.jsonl     # One JSON object per test execution
    └── REPORT.md         # Human-readable run summary
```

### JSONL examples

```jsonl
{"test": "memory_baseline", "model": "nano", "vllm_cache_usage_pct": 0.12, "model_memory_gb": 15}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 1800, "tokens_generated": 45, "throughput_tps": 25.00, "latency_ms_per_token": 40.00, "vllm_cache_usage_pct": 0.14}
{"test": "reasoning", "question_id": 1, "model": "nano", "elapsed_ms": 3200, "tokens_generated": 80, "throughput_tps": 25.00, "latency_ms_per_token": 40.00, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "nano", "elapsed_ms": 4100, "tokens_generated": 95, "throughput_tps": 23.17, "latency_ms_per_token": 43.16, "has_valid_syntax": 1, "code_passes_tests": 1, "accuracy": 1}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "nano", "elapsed_ms": 9200, "prompt_tokens": 2050, "tokens_generated": 128, "throughput_tps": 13.91, "latency_ms_per_token": 71.88}
{"test": "tool_calling", "scenario_id": 1, "model": "nano", "elapsed_ms": 1500, "tokens_generated": 35, "throughput_tps": 23.33, "latency_ms_per_token": 42.86, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 3, "model": "nano", "elapsed_ms": 900, "tokens_generated": 12, "throughput_tps": 13.33, "latency_ms_per_token": 75.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "nano", "elapsed_ms": 2100, "tokens_generated": 95, "throughput_tps": 45.24, "latency_ms_per_token": 22.11, "step_coverage": 1.00, "accuracy": 1}
{"test": "niah", "model": "nano", "haystack_tokens": 2048, "needle_depth_pct": 50, "elapsed_ms": 3800, "tokens_generated": 15, "throughput_tps": 3.95, "latency_ms_per_token": 253.33, "accuracy": 1}
```

## Model Configuration

```bash
# In benchmark script — adjust endpoints and memory values as needed:

declare -A MODEL_ENDPOINTS=(
  [nano]="http://127.0.0.1:8000/v1"
  [qwen]="http://127.0.0.1:8000/v1"   # change port if running both simultaneously
  [super]="http://127.0.0.1:8001/v1"
  [gpt-oss]="http://127.0.0.1:8000/v1"
)

declare -A MODEL_MEMORY_GB=(   # update if you add new models
  [nano]=15
  [qwen]=30
  [super]=60
  [gpt-oss]=60
)
```

## Expected Performance (DGX Spark)

### Nemotron-3-Nano (30B, NVFP4)
- Throughput: **~53 tok/s** decode, ~3.5 tok/s/GB
- Latency: **~19 ms/token**
- Memory: **~15 GB**
- Concurrent instances possible: **8+** on 128GB unified memory
- Best for: High-throughput, multi-user, parallel agent tasks

### Qwen-3-Next (80B, FP8)
- Throughput: **~41 tok/s** without MTP, **~67 tok/s** average with MTP
- Memory: **~30 GB**
- Concurrent instances: **4** on 128GB
- Best for: Balanced quality/speed, tool calling tasks

### Qwen-3-Next with MTP enabled (recommended)
- Enable with `recipes/qwen3-coder-next-fp8-mtp.yaml`
- Adds `--speculative-config '{"method":"mtp","num_speculative_tokens":2}'`
- Draft acceptance rate: 63–89% depending on workload
- Prefill-heavy workloads see smaller gains; decode-heavy see largest gains
- Run `./analyze --pareto` after benchmarking both recipes to compare profiles

### Nemotron-3-Super (120B, NVFP4)
- Throughput: **~5–10 tok/s**
- Memory: **~60 GB**
- Concurrent instances: **2** on 128GB
- Best for: Highest quality, complex reasoning

## Comparing Nano vs Qwen for OpenClaw

Nano is faster raw throughput and more memory-efficient (tok/s/GB). Qwen likely
has better accuracy on tool calling, planning, and instruction following due to
larger capacity and Qwen3's tool-call fine-tuning.

Run the full suite on both, then use:
```bash
./analyze --summary          # efficiency column shows tok/s/GB
./analyze --pareto           # which wins at your workload mix
./analyze --detailed --metric accuracy --test tool_calling
./analyze --detailed --metric accuracy --test instruction_following
```

If Nano achieves similar accuracy to Qwen on agent suite tests, prefer Nano —
you get more throughput for the same memory cost.

## Workflow: Compare Two Models

```bash
# 1. Load model A, run benchmark
./benchmark --model nano --runs 5

# 2. Load model B (update endpoint port if needed), run same benchmark
./benchmark --model qwen --runs 5

# 3. Compare
./analyze --summary          # side-by-side with efficiency column
./analyze --pareto           # throughput profile per workload type
./analyze --rank --metric accuracy --test tool_calling
./analyze --export comparison.csv
```

## Workflow: Track MTP Improvement

```bash
# 1. Benchmark Qwen without MTP (current recipe)
./benchmark --model qwen --runs 5 --output-dir results/qwen-baseline

# 2. Restart Qwen with MTP recipe (spark-vllm-docker/recipes/qwen3-coder-next-fp8-mtp.yaml)

# 3. Benchmark Qwen with MTP
./benchmark --model qwen --runs 5 --output-dir results/qwen-mtp

# 4. Compare — pareto profile is the most informative view
./analyze --results-dir results/qwen-baseline --pareto
./analyze --results-dir results/qwen-mtp --pareto
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Model is not responding" | Check vLLM is running; verify port in MODEL_ENDPOINTS |
| Timeout errors | Increase `--timeout 180` (Super model), or `--timeout 300` for NIAH |
| tool_calling all zeros | Model not configured with `--enable-auto-tool-choice` in vLLM recipe |
| vllm_cache_usage_pct null | vLLM not started with `--enable-metrics`; metrics still logged as null |
| Results vary wildly | Increase `--runs 10` for more stable averages |
| MTP not helping | Check draft acceptance rate in vLLM logs; may need warmer KV cache |

## Files & Directories

```
~/repos/model-benchmarking/
├── benchmark               # Bash benchmark runner
├── analyze                 # Python analysis tool
├── README.md               # Quick reference
├── docs/
│   └── FRAMEWORK.md       # This file
└── results/               # Auto-created
    └── benchmark_*/
        ├── benchmark.log
        ├── results.jsonl
        └── REPORT.md

~/repos/spark-vllm-docker/
└── recipes/
    ├── nemotron-3-nano-nvfp4.yaml          # Nano baseline
    ├── qwen3-coder-next-fp8.yaml           # Qwen baseline
    └── qwen3-coder-next-fp8-mtp.yaml       # Qwen + MTP (NEW — ~60% faster decode)
```
