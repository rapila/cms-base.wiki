# Version Control Strategy

## The `master` Branch

The master branch is reserved for development that happens on the next major or minor version to be released (See [[Version Management|Contributor-Version-Management]] for details).

## Current Version Branches

There is also a branch for the current minor version of each major version. Changes always happen in trunk (except for the case noted below) and MAY be back-ported (if sensible) to the branch of the current minor version of the current major version.

## Future Version Branches

Backwards-incompatible API changes always have to come in a new major version. If the next version to be released happens to be a minor version (and this has already been designated), a branch should be introduced for the development of the next major version.

## Naming

The Release branches always follow the pattern `release-major.minor`, e.g. `1.0`, `1.1`, `2.0`.

Release tags are named after the complete version number including ReleaseNo, e.g. `1.0.0`, `1.0.1`, `1.1.1`, without any prefix or suffix.