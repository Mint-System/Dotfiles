---
commit_ref: 7c1a614288ba7f4b9b0954efb8f7586b75cf121b
title: "New inference provider Hetzner"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a231b8-e469-7085-a3eb-c84d27a5dfd3
action: execute
state: completed
date_completed: 2026-12-01
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: none
input_tokens: 95928
output_tokens: 6568
---

# New inference provider Hetzner

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

There is a new inference provider in town: <https://inference.hetzner.com/v1>

Setup the `hetzner` provider and model `zai-org/GLM-5.3-Flash` in `pi/models.json` and `llm/extra-openai-models.yaml`.

Update the `install-llm` and `install-pi` task to load `HETZNER_INFERENCE_TOKEN` from `dotenv/hetzner_inference_token`.

## Worklog

- Added the `hetzner` provider (`https://inference.hetzner.com/v1`, `openai-completions`) with the model `zai-org/GLM-5.3-Flash` to `pi/models.json`, authenticating via `$HETZNER_INFERENCE_TOKEN`.
- Added the same model to `llm/extra-openai-models.yaml` with the API key name `hetzner_inference`.
- `install-llm` now sets the `hetzner_inference` LLM key from `dotenv/hetzner_inference_token` (KeePass).
- `install-pi` now exports `HETZNER_INFERENCE_TOKEN` from `dotenv/hetzner_inference_token` and passes it through `envsubst` when rendering `~/.pi/agent/models.json`.
- Verified: `pi/models.json` parses as valid JSON, `packages/*` pass `bash -n`, and the `envsubst` render substitutes the token correctly.
- Follow-up (outside this prompt's scope): `install-npm` now supports apt (Debian/Ubuntu) by adding the NodeSource Node.js 24.x repository and installing `nodejs`.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
