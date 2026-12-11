# Publishing through the Google Play Developer API

All uploads go through Google's official publishing API (`androidpublisher` v3) with a service
account that the user creates and grants access to. Nothing is done through a signed-in browser
session, and Claude never operates Play Console.

## One-time setup (the user does this; walk them through it)

1. **Google Cloud project**: at console.cloud.google.com, create or pick a project and enable
   the "Google Play Android Developer API".
2. **Service account**: IAM & Admin > Service Accounts > Create. No project roles are needed.
   Under Keys, add a JSON key and save the file somewhere outside the app's repository.
3. **Grant access in Play Console**: Users and permissions > Invite new users > paste the
   service account's email address. Give it access to this app only, with "Release to
   production, exclude devices, and use Play App Signing", "Release apps to testing tracks",
   and "Manage store presence". Send the invite. Access can take a few minutes to start working.
4. Tell Claude the **path** to the key file. Never paste the key's contents into the chat.

Handling the key:
- Pass only the path, with `--key`. Do not open, print, copy, commit or upload the key file.
- Make sure the key's folder or file name is in `.gitignore` if it sits near the project.
- The key talks to Google's API only. The script has no other network destination.
- The user can delete the key in Google Cloud, or remove the account in Play Console, at any time.

## What the API can and cannot do

| Task | How |
|---|---|
| Listing text per language | `play_publish.py listings` |
| Icon, feature graphic, phone and tablet screenshots | `play_publish.py images` |
| Contact email and website | `play_publish.py details` |
| Upload a bundle and prepare a draft production release with notes | `play_publish.py release` |
| Check an edit without saving it | add `--dry-run` before the subcommand |
| Create the app entry | The user, in Play Console. The API cannot create apps. |
| First bundle of a brand-new app | The user uploads it in Play Console if the API refuses it. |
| App content declarations, content rating, target audience, data safety | The user, in Play Console, from the answers prepared with `declarations.md`. |
| Countries and regions | The user, in Play Console. |
| Send for review / start rollout | The user, in Play Console. The script only ever creates a **draft** release. |

## How an edit works

Every command opens one edit, makes its changes, validates, and commits. An edit is a private
copy of the app's store data, so a failed command changes nothing. `--dry-run` validates and
then discards the edit. Only one edit should be open at a time: do not run two commands at once,
and ask the user not to save changes in Play Console while a command runs, because that
invalidates the open edit.

## Common errors

- `403 The caller does not have permission`: the invite has not been accepted or lacks a
  permission above, or access has not propagated yet. Wait a few minutes and retry once.
- `404 Package not found`: the app has not been created in Play Console yet, or the package
  name is misspelled.
- `403` mentioning the API is not enabled: enable the Google Play Android Developer API in the
  Cloud project.
- `Version code N has already been used`: raise the version code and rebuild.
- `This edit has been invalidated` or expired: something else changed the app. Run again.
- Image rejected: check the limits in `store-assets.md`. The API reports the failing dimension.

If an error is not in this list, show the user the exact message and check Google's Play
Developer API documentation before guessing.

## Order of work

1. The user creates the app in Play Console and completes the setup above.
2. `details`, then `listings`, then `images`, each first with `--dry-run`.
3. The user fills App content in Play Console from the prepared answers.
4. `release` uploads the bundle and creates the draft production release.
5. The user opens Production in Play Console, reads the warnings, sets countries, and presses
   **Send for review**.
