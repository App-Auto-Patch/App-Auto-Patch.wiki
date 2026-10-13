# What's New

User-facing changes in App Auto-Patch, newest first. For the full history, see the repository [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/3.7.6/CHANGELOG.md).

* [Version 3.7.6](#version-376)
* [Version 3.7.5](#version-375)
* [Version 3.7.4](#version-374)
* [Version 3.7.3](#version-373)
* [Version 3.7.2](#version-372)
* [Version 3.7.1](#version-371)
* [Version 3.7.0](#version-370)
* [Version 3.6.3](#version-363)
* [Version 3.6.2](#version-362)
* [Version 3.6.1](#version-361)
* [Version 3.6.0](#version-360)

## Version 3.7.6

There are no new settings.

A fragment whose filename is not an Installomator label is queued as the case name. `missiveapp.sh` is installed as `missive`. A filename that is one of the case names is still used, including `bracketsio`, `chatgpt`, and `microsoftvisualstudiocode`. [Label names](Populating-App-Labels#label-names-and-aliases-version-371)

A staged installer is kept when the available version is unknown. A known version that differs from the staged version is still downloaded again. [Update Staging](Workflows#update-staging-version-36)

## Version 3.7.5

There are no new settings.

### Failed version lookups

When an Installomator version helper fails, its timestamped warning is no longer used as the publicly available version. The lookup is treated as unknown, so AAP does not compare, queue, store, or display the warning as a version.

See [Version Comparison Methods](Version-Comparison-Methods#version-comparison-installomator-fallback).

### Versions in the install log

`aap.log` records the installed version and the version being installed for a silent background patch and for a normal install. A value that was not found is logged as `unknown`.

```text
[INFO] Silent background patch attempt for lowprofile: old version 1.2.0, new version 1.3.0
[INFO] Installing lowprofile: old version 1.2.0, new version 1.3.0
```

The staged-installer line uses the same version text. The installed version comes from discovery. The version being installed comes from discovery, or from the staged `.version` file when discovery was skipped.

See [Logs](Logs#versions-recorded-at-install-version-375).

### Verbose log per run

With `VerboseMode` on, `aap_verbose.log` holds only the current run. At the start of the next verbose run, the previous verbose log is copied to `logs-verbose-archive` as `aap_verbose_YYYY-MM-DD-HHMMSS.log`. The time is when that previous run last wrote. The archive keeps the 10 newest files. `VerboseMode` off leaves `aap_verbose.log` untouched.

See [Logs](Logs#verbose-mode-version-37).

### Separate webhooks for background and user-facing installs

A background patch sends its own webhook listing only the apps that installed successfully in the background. The status is **Success: Background update(s)**. Apps that were open or failed are left out of that notice.

The later user-facing webhook lists only the apps that installed successfully in that session. If every queued app was patched in the background, that second notice is not sent.

Both notices use the existing Slack, Teams, and Google Chat webhook URLs. `WebhookFeature` set to `FAILURES` still does not send a success notice.

See [Webhooks](Webhooks#background-and-user-facing-installs-version-375).

## Version 3.7.4

There are no new settings.

### Install dialog while an app is closing

When an update needs an open app to quit, the install list row shows **Closing...** as soon as that app is found. Earlier builds left the row on **Downloading...** for the whole quit, including a staged installer that had already finished copying.

`tell app to quit` does not return while a save dialog is open. The status changes before that call, so the row does not stay on the download progress while the user is saving.

After the app is told to quit, the wait checks once a second and continues as soon as the app has closed. It still waits up to 30 seconds so a save dialog can be answered.

This applies to `quit`, `quit_kill`, `prompt_user`, `prompt_user_then_kill`, `prompt_user_loop`, and `tell_user` / `tell_user_then_kill`. `kill` still closes the app without that wait.

App Auto-Patch applies this by rewriting the local `Installomator.sh` when Installomator is installed or refreshed.

See [Update Staging](Workflows#update-staging-version-36) and [Blocking Process Action](Installomator-Integration#blocking-process-action).

## Version 3.7.3

There are no new settings.

### Faster discovery

Discovery builds one inventory of installed application bundles and package receipts, then skips the search for a plain app that is not in that inventory.

These labels are still checked one by one:

* Required labels
* Labels with a package receipt
* A computed app name
* A custom install path
* An app name that includes a subfolder, such as `SketchUp 2026/SketchUp.app`
* A version check that is not a local plist read

Discovery also reads each Installomator label in the shell. Earlier builds started a new process for every line of every label, including labels that were then skipped.

### Logs

The console-user status lines are written to `aap.log`. Earlier builds checked a log-folder variable that is never set, so a root run printed them to the terminal and left the console user's account details out of the verbose log.

See [Logs](Logs).

### Update staging

The temporary script used to resolve a label's download URL is created with a randomized path. A trailing `.sh` in the old template kept the name fixed, and a leftover file made later staging attempts fail until it was removed by hand.

### Preparing updates window

In full interactive mode, the Preparing updates window opens only when `WorkflowStageUpdates` or `WorkflowBackgroundPatchClosedApps` is enabled. With both off, earlier builds opened the window and left it on screen over the pending-updates dialog.

`WorkflowBackgroundPatchClosedApps` is still enabled by default, so the window still appears on a normal interactive run. Pending-apps Install Now still skips the window.

See [Full Interactive](InteractiveMode-2#background-patch-closed-apps-update-staging-version-36).

## Version 3.7.2

There are no new required settings. Discovery-only runs still do not install anything until `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` is set to `true`.

### New managed preference key

| Key | Purpose |
| --- | --- |
| `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` | When `true`, a discovery-only run installs updates for apps that are not open. Default `false`. [Scheduled Discovery](Scheduled-Discovery-and-User-Driven-Patching#background-patch-closed-apps-version-372) |

```xml
<key>WorkflowDiscoveryOnlyBackgroundPatchClosedApps</key>
<true/>
```

This key does not change `WorkflowBackgroundPatchClosedApps`. That key still applies only to the normal interactive workflow.

The profile manifest is version 6 and includes this key.

### Discovery-only background patching

Scheduled discovery and `--workflow-discovery-only` can silently install updates for apps that are not open. Open apps, blocked apps, and anything in `ExcludedBackgroundLabels` stay in the pending-apps report. There is still no deferral dialog, and the regular patch cycle is not marked complete.

Notifications follow the same silent-updated, silent-and-queued, and apps-queued settings as a normal run.

Leave the new key unset or `false` to keep the 3.7.0 and 3.7.1 behavior: discover and notify, and wait for the user to start an install. [Full details](Scheduled-Discovery-and-User-Driven-Patching)

### LaunchDaemons

* If `xyz.techitout.aap` or `xyz.techitout.aap.pendingAppsDialogTrigger` is disabled in launchd, AAP enables it before loading. A disabled override survives a reinstall, and `launchctl bootstrap` otherwise fails with `Bootstrap failed: 5: Input/output error`.
* `com.apple.quarantine` is removed from those plists and their helper scripts after they are written. macOS 27 will not load a LaunchDaemon that still has the quarantine flag.
* A failed load is written to `aap.log`. Earlier builds discarded the `launchctl` error.
* A run from the installed folder loads `xyz.techitout.aap` when that job is not currently loaded.

See [Getting Started](Getting-Started#launchdaemons).

### Uninstall

`--uninstall` unloads and removes `xyz.techitout.aap.pendingAppsDialogTrigger` along with the other LaunchDaemons. It already removed `xyz.techitout.aap` and the legacy Install Now daemon.

## Version 3.7.1

There are no new required settings. Existing `IgnoredLabels`, `RequiredLabels`, and `OptionalLabels` values keep working. Two optional keys were added.

### New managed preference keys

| Key | Purpose |
| --- | --- |
| `WebhookURLGoogleChat` | Google Chat incoming webhook. Used when `WebhookFeature` is `ALL` or `FAILURES`. [Webhooks](Webhooks#google-chat) |
| `MosyleConsoleURL` | Optional Mosyle admin console host for webhook device links. [Webhooks](Webhooks#mosyle) |

CLI: `--webhook-url-google-chat=` and `--mosyle-console-url=`.

### Webhooks

Google Chat receives the same patch result already sent to Slack and Teams: status, serial number, model, user, labels, errors, and the MDM device link. [Full details](Webhooks)

Mosyle **View in Mosyle** links now open the admin console. Business enrollments use `https://mybusiness.mosyle.com`. Other Mosyle enrollments use `https://my.mosyle.com`. The enrollment `ServerURL` is no longer used for that link.

### Discovery and labels

* A same-line Installomator header such as `chatgpt|codex)` is read during discovery. Those labels were previously skipped with no log entry.
* A configured name that is an alias, rather than the fragment filename, is stored as the filename. `visualstudiocode` becomes `microsoftvisualstudiocode`. `codex` becomes `chatgpt`. An exact filename still wins, and wildcards are unchanged. [Label names](Populating-App-Labels#label-names-and-aliases-version-371)
* The `appautopatch` Installomator label is ignored during discovery and background patching, along with `swiftdialog` and `dialog`. App Auto-Patch still updates itself through the [self-update check](Self-Update-Function).
* A label that calls Installomator's `cleanupAndExit` (current `pique`) no longer ends the whole run or leaves an extra Dock icon. That label is skipped and discovery continues.
* Setapp copies under `/Applications/Setapp/` (including `~/Applications/Setapp/`) and `/Users/Shared/Apps/Setapp/` are ignored. A regular copy in `/Applications` is still patched.

### Notifications, uninstall, and logs

* **Install Now** on the queued-apps banner opens the Pending Apps window again. [Pending Apps Dialog](Notifications-and-Pending-Apps#pending-apps-dialog)
* `--uninstall` also removes staged downloads in `/private/tmp/AAPStage`. A symlink at that path is removed and is not followed.
* Log timestamps are `YYYY-MM-DD HH:MM:SS` on every run, including a pending-apps process started from a banner. [Logs](Logs)
* Update Staging no longer prints the previous label's variables into the Jamf policy log between apps.
* The console user short name is taken from the `scutil` ConsoleUser UID via `id -un`. A login alias in the `scutil` Name field is no longer used for `su` and other per-user commands. The login window still reports no GUI user.

## Version 3.7.0

`WorkflowBackgroundPatchClosedApps` is enabled by default under `InteractiveMode` 1 and 2. If you are not ready for silent closed-app patching, set it to `false` before deploying 3.6.0 or later. There are no additional breaking defaults in 3.6.1–3.7.0.

### Workflow control

* **Business Hours** blocks interactive workflow activity during configured weekday windows. Optional modes can still run discovery or silently patch closed apps. Deferrals and monthly-cadence dates are moved outside blocked windows. Explicit Install Now, Pending Apps, preview, and discovery-only workflows bypass the window. [Full details](Business-Hours)
* **Scheduled Discovery Only** keeps the pending-app report current while automatic patch prompts and installs remain disabled. [Full details](Scheduled-Discovery-and-User-Driven-Patching)
* **Pending Apps Dialog** reads the existing report without rescanning. Install Now patches exactly the displayed queue in-process and skips redundant staging/background-patch phases. [Full details](Notifications-and-Pending-Apps#pending-apps-dialog)
* **Pre/Post Patch Scripts** provide managed, validated hooks around Installomator installation work. [Full details](Workflows#prepost-patch-scripts-version-37)
* **Excluded Background Labels** keeps selected apps visible in discovery/reporting while excluding them from silent and background updates. [Full details](Populating-App-Labels#excluded-background-labels-version-37)

### End-user experience

* **Banner notifications** report silent updates and queued apps. Queued-app notifications can open the Pending Apps Dialog. [Full details](Notifications-and-Pending-Apps#banner-notifications)
* **Dock icon and badge** show AAP while dialogs are active, with pending/remaining counts during deferral and installation.
* **Safer Dock Quit behavior** reopens a dismissed deferral dialog, offers Show Progress or Continue in Background during patching, and applies an administrator-selected action to discovery/staging. Users cannot stop the workflow after a hard deadline or during Install Now.
* **Determinate preparation progress** shows the queued-app count, current app, and icon while staging or silently patching closed apps.
* **Preview Deferral Dialog** lets administrators test current appearance and language settings without discovery, installation, or schedule changes.
* Every interactive swiftDialog window includes the minimize button.

### Reliability, security, and administration

* **Stale-process recovery** uses a PID file plus heartbeat to recover hung runs and prevent stale or reused PIDs from blocking AAP. It also prevents duplicate AAP instances. [Full details](Process-Recovery)
* **Staging no-data timeout** prevents a stalled download from waiting forever.
* **Skip Pre-Update Verification** can bypass unreliable local Gatekeeper/Team ID checks during discovery while retaining Installomator's post-download validation.
* **GitHub API Authentication** supports a managed personal access token for higher API rate limits. The token is neither stored locally nor logged.
* **Mosyle support** adds enrollment detection, Self Service overlay selection, and webhook device links.
* **Workspace ONE Teams links** now resolve the same way as Slack links.
* The `AAP-LatestPatches` Jamf extension attribute no longer risks stalling inventory updates.

### Logging

* `aap.log` contains regular workflow output only.
* `aap_verbose.log` is written only while `VerboseMode` is enabled; when enabled, it contains regular plus verbose output.
* Duplicate verbose entries were removed, log identity is cached, file descriptors are reused, and high-frequency swiftDialog update logging was removed. [Full details](Logs)

### Label and preference fixes

* Ignored-label filtering now remains reliable after discovery.
* `IgnoredLabels="*"` stays a single wildcard instead of expanding into hundreds of local preference entries.
* Required labels always take priority over ignored wildcards.
* Array-form label preferences no longer introduce punctuation as fake labels.
* Local preference reads fall back to the plist when the preferences cache returns an empty value.
* One-shot Pending Apps and preview workflows preserve an existing `NextAutoLaunch`.
* Reset Defaults clears pending-apps and discovery-only one-shot state so a previous request cannot unexpectedly resume afterward.

### Migration notes

* Early 3.7.0 release candidates used `ScheduleWorkflowActive*`. Replace those allow-list settings with the inverse `BusinessHours*` blocked windows.
* Legacy `ShowNotifications` is treated as `ShowNotificationsAll`; the local legacy key is removed after migration.
* No configuration change is required for `IgnoredLabels="*"`.

## Version 3.6.3

* If no user is logged in, AAP waits briefly for the Dock and then continues headlessly instead of exiting; swiftDialog checks are skipped because no user session can display them.
* The `AAP-LatestPatches` Jamf extension attribute was hardened so it always returns a result and cannot stall `jamf recon`.

## Version 3.6.2

* Fully silent runs now correctly skip the Dock wait introduced in 3.6.1.
* Jamf Self Service/Self Service+ overlay selection validates the application and extracted icon, falls back safely, and logs its decisions in verbose mode.
* Release packages now expose real product/build versions to MDM systems instead of version `0`, allowing newer packages to replace older uploads.

## Version 3.6.1

* Fully silent runs (`InteractiveMode=0` and `--workflow-install-now-silent`) no longer depend on an active user session or swiftDialog.
* Self-update preferences are resolved before the first self-update check.
* Custom Installomator branch matching is exact.
* Empty support phone, email, and website values are hidden rather than displayed as placeholders.
* Monthly patch cadence preserves an already-correct future date when AAP is run early.
* Jamf Self Service overlay icons fall back to the app's default icon when no custom icon exists.
* The release package no longer prompts Apple silicon Macs to install Rosetta.
* The Jamf schema uses the correct `VersionComparisonMethod` key casing.
* Successful all-up-to-date runs no longer log errors caused by the obsolete `notice` function or undefined `scriptLog` variable.

## Version 3.6.0

Released 20-Jul-2026. This is the first of the quieter-fleet releases: closed apps can patch in the background, installers can be staged ahead of time, and discovery no longer has to re-scan on every deferral.

`WorkflowBackgroundPatchClosedApps` is enabled by default under `InteractiveMode` 1 and 2. If you are not ready for silent closed-app patching, set it to `false` before deploying 3.6.0 or later.

### Workflow

* **Background Patch Closed Apps** silently installs updates for apps that are not currently open, immediately after discovery and before any dialog. Open apps remain in the deferral/hard-deadline queue. If every pending update is resolved silently, no dialog appears. Enabled by default under `InteractiveMode` 1 and 2. `InteractiveMode` 0 is unchanged. [Full details](Workflows#background-patch-closed-apps-version-36)
  * Key: `WorkflowBackgroundPatchClosedApps` — default `true`
* **Update Staging** pre-downloads pending installers before the user is prompted. Staging always runs first; later steps reuse the local copy. Stale staged files are removed automatically. [Full details](Workflows#update-staging-version-36)
  * Key: `WorkflowStageUpdates` — default `false`
* **Discovery Frequency** skips re-scanning within a configurable number of hours and reuses the previous queue (backed by the report PLIST). [Full details](Workflows#discovery-frequency-version-36)
  * Key: `DiscoveryFrequency` — current default `24` hours (`0` still means discover every workflow)
* **`--force-discovery`** is a one-shot trigger that forces discovery on the next run, including after a LaunchDaemon relaunch. `WorkflowDisableAppDiscovery` still takes priority.
* Apps found in `.Trash`, `/Applications (Parallels)/`, and `/Applications (Virtual Machines)/` are ignored during discovery.

### Reporting and Support App

* **Update queue reporting** writes currently queued apps to `xyz.techitout.appAutoPatchReport.plist` in a Munki-style `ItemsToInstall` array. [Full details](Reporting)
* **Root3 Support App extension example** (`Resources/SupportApp-Extension/`) shows a pending-update count and can open a list dialog or start Install Now. In 3.7.0 the list action uses `--pending-apps-dialog` instead of spawning a second `--workflow-install-now` process.

### End-user experience

* **Banner images** can replace the plain text title on Patching, Deferral, and Hard Deadline dialogs (file, URL, colour, or gradient). Compact discovery and “all up to date” mini dialogs stay text-only. [Full details](End-User-Experience#banner-image)
  * Keys: `BannerImage`, `BannerTitle` (leave unset for no overlaid title), `BannerHeight`
* **Version details** show current and new versions under each app name in deferral and hard-deadline lists.
* **Install Now confirmation** asks before the deferral dialog proceeds. Default timeout is 15 seconds (`DialogTimeoutConfirmInstall`); expiry continues the install. “No, Go Back” restores the deferral countdown where it left off. The hard-deadline dialog is unchanged. [Full details](InteractiveMode-2#install-now-confirmation-version-36)
* **InteractiveMode 2 preparation dialog** stays visible while staging and silently patching closed apps, instead of an empty gap after discovery.
* **Ignore DND Apps** excludes named background utilities (for example Logi Options+ or Amphetamine) from Focus/display-sleep-assertion detection. Names must match macOS exactly.
  * Key: `IgnoreDNDApps`

### Logging, packaging, and reliability

* Verbose logs are archived instead of being deleted every run, matching main-log rotation (capped archives). 3.7.0 later gates `aap_verbose.log` behind `VerboseMode`. [Full details](Logs)
* Signed and notarized `.pkg` installers are attached to every GitHub Release. [Full details](Deployment-Methods)
* Startup waits for the Dock before interactive workflows (later refined in 3.6.1–3.6.3 for silent and no-user sessions).
* swiftDialog download and code-signing verification retry up to three times.

### Fixes

* `RemoveInstallomatorPath` honored when managed as `TRUE`
* Support Team Website hidden when set to `hide`
* Workspace ONE MDM URL populated correctly for Slack webhooks
* Support Team Name values with umlauts display correctly
* Installomator version/date logged correctly when the Installomator self-updater is disabled
* InteractiveMode 2 preparation dialog closes when every queued app is patched silently
* `SelfUpdateFrequency` no longer always behaves as daily
* Staging and error-log paths hardened on multi-user Macs
* Unset `BannerTitle` no longer overlays `AppTitle` on a banner that already contains title text
* Installomator labels that call `printlog` from their own fragment (for example `googlechrome`) are evaluated during discovery instead of being skipped
