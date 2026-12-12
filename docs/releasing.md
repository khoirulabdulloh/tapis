# Releasing

1. **Bump the version** in both `pyproject.toml` and `noise_filter/__init__.py` (CI reads the
   installer version from `pyproject.toml`).
2. **Update [CHANGELOG.md](../CHANGELOG.md)**: move the *Unreleased* entries under the new version
   with today's date, and add the compare link at the bottom.
3. **Merge** the pull request into the default branch. CI must be green.
4. **Create a draft GitHub release** with tag `vX.Y.Z` on the default branch, title
   `Tapis vX.Y.Z`, and the changelog section as the notes (in English). Releases become
   immutable once published, so nothing can be added afterwards.
   Create it only after the version bump is merged: the tag must point to that merge commit
   (v0.12.1 was tagged on the 0.12.0 commit and shipped a 0.12.0 installer).
5. **Build the installer onto the draft:** run the *CI* workflow by hand on the default branch
   (Actions, *Run workflow*) with the tag `vX.Y.Z`. It builds `Tapis-Setup-X.Y.Z.exe` and
   attaches it to the draft, usually within about 15 minutes. It refuses if the version in
   `pyproject.toml` does not match the tag or the release is not a draft.
6. **Check** that the file is on the draft, then **publish** the draft.

AI model updates do not need an app release: the weekly training workflow publishes new models
that every app downloads on its next update check.

## Versioning

[Semantic Versioning](https://semver.org/): a new feature bumps the minor version (0.9.0 → 0.10.0),
a fix bumps the patch version (0.9.0 → 0.9.1). 1.0.0 will mark the end of the beta.
