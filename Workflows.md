## Background Patch Closed Apps (Version 3.6+)
Under `InteractiveMode 1` or `2`, `AAP` silently installs updates for any app that isn't currently open, immediately after discovery and before any dialog is shown to the user. Apps that are open are left in the queue and presented to the user as before, via `dialog_install_or_defer` or `dialog_install_hard_deadline`, so they can choose when to close them. If every pending update is resolved silently, no dialog appears at all. `InteractiveMode 0` is unaffected, since it already installs everything silently regardless of whether an app is open.

Under `InteractiveMode 2`, a small progress dialog stays visible while closed apps are silently patched, so users aren't left looking at an empty screen between the discovery dialog closing and the deferral/hard-deadline dialog appearing.

This is enabled by default. If you are not ready for `AAP` to silently patch closed apps, set `WorkflowBackgroundPatchClosedApps` to `FALSE`.

Configuration profile example:<br />
`<key>WorkflowBackgroundPatchClosedApps</key>`<br />
`<true/>`

## Update Staging (Version 3.6+)
Pending updates can be pre-downloaded to a local staging folder before the user is ever prompted, making the actual install nearly instantaneous once approved. Staging always runs first - ahead of Background Patch Closed Apps and the user-facing dialog - and later steps reuse the staged installer instead of downloading it a second time, saving bandwidth. If a subsequent discovery detects a different version than what's already staged, the stale staged file is removed and the newer version is staged in its place.

This is disabled by default.

Command option example:<br />
`<key>WorkflowStageUpdates</key>`<br />
`<false/>`

## Discovery Frequency (Version 3.6+)
Skips the app-discovery (scanning) phase on subsequent runs within a configurable time window (in hours), set via [`DiscoveryFrequency`](Configure-Settings). This is useful when a user defers multiple times in a day - `AAP` won't re-scan every app each time, saving runtime, bandwidth, and system resources. The list of apps that still need updates is preserved across skipped-discovery runs (backed by the `xyz.techitout.appAutoPatchReport.plist` report file), so deferred updates aren't lost.

You can force discovery to run on the very next run, bypassing the `DiscoveryFrequency` window one time, using the [`--force-discovery`](Command-Line-Options) CLI trigger.

## Update Queue Reporting (Version 3.6+)
Every time a label is added to the update queue during discovery, App Auto-Patch writes an entry for it to a dedicated report file:

`/Library/Management/AppAutoPatch/xyz.techitout.appAutoPatchReport.plist`

This file tracks every currently-queued (pending) app under an `ItemsToInstall` array, and is intended for third-party reporting or inventory tooling to consume - it's formatted to be compatible with tools that already know how to ingest Munki's `ManagedInstallReport.plist` (e.g. `display_name` and `version_to_install` keys), such as the pattern used by [SupportCompanion's `MunkiApps.swift`](https://github.com/macadmins/SupportCompanion/blob/main/SupportCompanion/Helpers/MunkiApps.swift).

Each entry in `ItemsToInstall` records:

| Key | Description |
|---|---|
| `name` | The Installomator label name |
| `display_name` | The application's display name |
| `installed_version` | The currently-installed version, if known |
| `version_to_install` | The new version available |
| `date_discovered` | Timestamp of when the update was first discovered |

An app's entry is automatically removed from `ItemsToInstall` as soon as it's successfully patched, whether that happens silently (Background Patch Closed Apps) or via user-approved install - so the report always reflects the true, current set of pending updates. The array is fully rebuilt whenever a new discovery pass runs (i.e. it isn't cleared on runs where discovery is skipped due to [Discovery Frequency](#discovery-frequency-version-36)).

## Workflow Install Now (Self Service)
After the discovery phase, this workflow will bypass any deferral workflows and will proceed to the installation phase. This is ideal for a self-service policy that can be triggered by running `sudo appautopatch --workflow-install-now`

All dialogs will display with this workflow, ignoring the `interactiveMode` setting

Command option example:<br />
`--workflow-install-now`

## Workflow Install Now Silent (Version 3.2+)
Similar to the `--workflow-install-now` function, but does not display any dialogs from `App Auto-Patch`. Installomator dialogs will need to be controlled separately via [BLOCKING_PROCESS_ACTION](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Installomator-Integration#blocking-process-action) using the `InstallomatorOptions` key. 
This function can be run using `sudo appautopatch --workflow-install-now-silent`

Command option example:<br />
`--workflow-install-now-silent`

## Workflow Install Now Patching Status Action
This function determines if Patching Completion Status should be set to `TRUE` when using the `--workflow-install-now` option. The available options are `NEVER` , `ALWAYS` , `SUCCESS`. By default this is set to `SUCCESS` so the Patching Completion Status is set to TRUE only if all patching is successful and there are no errors

Command option example - NEVER:<br />
`--workflow-install-now-patching-status-action-never`

Command option example - ALWAYS:<br />
`--workflow-install-now-patching-status-action-always`

Command option example - SUCCESS:<br />
`--workflow-install-now-patching-status-action-success`

Configuration profile example:<br />
`<key>WorkflowInstallNowPatchingStatusAction</key>`<br />
`<string>SUCCESS</string>`


## Disable Automatic Relaunch
Disable the automatic relaunch of `AAP` after the current workflow successfully completes.\
This also prevents the relaunch of `AAP` after the initial install, allowing you to perform an install without scanning for app updates.

Command option example:<br />
`--workflow-disable-relaunch`

Command option disable example:<br />
`--workflow-disable-relaunch-off`

Configuration profile example:<br />
`<key>WorkflowDisableRelaunch</key>`<br />
`<true/>`

As a default, if the AAP workflow completes, `AAP` automatically relaunches every 24 hours. Additionally, every time `AAP` starts up it also checks for settings deployed via configuration profile.

While the `--workflow-disable-relaunch` option disables this behavior, you can also adjust the timing of the automatic relaunch via the `--deferral-timer-workflow-relaunch option`.

## Disable App Discovery
Can be used to disable the app discovery phase which can be beneficial with testing.

Command option example:<br />
`--workflow-disable-app-discovery`

Command option disable example:<br />
`--workflow-disable-app-discovery-off`

Configuration profile example:<br />
`<key>WorkflowDisableAppDiscovery</key>`<br />
`<true/>`