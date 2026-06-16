# Publishing to PyPI

Releases are published by the `.github/workflows/publish.yml` workflow using PyPI Trusted Publishing (OIDC). No API token is stored anywhere.

## One-time setup

1. **PyPI** — https://pypi.org/manage/project/jellyfishlights-py/settings/publishing/
   Add a trusted publisher:
   - Owner: `vinenoobjelly`
   - Repository: `jellyfishlights-py`
   - Workflow filename: `publish.yml`
   - Environment name: `pypi`

2. **GitHub** — Repo → Settings → Environments → create `pypi`
   (optional: require a reviewer so releases can't fire without approval)

## Release checklist

1. Bump `version` in `pyproject.toml` (PyPI rejects re-uploads of an existing version).
2. Update `README.md` if needed — it ships with each release and re-renders on the PyPI project page.
3. Commit:
   ```
   git commit -am "Release vX.Y.Z"
   git push
   ```
4. Tag and push:
   ```
   git tag vX.Y.Z
   git push --tags
   ```
5. Watch the **Publish to PyPI** workflow in the Actions tab.
   - `build` produces sdist + wheel
   - `publish` uploads via OIDC (approve in the `pypi` environment if you required a reviewer)
6. Verify at https://pypi.org/project/jellyfishlights-py/

## Manual run

The workflow also supports `workflow_dispatch` from the Actions tab if you need to re-run a publish without pushing a new tag (still subject to PyPI's no-overwrite rule).
