---
commit_ref:
title: "Fix shallow checkout of Odoo repo"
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

# Fix shallow checkout of Odoo repo

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos
- Update the todo list while working on task

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

I have issues with the `task checkout XX.0` command.

This command loads f.e. the `./versions/20.0/.gitmodules` file and then uses `clone-git-folder` and `checkout-git-folder` to checkout the target commit.

The `./odoo` and `./enterprise` repo are special case. I want to manage this as shallow clones.

However, the current state of these repos does not look right. I assume that shallow + branch + specific commit is a problem.

To update the repos I run `task pull-git-folder 20.0 .` and then use `task save-version` to update the `.gitmodules` file.

Currently when I do this I the commit for odoo is `HEAD`.

Not that the `*-git-folder` commands are part of `~/taskfile.build` and have to work for other projects too.

To get started I want you to run the `checkout` command and see if the checked out repos are shallow + right commit + branch is set.

## Worklog

@Clanker Add a summary here once the task has been completed.

@Clanker If author confirms results set frontmatter state to completed, otherwise to aborted. Update date, harness, sandbox, provider and model. If you have access to session info update token count. Finally, update the changelog with the most important changes.
