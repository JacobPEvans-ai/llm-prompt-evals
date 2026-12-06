# AGENTS.md

Rules for anyone (human or agent) working in this repo. Distilled from
[GOAL.md](GOAL.md) — read that too.

## Never

- **Never commit a secret or a fabric endpoint.** Keys and URLs are read from the
  environment.
- **Never copy a canonical prompt into this repo.** Canonical prompts live in
  `jpe-ai-agents/ai-llm-prompts`, checked out into `catalog/`. Files under
  `variants/` are candidates under test, not copies of the source of truth.
- **Never let a fork pull request reach cloud secrets.** Cloud jobs are gated to
  same-repo pull requests.
- **Never weaken a negative tool-call assertion.** A fabricated tool call must
  fail. That is the point of the negative bank.

## Always

- **Treat `catalog/` as read-only.** Workflows check it out with the shared
  `checkout-prompts` action. Change prompts in the catalog repository.
- **Work on a feature branch off `develop`**; open a pull request. Never push to
  the default branch directly. Use conventional-commit messages.
- **Read every credential and endpoint from the environment.** See
  `.env.example` for the variable names.

## Running an eval

Tooling comes from the Nix dev shell — never `npm install`. `promptfoo` is
provided by the flake (nixpkgs), alongside `python3` and `node`.

```bash
direnv allow           # dev shell: promptfoo, python, node (no npm)
git clone https://github.com/jpe-ai-agents/ai-llm-prompts.git catalog
promptfoo eval -c evals/hermes/promptfooconfig.yaml
promptfoo view         # the visual pass/fail report in a browser
./scripts/report.sh    # or write output/latest.{json,html} + a summary
```
