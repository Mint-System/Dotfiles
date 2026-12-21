# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Added `mistral-5-flash` to the `mistral` provider in `pi/models.json`.
- Added the `hetzner` inference provider (`https://inference.hetzner.com/v1`) and the `zai-org/GLM-5.3-Flash` model to `pi/models.json` and `llm/extra-openai-models.yaml`.
- Added `AGENTS.md` to define universal rules and expectations for LLM agents working within the repository, including safety, planning, context, sparsity, environment/tooling, and detailed Bash coding conventions.
- Added support for the `cortecs` LLM model in `llm/extra-openai-models.yaml` and configured API key setup in the `install-llm` task.
- Added `prompts/01_add-cortects-to-llm-models.md` to document the task of integrating the cortecs model.
- Added `packages/gondolin` to install the [Gondolin](https://github.com/earendil-works/gondolin) CLI and its Pi extension (`pi/extensions/gondolin.ts`).
- Added `packages/qemu` to install QEMU (headless), the default backend required by Gondolin micro-VMs.
- Added the Pi session directory as a read-only mount (`/sessions`) to the Gondolin Pi extension and forwarded the non-secret `PI_*` session variables, so agents running in the sandbox can read their own session log.
- Added `list-mistral-models` command to `./task` to list all available Mistral AI models using the API key from KeePass.
- Added the `mistral-code-latest` model to the `mistral` provider in `pi/models.json` and to `llm/extra-openai-models.yaml`.
- Added `packages/secret-tool` to install `libsecret` (`secret-tool`) for keyring access.
- Added `pi/bin/load-pi-api-key`, which reads the named key from the keyring for `pi`'s `auth.json` command entries.
- Added `load-pi-keyring-from-keepass` to `./task`, which stores the `pi` provider credentials from KeePass in the keyring (`service pi`), overwriting existing entries.
### Changed
- Removed the `apiKey` field from every provider in `pi/models.json`: the `!load-pi-api-key <KEY_NAME>` entries in `auth.json` are the single credential source, and the env-var reference was a redundant second path that would fall back to an empty variable if an `auth.json` entry went missing
- Added apt support to `install-npm`: the NodeSource Node.js 24.x repository is added and `nodejs` (with bundled npm) is installed on Debian/Ubuntu.
- Updated `install-pi` to keep no keys on disk: `pi/models.json` is symlinked (no `envsubst` substitution) and `auth.json` only holds `!load-pi-api-key <KEY_NAME>` references that read the keyring.
- Updated `./task load-pi-keyring-from-keepass` to always overwrite existing keyring entries, so a rotated key only needs a re-run.
- Updated `install-llm` to copy the keys from the keyring (`service pi`) with the key names written out in `LLM_KEYS` (`alias:KEY_NAME`), skipping missing entries with a hint to run `./task load-pi-keyring-from-keepass`.
- Updated license from GNU General Public License v3 to GNU Affero General Public License v3 to ensure source code availability for network server software.
- Updated `install-llm` task to use `dotenv/api_key_infomaniak` and `dotenv/api_key_cortecs` for API key retrieval from KeePass.

### Fixed
- `list-infomaniak-models` and `list-mistral-models` called a non-existent `get-pass-from-keepass` (the function is `get-password-from-keepass`), so both failed; reading the keyring removes the call entirely

### Removed
- Removed `setup-keepass`: `list-infomaniak-models` and `list-mistral-models` now read their key from the keyring (`service pi`) instead of prompting for the KeePass password
- Removed the `opencode` package and its `opencode/config.json`, which wrote the Infomaniak key into `~/.config/opencode/opencode.json` via `envsubst`
- Removed unnecessary newline at end of `CHANGELOG.md`.
