Currently [the oit repository](https://github.com/online-inquiry-tool/oit) has two branches: [`main`][main] and [`next`][next]. All modifications are done with pull requests targeted to [`next`][next]. When it's decided that a new release is needed a pull request to merge [`next`][next] into [`main`][main] is created and merged. Then [`next`][next] will be pulled on par with [`main`][main] and new development cycle begins.

We use [Conventional Commits](https://www.conventionalcommits.org/) to support release build automation which creates releases with [Semantic Versioning](https://semver.org/). Pull requests are also built automatically and after a successful build a link to test your changes is provided.

All builds happen automatically when a branch is updated or a pull request is created or updated. Pull requests' builds are only seen on the pull request's own page. Release candidates and releases are listed on [the releases page](https://github.com/online-inquiry-tool/oit/releases).

Below is an illustration of imaginary development starting from version `v15.0.0` (read from bottom to top). Red lines illustrate feature and fix branches which are merged into [`next`][next] branch (green). Release candidate versions (for example: `v15.0.1-rc.1`) are built from [`next`][next]. When a release is wanted [`next`][next] is merged into [`main`][main] (blue) and a release version is built (for example: `v15.1.0`).

![oit-branches](https://user-images.githubusercontent.com/49225291/173805571-d8a728cd-d2bd-4420-9da1-77644ac5d933.png)

[main]: https://github.com/online-inquiry-tool/oit/tree/main
[next]: https://github.com/online-inquiry-tool/oit/tree/next
