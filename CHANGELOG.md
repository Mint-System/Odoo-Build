# Changelog

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

### Added

- Added `task set-github-repo-default-branch` to set the default branch of `Odoo-Apps-*` repos to `19.0` or the latest version branch.
- Added `Guides` docs section with guides for developing and migrating Mint System and OCA modules.

### Changed

- Rewrote `bin/set-github-repo-default-branch` to use the `gh` cli instead of `curl` with a hardcoded GitHub token.
- Updated repo templates and generated module docs for all `addons` submodules across Odoo 15.0 to 20.0 (`.pre-commit-config.yaml`, `.pylintrc`, `.ruff.toml`, `.gitignore`, `task`, `README.md` and `*/static/description/index.html`).
- Renamed `docs/Development.md` to `docs/Usage.md` and moved the nav entry after `Home`.
- Replaced `pgadmin4` container with `mailgate` in Docker Compose setup.
- Removed `pgadmin4` service and related configuration from `compose.yml.template`.
- Removed `servers.json` configuration file.
- Reverted `requirements.txt` changes: Removed `pyproject.toml`, restored root `requirements.txt`, and reverted `install` command to use `uv pip install -r requirements.txt`.
- Updated `task` command `start` to remove `admin`, `hatch`, and `jupyter` options.
- Updated `task` command `remove` to remove `admin` option.
- Updated `install-vuepress` to use `pnpm runtime set node lts -g` instead of `pnpm env use --global lts`.
- Removed `package-lock.json`.
- Added `pnpm-workspace.yaml`.
- Removed `ripgrep` from system dependencies installation across all supported operating systems.
- Removed `base-devel` package installation on Arch Linux/SteamOS.
- Removed `python-ldap` build dependencies installation on Arch Linux/SteamOS.

### Removed

- Removed `admin` service from Docker Compose setup.
- Removed `hatch` and `jupyter` start options from `task` command.
- Removed `servers.json`.
- Removed `pyproject.toml`.
- Removed `package-lock.json`.

## Undefined

### Fixed

- Fixed `checkout-revision` and `create-revision` failing with `fatal: unable to read tree` on shallow clones: pinned commits are now fetched and checked out through a shared `_checkout-commit` helper.
- Fixed `checkout-git-folder` moving the local branch onto the pinned commit, which grafted history, showed `ahead 212531` and turned `pull-git-folder` into a conflicting rebase. Pinned commits are now checked out detached.
- Fixed `pull-git-folder` pulling into a detached HEAD or a branch without upstream; such folders are skipped with a warning.
- Fixed `switch-git-folder` not configuring the upstream for existing local branches, which left `git pull` without tracking information.
- Fixed `clone-git-folder` ignoring the `.gitmodules` branch for shallow clones and cloning the remote default branch instead.
- Fixed `save-git-folder` writing `HEAD` instead of a resolved commit hash.
- Fixed `list-git-folder` showing `detached` for pinned folders; it now reports the tracked branch name.
- Fixed `load-revision` not updating the `commit` of the `odoo` and `enterprise` submodules in `.gitmodules`: `ODOO_REF` and `ODOO_ENTERPRISE_REF` now overwrite the existing commit refs.
- Removed `ODOO_REVISION` from `.env` and `.env.template`: the active revision is now derived from the `odoo` commit in `.gitmodules` by looking up the matching file in `revisions/`.
- Fixed every command aborting on a fresh clone where `.gitmodules` is absent: the lookup now tolerates the failing `git config` under `set -e`.
- `load-revision` now exits on a missing revision file before changing `.env` or `.gitmodules`.
- Fixed `build-odoo` failing with `invalid tag "mintsystem/odoo:": invalid reference format` on every revision: sourcing `.env` was moved below the static env vars, so `ODOO_VERSION` was derived from an empty `ODOO_REVISION`. `.env` is now sourced before `ODOO_VERSION` is computed, `build-odoo` derives `ODOO_VERSION` from the revision file and exits on a missing revision or unsupported version.
- Fixed `commit-and-push-revision` tagging `HEAD` when the revision file was never written or committed, which silently moved multiple version tags onto the same commit. The command now exits when the revision file is missing or untracked.
- Fixed `generate-repo-docs` copying the `--repo-name=template` placeholder from the version templates into `.pre-commit-config.yaml`; it now templates `--repo-name=Odoo-Apps-<Repo-Name>`, preferring the name from the `origin` remote. Fixed `generate-module-docs` passing only the folder name to `oca-gen-addon-readme`. Corrected the repo name and regenerated the module docs in all `addons/*` submodules from 15.0 to 20.0.
- Fixed `versions/19.0/.gitmodules` pointing `addons/account_financial_reporting` at the non-existent repo `Mint-System/Odoo-Apps-account_financial_reporting`; it now uses `Mint-System/Odoo-Apps-Account-Financial-Reporting.git` like the other versions.
- Renamed the `addons/hr/` submodule key and path to `addons/hr` (trailing slash prevented `git config --get` lookups) and replaced its `commit = HEAD` placeholder with the actual hash.
- Fixed `checkout` command leaving git folders on a branch tip instead of the pinned revision: the version branch is now switched before the commit checkout, and `checkout-git-folder` moves the local branch onto the checked out commit instead of detaching `HEAD`.
- Fixed `switch-git-folder` failing for all non-shallow git folders: a missing local branch is now fetched and created as a tracking branch, and single-branch shallow clone refspecs are normalized.
- `switch-git-folder` now logs the git command it runs per folder, so failures name the failing step.
- Replaced PostgreSQL connection URI strings in `images/odoo/bin/` scripts with environment variable-based connections to avoid parsing issues with special characters.
- Updated `docker exec` command in `images/odoo/README.md` from `conf` to `config`.
- Removed `2>/dev/null` suppression from `init-db` script to surface connection errors in logs.
- Kept `*.pot` files in the `odoo` image, so `PoFileReader` can repair outdated translation comments and stale `.po` entries no longer crash the registry on `click-odoo-update` and `/web/webclient/translations`.

