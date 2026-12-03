# Contributing

## Local setup

This add-on is developed against a real DDEV project, since it has no
meaningful behaviour outside one.

```shell
mkdir my-test-extension && cd my-test-extension
composer init --name=vendor/my-test-extension --type=typo3-cms-extension --no-interaction
ddev config --project-type=php --docroot=public --webserver-type=apache-fpm --project-name=my-test-extension
ddev add-on get /path/to/your/ddev-typo3-multi-version-extension/checkout
ddev restart
ddev install all
```

`ddev add-on get` accepts a local path, so changes in your checkout are picked
up on the next `ddev add-on get` / `ddev restart` without publishing anything.

## Tests

Automated tests use [bats-core](https://bats-core.readthedocs.io/) and its
`bats-assert`, `bats-file` and `bats-support` helpers. On macOS, install them
with Homebrew (the helpers live in the `bats-core` tap):

```shell
brew install bats-core
brew tap bats-core/bats-core
brew install bats-assert bats-file bats-support
```

Without the helpers, bats aborts in `setup()` and only reports
`Executed 0 instead of expected N tests`.

Run the suite locally from the repository root:

```shell
bats ./tests/test.bats
# Exclude release tests:
bats ./tests/test.bats --filter-tags '!release'
# Run the heavy end-to-end install tests too (skipped by default):
RUN_DDEV_INSTALL=true bats ./tests/test.bats
```

CI runs the same suite via `ddev/github-action-add-on-test` on every pull
request, against both the stable and `HEAD` DDEV releases. The end-to-end
install tests run there only nightly and on manual runs, to keep pull requests
fast.

`tests/MANUAL_TESTING_CHECKLIST.md` tracks exploratory coverage against a real
extension that the automated suite does not reach - update it alongside a
change when it touches behaviour the checklist exercises.

## Linting

Shell scripts are checked with [shellcheck](https://www.shellcheck.net/) at
severity `warning` (`lint.yml`). Run it locally from the repository root:

```shell
shellcheck -s bash -S warning .setup/scripts/*.sh commands/web/* commands/web/.install-* commands/host/*
```

## Commit messages

Conventional commits: `<type>: <description>` (`feat`, `fix`, `refactor`,
`docs`, `test`, `chore`, `ci`), describing the change rather than the ticket
that triggered it.

## Files with a `#ddev-generated` marker

Anything shipped under `.ddev/` with a `#ddev-generated` marker is overwritten
on every `ddev add-on get` update - see
[Updating](README.md#updating). Keep that in mind when editing
`commands/`, `.setup/scripts/`, `.setup/templates/` or the compose files: a
change there ships to every consumer's project on their next update.

## Pull requests

Open the PR against `main`. CI must pass (`tests.yml`) before merge.
