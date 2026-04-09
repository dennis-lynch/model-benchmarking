# Benchmark Report

## Metadata
- Timestamp: 20260330_180243
- Model: Nemotron-3-Super-120B (60GB)
- Endpoint: http://127.0.0.1:8000/v1
- Warmup Runs: 2
- Benchmark Runs: 1
- Tests: core + pareto=true, tool_calling=true, instruction_following=true, planning=true, niah=false

## Tests Run

### Core (always on)
- **basic_prompt**: Throughput and latency baseline; captures vLLM KV-cache usage
- **reasoning**: 5 arithmetic problems; accuracy = fraction correct
- **code_generation**: 3 tasks executed in Python; accuracy = fraction with correct output
- **summarization**: Throughput only (subjective quality)
- **long_context**: 3 retrieval questions over a shared passage

### Pareto Workload Profile
- **pareto**: Throughput at 4 ISL/OSL operating points: short, balanced, prefill_heavy, decode_heavy

### Agent Suite
- **tool_calling**: 6 scenarios, 3 OpenClaw-style tools; grades tool selection + param extraction
- **instruction_following**: 7 format-constraint tests (JSON, bullets, word limits, etc.)
- **planning**: 3 multi-step scenarios; grades ordered step coverage

### Key Metrics
- **throughput_tps**: Tokens/second — higher is better
- **latency_ms_per_token**: ms/token — lower is better
- **accuracy**: Fraction of scenarios answered correctly
- **Efficiency**: tok/s per GB of model memory (computed by analyze --summary)
- **vllm_cache_usage_pct**: KV-cache utilisation from vLLM Prometheus metrics

## Raw Results

```jsonl
{"test": "memory_baseline", "model": "nemotron-super-nightly", "model_alias": "super", "vllm_cache_usage_pct": null, "model_memory_gb": 60}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 414, "tokens_generated": 1, "prompt_tokens": 11, "throughput_tps": 2.41, "latency_ms_per_token": 414.00, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 288, "tokens_generated": 1, "prompt_tokens": 11, "throughput_tps": 3.47, "latency_ms_per_token": 288.00, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 292, "tokens_generated": 1, "prompt_tokens": 11, "throughput_tps": 3.42, "latency_ms_per_token": 292.00, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "super", "elapsed_ms": 28892, "tokens_generated": 1000, "throughput_tps": 34.61, "latency_ms_per_token": 28.89, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "super", "elapsed_ms": 29531, "tokens_generated": 1000, "throughput_tps": 33.86, "latency_ms_per_token": 29.53, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "super", "elapsed_ms": 29511, "tokens_generated": 1000, "throughput_tps": 33.88, "latency_ms_per_token": 29.51, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "super", "elapsed_ms": 28755, "tokens_generated": 1000, "throughput_tps": 34.77, "latency_ms_per_token": 28.75, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "super", "elapsed_ms": 30539, "tokens_generated": 1000, "throughput_tps": 32.74, "latency_ms_per_token": 30.53, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "super", "elapsed_ms": 28540, "tokens_generated": 1000, "throughput_tps": 35.03, "latency_ms_per_token": 28.54, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "super", "elapsed_ms": 28534, "tokens_generated": 1000, "throughput_tps": 35.04, "latency_ms_per_token": 28.53, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "super", "elapsed_ms": 28410, "tokens_generated": 1000, "throughput_tps": 35.19, "latency_ms_per_token": 28.41, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "super", "elapsed_ms": 5685, "tokens_generated": 150, "throughput_tps": 26.38, "latency_ms_per_token": 37.90}
{"test": "long_context", "question_id": 1, "model": "super", "elapsed_ms": 4480, "tokens_generated": 100, "throughput_tps": 22.32, "latency_ms_per_token": 44.80, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "super", "elapsed_ms": 1585, "tokens_generated": 34, "throughput_tps": 21.45, "latency_ms_per_token": 46.61, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "super", "elapsed_ms": 3604, "tokens_generated": 100, "throughput_tps": 27.74, "latency_ms_per_token": 36.04, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "super", "elapsed_ms": 4479, "prompt_tokens": 85, "tokens_generated": 128, "throughput_tps": 28.57, "latency_ms_per_token": 34.99}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "super", "elapsed_ms": 15069, "prompt_tokens": 307, "tokens_generated": 512, "throughput_tps": 33.97, "latency_ms_per_token": 29.43}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "super", "elapsed_ms": 4557, "prompt_tokens": 1205, "tokens_generated": 128, "throughput_tps": 28.08, "latency_ms_per_token": 35.60}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "super", "elapsed_ms": 29849, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 34.30, "latency_ms_per_token": 29.14}
{"test": "tool_calling", "scenario_id": 1, "model": "super", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "super", "elapsed_ms": 8, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "super", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "super", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "super", "elapsed_ms": 7, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "super", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "super", "elapsed_ms": 1597, "tokens_generated": 35, "throughput_tps": 21.91, "latency_ms_per_token": 45.62, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "super", "elapsed_ms": 6871, "tokens_generated": 200, "throughput_tps": 29.10, "latency_ms_per_token": 34.35, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "super", "elapsed_ms": 6151, "tokens_generated": 200, "throughput_tps": 32.51, "latency_ms_per_token": 30.75, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "super", "elapsed_ms": 7345, "tokens_generated": 200, "throughput_tps": 27.22, "latency_ms_per_token": 36.72, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "super", "elapsed_ms": 6975, "tokens_generated": 200, "throughput_tps": 28.67, "latency_ms_per_token": 34.87, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 6, "model": "super", "elapsed_ms": 8659, "tokens_generated": 200, "throughput_tps": 23.09, "latency_ms_per_token": 43.29, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "super", "elapsed_ms": 6991, "tokens_generated": 200, "throughput_tps": 28.60, "latency_ms_per_token": 34.95, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "super", "elapsed_ms": 6518, "tokens_generated": 176, "throughput_tps": 27.00, "latency_ms_per_token": 37.03, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "super", "elapsed_ms": 10693, "tokens_generated": 295, "throughput_tps": 27.58, "latency_ms_per_token": 36.24, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "super", "elapsed_ms": 11391, "tokens_generated": 310, "throughput_tps": 27.21, "latency_ms_per_token": 36.74, "step_coverage": .66, "accuracy": 0}
```

---

Generated by model-benchmarking framework
