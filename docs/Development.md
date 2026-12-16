Development
===

How to develop the Odoo Build project.

## Build and publish container image

Ensure the host machine can build [multi-platform images](https://docs.docker.com/desktop/features/containerd/#build-multi-platform-images).

Checkout latest revision of the Odoo version.

```bash
task checkout-latest-revision
```

Build and publish the Odoo image.

```bash
task build images/odoo --push
```

## Create Odoo revision

Check the latest official Odoo image tag on <https://hub.docker.com/_/odoo/tags>.

Note the revision date an run this script to create, tag and push the revisions:

```bash
revision="20261215"

# Create revisions
while IFS= read -r version; do
    [[ -z "$version" ]] && continue
    echo "Create revision: $version.$revision"
    task checkout "$version"
    task create-revision "$version.$revision"
    git add --all
    task commit-and-push-revision "$version.$revision"
done < <(task list-versions | sed '/13.0/d' | sed '/14.0/d')
```

Replace image references in the docs.

```bash
OLD="20261123"
NEW="20261215"

sed -i "s/$OLD/$NEW/g" ./images/odoo/README.md
```

Update revision docs with:

```bash
task update-revisions-doc
```

Commit and push the changes.

## Update the registered repos

All repos in `.gitmodules` are updated in three steps: switch to the branch, pull it and store the
resulting commits in `versions/$ODOO_VERSION`.

Switch every repo to the branch and pull it.

```bash
task switch-git-folder $ODOO_VERSION .
task pull-git-folder $ODOO_VERSION .
```

Write the current commit of every repo to `.gitmodules` and copy it to `versions/$ODOO_VERSION`.

```bash
task save-version
```

`task checkout $ODOO_VERSION` switches all repos to the branch and does not pin a commit, so it can run
before or after this sequence.

Commit the updated `versions/$ODOO_VERSION/.gitmodules`.

### Why `.gitmodules` needs the commit

The `branch` alone is not enough. `task download-git-folder` reads `commit` and downloads
`archive/<commit>.tar.gz`, there is no fallback to the branch. `checkout-git-folder` and
`bin/update-modules-doc` read it as well.

Because `save-version` writes the commit of the working tree, the recorded commit is whatever the repos
were on when it ran. Run it after pulling, not before.

## Update repo template from OCA repo template

Prepare the enviroment:

```bash
export VERSION=20.0
source .venv$VERSION/bin/activate
uv tool install copier
```

Run copier to copy the OCA template files:

```bash
copier copy --UNSAFE https://github.com/OCA/oca-addons-repo-template.git "templates/$VERSION"
```

Answer with:

- Version: `$VERSION`
- Organisation slug: `Mint-System`
- Organisation name: `Mint System GmbH`
- Repo slug: `template`
- Accepts default for all remaining questions.

Remove unnecessary linter files.

```bash
cd "templates/$VERSION"
rm .copier-answers.yml
rm .pylintrc-mandatory
rm README.md
rm renovate.json
rm checklog-odoo.cfg
```

Copy the `templates/$VERSION/.github` from last version.

```bash
rm -rf .github
cp -r ../19.0/.github .
```

Extend the `templates/$VERSION/.gitignore` with:

```txt
# Odoo Build
tmp
prompt.md

```

In `.pre-commit-config.yaml` remove the mandatory `pylint_odoo` rule:

```yaml
  - id: pylint_odoo
    args:
      - --rcfile=.pylintrc-mandatory
```

Then set `https://www.mint-system.ch/` as arg for `oca-fix-manifest-website`.

In `.ruff.toml` at line 1 enter:

```toml
line-length = 120
```

Template the server tools repo and run the linter:

```bash
task generate-repo-docs addons/server_tools
cd addons/server_tools
task all
```

The first run of the linter will take some time.

Refine the templates based on the linter results.