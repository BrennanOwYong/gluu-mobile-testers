# Gluu mobile test runners

This public repository hosts Android and iPhone device jobs for Factory.

The manually dispatched **Mobile runner smoke** starts one device per platform in parallel and opens the system Settings app. It uses standard GitHub-hosted runners. It takes no app data, model credentials, or other secrets.

## References

- [GitHub-hosted runner labels](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job)
- [Workflow dispatch endpoint](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event)
- [Pinned Android emulator action](https://github.com/ReactiveCircus/android-emulator-runner/tree/a421e43855164a8197daf9d8d40fe71c6996bb0d)
- [GitHub macOS 15 runner image](https://github.com/actions/runner-images/blob/main/images/macos/macos-15-arm64-Readme.md)

