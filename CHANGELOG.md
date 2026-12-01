# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Added the `hetzner` inference provider (`https://inference.hetzner.com/v1`) and the `zai-org/GLM-5.3-Flash` model to `pi/models.json` and `llm/extra-openai-models.yaml`.
- Added `AGENTS.md` to define universal rules and expectations for LLM agents working within the repository, including safety, planning, context, sparsity, environment/tooling, and detailed Bash coding conventions.
- Added support for the `cortecs` LLM model in `llm/extra-openai-models.yaml` and configured API key setup in the `install-llm` task.
- Added `prompts/01_add-cortects-to-llm-models.md` to document the task of integrating the cortecs model.
- Added `packages/gondolin` to install the [Gondolin](https://github.com/earendil-works/gondolin) CLI and its Pi extension (`pi/extensions/gondolin.ts`).
- Added `packages/qemu` to install QEMU (headless), the default backend required by Gondolin micro-VMs.
- Added the Pi session directory as a read-only mount (`/sessions`) to the Gondolin Pi extension and forwarded the non-secret `PI_*` session variables, so agents running in the sandbox can read their own session log.
- Added `list-mistral-models` command to `./task` to list all available Mistral AI models using the API key from KeePass.
- Added the `mistral-code-latest` model to the `mistral` provider in `pi/models.json` and to `llm/extra-openai-models.yaml`.

### Changed
- Updated `install-pi` to load `HETZNER_INFERENCE_TOKEN` from `dotenv/hetzner_inference_token` and substitute it into the generated Pi models config; `install-llm` registers the matching `hetzner_inference` key.
- Updated license from GNU General Public License v3 to GNU Affero General Public License v3 to ensure source code availability for network server software.
- Updated `install-llm` task to use `dotenv/api_key_infomaniak` and `dotenv/api_key_cortecs` for API key retrieval from KeePass.

### Removed
- Removed unnecessary newline at end of `CHANGELOG.md`.
