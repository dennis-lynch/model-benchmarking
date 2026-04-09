# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Model Benchmarking Framework** — A comprehensive testing suite for comparing local LLMs and VLMs on DGX Spark hardware. Measures throughput, latency, accuracy, and capability metrics across different workload profiles.

## Architecture

### Core Components

- **`benchmark`** (bash script): Main entry point. Orchestrates test execution, handles model health checks, measures GPU metrics, writes results to JSONL format.
- **`analyze`** (Python script): Post-processing analysis tool. Reads JSONL results, computes statistics (mean/median/stdev), formats comparisons, exports to CSV/charts.
- **`vlm-launch`** (bash script): Helper for launching Vision Language Models (less frequently modified).

### Test Structure

Tests are organized into suites, each with different purposes:

| Suite | Tests | Use Case | Default |
|-------|-------|----------|---------|
| **Core** | basic_prompt, reasoning, code_generation, summarization, long_context | Baseline throughput/accuracy | ON |
| **Pareto** | short/balanced/prefill_heavy/decode_heavy workloads | Workload-specific throughput profiles | ON |
| **Agent** | tool_calling, instruction_following, planning | OpenClaw agent capability evaluation | ON |
| **NIAH** | needle-in-haystack at multiple context depths | Long-context retrieval accuracy | OFF (slow) |

### Results Format

Each benchmark run produces `results/benchmark_YYYYMMDD_HHMMSS/`:
- **`benchmark.log`**: Execution log with timing per test
- **`results.jsonl`**: One JSON object per test execution (metrics like throughput_tps, accuracy, latency_ms_per_token, etc.)
- **`REPORT.md`**: Human-readable summary

## Common Commands

### Running Benchmarks

```bash
# Standard comprehensive run (core + pareto + agent suite)
./benchmark --model nano
./benchmark --model qwen

# Quick run — core + pareto only, 1 pass
./benchmark --model nano --no-agent-suite --runs 1

# Full run including slow NIAH tests
./benchmark --model nano --niah

# Custom timeout (for Super model which is slower)
./benchmark --model super --timeout 180

# Minimal baseline — just core tests
./benchmark --model nano --no-agent-suite --no-pareto --runs 1
```

### Analyzing Results

```bash
# Summary table with efficiency metrics
./analyze --summary

# Pareto workload throughput profile
./analyze --pareto

# Detailed per-metric comparison
./analyze --detailed --metric accuracy --test tool_calling

# Model rankings
./analyze --rank --metric throughput_tps

# Export to CSV
./analyze --export comparison.csv
```

## Key Configuration

Model endpoints and memory footprints are in the `benchmark` script's top section (lines 18–47):

```bash
declare -A MODEL_ENDPOINTS=(  # Adjust ports if running multiple models
  [nano]="http://127.0.0.1:8000/v1"
  [qwen]="http://127.0.0.1:8000/v1"
  [super]="http://127.0.0.1:8001/v1"
)

declare -A MODEL_MEMORY_GB=(  # Update when adding models
  [nano]=15
  [qwen]=30
  [super]=60
)
```

Test parameters (temperature, top_p, timeouts) are also at the top of `benchmark` (lines 49–67).

## Important Implementation Notes

### Model Health Checks
- `check_model_health()` (line 93): Uses `curl` to verify `/models` endpoint responds before running tests
- Fails gracefully with clear error messages if model is unreachable

### GPU Metrics Collection
- `measure_gpu_memory()`: Queries current GPU memory via `nvidia-smi`
- `query_vllm_metrics()`: Fetches KV-cache % from vLLM Prometheus `/metrics` endpoint (requires `--enable-metrics` on vLLM server)
- Returns "N/A" or null if metrics unavailable — tests continue gracefully

### Result Recording
- `log_result()` appends JSON lines to `results.jsonl` (not structured, allows per-test writes mid-execution)
- Analyzer reads all JSONL files in results directory recursively, aggregating by model
- This design allows partial results to be analyzed even if a benchmark is interrupted

### Test Timeout Handling
- Each test is wrapped in a timeout enforced by bash (`timeout` command)
- Timed-out tests appear as incomplete records in JSONL (missing time/token fields)
- Analyzer filters out malformed metrics gracefully

### Agent Suite Special Cases
- **tool_calling**: Requires vLLM `--enable-auto-tool-choice`. Models without tool-call fine-tuning will score 0% (expected behavior, not an error).
- **tool_calling multi-tool**: Scenarios that expect a specific tool search through ALL tool_calls (not just the first) to find a match. This allows models to make multiple tool calls and still score correctly on the expected tool.
- **planning**: Grades on `step_coverage` (0.0–1.0 fraction of expected tools) and binary `accuracy` (all steps present).

### Analysis Quirk: Historical Data Accumulation
The `analyze` script loads results from ALL benchmark runs in `results/` and computes aggregate statistics. If you re-run a benchmark and scores change (e.g., 0% → 100%), the summary will show the average across old and new runs.

**Workaround**: Point `analyze` at a single benchmark run:
```bash
./analyze --results-dir results/benchmark_20260329_090204 --summary
```
Or delete old benchmark directories if you only want fresh results in the average.

## Documentation

- **`docs/FRAMEWORK.md`**: Complete reference (test details, metrics, performance expectations, troubleshooting)
- **`README.md`**: Quick start and command reference
- External: `~/obsidian/GUPPI/research/model-benchmarking-framework.md` (user's personal notes)

## Expected Performance (DGX Spark)

Useful baselines when interpreting results:

- **Nano (30B, NVFP4)**: ~53 tok/s decode, ~19 ms/token latency, 15GB memory
- **Qwen (80B, FP8)**: ~41 tok/s (without MTP), ~30GB memory; ~67 tok/s with MTP speculative decoding
- **Super (120B)**: ~5–10 tok/s, 60GB memory

## Common Modifications

**Adding a new test:**
1. Write `test_llm_<name>()` function in `benchmark` following the pattern (lines 145–839)
2. Call it from `main()` with `if $RUN_<NAME>`; create corresponding `--no-<name>` flag
3. Ensure it calls `log_result()` with JSON containing at minimum: `test`, `model`, `elapsed_ms`, `tokens_generated`
4. Update `FRAMEWORK.md` test table and add to analyzer if needs special handling

**Adding a new model:**
1. Update `MODEL_ENDPOINTS`, `MODEL_NAMES`, `MODEL_CONTEXT_LENGTHS`, `MODEL_MEMORY_GB` dicts in `benchmark`
2. Mirror changes in `analyze` script's `MODEL_MEMORY_GB` dict (for efficiency computation)
3. Test with `./benchmark --model <newname>`

**Adjusting test parameters:**
Lines 49–67 in `benchmark`: `TEMPERATURE`, `TOP_P`, `MAX_TOKENS`, `WARMUP_RUNS`, `BENCH_RUNS`, `TIMEOUT_SECONDS`, and context lengths for NIAH.

## Debugging Tips

- **Model not responding**: Verify vLLM is running and port matches `MODEL_ENDPOINTS`
- **Timeout errors**: Increase `--timeout` (Super model needs 180+)
- **Missing metrics**: Ensure vLLM started with `--enable-metrics` (for KV-cache % in basic_prompt)
- **Wildly varying results**: Increase `--runs` for statistical stability
- **Tool calling all zeros**: Verify vLLM server has `--enable-auto-tool-choice` flag
