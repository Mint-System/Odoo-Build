---
commit_ref: c3eb568e1cbd4cb72df9b574893727e0bce22c77
title: "Load revision must update gitmodules commit ref"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a273f3-5b97-77ae-b54d-c3b07a714074
action: execute
state: completed
date_completed: 2026-12-14
harness: Pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: none
input_tokens: 175707
output_tokens: 42275
---

# Load revision must update gitmodules commit ref

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

In the `load-revision` command I forgot to update the `commit` of `odoo` and `enterprise` in `.gitmodules` files.

```
load-revision() {
    if [[ -n "$1" ]]; then
        ODOO_REVISION=$(basename "$1")
    fi

    echo 'Update revision var in .env file'
    if grep -q "ODOO_REVISION" .env; then
        sed -i -e "s/^ODOO_REVISION=.*/ODOO_REVISION=${ODOO_REVISION}/" .env
    else
        echo "ODOO_REVISION=${ODOO_REVISION}" >> .env
    fi

    echo "Update commit ref in .gitmodules"
    # set commit in for [submodule "odoo"] and [submodule "enterprise"]

    echo "Export env vars of revisions/$ODOO_REVISION"
    export $(cat "revisions/$ODOO_REVISION" | sed 's/#.*//g' | xargs)
} 
```

Ensure that the existing commit ref is overwritten with `ODOO_REF` and `ODOO_ENTERPRISE_REF`.

## Worklog

`load-revision` now sets `submodule.odoo.commit` and `submodule.enterprise.commit` from
`ODOO_REF` and `ODOO_ENTERPRISE_REF` after sourcing the revision file. `_set-submodule-commit`
writes the ref as is: version revisions of a branch store the branch name (e.g. `20.0`),
revisions of a pin store the hash. `load-revision` exits on a missing revision file before
touching `.gitmodules`, so the env vars of a previous revision are not re-exported.

`ODOO_REVISION` is no longer stored in `.env` or `.env.template`. `_get-odoo-revision` derives it
at startup from the `odoo` commit in `.gitmodules`, preferring a literal `ODOO_REVISION=<commit>`
match and falling back to the latest `ODOO_REF=<commit>` match. It stays silent and returns 0 when
no commit or no matching revision exists.

Both lookups pass `|| true`, because a failing command substitution aborts the script under
`set -e`. A missing `.gitmodules` on a fresh clone made `git config` exit 1 and broke every command,
which is what failed the `Build Images` job at `clone-taskfile`.

Verified `20.0.20261123` (`530bc27` / `f7de3c4`) and `20.0` (writes the branch ref), `task info`
after each, the CI sequence `load-version` + `load-latest-revision`, and a fresh clone without
`.gitmodules`. `.gitmodules` formatting is preserved and the repo state was restored afterwards.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
