# TAVRYNT — Public Android releases

This repository publishes **APK release files only** for the TAVRYNT Android app. Application source code remains in the private repository [tavrynt-next](https://github.com/abu600x-create/tavrynt-next).

## Download

- [Latest release and APK](https://github.com/abu600x-create/tavrynt-releases/releases/tag/apk-latest)
- [All releases](https://github.com/abu600x-create/tavrynt-releases/releases)

## Update metadata contract

The Android app reads the GitHub Releases API endpoint:

`https://api.github.com/repos/abu600x-create/tavrynt-releases/releases/tags/apk-latest`

The release description contains `TAVRYNT_VERSION_CODE=<integer>` and `TAVRYNT_VERSION_NAME=<semver>`. Each release attaches an APK named `TAVRYNT-<version>.apk`.

## Publication

Builds and tests run in the private source repository. A repository-scoped GitHub Actions secret named `TAVRYNT_RELEASES_TOKEN` is required there to publish the tested APK to this public repository. The token needs Contents: Read and write access to this repository only.

No source code, signing keys, credentials, or private configuration belong in this public repository.
