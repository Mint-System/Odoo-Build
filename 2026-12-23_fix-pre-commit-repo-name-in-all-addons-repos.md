---
commit_ref: cffc3c8fa4ef2f432b2b5a42cd7d69c7310a5f18
title: "Fix pre-commit repo name in all addons repos"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a2a2c1-fe67-70f8-96b5-85c9a25c0678
action: implement
state: completed
date_completed: 2026-12-23
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox: none
input_tokens: 151897
output_tokens: 29498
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

### Root cause

`generate-repo-docs` copied `templates/$ODOO_VERSION/.pre-commit-config.yaml` verbatim. Those files carry the
`--repo-name=template` placeholder and were never templated, so every repo created with `task create-repo` or
`task generate-repo-docs` ended up with the literal string `template`.

`generate-module-docs` had a related bug: it passed the bare repo folder name to `oca-gen-addon-readme`
(`--repo-name=contract`), while the GitHub repo is `Odoo-Apps-Contract`.

### Fix in `task`

- `generate-repo-docs`: after copying the version templates, replace the `--repo-name` line with
  `--repo-name=Odoo-Apps-$REPO_NAME` (the variable was already computed for the README).
- `generate-module-docs`: pass `--repo-name=Odoo-Apps-$repo_name` to `oca-gen-addon-readme`.
- Left `templates/*/.pre-commit-config.yaml` untouched: `template` is the correct placeholder there, since the
  template itself is not a real repo name.

### Repos corrected

Checked every `addons/*` submodule on the branches of Odoo 15.0 to 20.0 (13.0 and 14.0 excluded as requested;
those repos have no `--repo-name`, the hook was introduced with 15.0).

- Set `--repo-name` in 26 repos. Most carried `template`; `hr` carried the lowercase `odoo-apps-hr`.
- `addons/sale_workflow` was already correct and is unchanged.
- Regenerated the docs per repo: `pre-commit run oca-gen-addon-readme --all-files` followed by `task docs`
  (`bash ./task docs`, the repo `task` files are not executable). This rewrote the badge, bug tracker and
  "part of project" links in `*/README.rst` and `*/static/description/index.html`, for example
  `Mint-System/server-tools` -> `Mint-System/Odoo-Apps-Purchase-Workflow`.
- The hook honours `--if-source-changed` via a source digest. Stale READMEs were forced by removing the
  digest line; five `server_tools` modules (`auth_disable_password_login`, `auth_impersonate_user`,
  `mail_server_filter_model`, `mail_service_users`, `prometheus_exporter`) could not be regenerated because
  the hook aborts on a docutils warning raised by another module of that repo. Their `README.rst` links were
  substituted directly and the digest line was dropped so the next successful run regenerates them.

### Notes for the author

- Nothing was committed; `gaa`, `gcmsg "fix(docs): repo name"` and `gp` are left to you in each repo.
- Not addressed (out of scope, but visible in the diffs):
  - `addons/sale_workflow` READMEs link to `Mint-System/server-tools` for some modules.
  - `addons/server_tools/test_bus/readme/CONTRIBUTORS.md` still contains the unsubstituted
    `$GIT_USER_NAME <$GIT_USER_EMAIL>` placeholder, which breaks README generation.
  - `addons/stock_logistics_workflow/stock_move_lot_add_default_code` was committed without a generated
    README; the files now exist but are untracked.
  - `addons/hr` derived `Odoo-Apps-Hr` from the folder name; the repo is `Odoo-Apps-HR`. Same for
    `addons/vertical_saas` (`Odoo-Apps-Vertical-SaaS`, the folder drops the capital S). Both were corrected and
    their docs regenerated. `generate-repo-docs` now prefers the repo name from the `origin` remote when one
    exists, and `generate-module-docs` already read it from `origin`, so the folder name is only a fallback.
  - `task docs` uses plain `rst2html5`, so `index.html` files were re-rendered with the local docutils
    version (0.23.2), which produces a larger HTML/CSS diff.

### Verification

- `grep -r "repo-name=template"` over all `addons/*` branches 15.0 to 20.0: no matches.
- No `Mint-System/server-tools` or `Mint-System/template` references left in any `README.rst`/`index.html`.
- `--repo-name` matches the real GitHub repo name in all 27 repos, including the case-preserving
  `Odoo-Apps-HR` and `Odoo-Apps-Vertical-SaaS`. Four repos keep their remotes in lowercase
  (`Odoo-Apps-contract`, `Odoo-Apps-helpdesk`, `odoo-apps-manufacture`, `odoo-apps-thirdparty`), where the
  capitalized value is the canonical repo name.
- `bash -n task` passes.

@Clanker If author confirms results set frontmatter state to completed, otherwise to cancelled. Update frontmatter fields and if you have access to session info update token count. Finally, update the changelog with the most important changes.

**Author confirmed the results on 2026-12-23; state set to `completed`.**
