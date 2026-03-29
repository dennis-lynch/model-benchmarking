# Benchmark Report

## Metadata
- Timestamp: 20260328_232500
- Model: Qwen-3-Next-80B (30GB)
- Endpoint: http://127.0.0.1:8000/v1
- Warmup Runs: 2
- Benchmark Runs: 5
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
{"test": "memory_baseline", "model": "qwen", "vllm_cache_usage_pct": null, "model_memory_gb": 30}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 7408, "tokens_generated": 46, "prompt_tokens": 11, "throughput_tps": 6.20, "latency_ms_per_token": 161.04, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 1147, "tokens_generated": 46, "prompt_tokens": 11, "throughput_tps": 40.10, "latency_ms_per_token": 24.93, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 1147, "tokens_generated": 46, "prompt_tokens": 11, "throughput_tps": 40.10, "latency_ms_per_token": 24.93, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 209, "tokens_generated": 5, "throughput_tps": 23.92, "latency_ms_per_token": 41.80, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 7214, "tokens_generated": 4, "throughput_tps": .55, "latency_ms_per_token": 1803.50, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 162, "tokens_generated": 4, "throughput_tps": 24.69, "latency_ms_per_token": 40.50, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 171, "tokens_generated": 4, "throughput_tps": 23.39, "latency_ms_per_token": 42.75, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 145, "tokens_generated": 4, "throughput_tps": 27.58, "latency_ms_per_token": 36.25, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 1158, "tokens_generated": 45, "throughput_tps": 38.86, "latency_ms_per_token": 25.73, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 584, "tokens_generated": 22, "throughput_tps": 37.67, "latency_ms_per_token": 26.54, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 859, "tokens_generated": 33, "throughput_tps": 38.41, "latency_ms_per_token": 26.03, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 2495, "tokens_generated": 99, "throughput_tps": 39.67, "latency_ms_per_token": 25.20}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 719, "tokens_generated": 25, "throughput_tps": 34.77, "latency_ms_per_token": 28.76, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 651, "tokens_generated": 23, "throughput_tps": 35.33, "latency_ms_per_token": 28.30, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 789, "tokens_generated": 28, "throughput_tps": 35.48, "latency_ms_per_token": 28.17, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 1003, "prompt_tokens": 83, "tokens_generated": 38, "throughput_tps": 37.88, "latency_ms_per_token": 26.39}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 6910, "prompt_tokens": 299, "tokens_generated": 284, "throughput_tps": 41.09, "latency_ms_per_token": 24.33}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1076, "prompt_tokens": 1172, "tokens_generated": 32, "throughput_tps": 29.73, "latency_ms_per_token": 33.62}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 24568, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 41.68, "latency_ms_per_token": 23.99}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1120, "tokens_generated": 39, "throughput_tps": 34.82, "latency_ms_per_token": 28.71, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 820, "tokens_generated": 27, "throughput_tps": 32.92, "latency_ms_per_token": 30.37, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1105, "tokens_generated": 39, "throughput_tps": 35.29, "latency_ms_per_token": 28.33, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 386, "tokens_generated": 9, "throughput_tps": 23.31, "latency_ms_per_token": 42.88, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 864, "tokens_generated": 29, "throughput_tps": 33.56, "latency_ms_per_token": 29.79, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1078, "tokens_generated": 38, "throughput_tps": 35.25, "latency_ms_per_token": 28.36, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 534, "tokens_generated": 19, "throughput_tps": 35.58, "latency_ms_per_token": 28.10, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 642, "tokens_generated": 25, "throughput_tps": 38.94, "latency_ms_per_token": 25.68, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1255, "tokens_generated": 50, "throughput_tps": 39.84, "latency_ms_per_token": 25.10, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1154, "tokens_generated": 46, "throughput_tps": 39.86, "latency_ms_per_token": 25.08, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 129, "tokens_generated": 3, "throughput_tps": 23.25, "latency_ms_per_token": 43.00, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 930, "tokens_generated": 36, "throughput_tps": 38.70, "latency_ms_per_token": 25.83, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1781, "tokens_generated": 72, "throughput_tps": 40.42, "latency_ms_per_token": 24.73, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 964, "tokens_generated": 36, "throughput_tps": 37.34, "latency_ms_per_token": 26.77, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1600, "tokens_generated": 63, "throughput_tps": 39.37, "latency_ms_per_token": 25.39, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1618, "tokens_generated": 64, "throughput_tps": 39.55, "latency_ms_per_token": 25.28, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 1149, "tokens_generated": 46, "prompt_tokens": 11, "throughput_tps": 40.03, "latency_ms_per_token": 24.97, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 199, "tokens_generated": 5, "throughput_tps": 25.12, "latency_ms_per_token": 39.80, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 162, "tokens_generated": 4, "throughput_tps": 24.69, "latency_ms_per_token": 40.50, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 164, "tokens_generated": 4, "throughput_tps": 24.39, "latency_ms_per_token": 41.00, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 156, "tokens_generated": 4, "throughput_tps": 25.64, "latency_ms_per_token": 39.00, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 142, "tokens_generated": 4, "throughput_tps": 28.16, "latency_ms_per_token": 35.50, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 1146, "tokens_generated": 45, "throughput_tps": 39.26, "latency_ms_per_token": 25.46, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 589, "tokens_generated": 22, "throughput_tps": 37.35, "latency_ms_per_token": 26.77, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 856, "tokens_generated": 33, "throughput_tps": 38.55, "latency_ms_per_token": 25.93, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 2717, "tokens_generated": 108, "throughput_tps": 39.74, "latency_ms_per_token": 25.15}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 710, "tokens_generated": 25, "throughput_tps": 35.21, "latency_ms_per_token": 28.40, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 653, "tokens_generated": 23, "throughput_tps": 35.22, "latency_ms_per_token": 28.39, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 779, "tokens_generated": 28, "throughput_tps": 35.94, "latency_ms_per_token": 27.82, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 993, "prompt_tokens": 83, "tokens_generated": 38, "throughput_tps": 38.26, "latency_ms_per_token": 26.13}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 5651, "prompt_tokens": 299, "tokens_generated": 231, "throughput_tps": 40.87, "latency_ms_per_token": 24.46}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1057, "prompt_tokens": 1172, "tokens_generated": 32, "throughput_tps": 30.27, "latency_ms_per_token": 33.03}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 24587, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 41.64, "latency_ms_per_token": 24.01}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1086, "tokens_generated": 38, "throughput_tps": 34.99, "latency_ms_per_token": 28.57, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 815, "tokens_generated": 27, "throughput_tps": 33.12, "latency_ms_per_token": 30.18, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1104, "tokens_generated": 39, "throughput_tps": 35.32, "latency_ms_per_token": 28.30, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 383, "tokens_generated": 9, "throughput_tps": 23.49, "latency_ms_per_token": 42.55, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 867, "tokens_generated": 29, "throughput_tps": 33.44, "latency_ms_per_token": 29.89, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1085, "tokens_generated": 38, "throughput_tps": 35.02, "latency_ms_per_token": 28.55, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 527, "tokens_generated": 19, "throughput_tps": 36.05, "latency_ms_per_token": 27.73, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 646, "tokens_generated": 25, "throughput_tps": 38.69, "latency_ms_per_token": 25.84, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1254, "tokens_generated": 50, "throughput_tps": 39.87, "latency_ms_per_token": 25.08, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1061, "tokens_generated": 42, "throughput_tps": 39.58, "latency_ms_per_token": 25.26, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 131, "tokens_generated": 3, "throughput_tps": 22.90, "latency_ms_per_token": 43.66, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 927, "tokens_generated": 36, "throughput_tps": 38.83, "latency_ms_per_token": 25.75, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1779, "tokens_generated": 72, "throughput_tps": 40.47, "latency_ms_per_token": 24.70, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 894, "tokens_generated": 32, "throughput_tps": 35.79, "latency_ms_per_token": 27.93, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1612, "tokens_generated": 63, "throughput_tps": 39.08, "latency_ms_per_token": 25.58, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1623, "tokens_generated": 64, "throughput_tps": 39.43, "latency_ms_per_token": 25.35, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 1152, "tokens_generated": 46, "prompt_tokens": 11, "throughput_tps": 39.93, "latency_ms_per_token": 25.04, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 193, "tokens_generated": 5, "throughput_tps": 25.90, "latency_ms_per_token": 38.60, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 159, "tokens_generated": 4, "throughput_tps": 25.15, "latency_ms_per_token": 39.75, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 165, "tokens_generated": 4, "throughput_tps": 24.24, "latency_ms_per_token": 41.25, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 163, "tokens_generated": 4, "throughput_tps": 24.53, "latency_ms_per_token": 40.75, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 144, "tokens_generated": 4, "throughput_tps": 27.77, "latency_ms_per_token": 36.00, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 1148, "tokens_generated": 45, "throughput_tps": 39.19, "latency_ms_per_token": 25.51, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 591, "tokens_generated": 22, "throughput_tps": 37.22, "latency_ms_per_token": 26.86, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 857, "tokens_generated": 33, "throughput_tps": 38.50, "latency_ms_per_token": 25.96, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 2557, "tokens_generated": 102, "throughput_tps": 39.89, "latency_ms_per_token": 25.06}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 718, "tokens_generated": 25, "throughput_tps": 34.81, "latency_ms_per_token": 28.72, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 652, "tokens_generated": 23, "throughput_tps": 35.27, "latency_ms_per_token": 28.34, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 778, "tokens_generated": 28, "throughput_tps": 35.98, "latency_ms_per_token": 27.78, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 992, "prompt_tokens": 83, "tokens_generated": 38, "throughput_tps": 38.30, "latency_ms_per_token": 26.10}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 5923, "prompt_tokens": 299, "tokens_generated": 242, "throughput_tps": 40.85, "latency_ms_per_token": 24.47}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1112, "prompt_tokens": 1172, "tokens_generated": 32, "throughput_tps": 28.77, "latency_ms_per_token": 34.75}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 24582, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 41.65, "latency_ms_per_token": 24.00}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1088, "tokens_generated": 38, "throughput_tps": 34.92, "latency_ms_per_token": 28.63, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 820, "tokens_generated": 27, "throughput_tps": 32.92, "latency_ms_per_token": 30.37, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1105, "tokens_generated": 39, "throughput_tps": 35.29, "latency_ms_per_token": 28.33, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 393, "tokens_generated": 9, "throughput_tps": 22.90, "latency_ms_per_token": 43.66, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 863, "tokens_generated": 29, "throughput_tps": 33.60, "latency_ms_per_token": 29.75, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1116, "tokens_generated": 38, "throughput_tps": 34.05, "latency_ms_per_token": 29.36, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 529, "tokens_generated": 19, "throughput_tps": 35.91, "latency_ms_per_token": 27.84, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 652, "tokens_generated": 25, "throughput_tps": 38.34, "latency_ms_per_token": 26.08, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1253, "tokens_generated": 50, "throughput_tps": 39.90, "latency_ms_per_token": 25.06, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1159, "tokens_generated": 46, "throughput_tps": 39.68, "latency_ms_per_token": 25.19, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 130, "tokens_generated": 3, "throughput_tps": 23.07, "latency_ms_per_token": 43.33, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 992, "tokens_generated": 39, "throughput_tps": 39.31, "latency_ms_per_token": 25.43, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1781, "tokens_generated": 72, "throughput_tps": 40.42, "latency_ms_per_token": 24.73, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 933, "tokens_generated": 35, "throughput_tps": 37.51, "latency_ms_per_token": 26.65, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1613, "tokens_generated": 63, "throughput_tps": 39.05, "latency_ms_per_token": 25.60, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1624, "tokens_generated": 64, "throughput_tps": 39.40, "latency_ms_per_token": 25.37, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 1151, "tokens_generated": 46, "prompt_tokens": 11, "throughput_tps": 39.96, "latency_ms_per_token": 25.02, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 197, "tokens_generated": 5, "throughput_tps": 25.38, "latency_ms_per_token": 39.40, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 157, "tokens_generated": 4, "throughput_tps": 25.47, "latency_ms_per_token": 39.25, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 164, "tokens_generated": 4, "throughput_tps": 24.39, "latency_ms_per_token": 41.00, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 166, "tokens_generated": 4, "throughput_tps": 24.09, "latency_ms_per_token": 41.50, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 143, "tokens_generated": 4, "throughput_tps": 27.97, "latency_ms_per_token": 35.75, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 1150, "tokens_generated": 45, "throughput_tps": 39.13, "latency_ms_per_token": 25.55, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 588, "tokens_generated": 22, "throughput_tps": 37.41, "latency_ms_per_token": 26.72, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 859, "tokens_generated": 33, "throughput_tps": 38.41, "latency_ms_per_token": 26.03, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 2418, "tokens_generated": 96, "throughput_tps": 39.70, "latency_ms_per_token": 25.18}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 719, "tokens_generated": 25, "throughput_tps": 34.77, "latency_ms_per_token": 28.76, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 652, "tokens_generated": 23, "throughput_tps": 35.27, "latency_ms_per_token": 28.34, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 782, "tokens_generated": 28, "throughput_tps": 35.80, "latency_ms_per_token": 27.92, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 995, "prompt_tokens": 83, "tokens_generated": 38, "throughput_tps": 38.19, "latency_ms_per_token": 26.18}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 7243, "prompt_tokens": 299, "tokens_generated": 297, "throughput_tps": 41.00, "latency_ms_per_token": 24.38}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1060, "prompt_tokens": 1172, "tokens_generated": 32, "throughput_tps": 30.18, "latency_ms_per_token": 33.12}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 24640, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 41.55, "latency_ms_per_token": 24.06}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1115, "tokens_generated": 39, "throughput_tps": 34.97, "latency_ms_per_token": 28.58, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 818, "tokens_generated": 27, "throughput_tps": 33.00, "latency_ms_per_token": 30.29, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1104, "tokens_generated": 39, "throughput_tps": 35.32, "latency_ms_per_token": 28.30, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 392, "tokens_generated": 9, "throughput_tps": 22.95, "latency_ms_per_token": 43.55, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 722, "tokens_generated": 23, "throughput_tps": 31.85, "latency_ms_per_token": 31.39, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1084, "tokens_generated": 38, "throughput_tps": 35.05, "latency_ms_per_token": 28.52, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 481, "tokens_generated": 17, "throughput_tps": 35.34, "latency_ms_per_token": 28.29, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 652, "tokens_generated": 25, "throughput_tps": 38.34, "latency_ms_per_token": 26.08, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1255, "tokens_generated": 50, "throughput_tps": 39.84, "latency_ms_per_token": 25.10, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1161, "tokens_generated": 46, "throughput_tps": 39.62, "latency_ms_per_token": 25.23, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 131, "tokens_generated": 3, "throughput_tps": 22.90, "latency_ms_per_token": 43.66, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 924, "tokens_generated": 36, "throughput_tps": 38.96, "latency_ms_per_token": 25.66, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1787, "tokens_generated": 72, "throughput_tps": 40.29, "latency_ms_per_token": 24.81, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 957, "tokens_generated": 36, "throughput_tps": 37.61, "latency_ms_per_token": 26.58, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1615, "tokens_generated": 63, "throughput_tps": 39.00, "latency_ms_per_token": 25.63, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1621, "tokens_generated": 64, "throughput_tps": 39.48, "latency_ms_per_token": 25.32, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 1151, "tokens_generated": 46, "prompt_tokens": 11, "throughput_tps": 39.96, "latency_ms_per_token": 25.02, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 196, "tokens_generated": 5, "throughput_tps": 25.51, "latency_ms_per_token": 39.20, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 160, "tokens_generated": 4, "throughput_tps": 25.00, "latency_ms_per_token": 40.00, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 164, "tokens_generated": 4, "throughput_tps": 24.39, "latency_ms_per_token": 41.00, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 160, "tokens_generated": 4, "throughput_tps": 25.00, "latency_ms_per_token": 40.00, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 148, "tokens_generated": 4, "throughput_tps": 27.02, "latency_ms_per_token": 37.00, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 1148, "tokens_generated": 45, "throughput_tps": 39.19, "latency_ms_per_token": 25.51, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 586, "tokens_generated": 22, "throughput_tps": 37.54, "latency_ms_per_token": 26.63, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 858, "tokens_generated": 33, "throughput_tps": 38.46, "latency_ms_per_token": 26.00, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 2518, "tokens_generated": 100, "throughput_tps": 39.71, "latency_ms_per_token": 25.18}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 717, "tokens_generated": 25, "throughput_tps": 34.86, "latency_ms_per_token": 28.68, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 651, "tokens_generated": 23, "throughput_tps": 35.33, "latency_ms_per_token": 28.30, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 784, "tokens_generated": 28, "throughput_tps": 35.71, "latency_ms_per_token": 28.00, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 993, "prompt_tokens": 83, "tokens_generated": 38, "throughput_tps": 38.26, "latency_ms_per_token": 26.13}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 5997, "prompt_tokens": 299, "tokens_generated": 245, "throughput_tps": 40.85, "latency_ms_per_token": 24.47}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1058, "prompt_tokens": 1172, "tokens_generated": 32, "throughput_tps": 30.24, "latency_ms_per_token": 33.06}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 24667, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 41.51, "latency_ms_per_token": 24.08}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1087, "tokens_generated": 38, "throughput_tps": 34.95, "latency_ms_per_token": 28.60, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 823, "tokens_generated": 27, "throughput_tps": 32.80, "latency_ms_per_token": 30.48, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1108, "tokens_generated": 39, "throughput_tps": 35.19, "latency_ms_per_token": 28.41, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 393, "tokens_generated": 9, "throughput_tps": 22.90, "latency_ms_per_token": 43.66, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 870, "tokens_generated": 29, "throughput_tps": 33.33, "latency_ms_per_token": 30.00, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1086, "tokens_generated": 38, "throughput_tps": 34.99, "latency_ms_per_token": 28.57, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 482, "tokens_generated": 17, "throughput_tps": 35.26, "latency_ms_per_token": 28.35, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 649, "tokens_generated": 25, "throughput_tps": 38.52, "latency_ms_per_token": 25.96, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1256, "tokens_generated": 50, "throughput_tps": 39.80, "latency_ms_per_token": 25.12, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1159, "tokens_generated": 46, "throughput_tps": 39.68, "latency_ms_per_token": 25.19, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 132, "tokens_generated": 3, "throughput_tps": 22.72, "latency_ms_per_token": 44.00, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 952, "tokens_generated": 36, "throughput_tps": 37.81, "latency_ms_per_token": 26.44, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1792, "tokens_generated": 72, "throughput_tps": 40.17, "latency_ms_per_token": 24.88, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 872, "tokens_generated": 32, "throughput_tps": 36.69, "latency_ms_per_token": 27.25, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1639, "tokens_generated": 63, "throughput_tps": 38.43, "latency_ms_per_token": 26.01, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1634, "tokens_generated": 64, "throughput_tps": 39.16, "latency_ms_per_token": 25.53, "step_coverage": .66, "accuracy": 0}
```

---

Generated by model-benchmarking framework
