## Background Patch Closed Apps (Version 3.6+)
Under `InteractiveMode 1` or `2`, `AAP` silently installs updates for any app that isn't currently open, immediately after discovery and before any dialog is shown to the user. Apps that are open are left in the queue and presented to the user as before, via `dialog_install_or_defer` or `dialog_install_hard_deadline`, so they can choose when to close them. If every pending update is resolved silently, no dialog appears at all. `InteractiveMode 0` is unaffected, since it already installs everything silently regardless of whether an app is open.

Under `InteractiveMode 2`, a small progress dialog stays visible while closed apps are silently patched, so users aren't left looking at an empty screen between the discovery dialog closing and the deferral/hard-deadline dialog appearing. As of 3.7.3 that window opens only when `WorkflowStageUpdates` or `WorkflowBackgroundPatchClosedApps` is enabled. With both off, it is not shown. Pending-apps Install Now still skips it.

This is enabled by default. If you are not ready for `AAP` to silently patch closed apps, set `WorkflowBackgroundPatchClosedApps` to `FALSE`.

As of 3.7.5, apps that install successfully in this step send their own webhook, listing only those apps. The later user-facing install sends a separate webhook for the apps that succeed in that session. `aap.log` also records the installed version and the version being installed for both steps. [Webhooks](Webhooks#background-and-user-facing-installs-version-375). [Logs](Logs#versions-recorded-at-install-version-375).

Configuration profile example:<br />
`<key>WorkflowBackgroundPatchClosedApps</key>`<br />
`<true/>`

## Update Staging (Version 3.6+)
Pending updates can be pre-downloaded to a local staging folder before the user is ever prompted, making the actual install nearly instantaneous once approved. Staging always runs first - ahead of Background Patch Closed Apps and the user-facing dialog - and later steps reuse the staged installer instead of downloading it a second time, saving bandwidth. If a subsequent discovery detects a different known version than what's already staged, the stale staged file is removed and the newer version is staged in its place. As of 3.7.6, an existing staged installer is kept when the available version is unknown.

This is disabled by default.

As of 3.7.4, when an open app has to quit before install, the list row shows **Closing...** as soon as that app is found, including while a save dialog is open. The wait checks once a second and continues as soon as the app has closed. It still allows up to 30 seconds for the user to save. A staged installer no longer sits on **Downloading** for that wait. `kill` still closes the app without waiting for it to quit. [Details](What's-New#version-374).

Command option example:<br />
`<key>WorkflowStageUpdates</key>`<br />
`<false/>`

## Discovery Frequency (Version 3.6+)
Skips the app-discovery (scanning) phase on subsequent runs within a configurable time window (in hours), set via [`DiscoveryFrequency`](Configure-Settings). This is useful when a user defers multiple times in a day - `AAP` won't re-scan every app each time, saving runtime, bandwidth, and system resources. The list of apps that still need updates is preserved across skipped-discovery runs (backed by the `xyz.techitout.appAutoPatchReport.plist` report file), so deferred updates aren't lost.

You can force discovery to run on the very next run, bypassing the `DiscoveryFrequency` window one time, using the [`--force-discovery`](Command-Line-Options) CLI trigger.

## Business Hours (Version 3.7+)

Business Hours defines weekday windows during which interactive discovery, dialogs, and patching are blocked. Optional modes allow discovery only or discovery plus closed-app silent patching. Deferrals and monthly-cadence dates are moved outside the blocked windows.

See [Business Hours](Business-Hours) for configuration, precedence, hard-deadline behavior, and examples.

## Scheduled Discovery Only (Version 3.7+)

Pair `WorkflowDisableRelaunch=true` with `WorkflowScheduledDiscovery=true` to keep discovery, reporting, and optional staging scheduled without a deferral dialog. As of 3.7.2, set `WorkflowDiscoveryOnlyBackgroundPatchClosedApps=true` to patch closed apps during those runs. The key defaults to `false`, so installations stay user-driven until it is enabled. Open apps stay queued.

Use `--workflow-discovery-only` for an immediate one-shot report refresh that preserves the existing schedule.

See [Scheduled Discovery and User-Driven Patching](Scheduled-Discovery-and-User-Driven-Patching).

## Update Queue Reporting (Version 3.6+)
App Auto-Patch maintains a dedicated report file (`xyz.techitout.appAutoPatchReport.plist`) tracking every currently-queued app, intended for third-party reporting/inventory tooling - including a ready-to-deploy [Root3 Support App](https://github.com/root3nl/SupportApp) extension example. See the [Reporting](Reporting) page for full details.

## Workflow Install Now (Self Service)
After the discovery phase, this workflow will bypass any deferral workflows and will proceed to the installation phase. This is ideal for a self-service policy that can be triggered by running `sudo appautopatch --workflow-install-now`

All dialogs will display with this workflow, ignoring the `interactiveMode` setting

Command option example:<br />
`--workflow-install-now`

## Pending Apps Install Now (Version 3.7+)

`--pending-apps-dialog` displays the existing report queue without discovery. If the user selects Install Now, AAP installs exactly that displayed queue inside the current process, skips redundant staging/background patching, and proceeds directly to the standard installation dialog.

See [Notifications and Pending Apps](Notifications-and-Pending-Apps#pending-apps-dialog).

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

`WorkflowScheduledDiscovery=true` changes this behavior: interactive/installation relaunch remains disabled, but AAP wakes at `DiscoveryFrequency` intervals for headless inventory refreshes. See [Scheduled Discovery and User-Driven Patching](Scheduled-Discovery-and-User-Driven-Patching).

## Disable App Discovery
Can be used to disable the app discovery phase which can be beneficial with testing.

Command option example:<br />
`--workflow-disable-app-discovery`

Command option disable example:<br />
`--workflow-disable-app-discovery-off`

Configuration profile example:<br />
`<key>WorkflowDisableAppDiscovery</key>`<br />
`<true/>`

## Pre/Post Patch Scripts (Version 3.7+)

AAP can run one managed script before and/or after Installomator installation work. Example use cases include stopping a service before patching or running `jamf recon` after patching.

For security, hook paths:

- Are accepted from managed preferences only (not CLI or local preferences)
- Must be absolute paths beneath `/Library/Management/AppAutoPatch/Hooks/`
- Must point to root-owned executable regular files
- Cannot be symlinks
- Cannot be group- or world-writable
- Are executed directly, never through `eval`

```xml
<key>PrePatchScript</key>
<string>/Library/Management/AppAutoPatch/Hooks/pre.sh</string>
<key>PrePatchScriptFailAction</key>
<string>ABORT</string>
<key>PostPatchScript</key>
<string>/Library/Management/AppAutoPatch/Hooks/post.sh</string>
<key>PostPatchScriptFailAction</key>
<string>CONTINUE</string>
<key>PatchScriptTimeoutSeconds</key>
<integer>300</integer>
```

Defaults:

- `PrePatchScriptFailAction`: `ABORT`
- `PostPatchScriptFailAction`: `CONTINUE`
- `PatchScriptTimeoutSeconds`: `300`

Each hook runs once per patch run, not once per application.

Hooks receive these environment variables:

- `AAP_HOOK` (`pre` or `post`)
- `AAP_VERSION` and `AAP_BUILD`
- `AAP_SERIAL` and `AAP_COMPUTER_NAME`
- `AAP_QUEUED_LABELS`
- `AAP_ERROR_COUNT`
- `AAP_HOOKS_DIR`

## Process Recovery (Version 3.7+)

AAP supervises live runs with a PID file and heartbeat. Hung processes can be recovered automatically after `StaleProcessTimeoutSeconds`, and administrators can stop a run with `sudo appautopatch --stop`.

See [Process Recovery](Process-Recovery).