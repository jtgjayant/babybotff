# Jimyyy OFC GGB

![Jimyyy OFC GGB logo](39908%281%29.png)

## APK validation and release

Open **Actions → Validate and Release Jimyyy OFC GGB APK → Run workflow**.

The workflow restores the APK from the two archive parts, then checks:
- APK archive integrity.
- Android package metadata using `aapt`.
- APK signing certificate and signature using `apksigner`.

If validation passes, it uploads the APK and logo as an Actions artifact and attaches both files to a GitHub prerelease.

After a successful run, open **Releases → latest prerelease → Assets** to download the APK.

## Important: branding and installation

The logo in this repository is the supplied Jimyyy OFC GGB artwork. It is attached to the release, but it is **not embedded as the app icon**.

The repository currently contains an already-built APK, not the editable Android Studio source project. Therefore this workflow cannot safely change the installed app's name, launcher icon, package ID, or app functionality.

If Android refuses to install the APK, the validation step reports whether its Android package metadata or signature is invalid. If it passes, the cause may instead be device compatibility or a conflict with an already-installed app signed with a different key. The original source project and, for updates to an existing installation, the original signing key are needed for a proper rebuilt update.

Only install apps from sources you trust and publish them only if you have permission to redistribute them.
