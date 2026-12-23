---
commit_ref:
title: "Fix pre-commit repo name in all addons repos"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id:
action: implement
state: draft
date_completed: YYYY-MM-DD
harness:
provider:
model:
sandbox:
input_tokens:
output_tokens:
---

# Fix pre-commit repo name in all addons repos

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

I just realized that the `--repo-name` in `.pre-commit-config.yaml` files in `addons/*` repos might be wrong.

Here is an example:

```
task checkout 19.0
cd addons/sale_workflow
```

```
git remote -v
origin	git@github.com:Mint-System/Odoo-Apps-Sale-Workflow.git (fetch)
origin	git@github.com:Mint-System/Odoo-Apps-Sale-Workflow.git (push)
grep "\--repo-name" .pre-commit-config.yaml
          - --repo-name=template
```

Correct is:
  
```
grep "\--repo-name" .pre-commit-config.yaml
          - --repo-name=Odoo-Apps-Sale-Workflow
```

And still in repo folder:

```
task docs
gaa
gcmsg "fix(docs): repo name"
gp
```

Can you check all `addons/*` for all `task list-versions` (exlcuding 13.0 / 14.0).

Also check the `create-repo` and `generate-repo-docs` commands. They are responsible for setting the `--repo-name`.

## Worklog

@Clanker Add a summary here once the task has been completed.

@Clanker If author confirms results set frontmatter state to completed, otherwise to cancelled. Update frontmatter fields and if you have access to session info update token count. Finally, update the changelog with the most important changes.
