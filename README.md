# AzurLane Modded Releases

Automated builds of the Azur Lane modded APK.

- Builds run on a schedule and can also be started manually (`workflow_dispatch`).
- Four final APKs are produced: LSPatch and direct-injection variants for both
  `publicCheat` and `cheat`.
- Packages are test-signed.
- APKs are uploaded to a **draft** release; the workflow never publishes it.
- Download the latest APK from [Releases](../../releases).
- This repository does not contain the build sources.
