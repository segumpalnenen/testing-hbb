# testing-hbb

Public build runner. This repository only contains the GitHub Actions
workflow that builds the APK from the private source repository and
publishes it to the rolling `latest` release.

Trigger: `repository_dispatch` event `build`, or manual
`workflow_dispatch`.
