# Release instructions for `scancode-action`

## Versions

Each release has a version tag following [Semantic Versioning](https://semver.org/), such as `v1.2.0`, and the major tag, such as `v1`, points to the latest release of that major version:

- Major, `v2.0.0`: a breaking change, such as a removed or renamed input, or a ScanCode.io release with breaking changes.
- Minor, `v1.3.0`: a new feature, or a new ScanCode.io release without breaking changes.
- Patch, `v1.2.1`: a bug fix.

## Use a new ScanCode.io release

When a new ScanCode.io release is published, update its image in a pull request:

- `action.yml`: the `scancodeio-image` default, with its tag and digest
- `azure-pipelines/scancode-template.yml`: the `scancodeioImage` default, same value
- `README.md`: the "Install extra packages" example
- `.github/workflows/ci.yml`: the `extra-packages` job, same as the README example

Get the digest of the image:

```sh
docker buildx imagetools inspect ghcr.io/aboutcode-org/scancode.io:vx.x.x-full
```

Once merged, release a new minor version, or a new major version if the ScanCode.io release has breaking changes.

## Release a new version

Tag the release on `main`, then move the major tag to it:

```sh
VERSION=v1.3.0  # <- Set the new version here
MAJOR=v1        # <- Set its major tag here
git switch main
git pull
git tag --annotate $VERSION --message "$VERSION"
git push origin $VERSION
git tag --force --annotate $MAJOR --message "$MAJOR" "$VERSION^{commit}"
git push --force origin $MAJOR
```

Create the [GitHub release](https://github.com/aboutcode-org/scancode-action/releases/new) from the tag, with "Generate release notes".

For a new major version, use the new major tag, such as `MAJOR=v2`, and update the `@v1` references in the README files. The `v1` tag stays on the latest `v1` release.
