# Contributing to RubyChain

Thanks for your interest in contributing!

## Development setup

1. Fork and clone the repository.
2. Create a branch: `git checkout -b feat/my-feature`.
3. Make your change.
4. Run the examples that use it:

```bash
cd examples/algorithm
ruby kruskal.rb
```

There is no automated test suite yet, so include the commands you ran and their output in your pull request.

## Bugs and features

Search the [existing issues](https://github.com/messeb/RubyChain/issues) first, then use the matching issue template.

## Pull requests

1. Keep each pull request focused on one change.
2. Add an entry to `CHANGELOG.md` under `[Unreleased]`.
3. Open the pull request against `master`.

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `docs:`, `chore:`.
