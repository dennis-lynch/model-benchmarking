# Benchmark Report

## Metadata
- Timestamp: 20260329_150739
- Model: Qwen-3-Next-80B (30GB)
- Endpoint: http://127.0.0.1:8000/v1
- Warmup Runs: 2
- Benchmark Runs: 3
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
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 8162, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 122.51, "latency_ms_per_token": 8.16, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 8080, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 123.76, "latency_ms_per_token": 8.08, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 8042, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 124.34, "latency_ms_per_token": 8.04, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 8062, "tokens_generated": 1000, "throughput_tps": 124.03, "latency_ms_per_token": 8.06, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 8058, "tokens_generated": 1000, "throughput_tps": 124.10, "latency_ms_per_token": 8.05, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 8062, "tokens_generated": 1000, "throughput_tps": 124.03, "latency_ms_per_token": 8.06, "accuracy": 0}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 8068, "tokens_generated": 1000, "throughput_tps": 123.94, "latency_ms_per_token": 8.06, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 8073, "tokens_generated": 1000, "throughput_tps": 123.86, "latency_ms_per_token": 8.07, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 8111, "tokens_generated": 1000, "throughput_tps": 123.28, "latency_ms_per_token": 8.11, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 8072, "tokens_generated": 1000, "throughput_tps": 123.88, "latency_ms_per_token": 8.07, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 8083, "tokens_generated": 1000, "throughput_tps": 123.71, "latency_ms_per_token": 8.08, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 1266, "tokens_generated": 150, "throughput_tps": 118.48, "latency_ms_per_token": 8.44}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 811, "tokens_generated": 100, "throughput_tps": 123.30, "latency_ms_per_token": 8.11, "accuracy": 0}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 807, "tokens_generated": 100, "throughput_tps": 123.91, "latency_ms_per_token": 8.07, "accuracy": 0}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 803, "tokens_generated": 100, "throughput_tps": 124.53, "latency_ms_per_token": 8.03, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 1028, "prompt_tokens": 83, "tokens_generated": 128, "throughput_tps": 124.51, "latency_ms_per_token": 8.03}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 4162, "prompt_tokens": 299, "tokens_generated": 512, "throughput_tps": 123.01, "latency_ms_per_token": 8.12}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1110, "prompt_tokens": 1172, "tokens_generated": 128, "throughput_tps": 115.31, "latency_ms_per_token": 8.67}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 8320, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 123.07, "latency_ms_per_token": 8.12}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 5, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 7, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 8, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 8, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1595, "tokens_generated": 200, "throughput_tps": 125.39, "latency_ms_per_token": 7.97, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1589, "tokens_generated": 200, "throughput_tps": 125.86, "latency_ms_per_token": 7.94, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1585, "tokens_generated": 200, "throughput_tps": 126.18, "latency_ms_per_token": 7.92, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1598, "tokens_generated": 200, "throughput_tps": 125.15, "latency_ms_per_token": 7.99, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 1587, "tokens_generated": 200, "throughput_tps": 126.02, "latency_ms_per_token": 7.93, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1592, "tokens_generated": 200, "throughput_tps": 125.62, "latency_ms_per_token": 7.96, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1590, "tokens_generated": 200, "throughput_tps": 125.78, "latency_ms_per_token": 7.95, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 3110, "tokens_generated": 389, "throughput_tps": 125.08, "latency_ms_per_token": 7.99, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 3204, "tokens_generated": 400, "throughput_tps": 124.84, "latency_ms_per_token": 8.01, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 2809, "tokens_generated": 351, "throughput_tps": 124.95, "latency_ms_per_token": 8.00, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 8081, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 123.74, "latency_ms_per_token": 8.08, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 8115, "tokens_generated": 1000, "throughput_tps": 123.22, "latency_ms_per_token": 8.11, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 8100, "tokens_generated": 1000, "throughput_tps": 123.45, "latency_ms_per_token": 8.10, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 8107, "tokens_generated": 1000, "throughput_tps": 123.35, "latency_ms_per_token": 8.10, "accuracy": 0}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 8106, "tokens_generated": 1000, "throughput_tps": 123.36, "latency_ms_per_token": 8.10, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 8111, "tokens_generated": 1000, "throughput_tps": 123.28, "latency_ms_per_token": 8.11, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 8110, "tokens_generated": 1000, "throughput_tps": 123.30, "latency_ms_per_token": 8.11, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 8111, "tokens_generated": 1000, "throughput_tps": 123.28, "latency_ms_per_token": 8.11, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 8112, "tokens_generated": 1000, "throughput_tps": 123.27, "latency_ms_per_token": 8.11, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 1250, "tokens_generated": 150, "throughput_tps": 120.00, "latency_ms_per_token": 8.33}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 812, "tokens_generated": 100, "throughput_tps": 123.15, "latency_ms_per_token": 8.12, "accuracy": 0}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 811, "tokens_generated": 100, "throughput_tps": 123.30, "latency_ms_per_token": 8.11, "accuracy": 0}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 809, "tokens_generated": 100, "throughput_tps": 123.60, "latency_ms_per_token": 8.09, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 1023, "prompt_tokens": 83, "tokens_generated": 128, "throughput_tps": 125.12, "latency_ms_per_token": 7.99}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 4159, "prompt_tokens": 299, "tokens_generated": 512, "throughput_tps": 123.10, "latency_ms_per_token": 8.12}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1094, "prompt_tokens": 1172, "tokens_generated": 128, "throughput_tps": 117.00, "latency_ms_per_token": 8.54}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 8327, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 122.97, "latency_ms_per_token": 8.13}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 7, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 7, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 5, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 7, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 8, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1592, "tokens_generated": 200, "throughput_tps": 125.62, "latency_ms_per_token": 7.96, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1594, "tokens_generated": 200, "throughput_tps": 125.47, "latency_ms_per_token": 7.97, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1594, "tokens_generated": 200, "throughput_tps": 125.47, "latency_ms_per_token": 7.97, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1589, "tokens_generated": 200, "throughput_tps": 125.86, "latency_ms_per_token": 7.94, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 1597, "tokens_generated": 200, "throughput_tps": 125.23, "latency_ms_per_token": 7.98, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1591, "tokens_generated": 200, "throughput_tps": 125.70, "latency_ms_per_token": 7.95, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1589, "tokens_generated": 200, "throughput_tps": 125.86, "latency_ms_per_token": 7.94, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 2423, "tokens_generated": 302, "throughput_tps": 124.63, "latency_ms_per_token": 8.02, "step_coverage": .50, "accuracy": 0}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 3204, "tokens_generated": 400, "throughput_tps": 124.84, "latency_ms_per_token": 8.01, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 2679, "tokens_generated": 335, "throughput_tps": 125.04, "latency_ms_per_token": 7.99, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "qwen", "elapsed_ms": 8089, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 123.62, "latency_ms_per_token": 8.08, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "qwen", "elapsed_ms": 8110, "tokens_generated": 1000, "throughput_tps": 123.30, "latency_ms_per_token": 8.11, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "qwen", "elapsed_ms": 8109, "tokens_generated": 1000, "throughput_tps": 123.31, "latency_ms_per_token": 8.10, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "qwen", "elapsed_ms": 8116, "tokens_generated": 1000, "throughput_tps": 123.21, "latency_ms_per_token": 8.11, "accuracy": 0}
{"test": "reasoning", "question_id": 4, "model": "qwen", "elapsed_ms": 8105, "tokens_generated": 1000, "throughput_tps": 123.38, "latency_ms_per_token": 8.10, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "qwen", "elapsed_ms": 8126, "tokens_generated": 1000, "throughput_tps": 123.06, "latency_ms_per_token": 8.12, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "qwen", "elapsed_ms": 8110, "tokens_generated": 1000, "throughput_tps": 123.30, "latency_ms_per_token": 8.11, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "qwen", "elapsed_ms": 8115, "tokens_generated": 1000, "throughput_tps": 123.22, "latency_ms_per_token": 8.11, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "qwen", "elapsed_ms": 8125, "tokens_generated": 1000, "throughput_tps": 123.07, "latency_ms_per_token": 8.12, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "qwen", "elapsed_ms": 1254, "tokens_generated": 150, "throughput_tps": 119.61, "latency_ms_per_token": 8.36}
{"test": "long_context", "question_id": 1, "model": "qwen", "elapsed_ms": 814, "tokens_generated": 100, "throughput_tps": 122.85, "latency_ms_per_token": 8.14, "accuracy": 0}
{"test": "long_context", "question_id": 2, "model": "qwen", "elapsed_ms": 809, "tokens_generated": 100, "throughput_tps": 123.60, "latency_ms_per_token": 8.09, "accuracy": 0}
{"test": "long_context", "question_id": 3, "model": "qwen", "elapsed_ms": 808, "tokens_generated": 100, "throughput_tps": 123.76, "latency_ms_per_token": 8.08, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "qwen", "elapsed_ms": 1028, "prompt_tokens": 83, "tokens_generated": 128, "throughput_tps": 124.51, "latency_ms_per_token": 8.03}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "qwen", "elapsed_ms": 4165, "prompt_tokens": 299, "tokens_generated": 512, "throughput_tps": 122.92, "latency_ms_per_token": 8.13}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "qwen", "elapsed_ms": 1097, "prompt_tokens": 1172, "tokens_generated": 128, "throughput_tps": 116.68, "latency_ms_per_token": 8.57}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "qwen", "elapsed_ms": 8334, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 122.87, "latency_ms_per_token": 8.13}
{"test": "tool_calling", "scenario_id": 1, "model": "qwen", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 2, "model": "qwen", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 3, "model": "qwen", "elapsed_ms": 8, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 4, "model": "qwen", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "qwen", "elapsed_ms": 6, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 6, "model": "qwen", "elapsed_ms": 9, "tokens_generated": 0, "throughput_tps": 0, "latency_ms_per_token": , "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 1, "model": "qwen", "elapsed_ms": 1595, "tokens_generated": 200, "throughput_tps": 125.39, "latency_ms_per_token": 7.97, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "qwen", "elapsed_ms": 1597, "tokens_generated": 200, "throughput_tps": 125.23, "latency_ms_per_token": 7.98, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "qwen", "elapsed_ms": 1590, "tokens_generated": 200, "throughput_tps": 125.78, "latency_ms_per_token": 7.95, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "qwen", "elapsed_ms": 1598, "tokens_generated": 200, "throughput_tps": 125.15, "latency_ms_per_token": 7.99, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "qwen", "elapsed_ms": 1593, "tokens_generated": 200, "throughput_tps": 125.54, "latency_ms_per_token": 7.96, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 6, "model": "qwen", "elapsed_ms": 1590, "tokens_generated": 200, "throughput_tps": 125.78, "latency_ms_per_token": 7.95, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "qwen", "elapsed_ms": 1594, "tokens_generated": 200, "throughput_tps": 125.47, "latency_ms_per_token": 7.97, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "qwen", "elapsed_ms": 2419, "tokens_generated": 302, "throughput_tps": 124.84, "latency_ms_per_token": 8.00, "step_coverage": .50, "accuracy": 0}
{"test": "planning", "scenario_id": 2, "model": "qwen", "elapsed_ms": 3210, "tokens_generated": 400, "throughput_tps": 124.61, "latency_ms_per_token": 8.02, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "qwen", "elapsed_ms": 2681, "tokens_generated": 335, "throughput_tps": 124.95, "latency_ms_per_token": 8.00, "step_coverage": .66, "accuracy": 0}
```

---

Generated by model-benchmarking framework
