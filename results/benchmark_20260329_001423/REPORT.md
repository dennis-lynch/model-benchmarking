# Benchmark Report

## Metadata
- Timestamp: 20260329_001423
- Model: Nemotron-3-Nano-30B (15GB)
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
{"test": "memory_baseline", "model": "nano", "vllm_cache_usage_pct": null, "model_memory_gb": 15}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 17562, "tokens_generated": 186, "prompt_tokens": 11, "throughput_tps": 10.59, "latency_ms_per_token": 94.41, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 3544, "tokens_generated": 186, "prompt_tokens": 11, "throughput_tps": 52.48, "latency_ms_per_token": 19.05, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 3426, "tokens_generated": 180, "prompt_tokens": 11, "throughput_tps": 52.53, "latency_ms_per_token": 19.03, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "nano", "elapsed_ms": 3717, "tokens_generated": 193, "throughput_tps": 51.92, "latency_ms_per_token": 19.25, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "nano", "elapsed_ms": 4146, "tokens_generated": 217, "throughput_tps": 52.33, "latency_ms_per_token": 19.10, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "nano", "elapsed_ms": 2046, "tokens_generated": 106, "throughput_tps": 51.80, "latency_ms_per_token": 19.30, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "nano", "elapsed_ms": 1479, "tokens_generated": 76, "throughput_tps": 51.38, "latency_ms_per_token": 19.46, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "nano", "elapsed_ms": 6092, "tokens_generated": 321, "throughput_tps": 52.69, "latency_ms_per_token": 18.97, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "nano", "elapsed_ms": 2358, "tokens_generated": 122, "throughput_tps": 51.73, "latency_ms_per_token": 19.32, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "nano", "elapsed_ms": 2259, "tokens_generated": 117, "throughput_tps": 51.79, "latency_ms_per_token": 19.30, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "nano", "elapsed_ms": 1872, "tokens_generated": 96, "throughput_tps": 51.28, "latency_ms_per_token": 19.50, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "nano", "elapsed_ms": 2360, "tokens_generated": 120, "throughput_tps": 50.84, "latency_ms_per_token": 19.66}
{"test": "long_context", "question_id": 1, "model": "nano", "elapsed_ms": 2063, "tokens_generated": 100, "throughput_tps": 48.47, "latency_ms_per_token": 20.63, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "nano", "elapsed_ms": 1972, "tokens_generated": 100, "throughput_tps": 50.70, "latency_ms_per_token": 19.72, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "nano", "elapsed_ms": 1973, "tokens_generated": 100, "throughput_tps": 50.68, "latency_ms_per_token": 19.73, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "nano", "elapsed_ms": 2241, "prompt_tokens": 85, "tokens_generated": 115, "throughput_tps": 51.31, "latency_ms_per_token": 19.48}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "nano", "elapsed_ms": 9762, "prompt_tokens": 307, "tokens_generated": 512, "throughput_tps": 52.44, "latency_ms_per_token": 19.06}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "nano", "elapsed_ms": 899, "prompt_tokens": 1205, "tokens_generated": 37, "throughput_tps": 41.15, "latency_ms_per_token": 24.29}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "nano", "elapsed_ms": 19432, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 52.69, "latency_ms_per_token": 18.97}
{"test": "tool_calling", "scenario_id": 1, "model": "nano", "elapsed_ms": 2635, "tokens_generated": 131, "throughput_tps": 49.71, "latency_ms_per_token": 20.11, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "nano", "elapsed_ms": 3246, "tokens_generated": 164, "throughput_tps": 50.52, "latency_ms_per_token": 19.79, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "nano", "elapsed_ms": 3893, "tokens_generated": 198, "throughput_tps": 50.86, "latency_ms_per_token": 19.66, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "nano", "elapsed_ms": 3497, "tokens_generated": 177, "throughput_tps": 50.61, "latency_ms_per_token": 19.75, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "nano", "elapsed_ms": 9593, "tokens_generated": 500, "throughput_tps": 52.12, "latency_ms_per_token": 19.18, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "nano", "elapsed_ms": 5885, "tokens_generated": 304, "throughput_tps": 51.65, "latency_ms_per_token": 19.35, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "nano", "elapsed_ms": 2082, "tokens_generated": 107, "throughput_tps": 51.39, "latency_ms_per_token": 19.45, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "nano", "elapsed_ms": 2735, "tokens_generated": 143, "throughput_tps": 52.28, "latency_ms_per_token": 19.12, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "nano", "elapsed_ms": 3381, "tokens_generated": 177, "throughput_tps": 52.35, "latency_ms_per_token": 19.10, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "nano", "elapsed_ms": 3500, "tokens_generated": 183, "throughput_tps": 52.28, "latency_ms_per_token": 19.12, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "nano", "elapsed_ms": 858, "tokens_generated": 43, "throughput_tps": 50.11, "latency_ms_per_token": 19.95, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "nano", "elapsed_ms": 3824, "tokens_generated": 200, "throughput_tps": 52.30, "latency_ms_per_token": 19.12, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "nano", "elapsed_ms": 3832, "tokens_generated": 200, "throughput_tps": 52.19, "latency_ms_per_token": 19.16, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "nano", "elapsed_ms": 7668, "tokens_generated": 400, "throughput_tps": 52.16, "latency_ms_per_token": 19.17, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 2, "model": "nano", "elapsed_ms": 7667, "tokens_generated": 400, "throughput_tps": 52.17, "latency_ms_per_token": 19.16, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 3, "model": "nano", "elapsed_ms": 7671, "tokens_generated": 400, "throughput_tps": 52.14, "latency_ms_per_token": 19.17, "step_coverage": 0, "accuracy": 0}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 3467, "tokens_generated": 181, "prompt_tokens": 11, "throughput_tps": 52.20, "latency_ms_per_token": 19.15, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "nano", "elapsed_ms": 6437, "tokens_generated": 336, "throughput_tps": 52.19, "latency_ms_per_token": 19.15, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "nano", "elapsed_ms": 3212, "tokens_generated": 167, "throughput_tps": 51.99, "latency_ms_per_token": 19.23, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "nano", "elapsed_ms": 2029, "tokens_generated": 104, "throughput_tps": 51.25, "latency_ms_per_token": 19.50, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "nano", "elapsed_ms": 6840, "tokens_generated": 358, "throughput_tps": 52.33, "latency_ms_per_token": 19.10, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "nano", "elapsed_ms": 6171, "tokens_generated": 323, "throughput_tps": 52.34, "latency_ms_per_token": 19.10, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "nano", "elapsed_ms": 2174, "tokens_generated": 112, "throughput_tps": 51.51, "latency_ms_per_token": 19.41, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "nano", "elapsed_ms": 1458, "tokens_generated": 74, "throughput_tps": 50.75, "latency_ms_per_token": 19.70, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "nano", "elapsed_ms": 1828, "tokens_generated": 93, "throughput_tps": 50.87, "latency_ms_per_token": 19.65, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "nano", "elapsed_ms": 2389, "tokens_generated": 121, "throughput_tps": 50.64, "latency_ms_per_token": 19.74}
{"test": "long_context", "question_id": 1, "model": "nano", "elapsed_ms": 1985, "tokens_generated": 100, "throughput_tps": 50.37, "latency_ms_per_token": 19.85, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "nano", "elapsed_ms": 1984, "tokens_generated": 100, "throughput_tps": 50.40, "latency_ms_per_token": 19.84, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "nano", "elapsed_ms": 1983, "tokens_generated": 100, "throughput_tps": 50.42, "latency_ms_per_token": 19.83, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "nano", "elapsed_ms": 2420, "prompt_tokens": 85, "tokens_generated": 123, "throughput_tps": 50.82, "latency_ms_per_token": 19.67}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "nano", "elapsed_ms": 4653, "prompt_tokens": 307, "tokens_generated": 240, "throughput_tps": 51.57, "latency_ms_per_token": 19.38}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "nano", "elapsed_ms": 2618, "prompt_tokens": 1205, "tokens_generated": 128, "throughput_tps": 48.89, "latency_ms_per_token": 20.45}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "nano", "elapsed_ms": 19508, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 52.49, "latency_ms_per_token": 19.05}
{"test": "tool_calling", "scenario_id": 1, "model": "nano", "elapsed_ms": 3046, "tokens_generated": 153, "throughput_tps": 50.22, "latency_ms_per_token": 19.90, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "nano", "elapsed_ms": 3491, "tokens_generated": 174, "throughput_tps": 49.84, "latency_ms_per_token": 20.06, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "nano", "elapsed_ms": 3674, "tokens_generated": 186, "throughput_tps": 50.62, "latency_ms_per_token": 19.75, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "nano", "elapsed_ms": 4926, "tokens_generated": 252, "throughput_tps": 51.15, "latency_ms_per_token": 19.54, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "nano", "elapsed_ms": 9638, "tokens_generated": 500, "throughput_tps": 51.87, "latency_ms_per_token": 19.27, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "nano", "elapsed_ms": 5389, "tokens_generated": 276, "throughput_tps": 51.21, "latency_ms_per_token": 19.52, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "nano", "elapsed_ms": 2092, "tokens_generated": 107, "throughput_tps": 51.14, "latency_ms_per_token": 19.55, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "nano", "elapsed_ms": 1936, "tokens_generated": 100, "throughput_tps": 51.65, "latency_ms_per_token": 19.36, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "nano", "elapsed_ms": 3841, "tokens_generated": 200, "throughput_tps": 52.06, "latency_ms_per_token": 19.20, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 4, "model": "nano", "elapsed_ms": 3084, "tokens_generated": 160, "throughput_tps": 51.88, "latency_ms_per_token": 19.27, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "nano", "elapsed_ms": 1146, "tokens_generated": 58, "throughput_tps": 50.61, "latency_ms_per_token": 19.75, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "nano", "elapsed_ms": 3835, "tokens_generated": 200, "throughput_tps": 52.15, "latency_ms_per_token": 19.17, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "nano", "elapsed_ms": 3835, "tokens_generated": 200, "throughput_tps": 52.15, "latency_ms_per_token": 19.17, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "nano", "elapsed_ms": 7675, "tokens_generated": 400, "throughput_tps": 52.11, "latency_ms_per_token": 19.18, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 2, "model": "nano", "elapsed_ms": 7688, "tokens_generated": 400, "throughput_tps": 52.02, "latency_ms_per_token": 19.22, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 3, "model": "nano", "elapsed_ms": 7683, "tokens_generated": 400, "throughput_tps": 52.06, "latency_ms_per_token": 19.20, "step_coverage": 0, "accuracy": 0}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 6280, "tokens_generated": 329, "prompt_tokens": 11, "throughput_tps": 52.38, "latency_ms_per_token": 19.08, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "nano", "elapsed_ms": 6681, "tokens_generated": 349, "throughput_tps": 52.23, "latency_ms_per_token": 19.14, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "nano", "elapsed_ms": 4204, "tokens_generated": 219, "throughput_tps": 52.09, "latency_ms_per_token": 19.19, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "nano", "elapsed_ms": 2008, "tokens_generated": 103, "throughput_tps": 51.29, "latency_ms_per_token": 19.49, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "nano", "elapsed_ms": 1271, "tokens_generated": 64, "throughput_tps": 50.35, "latency_ms_per_token": 19.85, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "nano", "elapsed_ms": 6163, "tokens_generated": 322, "throughput_tps": 52.24, "latency_ms_per_token": 19.13, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "nano", "elapsed_ms": 2321, "tokens_generated": 119, "throughput_tps": 51.27, "latency_ms_per_token": 19.50, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "nano", "elapsed_ms": 1457, "tokens_generated": 74, "throughput_tps": 50.78, "latency_ms_per_token": 19.68, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "nano", "elapsed_ms": 2367, "tokens_generated": 121, "throughput_tps": 51.11, "latency_ms_per_token": 19.56, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "nano", "elapsed_ms": 2594, "tokens_generated": 132, "throughput_tps": 50.88, "latency_ms_per_token": 19.65}
{"test": "long_context", "question_id": 1, "model": "nano", "elapsed_ms": 1984, "tokens_generated": 100, "throughput_tps": 50.40, "latency_ms_per_token": 19.84, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "nano", "elapsed_ms": 1983, "tokens_generated": 100, "throughput_tps": 50.42, "latency_ms_per_token": 19.83, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "nano", "elapsed_ms": 1983, "tokens_generated": 100, "throughput_tps": 50.42, "latency_ms_per_token": 19.83, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "nano", "elapsed_ms": 2373, "prompt_tokens": 85, "tokens_generated": 121, "throughput_tps": 50.99, "latency_ms_per_token": 19.61}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "nano", "elapsed_ms": 8955, "prompt_tokens": 307, "tokens_generated": 466, "throughput_tps": 52.03, "latency_ms_per_token": 19.21}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "nano", "elapsed_ms": 2627, "prompt_tokens": 1205, "tokens_generated": 128, "throughput_tps": 48.72, "latency_ms_per_token": 20.52}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "nano", "elapsed_ms": 19536, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 52.41, "latency_ms_per_token": 19.07}
{"test": "tool_calling", "scenario_id": 1, "model": "nano", "elapsed_ms": 3371, "tokens_generated": 170, "throughput_tps": 50.43, "latency_ms_per_token": 19.82, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "nano", "elapsed_ms": 6801, "tokens_generated": 350, "throughput_tps": 51.46, "latency_ms_per_token": 19.43, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "nano", "elapsed_ms": 4642, "tokens_generated": 236, "throughput_tps": 50.84, "latency_ms_per_token": 19.66, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "nano", "elapsed_ms": 7451, "tokens_generated": 384, "throughput_tps": 51.53, "latency_ms_per_token": 19.40, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "nano", "elapsed_ms": 9675, "tokens_generated": 500, "throughput_tps": 51.67, "latency_ms_per_token": 19.35, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "nano", "elapsed_ms": 6166, "tokens_generated": 316, "throughput_tps": 51.24, "latency_ms_per_token": 19.51, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "nano", "elapsed_ms": 2094, "tokens_generated": 107, "throughput_tps": 51.09, "latency_ms_per_token": 19.57, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "nano", "elapsed_ms": 2188, "tokens_generated": 113, "throughput_tps": 51.64, "latency_ms_per_token": 19.36, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "nano", "elapsed_ms": 2498, "tokens_generated": 129, "throughput_tps": 51.64, "latency_ms_per_token": 19.36, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "nano", "elapsed_ms": 2710, "tokens_generated": 140, "throughput_tps": 51.66, "latency_ms_per_token": 19.35, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "nano", "elapsed_ms": 867, "tokens_generated": 43, "throughput_tps": 49.59, "latency_ms_per_token": 20.16, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "nano", "elapsed_ms": 3847, "tokens_generated": 200, "throughput_tps": 51.98, "latency_ms_per_token": 19.23, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "nano", "elapsed_ms": 3848, "tokens_generated": 200, "throughput_tps": 51.97, "latency_ms_per_token": 19.24, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "nano", "elapsed_ms": 7736, "tokens_generated": 400, "throughput_tps": 51.70, "latency_ms_per_token": 19.34, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 2, "model": "nano", "elapsed_ms": 7706, "tokens_generated": 400, "throughput_tps": 51.90, "latency_ms_per_token": 19.26, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 3, "model": "nano", "elapsed_ms": 7716, "tokens_generated": 400, "throughput_tps": 51.84, "latency_ms_per_token": 19.29, "step_coverage": 0, "accuracy": 0}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 5531, "tokens_generated": 289, "prompt_tokens": 11, "throughput_tps": 52.25, "latency_ms_per_token": 19.13, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "nano", "elapsed_ms": 7066, "tokens_generated": 368, "throughput_tps": 52.08, "latency_ms_per_token": 19.20, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "nano", "elapsed_ms": 4222, "tokens_generated": 219, "throughput_tps": 51.87, "latency_ms_per_token": 19.27, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "nano", "elapsed_ms": 21184, "tokens_generated": 406, "throughput_tps": 19.16, "latency_ms_per_token": 52.17, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "nano", "elapsed_ms": 1496, "tokens_generated": 76, "throughput_tps": 50.80, "latency_ms_per_token": 19.68, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "nano", "elapsed_ms": 738, "tokens_generated": 36, "throughput_tps": 48.78, "latency_ms_per_token": 20.50, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "nano", "elapsed_ms": 2381, "tokens_generated": 122, "throughput_tps": 51.23, "latency_ms_per_token": 19.51, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "nano", "elapsed_ms": 1507, "tokens_generated": 76, "throughput_tps": 50.43, "latency_ms_per_token": 19.82, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "nano", "elapsed_ms": 2050, "tokens_generated": 104, "throughput_tps": 50.73, "latency_ms_per_token": 19.71, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "nano", "elapsed_ms": 2295, "tokens_generated": 116, "throughput_tps": 50.54, "latency_ms_per_token": 19.78}
{"test": "long_context", "question_id": 1, "model": "nano", "elapsed_ms": 1989, "tokens_generated": 100, "throughput_tps": 50.27, "latency_ms_per_token": 19.89, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "nano", "elapsed_ms": 1991, "tokens_generated": 100, "throughput_tps": 50.22, "latency_ms_per_token": 19.91, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "nano", "elapsed_ms": 1991, "tokens_generated": 100, "throughput_tps": 50.22, "latency_ms_per_token": 19.91, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "nano", "elapsed_ms": 2504, "prompt_tokens": 85, "tokens_generated": 128, "throughput_tps": 51.11, "latency_ms_per_token": 19.56}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "nano", "elapsed_ms": 9846, "prompt_tokens": 307, "tokens_generated": 512, "throughput_tps": 52.00, "latency_ms_per_token": 19.23}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "nano", "elapsed_ms": 8214, "prompt_tokens": 1205, "tokens_generated": 128, "throughput_tps": 15.58, "latency_ms_per_token": 64.17}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "nano", "elapsed_ms": 25704, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 39.83, "latency_ms_per_token": 25.10}
{"test": "tool_calling", "scenario_id": 1, "model": "nano", "elapsed_ms": 8111, "tokens_generated": 170, "throughput_tps": 20.95, "latency_ms_per_token": 47.71, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "nano", "elapsed_ms": 3497, "tokens_generated": 150, "throughput_tps": 42.89, "latency_ms_per_token": 23.31, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "nano", "elapsed_ms": 6068, "tokens_generated": 266, "throughput_tps": 43.83, "latency_ms_per_token": 22.81, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "nano", "elapsed_ms": 4098, "tokens_generated": 177, "throughput_tps": 43.19, "latency_ms_per_token": 23.15, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "nano", "elapsed_ms": 9742, "tokens_generated": 431, "throughput_tps": 44.24, "latency_ms_per_token": 22.60, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 6, "model": "nano", "elapsed_ms": 11813, "tokens_generated": 259, "throughput_tps": 21.92, "latency_ms_per_token": 45.61, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "nano", "elapsed_ms": 2476, "tokens_generated": 107, "throughput_tps": 43.21, "latency_ms_per_token": 23.14, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "nano", "elapsed_ms": 2426, "tokens_generated": 106, "throughput_tps": 43.69, "latency_ms_per_token": 22.88, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "nano", "elapsed_ms": 4510, "tokens_generated": 200, "throughput_tps": 44.34, "latency_ms_per_token": 22.55, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "nano", "elapsed_ms": 3934, "tokens_generated": 174, "throughput_tps": 44.22, "latency_ms_per_token": 22.60, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "nano", "elapsed_ms": 1548, "tokens_generated": 66, "throughput_tps": 42.63, "latency_ms_per_token": 23.45, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "nano", "elapsed_ms": 4512, "tokens_generated": 200, "throughput_tps": 44.32, "latency_ms_per_token": 22.56, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "nano", "elapsed_ms": 4493, "tokens_generated": 200, "throughput_tps": 44.51, "latency_ms_per_token": 22.46, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "nano", "elapsed_ms": 8942, "tokens_generated": 400, "throughput_tps": 44.73, "latency_ms_per_token": 22.35, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 2, "model": "nano", "elapsed_ms": 8974, "tokens_generated": 400, "throughput_tps": 44.57, "latency_ms_per_token": 22.43, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 3, "model": "nano", "elapsed_ms": 9013, "tokens_generated": 400, "throughput_tps": 44.38, "latency_ms_per_token": 22.53, "step_coverage": 0, "accuracy": 0}
{"test": "basic_prompt", "model": "nano", "elapsed_ms": 6117, "tokens_generated": 272, "prompt_tokens": 11, "throughput_tps": 44.46, "latency_ms_per_token": 22.48, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "nano", "elapsed_ms": 3586, "tokens_generated": 157, "throughput_tps": 43.78, "latency_ms_per_token": 22.84, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "nano", "elapsed_ms": 4931, "tokens_generated": 219, "throughput_tps": 44.41, "latency_ms_per_token": 22.51, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "nano", "elapsed_ms": 4187, "tokens_generated": 185, "throughput_tps": 44.18, "latency_ms_per_token": 22.63, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "nano", "elapsed_ms": 5654, "tokens_generated": 251, "throughput_tps": 44.39, "latency_ms_per_token": 22.52, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "nano", "elapsed_ms": 870, "tokens_generated": 36, "throughput_tps": 41.37, "latency_ms_per_token": 24.16, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "nano", "elapsed_ms": 2577, "tokens_generated": 112, "throughput_tps": 43.46, "latency_ms_per_token": 23.00, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "nano", "elapsed_ms": 1724, "tokens_generated": 74, "throughput_tps": 42.92, "latency_ms_per_token": 23.29, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "nano", "elapsed_ms": 2200, "tokens_generated": 95, "throughput_tps": 43.18, "latency_ms_per_token": 23.15, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "nano", "elapsed_ms": 2761, "tokens_generated": 119, "throughput_tps": 43.10, "latency_ms_per_token": 23.20}
{"test": "long_context", "question_id": 1, "model": "nano", "elapsed_ms": 2354, "tokens_generated": 100, "throughput_tps": 42.48, "latency_ms_per_token": 23.54, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "nano", "elapsed_ms": 2336, "tokens_generated": 100, "throughput_tps": 42.80, "latency_ms_per_token": 23.36, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "nano", "elapsed_ms": 2337, "tokens_generated": 100, "throughput_tps": 42.78, "latency_ms_per_token": 23.37, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "nano", "elapsed_ms": 2438, "prompt_tokens": 85, "tokens_generated": 105, "throughput_tps": 43.06, "latency_ms_per_token": 23.21}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "nano", "elapsed_ms": 10721, "prompt_tokens": 307, "tokens_generated": 478, "throughput_tps": 44.58, "latency_ms_per_token": 22.42}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "nano", "elapsed_ms": 1042, "prompt_tokens": 1205, "tokens_generated": 37, "throughput_tps": 35.50, "latency_ms_per_token": 28.16}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "nano", "elapsed_ms": 22885, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 44.74, "latency_ms_per_token": 22.34}
{"test": "tool_calling", "scenario_id": 1, "model": "nano", "elapsed_ms": 4213, "tokens_generated": 181, "throughput_tps": 42.96, "latency_ms_per_token": 23.27, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "nano", "elapsed_ms": 3459, "tokens_generated": 148, "throughput_tps": 42.78, "latency_ms_per_token": 23.37, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "nano", "elapsed_ms": 4975, "tokens_generated": 216, "throughput_tps": 43.41, "latency_ms_per_token": 23.03, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "nano", "elapsed_ms": 5944, "tokens_generated": 259, "throughput_tps": 43.57, "latency_ms_per_token": 22.94, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "nano", "elapsed_ms": 18583, "tokens_generated": 500, "throughput_tps": 26.90, "latency_ms_per_token": 37.16, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "nano", "elapsed_ms": 9930, "tokens_generated": 439, "throughput_tps": 44.20, "latency_ms_per_token": 22.61, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "nano", "elapsed_ms": 1982, "tokens_generated": 85, "throughput_tps": 42.88, "latency_ms_per_token": 23.31, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "nano", "elapsed_ms": 4493, "tokens_generated": 200, "throughput_tps": 44.51, "latency_ms_per_token": 22.46, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "nano", "elapsed_ms": 4505, "tokens_generated": 200, "throughput_tps": 44.39, "latency_ms_per_token": 22.52, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 4, "model": "nano", "elapsed_ms": 3353, "tokens_generated": 147, "throughput_tps": 43.84, "latency_ms_per_token": 22.80, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "nano", "elapsed_ms": 1040, "tokens_generated": 43, "throughput_tps": 41.34, "latency_ms_per_token": 24.18, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "nano", "elapsed_ms": 4510, "tokens_generated": 200, "throughput_tps": 44.34, "latency_ms_per_token": 22.55, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "nano", "elapsed_ms": 4523, "tokens_generated": 200, "throughput_tps": 44.21, "latency_ms_per_token": 22.61, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "nano", "elapsed_ms": 8994, "tokens_generated": 400, "throughput_tps": 44.47, "latency_ms_per_token": 22.48, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 2, "model": "nano", "elapsed_ms": 9030, "tokens_generated": 400, "throughput_tps": 44.29, "latency_ms_per_token": 22.57, "step_coverage": 0, "accuracy": 0}
{"test": "planning", "scenario_id": 3, "model": "nano", "elapsed_ms": 9034, "tokens_generated": 400, "throughput_tps": 44.27, "latency_ms_per_token": 22.58, "step_coverage": 0, "accuracy": 0}
```

---

Generated by model-benchmarking framework
