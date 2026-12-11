# Play Store Publisher by MrTalhaMTS (Unofficial)

A Claude skill for publishing an Android app to Google Play, from source code to a draft release
that is ready for you to send for review. Made by MrTalhaMTS. Not affiliated with, endorsed by
or sponsored by Google. Google Play is a trademark of Google LLC.

It covers what usually takes a day of clicking:

- **Build** a signed release bundle (.aab) for Expo/EAS, React Native, native Android or Flutter.
- **Check** the bundle's permissions so your Advertising ID and Data safety answers match it.
- **Write** the store listing (title, short and full description) in as many languages as you
  like, checked against Play's limits.
- **Make** phone and tablet screenshots from an emulator and turn them into captioned store
  images, plus a 1024x500 feature graphic.
- **Upload** the listing text, images, contact details and the bundle as a draft production
  release through Google's official **Play Developer API**, using a service account you create.
- **Prepare** the App content answers (ads, data safety, content rating and the rest) for you to
  enter in Play Console.

You stay in control of the parts that are legally yours: you create the app entry, enter the
declarations, choose countries, and press **Send for review** in Play Console. The skill never
operates Play Console or any signed-in browser session.

## Install

In Claude Code:

```
/plugin marketplace add MrTalhaMTS/google-play-publisher-skill
/plugin install play-store-publisher-by-mrtalhamts@play-store-publisher-by-mrtalhamts
```

## Use

Ask Claude something like:

- "Publish my Expo app in this folder to Google Play."
- "Build the aab and make the Play Store listing in English, Arabic and Urdu."
- "Upload my listing and screenshots to Google Play, the app is already built."

## Requirements

- A Google Play developer account (the $25 sign-up and identity verification are yours to do).
- A Google Cloud service account with the Google Play Android Developer API enabled, invited to
  your app in Play Console under Users and permissions. The skill walks you through it.
- For builds: the toolchain your app already uses (Node + EAS CLI, Gradle/JDK 17, or Flutter).
- For screenshots: Android SDK with an emulator image, Python 3 with Pillow.
- For uploads: Python 3 with `google-api-python-client` and `google-auth`.

## What it runs, sends and fetches

The plugin is Markdown instructions plus helper scripts printed as code blocks, which Claude
writes to a scratch folder and runs on your computer. It has no server of its own, no hooks and
no MCP server, and the author receives no data.

- **Google Play Developer API** (`androidpublisher.googleapis.com`): `play_publish.py` sends
  your app's listing text, images, contact email, website, release notes and the .aab, signed
  in with your own service account key. This is the only place the scripts send anything.
- **Your service account key**: you give Claude the file's path. The script hands that path to
  Google's auth library. The key is never printed, copied, committed or sent anywhere else.
- **Expo EAS** (expo.dev), only if your app uses it: builds run with your own Expo login.
- **Your Android SDK / Gradle / Flutter**: local builds and emulator screenshots.
- The four other scripts (bundle check, listing limits, screenshots, feature graphic) run
  locally and make no network requests.

## What's inside

```
skills/play-store-publisher/
  SKILL.md                        workflow Claude follows
  references/build.md             build paths, keys, version codes
  references/store-assets.md      limits, emulator screenshot recipe
  references/play-developer-api.md  service account setup, API coverage, errors
  references/declarations.md      App content forms, question by question
  references/scripts.md           helper scripts as code blocks
```

## Privacy

See [PRIVACY.md](PRIVACY.md).

## License

MIT
