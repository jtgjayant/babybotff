# Jimyyy OFC GGB

Repository for the Jimyyy OFC GGB Android app package.

## Prepare the APK

The repository contains the original APK package split into two upload-friendly ZIP files:

- `Jimyyy_upload_part1.zip`
- `Jimyyy_upload_part2.zip`

GitHub Actions now restores the original APK bytes from these two parts and uploads the result as an artifact named **Jimyyy-OFC-GGB-APK**.

To run it: open **Actions → Prepare Jimyyy OFC GGB APK → Run workflow**. The workflow also runs when either archive or the workflow file changes on `main`.

After a successful run, open the run and download **Jimyyy-OFC-GGB-APK** under Artifacts.

## Important distinction

This workflow **recovers the existing APK**; it does not compile Android source code or change the app's internal name, icon, or functionality. The uploaded archive contains an APK package (AndroidManifest.xml, DEX files and META-INF signature), not a complete editable Android Studio project.

To edit/rebrand and compile the app, the original Android Studio project is still needed. Do not install APKs from sources you do not trust.
