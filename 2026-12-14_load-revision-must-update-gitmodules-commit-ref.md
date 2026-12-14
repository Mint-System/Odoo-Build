---
commit_ref:
title: "Load revision must update gitmodules commit ref"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id:
action: execute
state: draft
date_completed: YYYY-MM-DD
harness:
provider:
model:
sandbox:
input_tokens:
output_tokens:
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

@Clanker Add a summary here once the task has been completed.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
