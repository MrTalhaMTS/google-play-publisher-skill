---
name: play-store-publisher
description: Publish an Android app to Google Play - build a signed .aab, prepare the store listing (title, descriptions, translations, icon, feature graphic, phone and tablet screenshots), then upload the listing, images and a draft production release through Google's official Play Developer API with the user's own service account, and prepare the App content answers for the user to enter. Use this whenever the user wants to publish, release, launch, submit or upload an Android / Expo / React Native / Flutter / Kotlin app on Google Play or the Play Store, asks for Play listing data, screenshots, feature graphics or data safety answers, or says things like "put my app on the Play Store" or "build the aab and publish it". Unofficial; not affiliated with Google.
---

# Play Store publisher

Takes an Android app from source code to a draft production release on Google Play, ready for the user to send for review. The work splits into what happens on this computer (build, assets, text) and what goes to Google Play through its official publishing API. Doing the local half first means the upload half is a few short commands. This skill is unofficial and not affiliated with Google.

## Ground rules that keep the user safe

Google Play acts on a real developer account with the user's legal identity behind it:

- **Official API only.** Send data to Google Play only through the Play Developer API with the user's service account, using `play_publish.py`. Never operate Play Console through a browser, a signed-in session, saved cookies or any private endpoint, even if browser tools are available.
- **Legal declarations and agreements** (Developer Program Policies, US export laws, content rating questionnaire, target audience, data safety, health, financial features) are statements made in the user's name, and the API does not cover them. Prepare the answers and hand them over; the user enters them in Play Console.
- **Sending for review is the user's.** The script only creates a draft release. The user presses "Send for review" in Play Console.
- **Never type or read secrets.** Do not ask for passwords, keystore passwords, card numbers or API keys, and never open or print the service account key file: pass its path only. Signing in, paying the $25 registration fee and identity verification are the user's.
- **Dry run first.** Run each upload with `--dry-run`, show the user what will change, and run it for real after a clear yes.

## Phase 0: Find out where things stand (ask once, in one message)

Read the project before asking anything. Then confirm only what you can't find:

1. **Developer account**: that the user has a Play Console developer account in good standing, and whether the app entry already exists there. If the account was removed or suspended, stop and tell the user.
2. **Package name** (`applicationId`, Expo `android.package`). It is permanent once the first bundle is uploaded.
3. **Personal or organization account**, and whether it already has production apps. New personal accounts must run a closed test with 12+ testers for 14 days before production. If the account already has production apps, production is open.
4. **Support email, privacy policy URL, website.** Check the privacy URL loads (HTTP 200) before using it.
5. **API access**: whether a service account already has access to this app (see `references/play-developer-api.md`). If not, walk the user through the setup while the build runs.
6. **Ads, analytics, logins, payments** now or planned. This drives the Ads, Advertising ID and Data safety answers, and whether the listing may say "no ads".

## Phase 1: Build a signed release bundle

Pick the path that matches the project. Details and pitfalls: `references/build.md`.

- **Expo / EAS**: `npx eas-cli@latest build --platform android --profile production`. If the cloud free-tier quota is used up, the same command with `--local` builds on this machine with the same remote keystore, so the upload key stays consistent. `eas init` links the project; make sure it does not leave stray `android.permissions` in `app.json` (check `git diff app.json`).
- **Bare React Native / Kotlin / Java**: `./gradlew bundleRelease` with a release `signingConfig`.
- **Flutter**: `flutter build appbundle --release`.

Then run `check_aab.py <path.aab>` (write it out from `references/scripts.md` first, as explained there). It prints the package name, permissions, and warns about `AD_ID`, storage, location, SMS and other permissions that trigger extra Play Console forms. Keep the result: the Advertising ID and Data safety answers must match it.

