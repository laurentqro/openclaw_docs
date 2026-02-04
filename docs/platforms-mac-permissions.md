<!-- Source: https://docs.openclaw.ai/platforms/mac/permissions -->

[Skip to main content](https://docs.openclaw.ai/platforms/mac/permissions#content-area)

[OpenClaw home page![light logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)![dark logo](https://mintcdn.com/clawdhub/4rYvG-uuZrMK_URE/assets/pixel-lobster.svg?fit=max&auto=format&n=4rYvG-uuZrMK_URE&q=85&s=da2032e9eac3b5d9bfe7eb96ca6a8a26)](https://docs.openclaw.ai/)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl K

Search...

Navigation

macOS companion app

macOS Permissions

[Get started](https://docs.openclaw.ai/) [Channels](https://docs.openclaw.ai/channels) [Agents](https://docs.openclaw.ai/concepts/architecture) [Tools](https://docs.openclaw.ai/tools) [Models](https://docs.openclaw.ai/providers) [Infrastructure](https://docs.openclaw.ai/gateway) [Reference](https://docs.openclaw.ai/cli) [Help](https://docs.openclaw.ai/help)

On this page

- [macOS permissions (TCC)](https://docs.openclaw.ai/platforms/mac/permissions#macos-permissions-tcc)
- [Requirements for stable permissions](https://docs.openclaw.ai/platforms/mac/permissions#requirements-for-stable-permissions)
- [Recovery checklist when prompts disappear](https://docs.openclaw.ai/platforms/mac/permissions#recovery-checklist-when-prompts-disappear)

# [​](https://docs.openclaw.ai/platforms/mac/permissions\#macos-permissions-tcc)  macOS permissions (TCC)

macOS permission grants are fragile. TCC associates a permission grant with the
app’s code signature, bundle identifier, and on-disk path. If any of those change,
macOS treats the app as new and may drop or hide prompts.

## [​](https://docs.openclaw.ai/platforms/mac/permissions\#requirements-for-stable-permissions)  Requirements for stable permissions

- Same path: run the app from a fixed location (for OpenClaw, `dist/OpenClaw.app`).
- Same bundle identifier: changing the bundle ID creates a new permission identity.
- Signed app: unsigned or ad-hoc signed builds do not persist permissions.
- Consistent signature: use a real Apple Development or Developer ID certificate
so the signature stays stable across rebuilds.

Ad-hoc signatures generate a new identity every build. macOS will forget previous
grants, and prompts can disappear entirely until the stale entries are cleared.

## [​](https://docs.openclaw.ai/platforms/mac/permissions\#recovery-checklist-when-prompts-disappear)  Recovery checklist when prompts disappear

1. Quit the app.
2. Remove the app entry in System Settings -> Privacy & Security.
3. Relaunch the app from the same path and re-grant permissions.
4. If the prompt still does not appear, reset TCC entries with `tccutil` and try again.
5. Some permissions only reappear after a full macOS restart.

Example resets (replace bundle ID as needed):

Copy

```
sudo tccutil reset Accessibility bot.molt.mac
sudo tccutil reset ScreenCapture bot.molt.mac
sudo tccutil reset AppleEvents
```

If you are testing permissions, always sign with a real certificate. Ad-hoc
builds are only acceptable for quick local runs where permissions do not matter.

[macOS Logging](https://docs.openclaw.ai/platforms/mac/logging) [Remote Control](https://docs.openclaw.ai/platforms/mac/remote)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.