# TOON Benchmark Notebook

`toon_benchmark.ipynb` compares how JSON, YAML, and Token-Oriented Object Notation (TOON) perform when local LLMs must reason over medium-sized, deeply nested datasets. The notebook synthesizes fake e-commerce orders, serializes them into each format, sends identical analytical questions to one or more Ollama-served models, and then visualizes accuracy, latency, throughput, and cost deltas.

## Notebook structure

- **Setup cells** import shared utilities, declare `BenchmarkConfig`, and (optionally) prompt for the list of Ollama models to benchmark.
- **Dataset generation** fabricates noisy nested orders with Faker so that each serialization format encodes the same in-memory objects.
- **Serialization helpers** export the dataset via `to_json_text`, `to_yaml_text`, and `to_toon_text` (the latter requires the `python-toon` package).
- **Ground-truth calculators** compute the total revenue, per-country counts, and top customer so that answers can be scored automatically.
- **Job dispatcher** builds prompts, spins up asynchronous Ollama calls per model/format/question, and aggregates timing/token metadata into `LLMResult` records.
- **Results section** converts the run list into a `pandas` DataFrame, engineers helper columns (`question_type`, `size_n_objects`, `status`, etc.), and plots comparisons such as accuracy by format, stacked correctness bars, latency vs. depth/size, and 3D projections for cost/throughput.

## Prerequisites

- Python 3.10+ and `pip`
- Running [Ollama](https://github.com/ollama/ollama) daemon with every model you plan to test (`ollama serve` + `ollama pull gemma3:1b`, etc.)
- Packages: `ollama`, `faker`, `pandas`, `matplotlib`, `seaborn`, `pyyaml`, `tqdm`, and the optional `python-toon` encoder (required to exercise the TOON branch)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U ollama faker pandas matplotlib seaborn pyyaml tqdm python-toon
```

> **Tip:** Install `python-toon` only if you intend to generate TOON payloads. When it is absent the helpers raise a `SerializationError`, which lets you temporarily remove the TOON format from `formats = ["json", "yaml", "toon"]`.

## Running the benchmark notebook

1. Start the Ollama service (`ollama serve`) in a separate terminal and ensure that the listed models are already downloaded.
2. Open `toon_benchmark.ipynb` in Jupyter/Lab/VScode and run the setup cells to import dependencies and define helper functions.
3. Edit the `models` list near the bottom of the notebook (default is `["gemma3:1b"]`) to include every Ollama model you want to evaluate.
4. Adjust the `params` dictionary if you want to sweep different dataset sizes (`sizes`), nesting depths (`depths`), repeat counts, temperatures, or price assumptions.
5. Execute the cell that calls `run_benchmark_async(params)`—this generates the synthetic dataset for each size/depth, serializes it three ways, prepares all prompts, and asynchronously dispatches them.
6. Let the analysis cells run. They materialize the `df` DataFrame plus the summary tables/plots that summarize accuracy, cost, latency, throughput, and correctness splits.

## Interpreting the output

- `df` columns such as `latency_s`, `ttft_s`, `tps`, `input_size_bytes`, `cost_usd`, `correct`, and `semi_correct` tell you how each (model, format, question, size, depth) tuple performed.
- `status`/`correctness_category` separate exact matches, “semi-correct” answers that supplied the right number in the wrong format, and outright failures.
- Aggregations like `summary_format` surface mean latency, prompt size, throughput, and accuracy across serialization types.
- Visual blocks (stacked bars, heatmaps, scatter/bubble plots, latency/size/depth curves, 3D projections) expose how increasing nesting or payload size impacts different models and formats.

## Troubleshooting & tips

- If you hit `OllamaCallError`, verify that the daemon is running and that the model name matches an installed tag (`ollama list`).
- Timeouts usually stem from asking for too many concurrent calls versus what your hardware can handle—lower `CONFIG.max_concurrent_calls` or reduce `sizes`/`depths`.
- The notebook assumes macOS system sounds in `StatusSounds`; remove or adapt those helpers if you run on Linux/Windows.
- When benchmarking many models, consider running a single format first (adjust `formats` in the params loop) to validate the setup before launching the full sweep.
