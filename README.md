# llm-migration-prompt-optimizer

Work in progress on prompt optimization for migration between LLM versions.

This repository is a scaffold, not a completed experiment. It currently
contains a GSM8K data-loading notebook, a small download script and reference
papers. It does not yet include prompt-optimization runs, saved model outputs
or result tables.

## Research question

When a prompt tuned for one model version is moved to another, how much of the
performance gap can DSPy/GEPA recover by re-optimizing the prompt? The planned
comparison is:

1. a prompt tuned on the source model;
2. the same prompt on the target model;
3. a prompt re-optimized on the target model;
4. a prompt optimized from scratch on the target model.

No conclusion should be drawn from this repository until those runs and their
saved outputs are present.

## Current contents

```text
notebooks/use.ipynb       # GSM8K data-loading exploration
src/download_gsm8k.py    # Reproducible dataset download
papers/                  # Reference papers
```

## Download the data

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python src/download_gsm8k.py --output data/gsm8k_train.jsonl
```

## Status

The repository is public so the data-preparation step can be inspected. It is
not yet a finished research project and is intentionally not featured on the
profile.

## License

MIT.