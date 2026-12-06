# GOAL — llm-prompt-evals

Binding goal for this repo. Read it before changing anything here.

## Purpose

Evaluate and compare dryvist LLM prompts with [promptfoo](https://promptfoo.dev).
Prompts are the product; this repo is the test bench that tells you whether a
prompt change is better, worse, or neutral before it ships.

## The one hard rule about prompts

Prompts stay **canonical** in `jpe-ai-agents/ai-llm-prompts`. This repo consumes
them through a `catalog/` checkout of the catalog's current major release.
**Never copy a canonical prompt into this repo.** A prompt file under
`variants/` is a *candidate under test* — a deliberate fork you want to measure
against the canonical version — not a second copy of the source of truth.

## Non-negotiables

- **Never commit secrets or fabric endpoints.** Every key and URL comes from the
  environment.
- **Fork pull requests never receive cloud secrets.** Cloud-provider jobs run
  only on same-repo pull requests; forks fall back to a runner with no secrets.
- **Negative tool-call cases must FAIL a fabricated call.** When no registered
  tool fits, or a required argument is missing, the correct behavior is to ask
  or explain — not to invent a tool call. The assertion enforces that.
- **`catalog/` is a read-only checkout.** Change prompts in the catalog, never by
  editing prompt files in place.
- **Conventional commits.** Work on a feature branch off `develop`; never edit
  the default branch directly.

## Layout

| Path | Holds |
| --- | --- |
| `catalog/` | Ignored checkout of the canonical prompt catalog (read-only). |
| `prompts/` | `load_okf.py`: loads an OKF prompt, strips frontmatter. |
| `variants/` | Candidate prompts under test (e.g. `hermes/candidate-a.md`). |
| `providers/` | promptfoo provider configs (`local.yaml`, `cloud.yaml`). |
| `evals/` | Eval suites (`hermes/promptfooconfig.yaml` + `tests.yaml`). |
| `datasets/` | Test cases ported from `mlx-benchmarks` probe banks. |
| `scripts/` | `report.sh`: writes `output/latest.{json,html}` and a summary. |

## Definition of done

- `promptfoo eval` runs green against a cloud provider, with the canonical Hermes
  prompt compared to at least one candidate variant.
- The eval carries at least 8 deterministic assertions and at least 2 llm-rubric
  assertions; every negative tool-call case fails a fabricated call.
- CI runs the cloud matrix on same-repo pull requests and a gated fabric job on
  the self-hosted runner, with no secrets or endpoints in the repo.
- The "LLM prompt evaluation" page exists in `dryvist/docs` and
  the private docs site.
