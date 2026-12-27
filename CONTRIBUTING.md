# Contributing

Thanks for contributing to this template. Please also read the [Code of Conduct](.github/CODE_OF_CONDUCT.md).

## Getting started

After cloning, run the setup recipe from the `Justfile`:

```bash
just get-started
```

This installs the pre-commit hooks, syncs the `uv` environment, and installs the project in editable mode.

## Checks

Before opening a pull request, run the checks that apply to your change:

```bash
just lint-py
just fmt-all
just pre-commit-run
```

## Pull requests

- Keep each pull request focused on one change and fill in the pull request template.
- Link any related issue and describe what you tested.
- Update the README when setup or usage changes.

## Security

Do not open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).
