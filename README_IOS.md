# GridWave for iPhone (App Store, built in the cloud, no Mac)

This folder builds the GridWave iPhone app on GitHub and uploads it to TestFlight. It is iPhone only.
Bundle ID: `com.aaroncav2.gridwave` (it can never be changed after the first upload).

```
www/index.html            the app (identical to the Android app). KEEP IT IN THE REPO: no file, no build.
www/ads.js                AdMob banner + occasional full-screen ad (iPhone version), starts after the first tap
assets/icon-1024.png      app icon, RGB, no transparency
assets/splash.png         launch image (green-to-purple gradient)
scripts/prepare.sh        sets the bundle ID and ad IDs, creates the iOS project, patches it
scripts/patch_ios.py      Info.plist, iPhone-only, icon, launch image, audio session
.github/workflows/ios-testflight.yml    the build + upload to TestFlight (copy in github-workflows-copy/)
.github/workflows/ios-launch-test.yml   starts the app on iOS 27 iPhone + iPad simulators before you submit (copy in github-workflows-copy/)
docs/                     privacy policy + support page for GitHub Pages
```

## Before every App Store submission: run the launch test

Actions -> **iOS - launch test on iOS 27** -> Run workflow. It takes about 15 minutes, costs nothing and uploads nothing.
It starts the app three times on an iOS 27 iPhone and an iOS 27 iPad simulator and goes to the background and back each time.
Green = the app stayed running. Red = open the run, scroll to **Artifacts**, download `launch-results-iPhone` or
`launch-results-iPad` (crash report, screenshots, the app's output). Do not submit while it is red.

## One-time setup (in this order)

1. **Apple identifier + App Store Connect app** for `com.aaroncav2.gridwave`.
2. **AdMob**: one iOS app, then a Banner unit and an Interstitial unit under it.
3. **Provisioning profile**: App Store Connect distribution profile for the new bundle ID, made with your existing Apple Distribution certificate.
4. **GitHub**: new **public** repo `gridwave-ios`, upload this folder, add the secrets and variables below.
5. **Build** (Actions → Run workflow) with the ad variables empty, install from TestFlight, check the test banner.
6. Fill in the **ad variables**, build again, then submit.

## GitHub settings (Settings → Secrets and variables → Actions)

**Secrets** (the same values as War Room, except the profile)

| Name | Value |
|---|---|
| `APPLE_TEAM_ID` | Team ID |
| `ASC_KEY_ID` | App Store Connect API Key ID |
| `ASC_ISSUER_ID` | Issuer ID |
| `ASC_KEY_P8` | Entire contents of the `.p8` file |
| `IOS_CERTIFICATE_BASE64` | Base64 of your `.p12` (one line) |
| `IOS_CERTIFICATE_PASSWORD` | The `.p12` password |
| `IOS_PROVISION_PROFILE_BASE64` | Base64 of the **new** GridWave `.mobileprovision` |

**Variables**

| Name | Value |
|---|---|
| `BUNDLE_ID` | `com.aaroncav2.gridwave` |
| `ADMOB_APP_ID` | AdMob iOS App ID (`ca-app-pub-…~…`) |
| `ADMOB_BANNER_ID` | Banner unit ID (`ca-app-pub-…/…`). **Leave empty for the first test build.** |
| `ADMOB_INTERSTITIAL_ID` | Interstitial unit ID (`ca-app-pub-…/…`). Leave empty with the banner. |
| `APP_VERSION` | Optional, default `1.0.0` |
| `ADMOB_DEFER` | Optional. Empty or `true` (normal): the ad system starts after the person's first tap. `false`: right after launch. |
| `ADS_MODE` | Optional. Empty (normal) or `off`: build WITHOUT the AdMob plugin (no ads, no Google ad code inside the app). |

Secrets and variables are different tabs. Put each one in the right tab.

## What the build does

- With `ADMOB_BANNER_ID` empty, the app shows Google's **test** ads (safe to tap).
- With it set, the app shows your **live** ads. Live ads do not show in TestFlight, and new units can take a day or more to fill.
- The build number is the workflow run number, so each run is higher than the last.
- A green check is not enough. Confirm the build appears in App Store Connect → TestFlight (10–30 minutes after the run).
- If a run fails, open the failed step, or download the `build-logs` file at the bottom of the run page.

## Never commit

`.p8`, `.p12`, `.cer`, `.key`, `.mobileprovision` or any password. `.gitignore` blocks them; they belong in GitHub Secrets and in your own backup.

## Never delete

`www/index.html`. Deleting it does not hide the app (the old versions stay in the repo history), and every build after that fails with
"The web assets directory (./www) must contain an index.html file."
