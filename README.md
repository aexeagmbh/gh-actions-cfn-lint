# gh-actions-cfn-lint

This action runs cfn-lint with the cfn-lint-ax rules enabled (see below).


## Requirements

- A Linux or macOS runner. Windows runners are not supported.
- Python as `python` on the `PATH`, with the `venv` module (on Debian/Ubuntu: the `python3-venv`
  package), e.g. via `actions/setup-python`. cfn-lint declares the Python versions it supports in
  its package metadata (currently `>=3.11,<3.16`), and pip will not install it outside that range.
  Pin a supported minor version such as `python-version: "3.14"` rather than `3.x`, which picks up
  a new Python release before cfn-lint supports it. Avoid Python 3.14.1: networkx, which cfn-lint
  needs, excludes that release. The action's tests cover Python 3.11 to 3.15 (see [Tests](#tests)).


## Versions

The action installs exact versions of cfn-lint, cfn-lint-ax and their dependencies, checked
against hashes, from `requirements.txt`. That file is compiled from the ranges in
`requirements.in`:

```sh
uv pip compile requirements.in --universal --python-version 3.11 --generate-hashes --output-file requirements.txt
```

`--universal` resolves for every Python from 3.11 on, pinning a package once per Python version
where one version can't serve them all. uv also reads `pyproject.toml`, which makes it skip
releases younger than 7 days (see below). That needs uv 0.9.25 or newer; older versions ignore
the file. Compile against PyPI: if your uv config sets another default index, add
`--default-index https://pypi.org/simple`, but not `--no-config`, which would skip
`pyproject.toml` too. If your uv config adds further indexes, which `--default-index` leaves in,
compile with `--no-config --exclude-newer "7 days" --exclude-newer-package cfn-lint-ax=false`
instead, and put back the header of `requirements.txt`, which then lists these flags. Another
index can add md5 hashes, which pip refuses.

Dependabot updates `requirements.txt` daily, and its pull requests merge by themselves when the
tests pass. An update takes the newest release that is at least 7 days old, so a broken release
has time to be yanked or fixed first. Two settings do this together: the cooldown in
`.github/dependabot.yml` decides when a package is due, and `exclude-newer` in `pyproject.toml`
makes uv pick a release old enough. The cooldown alone would take the newest release, however new.
cfn-lint-ax, our own package, is exempt from both and comes the next day, unless it needs a
dependency release younger than 7 days: then it waits until that release is 7 days old.

To take a younger release, such as an urgent fix, add `<package> = false` to
`exclude-newer-package` in `pyproject.toml`, compile with `-P <package>`, and commit both files.
Exempt any young release that the package needs as well. Remove the entry once the release is 7
days old; until then, Dependabot takes each new release of that package without waiting. An
exemption on the command line doesn't last: the next compile or Dependabot update goes back to
an older release.

Dependabot stays within the ranges in `requirements.in` and never changes them. Repositories using
the action from `@main` get an update when it merges; repositories that pin the action to a commit
get it when they move the pin.

`requirements.in` caps the major versions of cfn-lint and cfn-lint-ax. Moving a cap means editing
`requirements.in` and compiling again.

`--python-version` is the oldest Python the action supports. Once cfn-lint or one of its
dependencies drops that Python in a release, Dependabot can't take that release: it pins the new
version for every Python from `--python-version` on, and its daily job fails with
`dependency_file_not_resolvable`. The other packages still get their updates. To take the release,
raise `--python-version` to the new minimum and compile again without `--upgrade`, so the pins
stay and Dependabot brings the updates. Also move the test matrix and the Python versions in this
README. While cfn-lint itself still supports the old Python, raising it is a choice: the
alternative is to leave the job failing, and the release held back, until cfn-lint drops that
Python too.


## Tests

`.github/workflows/test.yml` runs the action on every Python from 3.11 to 3.15, with two fixtures
in `test/`. `templates-only` is the supported setup: a `.cfnlintrc` with only `templates`.
`user-config` has `append_rules` in `~/.cfnlintrc` next to the action's flag, which must not break
the run. Each lints a template that must pass, then two that must fail, each breaking a rule from
only one of the two cfn-lint-ax packs.


## Inputs

### `working-directory`

**Optional** Specifies the working directory where the commands are run.


## Configuring cfn-lint

The action passes nothing but the rule packs (see below) to `cfn-lint`; everything else cfn-lint
reads from `.cfnlintrc` (or `.cfnlintrc.yaml` / `.cfnlintrc.yml`) in the directory given by the
`working-directory` input (default `./`). That file must list the templates to lint under
`templates`. Without it, cfn-lint reads a template from stdin, which is empty in CI, and fails with
`E1001 'Resources' is a required property`.

The action enables both cfn-lint-ax packs itself, with
`cfn-lint --append-rules cfn_lint_ax.rules cfn_lint_ax.serverless_rules`. Your `.cfnlintrc` lists
`templates` and any other settings, but no `append_rules`:

```yaml
templates:
  - "**/*.template.yaml"
```

Without `merge_configs`, the command-line `--append-rules` replaces `append_rules` from config
files, so you can't add rule modules that way. With `merge_configs: true`, a `~/.cfnlintrc` that
lists the packs fails with `DuplicateRuleError`.

cfn-lint 1.59.0 and later refuse `append_rules` and `output_file` in the project's `.cfnlintrc`, the
one they find in the working directory (`'append_rules' cannot be set in …/.cfnlintrc`), so neither
belongs there. `~/.cfnlintrc` may still set `append_rules`.

To run the rules locally, use
`cfn-lint --append-rules cfn_lint_ax.rules cfn_lint_ax.serverless_rules`, or put `append_rules` in
`~/.cfnlintrc`, which also covers the editor plugin.

The rules are listed in [aexeagmbh/cfn-lint-rules](https://github.com/aexeagmbh/cfn-lint-rules).


## Example usage

```yaml
uses: aexeagmbh/gh-actions-cfn-lint@main
with:
  working-directory: ./foo
```
