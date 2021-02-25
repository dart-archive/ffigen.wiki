Describes the branching strategy of this repository.

## master (Dart dev, package prereleases / Dart beta, package previews)

`package:ffigen` targets new `dart:ffi` features as they become available.
To enable targeting new `dart:ffi` features right away, the [master branch](https://github.com/dart-lang/ffigen/tree/master) tracks the [Dart dev channel](https://dart.dev/tools/sdk/archive#dev-channel).
The CI build this branch and pull requests against the latest Dart dev release.
We make [prereleases](https://dart.dev/tools/pub/publishing#publishing-prereleases) from this branch.

The weeks before Dart stable is coming out, there are Dart beta-releases on the [Dart beta channel](https://dart.dev/tools/sdk/archive#beta-channel).
We change the CI to build this branch against the latest Dart beta release.
In this stage, we make [previews](https://dart.dev/tools/pub/publishing#publishing-previews) from this branch.

## stable (Dart stable, package stable releases)

The [stable branch](https://github.com/dart-lang/ffigen/tree/stable) tracks the [Dart stable channel](https://dart.dev/tools/sdk/archive#stable-channel).
The CI build this branch and pull requests against the latest Dart stable release.
When a new Dart stable is released, we merge the `master` branch into this branch.

## Pull requests

Pull requests that work only on Dart dev or Dart beta should go on the `master` branch.

Pull requests that work on Dart master can be made on the `stable` branch to be able to release a new stable version of the package before a new stable version from Dart is released.
We merge these changes back into `master`.