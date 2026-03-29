# Model Benchmarking Framework

Comprehensive testing suite for comparing local LLMs and VLMs on DGX Spark hardware.

## Quick Start

```bash
cd ~/repos/model-benchmarking

# Benchmark Nemotron Nano
./benchmark --model nano --runs 3

# Analyze results
./analyze --summary
```

## Structure

```
model-benchmarking/
├── README.md                    # This file
├── benchmark                    # Main benchmarking script
├── analyze                      # Analysis tool
├── results/                     # Benchmark results (auto-created)
│   └── benchmark_<timestamp>/
│       ├── benchmark.log
│       ├── results.jsonl
│       ├── REPORT.md
│       └── system_metrics.csv
└── docs/
    └── FRAMEWORK.md             # Full documentation
```

## Commands

```bash
# Run benchmark
./benchmark --model nano --runs 5
./benchmark --model qwen --output-dir ~/my-results

# Analyze results
./analyze --summary
./analyze --chart --metric throughput_tps
./analyze --rank --test basic_prompt
./analyze --export comparison.csv
```

## Documentation

- **FRAMEWORK.md** — Full benchmarking guide, VLM setup, extended tests
- **../GUPPI/guides/** — Integration with your Obsidian workspace

## Results Location

By default, results are saved to: `./results/`

View latest results:
```bash
cat results/benchmark_*/REPORT.md
```

## For More Info

See documentation at: `~/obsidian/GUPPI/research/model-benchmarking-framework.md`
