# Gluu mobile test runners

This public repository hosts Android and iPhone device jobs for Factory.

The manually dispatched **Mobile runner smoke** starts one device per platform in parallel and opens the system Settings app. It uses standard GitHub-hosted runners. It takes no app data, model credentials, or other secrets.

## References

- [GitHub-hosted runner labels](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job)
- [Workflow dispatch endpoint](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event)
- [Pinned Android emulator action](https://github.com/ReactiveCircus/android-emulator-runner/tree/a421e43855164a8197daf9d8d40fe71c6996bb0d)
- [GitHub macOS 15 runner image](https://github.com/actions/runner-images/blob/main/images/macos/macos-15-arm64-Readme.md)


## Factory campaign workflow

`agent-testers.yml` and its runtime files come from [mobile-agent-testers revision 8922361](https://github.com/pierridotite/mobile-agent-testers/tree/892236153e3d0e1788267588dbff41456d2d5f6e) under the included MIT license. The campaign accepts manual or Factory dispatch. It stops at setup until this repository has its own results encryption public key. Model campaigns also need an approved model endpoint and a scoped workflow secret.

- [Upstream workflow privacy model](https://github.com/pierridotite/mobile-agent-testers/blob/892236153e3d0e1788267588dbff41456d2d5f6e/PRIVACY.md)
- [GitHub tag lookup for Factory dispatch](https://docs.github.com/en/rest/git/refs#get-a-reference)
