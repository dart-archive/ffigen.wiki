Release checklist:

1. Commit is merged on `master` branch and all Dart CI checks are green.
2. The version number is bumped in `pubspec.yaml` and `CHANGELOG.md` has an entry describing the changes.
   * We follow semantic versioning. Breaking changes require a major version number increase.
3. Pull `master` in a local check out, and double check there are no local changes.
4. Run `dart pub publish`.
5. ...
6. Happy users!