Before building for real, install a release APK on an emulator or phone and look at the main screens. In practice this is where layout bugs show up that look fine in the browser (rounding that wraps grid tiles, content that doesn't scroll on 16:9 screens). Fix them before the store screenshots, because screenshots of a bug are worse than no screenshots.

## Phase 2: Store assets

Read `references/store-assets.md` for the exact limits. Short version:

| Asset | Requirement |
|---|---|
| App name | ≤ 30 chars |
| Short description | ≤ 80 chars |
| Full description | ≤ 4000 chars |
| Icon | 512×512 PNG, ≤ 1 MB |
| Feature graphic | 1024×500 PNG/JPG |
| Phone screenshots | 2-8, each side 320-3840 px, long side ≤ 2× short side (so 1080×2400 is rejected; use 1080×1920) |
| 7-inch / 10-inch tablet | up to 8 each; e.g. 1200×1920 and 1600×2560 |

1. **Listing text**: write `listings.json` keyed by Play locale (`en-US`, `ar`, `hi-IN`, `bn-BD`, `id`, `tr-TR`, `ur`, ...), each with `title`, `short`, `full`. Run `check_listing.py listings.json` (from `references/scripts.md`) to verify limits. Describe only what the app does today. Avoid "no ads" if ads are planned, and say when parts of the app are English-only.
2. **Screenshots**: capture real screens from an emulator running the release build (`references/store-assets.md` has the adb recipe: set `wm size 1080x1920`, install, tap through, `screencap`). Then `compose_screenshots.py` (from `references/scripts.md`) adds a caption band on a gradient. Keep the raw set too.
3. **Feature graphic**: `feature_graphic.py --title ... --tagline ... --icon app-icon.png --out feature.png` (from `references/scripts.md`). Look at the result before uploading. Name the output `featureGraphic.png` in the locale's image folder.

## Phase 3: Upload through the Play Developer API

Read `references/play-developer-api.md` first. It has the one-time setup, what the API covers, and the common errors.

1. **Setup (the user's, once)**: the app is created in Play Console, the Google Play Android Developer API is enabled in a Google Cloud project, and a service account with a JSON key is invited in Play Console with access to this app. Ask for the path to the key file, never its contents.
2. **Write out `play_publish.py`** from `references/scripts.md` and install its two libraries (`pip install google-api-python-client google-auth`).
3. **Contact details**: `play_publish.py --key KEY --package PKG --dry-run details --email ... --website ...`, then without `--dry-run` after the user agrees.
4. **Listings**: `... listings listings.json` uploads every locale in the file.
5. **Images**: arrange one folder per locale as `app-icon.png`, `featureGraphic.png`, `phoneScreenshots/`, `sevenInchScreenshots/`, `tenInchScreenshots/`, then `... images en-US ./store/en-US`. It replaces the images of each type it finds and leaves the other types alone.
6. **App content (the user's)**: give the user the prepared answers from `references/declarations.md`, form by form, to enter in Play Console: privacy policy, ads, app access, advertising ID, government, financial, health, target audience, content rating, data safety.
7. **Release**: `... release path/to/app.aab --notes notes.json` uploads the bundle and creates a **draft** release on the production track (release notes: 500 characters per language). If Google refuses the first bundle of a brand-new app, the user uploads that one in Play Console.
8. **The user finishes in Play Console**: choose countries and regions, read the warnings on the release, and press Send for review.

## Phase 4: Report

Tell the user, in plain words: what was uploaded (listings, images, contact details, the draft release and its version code), what is still theirs to do in Play Console (App content, countries, Send for review), and how long review usually takes (a few days for a new app). If they plan ads or tracking later, remind them to update Ads, Advertising ID and Data safety **before** that release, or it can be rejected.

## Files in this skill

- `references/build.md`: Expo/EAS, Gradle, Flutter build paths, keystore and version-code notes.
- `references/store-assets.md`: limits, emulator screenshot recipe, caption and graphic tips.
- `references/play-developer-api.md`: service account setup, what the API covers, common errors.
- `references/declarations.md`: question-by-question guide for App content forms.
- `references/scripts.md`: helper scripts as code blocks (write them to a scratch folder, then run):
  - `check_aab.py`: inspect a bundle's package and permissions.
  - `check_listing.py`: verify listing text limits for every locale.
  - `compose_screenshots.py`: captioned store screenshots from raw captures.
  - `feature_graphic.py`: 1024x500 feature graphic from an icon and two lines of text.
  - `play_publish.py`: upload listings, images, contact details and a draft release through the Play Developer API.
