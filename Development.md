Currently [the oit repository](https://github.com/online-inquiry-tool/oit) has two branches: [`main`][main] and [`next`][next]. All modifications are done with pull requests targeted to [`next`][next]. When it's decided that a new release is needed a pull request to merge [`next`][next] into [`main`][main] is created and merged. Then [`next`][next] will be pulled on par with [`main`][main] and new development cycle begins. The idea is that old versions are not maintained and only the latest version should be used, though old versions are available in case there's a need for them.

Below is an illustration of imaginary development starting from version `v15.0.0` (read from bottom to top). Red lines illustrate feature and fix branches which are merged into [`next`][next] branch (green). Release candidate versions (for example: `v15.0.1-rc.1`) are built from [`next`][next]. When a release is wanted [`next`][next] is merged into [`main`][main] (blue) and a release version is built (for example: `v15.1.0`).

![oit-branches](https://user-images.githubusercontent.com/49225291/173805571-d8a728cd-d2bd-4420-9da1-77644ac5d933.png)

We use [Conventional Commits](https://www.conventionalcommits.org/) to support release build automation which creates releases with [Semantic Versioning](https://semver.org/). Pull requests are also built automatically and after a successful build a link to test your changes is provided.

All builds happen automatically when a branch is updated or a pull request is created or updated. Pull requests' builds are only seen on the pull request's own page. Release candidates and releases are listed on [the releases page](https://github.com/online-inquiry-tool/oit/releases).

### Making releases

Releases are built by merging [`next`][next] into [`main`][main]. You have to be an admin or a maintainer to make a release. Simplest way to do that is to open [`main`][main] branch when a release is needed. It should show a message saying "This branch is N commits behind next" where "N commits behind" is a link.

![Screenshot_20220616_121448](https://user-images.githubusercontent.com/49225291/174037561-efb0a82c-791e-4a9b-9f1e-fceb6f742de7.png)

Click on the "N commits behind" link and then click the "Create pull request" button. Merge the pull request, wait for the automated build to complete and you're done.

### Upscaling the development model

In the case of current development model getting too restrictive the model can be changed. Firstly, if there's a lot of separate pull requests coming in and it feels like release candidate builds are spamming the release page, separate integration branches could be used to bundle changes before merging them to [`next`][next]. Additional maintenance burden of integration branches should be minimal. It's also possible to change automatic builds of [`next`][next] to be manually triggered. Secondly, if there's a wish for supporting old releases, release branches could be used. Supporting old releases adds a lot of maintenance burden as all fixes have to be back ported to supported old releases.

[main]: https://github.com/online-inquiry-tool/oit/tree/main
[next]: https://github.com/online-inquiry-tool/oit/tree/next
