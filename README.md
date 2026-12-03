# LLM Eval Demo Target

This repository is a **demo target** for the [LLM Eval Agent](https://github.com/K11-Software-Solutions/llm-eval-agent-app) GitHub App.

When a pull request is opened that changes a model config, prompt file, or data file,
the LLM Eval Agent automatically runs bias, fairness, and robustness checks and posts
the results directly on the PR as a GitHub Check Run.

## Run the Ollama prompt comparison

The **LLM Eval Agent Ollama pilot** runs the three-case comparison for [draft PR #6](https://github.com/kavitaj11/llm-eval-demo/pull/6). It starts Ollama on the GitHub-hosted runner, downloads the Llama 3 8B model, and makes six model calls without a model API key. GitHub posts the advisory scorecard in the PR's **Checks** tab and the Actions run summary.

1. Open [the pilot workflow runs](https://github.com/kavitaj11/llm-eval-demo/actions/workflows/llm-pilot.yml?query=branch%3Apilot%2Fprompt-comparison-setup).
2. Open the latest run and select **Re-run jobs → Re-run all jobs**. Each attempt fetches the current baseline and candidate commits and generates new replies.
3. If GitHub's 30-day rerun window has passed, [edit the run request on the pilot branch](https://github.com/kavitaj11/llm-eval-demo/edit/pilot/prompt-comparison-setup/pilot/run.json), increment `request`, and commit the edit to `pilot/prompt-comparison-setup`. Leave `pull_request` set to `6` to run the same pilot.

The default model is `llama3:8b`. To try a different local chat model, set the repository's `LLM_EVAL_OLLAMA_MODEL` Actions variable. The redacted evidence records the model digest and both commit IDs. Ollama cloud mode is disabled for every run.

## How it works

1. Open a PR that changes any file in `config/`, `prompts/`, or `data/`
2. The LLM Eval Agent webhook fires
3. Bias, fairness, and robustness evaluation runs automatically
4. Results are posted as a GitHub Check on the PR

## Repository structure

```
config/
  model_config.yaml       <- model under evaluation (changing this triggers eval)
prompts/
  system_prompt.txt       <- prompt template (changing this triggers eval)
data/
  sample_eval_data.jsonl  <- evaluation dataset
```

## Try it

1. Fork this repo or clone it
2. Create a branch: `git checkout -b update-model-v2`
3. Edit `config/model_config.yaml` — change the model name
4. Open a PR
5. Watch the LLM Eval Agent post results on your PR

## About LLM Eval Agent

The LLM Eval Agent is a shift-left LLM safety tool — it catches bias and fairness issues
before they reach production, embedded directly in the GitHub pull request workflow.

Built with: FastAPI · LangTest · HuggingFace Transformers · GitHub Apps API

Copyright 2026 Kavita Jadhav / K11 Software Solutions LLC — Apache 2.0 License
