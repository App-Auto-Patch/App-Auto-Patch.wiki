# What's New in App Auto-Patch 3.7.1

Changes in 3.7.2 are on [What's New in 3.7.2](What's-New-in-3.7.2).

This page summarizes the user-facing changes in **3.7.1**. For the full history, see the repository [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/CHANGELOG.md). Earlier releases are on [What's New in 3.6.0 through 3.7.0](What's-New-in-3.6.0-through-3.7.0).

There are no new required settings. Existing `IgnoredLabels`, `RequiredLabels`, and `OptionalLabels` values keep working. Two optional keys were added.

## New managed preference keys

| Key | Purpose |
| --- | --- |
| `WebhookURLGoogleChat` | Google Chat incoming webhook. Used when `WebhookFeature` is `ALL` or `FAILURES`. [Webhooks](Webhooks#google-chat) |
| `MosyleConsoleURL` | Optional Mosyle admin console host for webhook device links. [Webhooks](Webhooks#mosyle) |

CLI: `--webhook-url-google-chat=` and `--mosyle-console-url=`.

## Webhooks

Google Chat receives the same patch result already sent to Slack and Teams: status, serial number, model, user, labels, errors, and the MDM device link. [Full details](Webhooks)

Mosyle **View in Mosyle** links now open the admin console. Business enrollments use `https://mybusiness.mosyle.com`. Other Mosyle enrollments use `https://my.mosyle.com`. The enrollment `ServerURL` is no longer used for that link.

## Discovery and labels

- A same-line Installomator header such as `chatgpt|codex)` is read during discovery. Those labels were previously skipped with no log entry.
- A configured name that is an alias, rather than the fragment filename, is stored as the filename. `visualstudiocode` becomes `microsoftvisualstudiocode`. `codex` becomes `chatgpt`. An exact filename still wins, and wildcards are unchanged. [Label names](Populating-App-Labels#label-names-and-aliases-version-371)
- The `appautopatch` Installomator label is ignored during discovery and background patching, along with `swiftdialog` and `dialog`. App Auto-Patch still updates itself through the [self-update check](Self-Update-Function).
- A label that calls Installomator's `cleanupAndExit` (current `pique`) no longer ends the whole run or leaves an extra Dock icon. That label is skipped and discovery continues.
- Setapp copies under `/Applications/Setapp/` (including `~/Applications/Setapp/`) and `/Users/Shared/Apps/Setapp/` are ignored. A regular copy in `/Applications` is still patched.

## Notifications, uninstall, and logs

- **Install Now** on the queued-apps banner opens the Pending Apps window again. [Pending Apps Dialog](Notifications-and-Pending-Apps#pending-apps-dialog)
- `--uninstall` also removes staged downloads in `/private/tmp/AAPStage`. A symlink at that path is removed and is not followed.
- Log timestamps are `YYYY-MM-DD HH:MM:SS` on every run, including a pending-apps process started from a banner. [Logs](Logs)
- Update Staging no longer prints the previous label's variables into the Jamf policy log between apps.
- The console user short name is taken from the `scutil` ConsoleUser UID via `id -un`. A login alias in the `scutil` Name field is no longer used for `su` and other per-user commands. The login window still reports no GUI user.
