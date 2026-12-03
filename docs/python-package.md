# Test and publish Python package

[`.github/workflows/python-package.yaml`](../.github/workflows/python-package.yaml)

Lints, builds and publishes a [Poetry](https://python-poetry.org/) project to PyPI. The project
needs a `pyproject.toml` and a `poetry.lock`; `setup.py` and `requirements*.txt` are not used.
At publish time the version in `pyproject.toml` is replaced with the release tag (`v1.2.3` becomes
`1.2.3`) or, for preview releases, with `0.0.1-dev-<run number>`.

Publishing uses [PyPI trusted publishing](https://docs.pypi.org/trusted-publishers/) (OIDC). There
are no tokens or secrets.

## Usage

```yaml
jobs:
  test-and-publish:
    name: Test and publish
    uses: significa/actions/.github/workflows/python-package.yaml@main
    permissions:
      contents: read
      id-token: write
    with:
      lint_command: make lint
```

The calling job must grant `id-token: write`, otherwise the publish job cannot request an OIDC token.

## PyPI trusted publisher setup

On PyPI, open the project's *Publishing* settings (or *Your projects → Publishing* to add a pending
publisher for a project that does not exist yet) and add a GitHub publisher:

| Field | Value |
| --- | --- |
| PyPI Project Name | the `name` in `pyproject.toml` |
| Owner | the GitHub organisation, e.g. `significa` |
| Repository name | the repository calling this workflow |
| Workflow name | the **calling** workflow file in that repository, e.g. `ci-cd.yaml` (not `python-package.yaml`) |
| Environment name | `pypi` (or the `publish_environment` input) |

Then create the environment in the repository under *Settings → Environments*, optionally
restricted to protected branches and tags.

## Inputs

- `python_version` (default `3.11`)
- `poetry_version` (default: latest)
- `install_command` (default `poetry install`)
- `lint_command` (default: `ruff check` and `ruff format --check` through `poetry run`)
- `publish_to_pip` (default `true`)
- `publish_preview_releases_branch_name` (default `main`)
- `publish_environment` (default `pypi`)
