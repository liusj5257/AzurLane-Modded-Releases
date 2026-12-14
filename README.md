# AzurLane Modded Releases

Automated builds of the Azur Lane modded APK.

- Builds run on a schedule and can also be started manually (`workflow_dispatch`).
- Four final APKs are produced: LSPatch and direct-injection variants for both
  `publicCheat` and `cheat`.
- Before signing, the base APK overlays the public `azurlane_anti_name`
  `AssetBundles` tree (chargeicon/props/updatebg).
- Pass `force_repack=true` when only the 32-hex `AZUR_LICENSE_KEY` secret
  changes; this rebuilds the native libraries and repackages the four APKs.
- Packages are test-signed.
- APKs are uploaded to a **draft** release; the workflow never publishes it.
- Download the latest APK from [Releases](../../releases).
- This repository does not contain the build sources.