### Removed

- Removed `upgrade-odoo` command and associated documentation.
- Removed `Upgrade` section from documentation navigation.

## 2026-07-27

### Fixed

- Removed unnecessary `local` keyword in `list-databases` script to avoid scoping issues.

### Removed

- Removed command `setup-mail`.
- Removed `activate-venv` call from all functions.
- Remove command definitions:
	- clean-git-folder
	- commit-git-folder
	- push-git-folder
	- reset-git-folder
	- stage-git-folder
	- status-git-folder
- Removed `lint-module` and `lint-module-repo` commands from help table and implementation.

### Added

- Added OCA maintainer toools repo.
- Repo task and workflow templates to build and publish modules as python packages.
- Added `hatch-odoo` and new command option `start hatch`.
- Repo templates for Odoo 19.0.
- Generate module checksum with `get-module-checksum`.
- New command `run-open-upgrade`.
- Added `OpenUpgrade` as submodule.
- Added `activate-venv` as default call for all commands.
- New command `aggregate-git-repos`.
- Template migration scripts with `generate-module-migration`
- New command `create-repo` to initialize Odoo module repo from template.
- New command `generate-repo-docs` to generate repo files from template.
- New command `register-module-repos` to register module repositories on apps.odoo.com with auto-scan enabled.

### Changed

- Grouped the help table entries.
- Use `odoo-module-migrator` instead of `upgrade_code` command.
- Renamed `upgrade-module` to `migrate-module`.
- **BREAKING**: Replaced `ODOO_INIT_DEMO_DATA` to `WITHOUT_DEMO`.
- Env var `IR_CONFIG_PARAMETER` to append to ir config section.
- **BREAKING**: Renamed `ENVIRONMENT` to `RUNNING_ENV`.
- **BREAKING**: Renamed `native` to `source`.
- Simplified the install command.
- Replace `generate-module-docs` with `generate-oca-module-docs`.
- Renamed `upgrade-odoo` to `run-enterprise-upgrade`.
- Renamed `test-module-repo` to `test-modules`.
- Refactored `test-modules` function.
- Renamed `generate-module` to `create-module`.
- **BREAKING**: Renamed `ODOO_DATABASE` to `DB_NAME` across all scripts, templates, and documentation.
- Help table section `===GENERATE===` renamed to `===DEVELOP===`.
- Help table section `===DOCS===` renamed to `===DOC===`.
- Renamed `generate-module-inherit` to `generate-module-inherit-model`.
- Renamed `generate-module-snippet` to `generate-module-inherit-view`.
- Renamed `generate-module-views` output file from `${MODEL_NAME}_views.xml` to `${MODEL_NAME}.xml`.
- Renamed `generate-module-inherit-view` output file from `${MODEL_NAME}_views.xml` to `${MODEL_NAME}.xml`.
- Renamed `generate-module-report` output file from `${MODEL_NAME}_templates.xml` to `${MODEL_NAME}.xml`.
- Updated template file names: `model_views.xml` to `view.xml`, `model_snippet.xml` to `inherit.xml`, `model_templates.xml` to `template.xml`.

## 2025-09-12

### Updated

- Refactored the use upgrade util libraries.
- Set `PYTHONPATH` env var.
- Removed any instance `--upgrade-path`.
- The `build`, `push` and `test-image` require folder param.
- Replace `--xmlrpc-port` with `--htt-port`.
- Updated Odoo CLI commands to use `--config="$ODOO_RC"` instead of `--config "$ODOO_RC"` for consistent quoting.

### Added

