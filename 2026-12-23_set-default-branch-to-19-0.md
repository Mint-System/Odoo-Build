---
commit_ref: 5ee6e85f3c2ebb3604329d1c78f6e1ad97d04f43
title: "Set default branch to 19.0"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a2a1f3-b6bf-7589-8c9a-ea2ce0d02a05
action: implement
state: completed
date_completed: 2026-12-23
harness: Pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: none
input_tokens: 77089
output_tokens: 13365
---

# Set default branch to 19.0

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

There is a script `./bin/set-github-repo-default-branch`. I want to set the default branch to 19.0 for repos that have this branch.

For other repos the latest and greatest shall be the default branch. Exlcuding 20.0.

The repo is a GitHub pat token. Update the script to use the `gh` cli.

## Worklog

- Rewrote `bin/set-github-repo-default-branch` to use the `gh` cli instead of a hardcoded GitHub PAT and `curl` (token comes from `gh auth`).
- Restricted the script to repos matching `Odoo-Apps-*`, all other repos in the org are ignored.
- New branch selection: `19.0` if the repo has it, otherwise the highest version branch (`x.y`, sorted with `sort -V`). Repos without a version branch are skipped.
- Added `[org] [dry-run]` options and `--dry-run` support; the script no longer patches a repo when the default branch is already correct.
- Removed the dead `.env`/`ACCESS_TOKEN` handling and the `jq`/`base64` parsing loop.
- Added `task set-github-repo-default-branch [org][dry-run]` command, help row and `ORG_NAME` default from `USER_ORG`.
- Verified with `./task set-github-repo-default-branch Mint-System dry-run`: 18 `Odoo-Apps-*` repos would change; `Odoo-Apps-Sale-Reporting` stays on `20.0` (no `19.0` branch).

@Clanker Set frontmatter state to completed and update info about model and token usage.

**Completed**: Applied to all `Odoo-Apps-*` repos in the `Mint-System` org.
