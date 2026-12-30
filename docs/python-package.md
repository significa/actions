# Test and publish Python package

[`.github/workflows/python-package.yaml`](../.github/workflows/python-package.yaml)

Lints, builds and publishes a [Poetry](https://python-poetry.org/) project to PyPI. The project
needs a `pyproject.toml` and a `poetry.lock`; `setup.py` and `requirements*.txt` are not used.
At publish time the version in `pyproject.toml` is replaced with the release tag (`v1.2.3` becomes
`1.2.3`) or, for preview releases, with `0.0.1-dev-<run number>`.

Publishing uses [PyPI trusted publishing](https://docs.pypi.org/trusted-publishers/) (OIDC). There
are no tokens or secrets.

## Usage

PyPI [does not support trusted publishing from reusable
workflows](https://docs.pypi.org/trusted-publishers/troubleshooting/#reusable-workflows-on-github),
so this workflow only lints and builds. It uploads the distributions as an artifact, and the
upload to PyPI runs in a job defined **in the calling workflow**:

```yaml
jobs:
  test-and-build:
    name: Test and build
    uses: significa/actions/.github/workflows/python-package.yaml@main
    with:
      lint_command: make lint

  publish:
    name: Publish to PyPI
    needs: test-and-build
    if: needs.test-and-build.outputs.publish == 'true'
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write # PyPI trusted publishing (OIDC)
    concurrency:
      group: ${{ github.workflow }}-${{ github.ref }}-pypi-publish
      cancel-in-progress: false
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: ${{ needs.test-and-build.outputs.artifact_name }}
          path: dist/

      - uses: pypa/gh-action-pypi-publish@release/v1
```

Copy the `publish` job as it is. Its `environment` must match the environment configured in the
PyPI trusted publisher.

## Publishing setup

Publishing needs two things: a GitHub environment that controls which refs can publish, and a PyPI
trusted publisher that trusts that environment.

### 1. GitHub environment

PyPI's trusted publisher cannot restrict branches or tags (unlike AWS or GCP OIDC trust policies,
there is no `sub` condition). The environment's deployment rules are what limit publishing to the
right refs. Without them, any branch able to run the calling workflow, including one with an edited
workflow, could publish.

In the repository, go to *Settings → Environments → New environment*, name it `pypi` (the `environment` of
the `publish` job) and configure:

| Setting | Value |
| --- | --- |
| Deployment branches and tags | *Selected branches and tags*, with a **branch** rule `main` (preview releases, or the value of `publish_preview_releases_branch_name`) and a **tag** rule `v*` (releases) |
| Required reviewers | We recommend to leave it off |
| Prevent self-review | Only relevant with required reviewers |
| Wait timer | Off |
| Allow administrators to bypass configured protection rules | Off, so the rules also apply to admins |
| Environment secrets and variables | None; OIDC needs no secrets |

If the environment does not exist, GitHub creates it on the first run **with no rules**, so create
and configure it before the first publish.

### 2. PyPI trusted publisher

On PyPI, open the project's *Publishing* settings (or *Your projects → Publishing* to add a pending
publisher for a project that does not exist yet) and add a GitHub publisher:

| Field | Value |
| --- | --- |
| PyPI Project Name | the `name` in `pyproject.toml` |
| Owner | the GitHub organisation, e.g. `significa` |
| Repository name | the repository calling this workflow |
| Workflow name | the **calling** workflow file in that repository, e.g. `ci-cd.yaml` (not `python-package.yaml`) |
| Environment name | `pypi` (the `environment` of the `publish` job) |

Once the publisher is in place, remove any leftover `TWINE_USERNAME`, `TWINE_PASSWORD` or
`PYPI_TOKEN` repository secrets, and revoke the old token on PyPI.

## Inputs

- `python_version` (default `3.11`)
- `poetry_version` (default: latest)
- `install_command` (default `poetry install`)
- `lint_command` (default: `ruff check` and `ruff format --check` through `poetry run`)
- `publish_to_pip` (default `true`)
- `publish_preview_releases_branch_name` (default `main`)
- `artifact_name` (default `python-package-distributions`)

## Outputs

- `publish`: `'true'` when distributions were built for publishing.
- `version`: the version the distributions were built with.
- `artifact_name`: the artifact holding `dist/`.