- Support SteamOS.
- Odoo 19.0 version folder.
- Set `pgvector/pgvector:pg16-trixie` as default postgres image.
- Added Python version condition to upgrade-util lib.

### Fixed

- Removed `ls-modules` and updated `list-modules`.
- Make task script grep `-P` free.
## 2025-08-22

### Added

- Support Arch Linux.
- Odoo Docker image healthcheck.
- On install the Odoo upgrade utils are cloned.
- Odoo Docker image ships with upgrade utils.
- Test the upgrade utils.
- Split `checkout-revision` into `load-revision`.
- Added `download-git-folder` command.
- Docker image supports linux arm64.

### Updated

- The `build.yml` workflow builds the Docker image.

### Fixed
- Change sysctl conf file.
- Add submodule will checout branch.

## 2025-07-15

### Added

- Export import website data with `export-website-data` and `import-website-data`.
- Odoo image scripts `setup-tests` and `run-tests`.
- Extended `test-project` with module tests.
- New command `exec` to run commands in containers.
- New env var to include and exclude modules for tests.
- Command `reset-venv`.
- Another Odoo image script `update-translations`.

### Fixed

- Check grep vs ggrep for Mac OS.
- Wrap system param env vars in odoo conf template.

### Updated

- Export import website data with translations.
- Updated install function to support *Fedora Linux*.

## 2025-05-16

### Added

- Odoo image env vars to set initial admin login and password.
- Added script `init-module` to Odoo image.
- Odoo image supports verify-ca as postgres ssl mode.

### Updated

- Rename `start-psql` to `psql` and `start-shell` to `shell`.
- Added code parameter to `shell` command.
- Renamed `install-native` to `install`.
- Removed `start queue`.
- Do not check version in module manifest files.
- Updated the `setup-mail` script.
- Make pg ssl mode the default.

### Fixed

- Wrappend ssh key env vars in `.env.template`.
- Set default value for smtp_port to 0.
- Improved regex pattern to match module manifest version.

### Removed

- Command `setup-mail-sql` is gone.
- Removed Odoo scripts as requirement.

## 2025-05-16

### Added

- Smtp connection vars for server mail.
- Add `coding-guidelines.py` to pre-commit for templates 18.0.
- New Docker image `odoo-mailgate`.
- Clone task file repo on install.

### Updated

- The env var `CLICK_ODOO_UPDATE` has been renamed to `AUTO_UPDATE_MODULES`.
- Support any container name with `logs <name>`.
- Added the compose vars.
- Import selected commands from taskfile repo.
- The help command supports a grep param.
- Moved develop instructions of images to main readme.

## 20205-04-28

### Added

- Added license files to Docker images.
- New Docker image `odoocli`.
- Refactored the `visualize-dependencies` command.
- Odoo image script `download-odoo-enterprise`

### Updated

- Distinct between git submodules and git folders.
- Docker ignore file selects only necessary files.
- Mark odoo and entprise git modules as shallow.
- Set empty default for Odoo image db filter
- Update `odoo/Dockerfile` with multi stage build

## 2025-03-20

### Added

- New commands to analyse odoo: `debug`, `record-with-py-spy` and `record-with-memray`.
- Integrated memray into the Odoo image.
- Added a separate readme file in images folder.

### Updated

- Renamed `test-container` to `test-project`.
- Rename `docker-compose` to `compose`.
- Renamed `init-git-submodule` to `clone-git-submdule`.
- Updated `*-git-subodule` commands to clone repos without git submodule.
- Renamed `image` to `images`.
- Renamed `-git-submodule` to `-git-folder`.

### Removed

- Removed all git submodules

## 2025-03-20

### Added

- Update module docs with `update-module-docs`.
- Added develop section with guied on how to update the repo templates.
- Config for pre-commit added.
- Added `versions` and `revisions` folder.
- The new command `save-version` stores the Odoo version files.

### Updated

- Changed base image to `python:3.12-slim-bookworm`.
- Renamed all task functions to match the naming pattern.
- Updated the repo templates for 16.0, 17.0 and 18.0.
- Renamed all files in `bin` folder.
- Renamed the `generate-*-docs` commands.
- The `checkout` command loads the Odoo version from the `versions` folder.
- Moved all revision definitions to the `revisions` folder.

### Removed

- Removed everything related to Kubernetes.
- Removed repo templates for 14.0 and 15.0.
- Removed any user/group definitions from image.
- These commands have been removed: `checkout-config-files`, `save-config`.
- These files have been removed: `.gitmodules`, `.python-version`.

### Fixed

- Missing dependency `rlPyCairo` in Docker image.

## 2025-02-20

### Fixed

- Escape double quotes for database name in create statement.

### Added

- Commands to update git submodules in batch `-status`, `-commit-all`, `-push`.
- Support `GITHUB_USERNAME` and `GITHUB_PERSONAL_ACCESS_TOKEN` in image.
- Install `pnpm` instead of `npm`.

