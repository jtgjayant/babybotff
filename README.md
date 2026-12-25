# Jimyyy OFC GGB

Repository for the Jimyyy OFC GGB Android app package.

## Build, download, and publish the APK

Open **Actions → Build and Release Jimyyy OFC GGB APK → Run workflow**.

The workflow:
1. Reconstructs the existing APK from `Jimyyy_upload_part1.zip` and `Jimyyy_upload_part2.zip`.
2. Checks that the recovered APK archive contains expected Android package entries.
3. Uploads a temporary workflow artifact named **Jimyyy-OFC-GGB-APK** (kept for 14 days).
4. Publishes the APK in the repository's **Releases** section with a unique build tag.

After the workflow succeeds, download the APK from either:
- **Actions → successful run → Artifacts**, or
- **Repository → Releases → latest release → Assets**.

Each successful workflow run publishes a new release named **Jimyyy OFC GGB - Build #N**.

## Important distinction

This workflow **recovers and republishes the existing APK**. It does not compile Android source code or change the app's internal name, icon, signing, or functionality. The uploaded archive contains an APK package (AndroidManifest.xml, DEX files and META-INF signature), not a complete editable Android Studio project.

To edit/rebrand and compile the app, the original Android Studio project and authorization to modify it are still needed. Only install APKs from sources you trust.
