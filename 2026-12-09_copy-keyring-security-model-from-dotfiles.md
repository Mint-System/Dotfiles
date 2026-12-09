---
commit_ref: bc8bbf6e3af62a90fc05cea041e3433f5d035ee2
title: "Copy keyring security model from dotfiles"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a25a41-19ff-728f-933b-3005febdb777
action: execute
state: completed
date_completed: 2026-12-09
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: none
input_tokens: 55994
output_tokens: 23730
---

# Copy keyring security model from dotfiles

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

I have updated the `~/dotfiles` project so `pi` loads credentials form keyring.

Copy the `secret-tool` and `pi` packages to this project.

Then copy the `load-pi-keyring-from-keepass` function to this project. Update the list of env vars.

Also copy `~/dotfiles/pi/bin/load-pi-api-key`.

Do not copy the nono package nor the nono config files.

## Worklog

Ported the keyring-based credential model from `~/dotfiles`. The nono package and its config were deliberately left out.

- **`packages/secret-tool`** (new): installs/uninstalls `libsecret` (`secret-tool`) for apt, dnf and pacman. Copied verbatim.
- **`pi/bin/load-pi-api-key`** (new): takes the key name verbatim — no mapping — and prints the value. Reads the keyring on the host and the exported variable when `NONO_CAP_FILE`/`NONO_SESSION_ID` are set.
- **`packages/pi`** (rewritten key handling): `models.json` is now symlinked instead of generated with `envsubst`, `auth.json` receives only `!load-pi-api-key <KEY_NAME>` command references (merged, so `/login` entries survive) and the helper is linked to `~/.local/bin`. `install-secret-tool` is called, and `install-pi` warns about missing keyring entries. No API key is read from KeePass during install anymore.
- **`task`**: added `_store-pi-credential` and `load-pi-keyring-from-keepass` plus a `help` row. The command always reads from KeePass and **overwrites** existing keyring entries (`secret-tool store` replaces the entry with matching attributes), so a rotated key only needs a re-run.

**Env var list adapted** to the providers in this repo's `pi/models.json`. The single `PI_KEYS` list (`provider:KEY_NAME`) drives both the `auth.json` entries and the missing-credential check, so they cannot drift:

| Keyring item | KeePass entry |
| --- | --- |
| `INFOMANIAK_API_KEY` | `dotenv/infomaniak_ai_service_api_key` |
| `HUGGINGFACE_ACCESS_TOKEN` | `dotenv/huggingface_access_token_${USER}` |
| `HETZNER_INFERENCE_TOKEN` | `dotenv/hetzner_inference_token` |
| `SCALEWAY_API_KEY` | `dotenv/scaleway_api_key_${USER}` |
| `MISTRAL_API_KEY` | `dotenv/mistral_api_key` |

**Notes**

- `packages/llm` reads the same keyring entries. `llm` cannot run a command for a key (`keys.json` holds literals), so `install-llm` copies the values, with `LLM_KEYS` (`alias:KEY_NAME`) spelling out the key names.

- The helper takes the literal key name, so `HUGGINGFACE_ACCESS_TOKEN` and `HETZNER_INFERENCE_TOKEN` — which do not follow `<PROVIDER>_API_KEY` — resolve like any other.
- Keys are stored upper-case in the keyring (`service pi`); `auth.json` passes the exact stored spelling.
- `install-pi` no longer prompts for the KeePass password; a fresh install needs `./task load-pi-keyring-from-keepass` afterwards (the warning says so).
- `./task list-secrets pi` comes from `taskfile.build` and shows the stored names.
- The same verbatim-name change was applied to `~/dotfiles` (helper, `PI_KEYS`, docs, CHANGELOG).

Verified: `bash -n` on all touched scripts, `shellcheck -S warning` on `packages/pi`, `packages/secret-tool`, the helper and the new `task` section; `./task help` and `./task list` show the new entries; the `auth.json` merge preserves existing entries; all five key names resolve against the keyring; `secret-tool store` was confirmed to overwrite an existing entry in place (throwaway namespace, cleaned up afterwards).

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