### Updated

- Ensure that `image/scripts/setup-mail` and `scripts/setup-mail` have the same structure.
- Command `setup-mail` is tested with `test-container`.
- Renamed `scripts` to `bin`.
- Refactored the initialisation of the Odoo image.
- Removed xml header from snippet files.
- Switched from Python 3.11 to 3.12.

### Removed

- Remove Odoo patch scripts.
- Removed `node-less` and `npm` packages from image.

## 2025-01-27

### Added

- Build Docker image for `linux/amd64` and `linux/arm64`.
- Store and restore `.env` to pass store with `pass-store-dotenv` and `pass-restore-dotenv`.
- Init database with selected modules defined in `ODOO_INIT_ADDONS`.
- Enable mail server configuration from env vars.
- Support podman as container engine.
- Docker compose file is now a template `template-docker-compose`.
- Command to update module code with LLMs `llm-update`.
- Add LLM integration as feature to the README.

### Updated

- Ensure `templates/task` is using `uv`.
- Split functions in `entrypoint.sh` into multiple scripts.
- Ensure task file matches <https://taskfile.build> specification.
- Fallback to empty string for docker compose env vars.
- Renamed `DOCKER` to `CONTAINER` and `docker` to `container`.

### Fixed

- Set default `base,web` for server environment module.

## 2025-01-10

### Added

- Run the Odoo upgrade script with `upgrade-odoo`.
- Upgrade module code with `upgrade-module`.
- After switching version branch with `checkout` the new branch is pulled.
- Image shows revision date in settings page.
- Image supports env vars to initialize database.
- `test-docker` uses new env vars to initialize database.
- Test image features with `test-docker`.
- Extended usage section of the Image README file.
- Use prefixed `PG` env vars for database connection.
- Image supports auto update modules with click-odoo.
- New commands to manage snippets `disable-snippet` and `remove-snippet`.
- Support `MODULE_AUTO_INSTALL_DISABLED` for native path.
- Shallow checkout for submodules with option `shallow = true`.
- Replace `pip` with `uv`.

### Updated

- Command `test-xmlrpc` renamed to `test-xmlrpc`.
- Refactored `odoocli` cli.
- Added emojies to the README feature list.
- Rename `build` folder to `image`.
- Moved selected Python packages to `requirements.txt`.

### Fixed

- Append nested module paths to the addons path env var.

### Removed

- Removed `logo.png`.
- Removed `scripts/jsonrpc`.
- Removed commands `get-jsonrpc-session`, `odoo-checkin` and `odoo-checkout`.
- Removed `odoorpc` from requirements.txt.
- Removed packages for `psql`.
- Removed command `disable-auto-install`.

## 2024-12-16

### Added

- New commands `lint-module-repo` and `test-module-repo` to test all modules in repo.
- New test commands `task test-k8s` and `task test-docker` for CI.
- Run test commands on every push  and PR.
- Show GitHub action badge in README file.
- Odoo Build image load ssh private and public key to Odoo config. They can be used with `git_base`.
- Added command `show-revision`
- Added command `git-fetch`

### Updated

- All functions in `task` have been sorted and grouped.
- `checkout-revision` updates var in `.env` file.
- Replaced Mailhog with Mailpit
- Refactored Odoo revision scripts.

## 2024-11-27

### Added

There are new commands in the Odoo Build project:

- `task create-revision` ⁠David Denicolò I use this command to define a new Odoo Revision. Here is the latest: [https://github.com/Mint-System/Odoo-Build/blob/16.0/scripts/odoo_revision_16.0.20241125](https://github.com/Mint-System/Odoo-Build/blob/16.0/scripts/odoo_revision_16.0.20241125 "https://github.com/mint-system/odoo-build/blob/16.0/scripts/odoo_revision_16.0.20241125")
- `task start-kind` / `task start-minikube` to deploy a local Kubernetes cluster
- `task k8s-apply` to deploy Odoo to the Kubernetes cluster
- `task create-module` / `task generate-module-model` / `generate-module-security` for bootstraping new modules
- `task list-revisions` to list the available revisions.
- The config folder has been removed. When starting Odoo with `task start native` the `odoo.conf.template` will be templated with env vars.
- `task test-json-rpc` has now a model parameter.

## 2024-11-13

### Added

- Boostrap modules with `task create-module|generate-module-model|generate-module-security`
- Updated module templates in `templates`
- Start and deploy to Minikube (Kubernetes) `task start-minikube|init-minikube` see `k8s` folder for details
- Removed `compose` in favor of `docker compose` plugin
- Updated troubleshooting section

## 2025-09-12

### Changed

- Renamed `remove-module` to `uninstall-module` for consistency with Odoo terminology.
