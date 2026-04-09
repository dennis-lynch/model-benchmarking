# Benchmark Report

## Metadata
- Timestamp: 20260408_093418
- Model: Gemma-4-26B-MoE (15GB)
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
{"test": "memory_baseline", "model": "gemma-4-26b-moe", "model_alias": "gemma-26b", "vllm_cache_usage_pct": null, "model_memory_gb": 15}
{"test": "basic_prompt", "model": "gemma-4-26b-moe", "elapsed_ms": 19105, "tokens_generated": 1000, "prompt_tokens": 10, "throughput_tps": 52.34, "latency_ms_per_token": 19.10, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "gemma-4-26b-moe", "elapsed_ms": 19157, "tokens_generated": 1000, "prompt_tokens": 10, "throughput_tps": 52.20, "latency_ms_per_token": 19.15, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "gemma-4-26b-moe", "elapsed_ms": 19249, "tokens_generated": 1000, "prompt_tokens": 10, "throughput_tps": 51.95, "latency_ms_per_token": 19.24, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 19355, "tokens_generated": 1000, "throughput_tps": 51.66, "latency_ms_per_token": 19.35, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 61, "tokens_generated": 1, "throughput_tps": 16.39, "latency_ms_per_token": 61.00, "accuracy": 0}
{"test": "reasoning", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 19363, "tokens_generated": 1000, "throughput_tps": 51.64, "latency_ms_per_token": 19.36, "accuracy": 0}
{"test": "reasoning", "question_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 19315, "tokens_generated": 1000, "throughput_tps": 51.77, "latency_ms_per_token": 19.31, "accuracy": 0}
{"test": "reasoning", "question_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 19361, "tokens_generated": 1000, "throughput_tps": 51.65, "latency_ms_per_token": 19.36, "accuracy": 0}
{"test": "code_generation", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 19381, "tokens_generated": 1000, "throughput_tps": 51.59, "latency_ms_per_token": 19.38, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 19421, "tokens_generated": 1000, "throughput_tps": 51.49, "latency_ms_per_token": 19.42, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 19365, "tokens_generated": 1000, "throughput_tps": 51.63, "latency_ms_per_token": 19.36, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "gemma-4-26b-moe", "elapsed_ms": 3010, "tokens_generated": 150, "throughput_tps": 49.83, "latency_ms_per_token": 20.06}
{"test": "long_context", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 1977, "tokens_generated": 100, "throughput_tps": 50.58, "latency_ms_per_token": 19.77, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 1957, "tokens_generated": 100, "throughput_tps": 51.09, "latency_ms_per_token": 19.57, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 1965, "tokens_generated": 100, "throughput_tps": 50.89, "latency_ms_per_token": 19.65, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "gemma-4-26b-moe", "elapsed_ms": 2480, "prompt_tokens": 83, "tokens_generated": 128, "throughput_tps": 51.61, "latency_ms_per_token": 19.37}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "gemma-4-26b-moe", "elapsed_ms": 9978, "prompt_tokens": 299, "tokens_generated": 512, "throughput_tps": 51.31, "latency_ms_per_token": 19.48}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "gemma-4-26b-moe", "elapsed_ms": 2678, "prompt_tokens": 1172, "tokens_generated": 128, "throughput_tps": 47.79, "latency_ms_per_token": 20.92}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "gemma-4-26b-moe", "elapsed_ms": 19894, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 51.47, "latency_ms_per_token": 19.42}
{"test": "tool_calling", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 736, "tokens_generated": 33, "throughput_tps": 44.83, "latency_ms_per_token": 22.30, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 330, "tokens_generated": 15, "throughput_tps": 45.45, "latency_ms_per_token": 22.00, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 683, "tokens_generated": 33, "throughput_tps": 48.31, "latency_ms_per_token": 20.69, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 190, "tokens_generated": 8, "throughput_tps": 42.10, "latency_ms_per_token": 23.75, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 364, "tokens_generated": 17, "throughput_tps": 46.70, "latency_ms_per_token": 21.41, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 6, "model": "gemma-4-26b-moe", "elapsed_ms": 722, "tokens_generated": 35, "throughput_tps": 48.47, "latency_ms_per_token": 20.62, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 3854, "tokens_generated": 200, "throughput_tps": 51.89, "latency_ms_per_token": 19.27, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 3854, "tokens_generated": 200, "throughput_tps": 51.89, "latency_ms_per_token": 19.27, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 3844, "tokens_generated": 200, "throughput_tps": 52.02, "latency_ms_per_token": 19.22, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 3858, "tokens_generated": 200, "throughput_tps": 51.84, "latency_ms_per_token": 19.29, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 3843, "tokens_generated": 200, "throughput_tps": 52.04, "latency_ms_per_token": 19.21, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 6, "model": "gemma-4-26b-moe", "elapsed_ms": 3845, "tokens_generated": 200, "throughput_tps": 52.01, "latency_ms_per_token": 19.22, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "gemma-4-26b-moe", "elapsed_ms": 3856, "tokens_generated": 200, "throughput_tps": 51.86, "latency_ms_per_token": 19.28, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 1017, "tokens_generated": 50, "throughput_tps": 49.16, "latency_ms_per_token": 20.34, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 1151, "tokens_generated": 58, "throughput_tps": 50.39, "latency_ms_per_token": 19.84, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 1326, "tokens_generated": 67, "throughput_tps": 50.52, "latency_ms_per_token": 19.79, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "gemma-4-26b-moe", "elapsed_ms": 19296, "tokens_generated": 1000, "prompt_tokens": 10, "throughput_tps": 51.82, "latency_ms_per_token": 19.29, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 19359, "tokens_generated": 1000, "throughput_tps": 51.65, "latency_ms_per_token": 19.35, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 59, "tokens_generated": 1, "throughput_tps": 16.94, "latency_ms_per_token": 59.00, "accuracy": 0}
{"test": "reasoning", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 19370, "tokens_generated": 1000, "throughput_tps": 51.62, "latency_ms_per_token": 19.37, "accuracy": 0}
{"test": "reasoning", "question_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 19395, "tokens_generated": 1000, "throughput_tps": 51.55, "latency_ms_per_token": 19.39, "accuracy": 0}
{"test": "reasoning", "question_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 19425, "tokens_generated": 1000, "throughput_tps": 51.48, "latency_ms_per_token": 19.42, "accuracy": 0}
{"test": "code_generation", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 19424, "tokens_generated": 1000, "throughput_tps": 51.48, "latency_ms_per_token": 19.42, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 19434, "tokens_generated": 1000, "throughput_tps": 51.45, "latency_ms_per_token": 19.43, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 19469, "tokens_generated": 1000, "throughput_tps": 51.36, "latency_ms_per_token": 19.46, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "gemma-4-26b-moe", "elapsed_ms": 2970, "tokens_generated": 150, "throughput_tps": 50.50, "latency_ms_per_token": 19.80}
{"test": "long_context", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 1956, "tokens_generated": 100, "throughput_tps": 51.12, "latency_ms_per_token": 19.56, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 1959, "tokens_generated": 100, "throughput_tps": 51.04, "latency_ms_per_token": 19.59, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 1969, "tokens_generated": 100, "throughput_tps": 50.78, "latency_ms_per_token": 19.69, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "gemma-4-26b-moe", "elapsed_ms": 2485, "prompt_tokens": 83, "tokens_generated": 128, "throughput_tps": 51.50, "latency_ms_per_token": 19.41}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "gemma-4-26b-moe", "elapsed_ms": 9971, "prompt_tokens": 299, "tokens_generated": 512, "throughput_tps": 51.34, "latency_ms_per_token": 19.47}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "gemma-4-26b-moe", "elapsed_ms": 2543, "prompt_tokens": 1172, "tokens_generated": 128, "throughput_tps": 50.33, "latency_ms_per_token": 19.86}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "gemma-4-26b-moe", "elapsed_ms": 19969, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 51.27, "latency_ms_per_token": 19.50}
{"test": "tool_calling", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 679, "tokens_generated": 33, "throughput_tps": 48.60, "latency_ms_per_token": 20.57, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 327, "tokens_generated": 15, "throughput_tps": 45.87, "latency_ms_per_token": 21.80, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 684, "tokens_generated": 33, "throughput_tps": 48.24, "latency_ms_per_token": 20.72, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 192, "tokens_generated": 8, "throughput_tps": 41.66, "latency_ms_per_token": 24.00, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 370, "tokens_generated": 17, "throughput_tps": 45.94, "latency_ms_per_token": 21.76, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 6, "model": "gemma-4-26b-moe", "elapsed_ms": 736, "tokens_generated": 36, "throughput_tps": 48.91, "latency_ms_per_token": 20.44, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 3839, "tokens_generated": 200, "throughput_tps": 52.09, "latency_ms_per_token": 19.19, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 3864, "tokens_generated": 200, "throughput_tps": 51.75, "latency_ms_per_token": 19.32, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 3855, "tokens_generated": 200, "throughput_tps": 51.88, "latency_ms_per_token": 19.27, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 3853, "tokens_generated": 200, "throughput_tps": 51.90, "latency_ms_per_token": 19.26, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 3857, "tokens_generated": 200, "throughput_tps": 51.85, "latency_ms_per_token": 19.28, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 6, "model": "gemma-4-26b-moe", "elapsed_ms": 3856, "tokens_generated": 200, "throughput_tps": 51.86, "latency_ms_per_token": 19.28, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "gemma-4-26b-moe", "elapsed_ms": 3865, "tokens_generated": 200, "throughput_tps": 51.74, "latency_ms_per_token": 19.32, "accuracy": 0}
{"test": "planning", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 993, "tokens_generated": 50, "throughput_tps": 50.35, "latency_ms_per_token": 19.86, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 1154, "tokens_generated": 58, "throughput_tps": 50.25, "latency_ms_per_token": 19.89, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 1324, "tokens_generated": 67, "throughput_tps": 50.60, "latency_ms_per_token": 19.76, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "gemma-4-26b-moe", "elapsed_ms": 19328, "tokens_generated": 1000, "prompt_tokens": 10, "throughput_tps": 51.73, "latency_ms_per_token": 19.32, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 19377, "tokens_generated": 1000, "throughput_tps": 51.60, "latency_ms_per_token": 19.37, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 61, "tokens_generated": 1, "throughput_tps": 16.39, "latency_ms_per_token": 61.00, "accuracy": 0}
{"test": "reasoning", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 19376, "tokens_generated": 1000, "throughput_tps": 51.61, "latency_ms_per_token": 19.37, "accuracy": 0}
{"test": "reasoning", "question_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 19383, "tokens_generated": 1000, "throughput_tps": 51.59, "latency_ms_per_token": 19.38, "accuracy": 0}
{"test": "reasoning", "question_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 19399, "tokens_generated": 1000, "throughput_tps": 51.54, "latency_ms_per_token": 19.39, "accuracy": 0}
{"test": "code_generation", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 19411, "tokens_generated": 1000, "throughput_tps": 51.51, "latency_ms_per_token": 19.41, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 19410, "tokens_generated": 1000, "throughput_tps": 51.51, "latency_ms_per_token": 19.41, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 19429, "tokens_generated": 1000, "throughput_tps": 51.46, "latency_ms_per_token": 19.42, "has_valid_syntax": 0, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "gemma-4-26b-moe", "elapsed_ms": 2963, "tokens_generated": 150, "throughput_tps": 50.62, "latency_ms_per_token": 19.75}
{"test": "long_context", "question_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 1956, "tokens_generated": 100, "throughput_tps": 51.12, "latency_ms_per_token": 19.56, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 1962, "tokens_generated": 100, "throughput_tps": 50.96, "latency_ms_per_token": 19.62, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 1957, "tokens_generated": 100, "throughput_tps": 51.09, "latency_ms_per_token": 19.57, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "gemma-4-26b-moe", "elapsed_ms": 2478, "prompt_tokens": 83, "tokens_generated": 128, "throughput_tps": 51.65, "latency_ms_per_token": 19.35}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "gemma-4-26b-moe", "elapsed_ms": 9953, "prompt_tokens": 299, "tokens_generated": 512, "throughput_tps": 51.44, "latency_ms_per_token": 19.43}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "gemma-4-26b-moe", "elapsed_ms": 2546, "prompt_tokens": 1172, "tokens_generated": 128, "throughput_tps": 50.27, "latency_ms_per_token": 19.89}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "gemma-4-26b-moe", "elapsed_ms": 19926, "prompt_tokens": 85, "tokens_generated": 1024, "throughput_tps": 51.39, "latency_ms_per_token": 19.45}
{"test": "tool_calling", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 674, "tokens_generated": 33, "throughput_tps": 48.96, "latency_ms_per_token": 20.42, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 334, "tokens_generated": 15, "throughput_tps": 44.91, "latency_ms_per_token": 22.26, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 682, "tokens_generated": 33, "throughput_tps": 48.38, "latency_ms_per_token": 20.66, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 195, "tokens_generated": 8, "throughput_tps": 41.02, "latency_ms_per_token": 24.37, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 367, "tokens_generated": 17, "throughput_tps": 46.32, "latency_ms_per_token": 21.58, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 6, "model": "gemma-4-26b-moe", "elapsed_ms": 721, "tokens_generated": 35, "throughput_tps": 48.54, "latency_ms_per_token": 20.60, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 3841, "tokens_generated": 200, "throughput_tps": 52.06, "latency_ms_per_token": 19.20, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 3838, "tokens_generated": 200, "throughput_tps": 52.11, "latency_ms_per_token": 19.19, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 3840, "tokens_generated": 200, "throughput_tps": 52.08, "latency_ms_per_token": 19.20, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 4, "model": "gemma-4-26b-moe", "elapsed_ms": 3843, "tokens_generated": 200, "throughput_tps": 52.04, "latency_ms_per_token": 19.21, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "gemma-4-26b-moe", "elapsed_ms": 3849, "tokens_generated": 200, "throughput_tps": 51.96, "latency_ms_per_token": 19.24, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 6, "model": "gemma-4-26b-moe", "elapsed_ms": 3842, "tokens_generated": 200, "throughput_tps": 52.05, "latency_ms_per_token": 19.21, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 7, "model": "gemma-4-26b-moe", "elapsed_ms": 3853, "tokens_generated": 200, "throughput_tps": 51.90, "latency_ms_per_token": 19.26, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "gemma-4-26b-moe", "elapsed_ms": 992, "tokens_generated": 50, "throughput_tps": 50.40, "latency_ms_per_token": 19.84, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "gemma-4-26b-moe", "elapsed_ms": 1150, "tokens_generated": 58, "throughput_tps": 50.43, "latency_ms_per_token": 19.82, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "gemma-4-26b-moe", "elapsed_ms": 1324, "tokens_generated": 67, "throughput_tps": 50.60, "latency_ms_per_token": 19.76, "step_coverage": .66, "accuracy": 0}
```

---

Generated by model-benchmarking framework
