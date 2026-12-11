# Privacy policy: Play Store Publisher by MrTalhaMTS (Claude skill, unofficial)

_Last updated: December 11, 2026_

This skill is a set of instructions and local scripts for Claude. It has no server, no analytics
and no tracking, and the author receives no data from it. It is not affiliated with Google.

## What it reads
- Your app's source code and build files on your computer, to build the release bundle and check
  its permissions.
- Developer contact details you provide (support email, website, privacy policy URL) and your
  app's listing text and images.

## Where data goes
- **Google Play Developer API**, Google's official publishing API, using a service account you
  create and can revoke: listing text, images, screenshots, contact details, release notes and
  your app bundle. Google's privacy policy applies there.
- **Expo EAS**, only if your project uses it: your project is built with your own Expo login.
  Expo's privacy policy applies there.
- Nothing is sent anywhere else. The other bundled scripts run locally and make no network
  requests.

## Credentials
The skill never asks for, types or stores passwords, keystore passwords or API keys. You give
the path to your service account key file; the upload script passes that path to Google's auth
library, and the key's contents are never printed, copied or sent anywhere except to Google to
sign in. The skill does not use your browser session and does not operate Play Console.

## Retention
The skill stores nothing. Files it creates (bundles, screenshots, listing text) stay in your
project folder.

## Contact
Questions: open an issue at https://github.com/MrTalhaMTS/google-play-publisher-skill/issues
