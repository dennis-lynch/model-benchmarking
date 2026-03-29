# Benchmark Report

## Metadata
- Timestamp: 20260329_090204
- Model: Nemotron-3-Super-120B (60GB)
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
{"test": "memory_baseline", "model": "super", "vllm_cache_usage_pct": null, "model_memory_gb": 60}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 78631, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 12.71, "latency_ms_per_token": 78.63, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 63019, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 15.86, "latency_ms_per_token": 63.01, "vllm_cache_usage_pct": null}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 63061, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 15.85, "latency_ms_per_token": 63.06, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "super", "elapsed_ms": 63248, "tokens_generated": 1000, "throughput_tps": 15.81, "latency_ms_per_token": 63.24, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "super", "elapsed_ms": 63323, "tokens_generated": 1000, "throughput_tps": 15.79, "latency_ms_per_token": 63.32, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "super", "elapsed_ms": 63346, "tokens_generated": 1000, "throughput_tps": 15.78, "latency_ms_per_token": 63.34, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "super", "elapsed_ms": 63338, "tokens_generated": 1000, "throughput_tps": 15.78, "latency_ms_per_token": 63.33, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "super", "elapsed_ms": 63383, "tokens_generated": 1000, "throughput_tps": 15.77, "latency_ms_per_token": 63.38, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "super", "elapsed_ms": 10163, "tokens_generated": 158, "throughput_tps": 15.54, "latency_ms_per_token": 64.32, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "super", "elapsed_ms": 5285, "tokens_generated": 81, "throughput_tps": 15.32, "latency_ms_per_token": 65.24, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "super", "elapsed_ms": 24562, "tokens_generated": 385, "throughput_tps": 15.67, "latency_ms_per_token": 63.79, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "super", "elapsed_ms": 7999, "tokens_generated": 121, "throughput_tps": 15.12, "latency_ms_per_token": 66.10}
{"test": "long_context", "question_id": 1, "model": "super", "elapsed_ms": 3679, "tokens_generated": 50, "throughput_tps": 13.59, "latency_ms_per_token": 73.58, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "super", "elapsed_ms": 6611, "tokens_generated": 100, "throughput_tps": 15.12, "latency_ms_per_token": 66.11, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "super", "elapsed_ms": 4458, "tokens_generated": 66, "throughput_tps": 14.80, "latency_ms_per_token": 67.54, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "super", "elapsed_ms": 8331, "prompt_tokens": 85, "tokens_generated": 128, "throughput_tps": 15.36, "latency_ms_per_token": 65.08}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "super", "elapsed_ms": 32735, "prompt_tokens": 307, "tokens_generated": 512, "throughput_tps": 15.64, "latency_ms_per_token": 63.93}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "super", "elapsed_ms": 8802, "prompt_tokens": 1205, "tokens_generated": 128, "throughput_tps": 14.54, "latency_ms_per_token": 68.76}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "super", "elapsed_ms": 65072, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 15.73, "latency_ms_per_token": 63.54}
{"test": "tool_calling", "scenario_id": 1, "model": "super", "elapsed_ms": 5688, "tokens_generated": 80, "throughput_tps": 14.06, "latency_ms_per_token": 71.10, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "super", "elapsed_ms": 4161, "tokens_generated": 58, "throughput_tps": 13.93, "latency_ms_per_token": 71.74, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "super", "elapsed_ms": 8719, "tokens_generated": 130, "throughput_tps": 14.90, "latency_ms_per_token": 67.06, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "super", "elapsed_ms": 17207, "tokens_generated": 264, "throughput_tps": 15.34, "latency_ms_per_token": 65.17, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 5, "model": "super", "elapsed_ms": 6344, "tokens_generated": 92, "throughput_tps": 14.50, "latency_ms_per_token": 68.95, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 6, "model": "super", "elapsed_ms": 13796, "tokens_generated": 210, "throughput_tps": 15.22, "latency_ms_per_token": 65.69, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 1, "model": "super", "elapsed_ms": 12856, "tokens_generated": 200, "throughput_tps": 15.55, "latency_ms_per_token": 64.28, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "super", "elapsed_ms": 12780, "tokens_generated": 200, "throughput_tps": 15.64, "latency_ms_per_token": 63.90, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "super", "elapsed_ms": 12780, "tokens_generated": 200, "throughput_tps": 15.64, "latency_ms_per_token": 63.90, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "super", "elapsed_ms": 10594, "tokens_generated": 165, "throughput_tps": 15.57, "latency_ms_per_token": 64.20, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "super", "elapsed_ms": 12801, "tokens_generated": 200, "throughput_tps": 15.62, "latency_ms_per_token": 64.00, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "super", "elapsed_ms": 1898, "tokens_generated": 28, "throughput_tps": 14.75, "latency_ms_per_token": 67.78, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 7, "model": "super", "elapsed_ms": 12807, "tokens_generated": 200, "throughput_tps": 15.61, "latency_ms_per_token": 64.03, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "super", "elapsed_ms": 24495, "tokens_generated": 382, "throughput_tps": 15.59, "latency_ms_per_token": 64.12, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "super", "elapsed_ms": 16744, "tokens_generated": 260, "throughput_tps": 15.52, "latency_ms_per_token": 64.40, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "super", "elapsed_ms": 23375, "tokens_generated": 364, "throughput_tps": 15.57, "latency_ms_per_token": 64.21, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 63456, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 15.75, "latency_ms_per_token": 63.45, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "super", "elapsed_ms": 63846, "tokens_generated": 1000, "throughput_tps": 15.66, "latency_ms_per_token": 63.84, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "super", "elapsed_ms": 63975, "tokens_generated": 1000, "throughput_tps": 15.63, "latency_ms_per_token": 63.97, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "super", "elapsed_ms": 63984, "tokens_generated": 1000, "throughput_tps": 15.62, "latency_ms_per_token": 63.98, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "super", "elapsed_ms": 64514, "tokens_generated": 1000, "throughput_tps": 15.50, "latency_ms_per_token": 64.51, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "super", "elapsed_ms": 64451, "tokens_generated": 1000, "throughput_tps": 15.51, "latency_ms_per_token": 64.45, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "super", "elapsed_ms": 10322, "tokens_generated": 158, "throughput_tps": 15.30, "latency_ms_per_token": 65.32, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "super", "elapsed_ms": 5282, "tokens_generated": 81, "throughput_tps": 15.33, "latency_ms_per_token": 65.20, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "super", "elapsed_ms": 24590, "tokens_generated": 385, "throughput_tps": 15.65, "latency_ms_per_token": 63.87, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "super", "elapsed_ms": 7303, "tokens_generated": 111, "throughput_tps": 15.19, "latency_ms_per_token": 65.79}
{"test": "long_context", "question_id": 1, "model": "super", "elapsed_ms": 6598, "tokens_generated": 100, "throughput_tps": 15.15, "latency_ms_per_token": 65.98, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "super", "elapsed_ms": 2475, "tokens_generated": 35, "throughput_tps": 14.14, "latency_ms_per_token": 70.71, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "super", "elapsed_ms": 4469, "tokens_generated": 66, "throughput_tps": 14.76, "latency_ms_per_token": 67.71, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "super", "elapsed_ms": 8329, "prompt_tokens": 85, "tokens_generated": 128, "throughput_tps": 15.36, "latency_ms_per_token": 65.07}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "super", "elapsed_ms": 32824, "prompt_tokens": 307, "tokens_generated": 512, "throughput_tps": 15.59, "latency_ms_per_token": 64.10}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "super", "elapsed_ms": 8818, "prompt_tokens": 1205, "tokens_generated": 128, "throughput_tps": 14.51, "latency_ms_per_token": 68.89}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "super", "elapsed_ms": 65217, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 15.70, "latency_ms_per_token": 63.68}
{"test": "tool_calling", "scenario_id": 1, "model": "super", "elapsed_ms": 5555, "tokens_generated": 80, "throughput_tps": 14.40, "latency_ms_per_token": 69.43, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "super", "elapsed_ms": 4175, "tokens_generated": 58, "throughput_tps": 13.89, "latency_ms_per_token": 71.98, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "super", "elapsed_ms": 10028, "tokens_generated": 150, "throughput_tps": 14.95, "latency_ms_per_token": 66.85, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "super", "elapsed_ms": 18065, "tokens_generated": 277, "throughput_tps": 15.33, "latency_ms_per_token": 65.21, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 5, "model": "super", "elapsed_ms": 6330, "tokens_generated": 92, "throughput_tps": 14.53, "latency_ms_per_token": 68.80, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 6, "model": "super", "elapsed_ms": 25329, "tokens_generated": 391, "throughput_tps": 15.43, "latency_ms_per_token": 64.78, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 1, "model": "super", "elapsed_ms": 12296, "tokens_generated": 191, "throughput_tps": 15.53, "latency_ms_per_token": 64.37, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "super", "elapsed_ms": 12809, "tokens_generated": 200, "throughput_tps": 15.61, "latency_ms_per_token": 64.04, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "super", "elapsed_ms": 12803, "tokens_generated": 200, "throughput_tps": 15.62, "latency_ms_per_token": 64.01, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "super", "elapsed_ms": 10596, "tokens_generated": 165, "throughput_tps": 15.57, "latency_ms_per_token": 64.21, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 5, "model": "super", "elapsed_ms": 12811, "tokens_generated": 200, "throughput_tps": 15.61, "latency_ms_per_token": 64.05, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "super", "elapsed_ms": 1888, "tokens_generated": 28, "throughput_tps": 14.83, "latency_ms_per_token": 67.42, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 7, "model": "super", "elapsed_ms": 12810, "tokens_generated": 200, "throughput_tps": 15.61, "latency_ms_per_token": 64.05, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "super", "elapsed_ms": 14920, "tokens_generated": 231, "throughput_tps": 15.48, "latency_ms_per_token": 64.58, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "super", "elapsed_ms": 19438, "tokens_generated": 302, "throughput_tps": 15.53, "latency_ms_per_token": 64.36, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "super", "elapsed_ms": 25666, "tokens_generated": 400, "throughput_tps": 15.58, "latency_ms_per_token": 64.16, "step_coverage": .66, "accuracy": 0}
{"test": "basic_prompt", "model": "super", "elapsed_ms": 63623, "tokens_generated": 1000, "prompt_tokens": 11, "throughput_tps": 15.71, "latency_ms_per_token": 63.62, "vllm_cache_usage_pct": null}
{"test": "reasoning", "question_id": 1, "model": "super", "elapsed_ms": 63859, "tokens_generated": 1000, "throughput_tps": 15.65, "latency_ms_per_token": 63.85, "accuracy": 0}
{"test": "reasoning", "question_id": 2, "model": "super", "elapsed_ms": 63953, "tokens_generated": 1000, "throughput_tps": 15.63, "latency_ms_per_token": 63.95, "accuracy": 1}
{"test": "reasoning", "question_id": 3, "model": "super", "elapsed_ms": 63644, "tokens_generated": 1000, "throughput_tps": 15.71, "latency_ms_per_token": 63.64, "accuracy": 1}
{"test": "reasoning", "question_id": 4, "model": "super", "elapsed_ms": 63613, "tokens_generated": 1000, "throughput_tps": 15.72, "latency_ms_per_token": 63.61, "accuracy": 1}
{"test": "reasoning", "question_id": 5, "model": "super", "elapsed_ms": 64235, "tokens_generated": 1000, "throughput_tps": 15.56, "latency_ms_per_token": 64.23, "accuracy": 1}
{"test": "code_generation", "question_id": 1, "model": "super", "elapsed_ms": 10310, "tokens_generated": 158, "throughput_tps": 15.32, "latency_ms_per_token": 65.25, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 2, "model": "super", "elapsed_ms": 5368, "tokens_generated": 81, "throughput_tps": 15.08, "latency_ms_per_token": 66.27, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "code_generation", "question_id": 3, "model": "super", "elapsed_ms": 25071, "tokens_generated": 385, "throughput_tps": 15.35, "latency_ms_per_token": 65.11, "has_valid_syntax": 1, "code_passes_tests": 0, "accuracy": 0}
{"test": "summarization", "model": "super", "elapsed_ms": 7423, "tokens_generated": 110, "throughput_tps": 14.81, "latency_ms_per_token": 67.48}
{"test": "long_context", "question_id": 1, "model": "super", "elapsed_ms": 3511, "tokens_generated": 50, "throughput_tps": 14.24, "latency_ms_per_token": 70.22, "accuracy": 1}
{"test": "long_context", "question_id": 2, "model": "super", "elapsed_ms": 2316, "tokens_generated": 32, "throughput_tps": 13.81, "latency_ms_per_token": 72.37, "accuracy": 1}
{"test": "long_context", "question_id": 3, "model": "super", "elapsed_ms": 4502, "tokens_generated": 66, "throughput_tps": 14.66, "latency_ms_per_token": 68.21, "accuracy": 1}
{"test": "pareto", "workload": "short", "target_isl": 128, "target_osl": 128, "model": "super", "elapsed_ms": 8330, "prompt_tokens": 85, "tokens_generated": 128, "throughput_tps": 15.36, "latency_ms_per_token": 65.07}
{"test": "pareto", "workload": "balanced", "target_isl": 512, "target_osl": 512, "model": "super", "elapsed_ms": 32854, "prompt_tokens": 307, "tokens_generated": 512, "throughput_tps": 15.58, "latency_ms_per_token": 64.16}
{"test": "pareto", "workload": "prefill_heavy", "target_isl": 2048, "target_osl": 128, "model": "super", "elapsed_ms": 8823, "prompt_tokens": 1205, "tokens_generated": 128, "throughput_tps": 14.50, "latency_ms_per_token": 68.92}
{"test": "pareto", "workload": "decode_heavy", "target_isl": 128, "target_osl": 1024, "model": "super", "elapsed_ms": 65199, "prompt_tokens": 87, "tokens_generated": 1024, "throughput_tps": 15.70, "latency_ms_per_token": 63.67}
{"test": "tool_calling", "scenario_id": 1, "model": "super", "elapsed_ms": 5553, "tokens_generated": 80, "throughput_tps": 14.40, "latency_ms_per_token": 69.41, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 2, "model": "super", "elapsed_ms": 4230, "tokens_generated": 59, "throughput_tps": 13.94, "latency_ms_per_token": 71.69, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 3, "model": "super", "elapsed_ms": 7908, "tokens_generated": 117, "throughput_tps": 14.79, "latency_ms_per_token": 67.58, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 4, "model": "super", "elapsed_ms": 18296, "tokens_generated": 281, "throughput_tps": 15.35, "latency_ms_per_token": 65.11, "valid_json": 1, "correct_tool": 0, "valid_params": 0, "accuracy": 0}
{"test": "tool_calling", "scenario_id": 5, "model": "super", "elapsed_ms": 6272, "tokens_generated": 91, "throughput_tps": 14.50, "latency_ms_per_token": 68.92, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "tool_calling", "scenario_id": 6, "model": "super", "elapsed_ms": 13935, "tokens_generated": 212, "throughput_tps": 15.21, "latency_ms_per_token": 65.73, "valid_json": 1, "correct_tool": 1, "valid_params": 1, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 1, "model": "super", "elapsed_ms": 12287, "tokens_generated": 191, "throughput_tps": 15.54, "latency_ms_per_token": 64.32, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 2, "model": "super", "elapsed_ms": 12816, "tokens_generated": 200, "throughput_tps": 15.60, "latency_ms_per_token": 64.08, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 3, "model": "super", "elapsed_ms": 12813, "tokens_generated": 200, "throughput_tps": 15.60, "latency_ms_per_token": 64.06, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 4, "model": "super", "elapsed_ms": 12824, "tokens_generated": 200, "throughput_tps": 15.59, "latency_ms_per_token": 64.12, "accuracy": 0}
{"test": "instruction_following", "scenario_id": 5, "model": "super", "elapsed_ms": 12813, "tokens_generated": 200, "throughput_tps": 15.60, "latency_ms_per_token": 64.06, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 6, "model": "super", "elapsed_ms": 1885, "tokens_generated": 28, "throughput_tps": 14.85, "latency_ms_per_token": 67.32, "accuracy": 1}
{"test": "instruction_following", "scenario_id": 7, "model": "super", "elapsed_ms": 12811, "tokens_generated": 200, "throughput_tps": 15.61, "latency_ms_per_token": 64.05, "accuracy": 1}
{"test": "planning", "scenario_id": 1, "model": "super", "elapsed_ms": 15415, "tokens_generated": 239, "throughput_tps": 15.50, "latency_ms_per_token": 64.49, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 2, "model": "super", "elapsed_ms": 19470, "tokens_generated": 302, "throughput_tps": 15.51, "latency_ms_per_token": 64.47, "step_coverage": 1.00, "accuracy": 1}
{"test": "planning", "scenario_id": 3, "model": "super", "elapsed_ms": 25641, "tokens_generated": 400, "throughput_tps": 15.60, "latency_ms_per_token": 64.10, "step_coverage": .66, "accuracy": 0}
```

---

Generated by model-benchmarking framework
