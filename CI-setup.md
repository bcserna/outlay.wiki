# Travis CI setup

### Task
Set up continuous integration for the project, so that new commits are automatically built and pull request are checked.

### Summary of changes
- The Travis config file was added, this had to account for the *unusual* setup of the project, where the root of the Android project does not correspond to the root of the Git repository, but is instead nested inside another, additional `outlay` folder. We decided not to change this, but fix it by adopting the Travis config to it.
- The Gradle build files had apk signing options in them, these had to be adjusted so that Travis builds can run without a keystore file present in the repository.
- Since this was a build system task, the project's Gradle version has been updated from the very old `2.14.1` to the latest stable `3.5`.
- Continuing the last note, we've added some configuration options to the `gradle.properties` file, cutting down build times significantly, by just about 17 seconds out of the old total of 69 seconds (on repeated builds) on one machine where the benchmarking was done, a 25% improvement.

### Contributors
- [zsmb13](https://github.com/zsmb13)

### Reviewers
- [bcserna](https://github.com/bcserna)

### Conclusion
- The Travis integrations have made our later changes and pull requests more trustworthy, and worked well so far.
- Unfortunately, the build optimizations don't seem to make a difference for the Travis builds, but make local builds more convenient.
- The Travis build only does a simple build of the project so far; as there are no tests present, it doesn't launch an emulator or run the Gradle tasks related to testing. This can be easily added later when tests will be present.
