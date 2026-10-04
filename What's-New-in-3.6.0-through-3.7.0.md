# What's New in App Auto-Patch 3.6.0 through 3.7.0

Changes in 3.7.1 are on [What's New in 3.7.1](What's-New-in-3.7.1).

This page summarizes the user-facing changes from **3.6.0 through 3.7.0**. For full implementation history, see the repository's [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/CHANGELOG.md).

## Before upgrading

The important 3.6.0 upgrade note still applies: `WorkflowBackgroundPatchClosedApps` is enabled by default under `InteractiveMode` 1 and 2. If you are not ready for silent closed-app patching, set it to `false` before deploying 3.6.0 or later. There are no additional breaking defaults in 3.6.1–3.7.0.

Administrators upgrading from 3.5.x should start with the [3.6.0](#version-360) features below. Administrators already on 3.6.0 should review:

- [Business Hours](Business-Hours), which replaces the earlier `ScheduleWorkflowActive` allow-list design
- [Notifications and the Pending Apps Dialog](Notifications-and-Pending-Apps)
- [Scheduled Discovery and User-Driven Patching](Scheduled-Discovery-and-User-Driven-Patching)
- [Process Recovery](Process-Recovery)
- [Pre/Post Patch Scripts](Workflows#prepost-patch-scripts-version-37)
- The revised [verbose logging behavior](Logs#verbose-mode-version-37)

## Version 3.7.0

### Workflow control

- **Business Hours** blocks interactive workflow activity during configured weekday windows. Optional modes can still run discovery or silently patch closed apps. Deferrals and monthly-cadence dates are moved outside blocked windows. Explicit Install Now, Pending Apps, preview, and discovery-only workflows bypass the window. [Full details](Business-Hours)
- **Scheduled Discovery Only** keeps the pending-app report current while automatic patch prompts and installs remain disabled. [Full details](Scheduled-Discovery-and-User-Driven-Patching)
- **Pending Apps Dialog** reads the existing report without rescanning. Install Now patches exactly the displayed queue in-process and skips redundant staging/background-patch phases. [Full details](Notifications-and-Pending-Apps#pending-apps-dialog)
- **Pre/Post Patch Scripts** provide managed, validated hooks around Installomator installation work. [Full details](Workflows#prepost-patch-scripts-version-37)
- **Excluded Background Labels** keeps selected apps visible in discovery/reporting while excluding them from silent and background updates. [Full details](Populating-App-Labels#excluded-background-labels-version-37)

### End-user experience

- **Banner notifications** report silent updates and queued apps. Queued-app notifications can open the Pending Apps Dialog. [Full details](Notifications-and-Pending-Apps#banner-notifications)
- **Dock icon and badge** show AAP while dialogs are active, with pending/remaining counts during deferral and installation.
- **Safer Dock Quit behavior** reopens a dismissed deferral dialog, offers Show Progress or Continue in Background during patching, and applies an administrator-selected action to discovery/staging. Users cannot stop the workflow after a hard deadline or during Install Now.
- **Determinate preparation progress** shows the queued-app count, current app, and icon while staging or silently patching closed apps.
- **Preview Deferral Dialog** lets administrators test current appearance and language settings without discovery, installation, or schedule changes.
- Every interactive swiftDialog window includes the minimize button.

### Reliability, security, and administration

- **Stale-process recovery** uses a PID file plus heartbeat to recover hung runs and prevent stale or reused PIDs from blocking AAP. It also prevents duplicate AAP instances. [Full details](Process-Recovery)
- **Staging no-data timeout** prevents a stalled download from waiting forever.
- **Skip Pre-Update Verification** can bypass unreliable local Gatekeeper/Team ID checks during discovery while retaining Installomator's post-download validation.
- **GitHub API Authentication** supports a managed personal access token for higher API rate limits. The token is neither stored locally nor logged.
- **Mosyle support** adds enrollment detection, Self Service overlay selection, and webhook device links.
- **Workspace ONE Teams links** now resolve the same way as Slack links.
- The `AAP-LatestPatches` Jamf extension attribute no longer risks stalling inventory updates.

### Logging

- `aap.log` contains regular workflow output only.
- `aap_verbose.log` is written only while `VerboseMode` is enabled; when enabled, it contains regular plus verbose output.
- Duplicate verbose entries were removed, log identity is cached, file descriptors are reused, and high-frequency swiftDialog update logging was removed. [Full details](Logs)

### Label and preference fixes

- Ignored-label filtering now remains reliable after discovery.
- `IgnoredLabels="*"` stays a single wildcard instead of expanding into hundreds of local preference entries.
- Required labels always take priority over ignored wildcards.
- Array-form label preferences no longer introduce punctuation as fake labels.
- Local preference reads fall back to the plist when the preferences cache returns an empty value.
- One-shot Pending Apps and preview workflows preserve an existing `NextAutoLaunch`.
- Reset Defaults clears pending-apps and discovery-only one-shot state so a
  previous request cannot unexpectedly resume afterward.

### Migration notes

- Early 3.7.0 release candidates used `ScheduleWorkflowActive*`. Replace those
  allow-list settings with the inverse `BusinessHours*` blocked windows.
- Legacy `ShowNotifications` is treated as `ShowNotificationsAll`; the local
  legacy key is removed after migration.
- No configuration change is required for `IgnoredLabels="*"`.

## Version 3.6.3

- If no user is logged in, AAP waits briefly for the Dock and then continues headlessly instead of exiting; swiftDialog checks are skipped because no user session can display them.
- The `AAP-LatestPatches` Jamf extension attribute was hardened so it always returns a result and cannot stall `jamf recon`.

## Version 3.6.2

- Fully silent runs now correctly skip the Dock wait introduced in 3.6.1.
- Jamf Self Service/Self Service+ overlay selection validates the application and extracted icon, falls back safely, and logs its decisions in verbose mode.
- Release packages now expose real product/build versions to MDM systems instead of version `0`, allowing newer packages to replace older uploads.

## Version 3.6.1

- Fully silent runs (`InteractiveMode=0` and `--workflow-install-now-silent`) no longer depend on an active user session or swiftDialog.
- Self-update preferences are resolved before the first self-update check.
- Custom Installomator branch matching is exact.
- Empty support phone, email, and website values are hidden rather than displayed as placeholders.
- Monthly patch cadence preserves an already-correct future date when AAP is run early.
- Jamf Self Service overlay icons fall back to the app's default icon when no custom icon exists.
- The release package no longer prompts Apple silicon Macs to install Rosetta.
- The Jamf schema uses the correct `VersionComparisonMethod` key casing.
- Successful all-up-to-date runs no longer log errors caused by the obsolete
  `notice` function or undefined `scriptLog` variable.

## Version 3.6.0

Released 20-Jul-2026. This is the first of the quieter-fleet releases: closed apps can patch in the background, installers can be staged ahead of time, and discovery no longer has to re-scan on every deferral.

### Workflow

- **Background Patch Closed Apps** silently installs updates for apps that are not currently open, immediately after discovery and before any dialog. Open apps remain in the deferral/hard-deadline queue. If every pending update is resolved silently, no dialog appears. Enabled by default under `InteractiveMode` 1 and 2. `InteractiveMode` 0 is unchanged. [Full details](Workflows#background-patch-closed-apps-version-36)
  - Key: `WorkflowBackgroundPatchClosedApps` — default `true`
- **Update Staging** pre-downloads pending installers before the user is prompted. Staging always runs first; later steps reuse the local copy. Stale staged files are removed automatically. [Full details](Workflows#update-staging-version-36)
  - Key: `WorkflowStageUpdates` — default `false`
- **Discovery Frequency** skips re-scanning within a configurable number of hours and reuses the previous queue (backed by the report PLIST). [Full details](Workflows#discovery-frequency-version-36)
  - Key: `DiscoveryFrequency` — current default `24` hours (`0` still means discover every workflow)
- **`--force-discovery`** is a one-shot trigger that forces discovery on the next run, including after a LaunchDaemon relaunch. `WorkflowDisableAppDiscovery` still takes priority.
- Apps found in `.Trash`, `/Applications (Parallels)/`, and `/Applications (Virtual Machines)/` are ignored during discovery.

### Reporting and Support App

- **Update queue reporting** writes currently queued apps to `xyz.techitout.appAutoPatchReport.plist` in a Munki-style `ItemsToInstall` array. [Full details](Reporting)
- **Root3 Support App extension example** (`Resources/SupportApp-Extension/`) shows a pending-update count and can open a list dialog or start Install Now. In 3.7.0 the list action uses `--pending-apps-dialog` instead of spawning a second `--workflow-install-now` process.

### End-user experience

- **Banner images** can replace the plain text title on Patching, Deferral, and Hard Deadline dialogs (file, URL, colour, or gradient). Compact discovery and “all up to date” mini dialogs stay text-only. [Full details](End-User-Experience#banner-image)
  - Keys: `BannerImage`, `BannerTitle` (leave unset for no overlaid title), `BannerHeight`
- **Version details** show current and new versions under each app name in deferral and hard-deadline lists.
- **Install Now confirmation** asks before the deferral dialog proceeds. Default timeout is 15 seconds (`DialogTimeoutConfirmInstall`); expiry continues the install. “No, Go Back” restores the deferral countdown where it left off. The hard-deadline dialog is unchanged. [Full details](InteractiveMode-2#install-now-confirmation-version-36)
- **InteractiveMode 2 preparation dialog** stays visible while staging and silently patching closed apps, instead of an empty gap after discovery.
- **Ignore DND Apps** excludes named background utilities (for example Logi Options+ or Amphetamine) from Focus/display-sleep-assertion detection. Names must match macOS exactly.
  - Key: `IgnoreDNDApps`

### Logging, packaging, and reliability

- Verbose logs are archived instead of being deleted every run, matching main-log rotation (capped archives). 3.7.0 later gates `aap_verbose.log` behind `VerboseMode`. [Full details](Logs)
- Signed and notarized `.pkg` installers are attached to every GitHub Release. [Full details](Deployment-Methods)
- Startup waits for the Dock before interactive workflows (later refined in 3.6.1–3.6.3 for silent and no-user sessions).
- swiftDialog download and code-signing verification retry up to three times.

### Fixes

- `RemoveInstallomatorPath` honored when managed as `TRUE`
- Support Team Website hidden when set to `hide`
- Workspace ONE MDM URL populated correctly for Slack webhooks
- Support Team Name values with umlauts display correctly
- Installomator version/date logged correctly when the Installomator self-updater is disabled
- InteractiveMode 2 preparation dialog closes when every queued app is patched silently
- `SelfUpdateFrequency` no longer always behaves as daily
- Staging and error-log paths hardened on multi-user Macs
- Unset `BannerTitle` no longer overlays `AppTitle` on a banner that already contains title text
- Installomator labels that call `printlog` from their own fragment (for example `googlechrome`) are evaluated during discovery instead of being skipped

## Related pages

- [Configure Settings](Configure-Settings)
- [Command Line Options](Command-Line-Options)
- [Workflows](Workflows)
- [End User Experience](End-User-Experience)
- [Reporting](Reporting)
