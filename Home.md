# App Auto-Patch v3.7.5

<!-- markdownlint-disable-next-line first-line-heading no-inline-html -->
[<img align="left" alt="App Auto Patch" src="https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Images/AAPLogo.png" width="128" />](https://github.com/App-Auto-Patch/App-Auto-Patch)

## Introduction

App Auto-Patch integrates local application discovery, Installomator, and user-friendly swiftDialog prompts to automate application patch management for Mac computers. With version 3.0, we have elevated automation by introducing several new features, including an automated background agent, settings via configuration profiles, and enhanced deferral options.

![GitHub release (latest by date)](https://img.shields.io/github/v/release/App-Auto-Patch/App-Auto-Patch?display_name=tag)


## Main Features
* AAP 3.0 is designed to be MDM agnostic. While it still works great with Jamf Pro, setup and configuration have moved away from using Jamf Pro parameters.
* AAP 3.0 uses a background agent (LaunchDaemon) which allows `AAP` to work independently of a mobile device management (MDM) service. (In other words, you can take advantage of `AAP` with or without an MDM service.)
* AAP 3.0 performs an automatic installation of all required items and dependencies.
* AAP 3.0 is configurable using interactive command line or managed configuration profiles.
* AAP uses Installomator to inventory installed applications and patch them
* Customized options to ignore installomator labels, require them whether or not the app is installed, or force update only if installed

## New in 3.7.5

* A failed Installomator version lookup is treated as unknown instead of using its timestamped warning as the new version
* `aap.log` records the installed version and the version being installed for background and normal installs
* `aap_verbose.log` holds only the current run. The previous run is copied into `logs-verbose-archive` when the next verbose run starts, and the archive keeps the 10 newest files
* Background installs and the later user-facing install send separate webhooks. Each list contains only the apps that succeeded in that step

See [What's New in 3.7.5](What's-New-in-3.7.5).

## New in 3.7.4

* The install list row shows **Closing...** as soon as an open app has to quit, including while a save dialog is open. The wait checks once a second and continues when the app has closed, still allowing up to 30 seconds.

See [What's New in 3.7.4](What's-New-in-3.7.4).

## New in 3.7.3

* Discovery skips plain apps that are not installed, and still checks required labels, package receipts, computed names, custom install paths, and subfolder app names such as `SketchUp 2026/SketchUp.app`
* The Preparing updates window opens only when `WorkflowStageUpdates` or `WorkflowBackgroundPatchClosedApps` is enabled
* Console-user status lines are written to `aap.log`

See [What's New in 3.7.3](What's-New-in-3.7.3).

## New in 3.7.2

* Discovery-only runs can patch closed apps when `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` is `true`. The default is `false`. Open apps stay queued. [Scheduled Discovery](Scheduled-Discovery-and-User-Driven-Patching#background-patch-closed-apps-version-372)
* `xyz.techitout.aap` and `xyz.techitout.aap.pendingAppsDialogTrigger` are enabled when launchd has them disabled, and `com.apple.quarantine` is removed from those plists so macOS 27 will load them
* `--uninstall` also unloads and removes the pending-apps LaunchDaemon

See [What's New in 3.7.2](What's-New-in-3.7.2).

## New in 3.7.1

* [Google Chat webhooks](Webhooks) and corrected Mosyle admin-console links (`WebhookURLGoogleChat`, `MosyleConsoleURL`)
* Installomator labels with more than one name, such as `chatgpt|codex)`, are discovered. An alias such as `visualstudiocode` is stored as its fragment filename.
* The `appautopatch` label is left to the self-update check instead of background patching
* Queued-app banner **Install Now** opens the Pending Apps window again
* `--uninstall` removes staged downloads in `/private/tmp/AAPStage`
* A label abort during discovery no longer ends the run, and Setapp copies are ignored
* Log timestamps use `YYYY-MM-DD HH:MM:SS` on every run

See [What's New in 3.7.1](What's-New-in-3.7.1).

## New in 3.7.0

* [Business Hours](Business-Hours) — Keep interactive discovery, dialogs, and patching outside configured weekday windows, with optional discovery-only or closed-app silent-patching behavior during those windows
* [Banner Notifications and Pending Apps Dialog](Notifications-and-Pending-Apps) — Notify users about silent/queued updates and let them review the existing queue before installing
* [Scheduled Discovery and User-Driven Patching](Scheduled-Discovery-and-User-Driven-Patching) — Keep reporting current while automatic patch prompts and installations remain disabled
* [Dock Icon and Safer Quit Handling](End-User-Experience#dock-icon-and-quit-behavior-version-37) — Show pending/remaining badges and apply predictable behavior when users quit workflow windows
* [Process Recovery](Process-Recovery) — Recover stale runs, avoid duplicate instances, stop stalled staging downloads, and provide an administrator `--stop` action
* [Pre/Post Patch Scripts](Workflows#prepost-patch-scripts-version-37) — Run validated, managed hooks around Installomator work
* [Excluded Background Labels](Populating-App-Labels#excluded-background-labels-version-37) — Keep selected apps discoverable while excluding them from silent/background updates
* [Cleaner Verbose Logging](Logs#verbose-mode-version-37) — Write verbose output only when requested and keep it out of `aap.log`
* GitHub API authentication, Mosyle integration, Skip Pre-Update Verification, a deferral-dialog preview trigger, determinate preparation progress, and additional reliability fixes

See [What's New in 3.7.5](What's-New-in-3.7.5), [What's New in 3.7.4](What's-New-in-3.7.4), [What's New in 3.7.3](What's-New-in-3.7.3), [What's New in 3.7.2](What's-New-in-3.7.2), [What's New in 3.7.1](What's-New-in-3.7.1), and [What's New in 3.6.0 through 3.7.0](What's-New-in-3.6.0-through-3.7.0).

## Requirements

Although App Auto-Patch can be run completely silently, it is recommended that swiftDialog be installed on computers for end-user dialog. Below is a list of requirements that App Auto-Patch will confirm while starting the script:
- Script must be run as root
- Interactive workflows use Finder/Dock when a user session is available. Fully silent runs skip this dependency. As of 3.6.3, other runs wait briefly and continue headlessly when no user logs in instead of exiting.
- The computer is not logged into a system account
- Computer is running macOS 12 Monterey or later
- Dialog is installed, and the minimum required version is met if an interactive level is desired

## Getting Started

[Getting Started Wiki Page](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Getting-Started)

[<img alt="App Auto Patch" src="https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Images/AAP-Demo.gif" />](https://github.com/App-Auto-Patch/App-Auto-Patch)

## Thank you
Thank you to everyone who has helped contribute to App Auto-Patch, including but not limited to:

- Robert Schroeder ([@robjschroeder](https://github.com/robjschroeder))
- Andrew Spokes ([@TechTrekkie](https://github.com/TechTrekkie))
- Dan Snelson ([@dan-snelson](https://github.com/dan-snelson))
- Andrew Clarke ([@drtaru](https://github.com/drtaru))
- Andrew Barnett ([@andrewmbarnett](https://github.com/AndrewMBarnett))
- Trevor Sysock ([@bigmacadmin](https://github.com/bigmacadmin))
- Bart Reardon ([@bartreardon](https://github.com/bartreardon))
- Charles Mangin ([@option8](https://github.com/option8))
- Gil Burns ([@gilburns](https://github.com/gilburns))