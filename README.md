# VFD POS downloads

Choose **Dev** for testing. Use test data only. An orange dot marks the development app. It installs alongside the production version. If the dev service has been idle for 30 minutes, allow time for it to start before retrying.

**Production is restricted.** VFD POS is an installation preview. Its production customer API is disabled. Do not enter real sales, collect payments or issue receipts.

## Android build 1000

| App | Environment | Installer | API host |
| --- | --- | --- | --- |
| VFD POS | Dev | [Download APK](https://github.com/EQUPOINT-PROPERTIES-LIMTED/equpoint-downloads/releases/download/android-dev-20261230-1000/vfd-pos-dev.apk) | `dev.kaizar.app` |
| VFD POS | Production | [Download APK](https://github.com/EQUPOINT-PROPERTIES-LIMTED/equpoint-downloads/releases/download/android-prod-20261230-1000/vfd-pos-prod.apk) | `kaizar.app` |

Find newer builds and their checksum files under [Releases](https://github.com/EQUPOINT-PROPERTIES-LIMTED/equpoint-downloads/releases). Confirm the environment in the filename before installing an update.

1. Open the APK link in your Android browser. If prompted, confirm the download.
2. Open **Files → Downloads**, choose the APK, then tap **Install**.
3. If Android blocks installation, open **Settings** from the prompt and allow installation from that browser or file manager. Return to the APK and install it. Turn off **Allow from this source** afterwards. Keep Play Protect enabled.
4. Choose **Open**. If an update reports a signature conflict, keep the installed app and contact the release owner before removing anything. Removing the app can erase local data.

To check the download on a Mac, save the matching APK and its `.sha256` file in the same folder. In that folder run `shasum -a 256 -c vfd-pos-dev.apk.sha256`, substituting the matching filename. Install only if the result is `OK`.

## iPhone

TestFlight invitations are pending Apple signing and App Store Connect setup. The unsigned iOS builds in CI cannot be installed on an iPhone.

1. Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) on your iPhone.
2. When invited, open the Equpoint invitation on that phone, tap **View in TestFlight**, then **Accept** and **Install**.
3. Check the app name. The development app ends in **Dev**. Use TestFlight for updates.
