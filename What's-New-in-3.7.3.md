# What's New in App Auto-Patch 3.7.3

Changes in 3.7.4 are on [What's New in 3.7.4](What's-New-in-3.7.4).

This page summarizes the user-facing changes in **3.7.3**. For the full history, see the repository [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/CHANGELOG.md). Earlier releases are on [What's New in 3.7.2](What's-New-in-3.7.2).

There are no new settings.

## Faster discovery

Discovery builds one inventory of installed application bundles and package receipts, then skips the search for a plain app that is not in that inventory.

These labels are still checked one by one:

* Required labels
* Labels with a package receipt
* A computed app name
* A custom install path
* An app name that includes a subfolder, such as `SketchUp 2026/SketchUp.app`
* A version check that is not a local plist read

Discovery also reads each Installomator label in the shell. Earlier builds started a new process for every line of every label, including labels that were then skipped.

## Logs

The console-user status lines are written to `aap.log`. Earlier builds checked a log-folder variable that is never set, so a root run printed them to the terminal and left the console user's account details out of the verbose log.

See [Logs](Logs).

## Update staging

The temporary script used to resolve a label's download URL is created with a randomized path. A trailing `.sh` in the old template kept the name fixed, and a leftover file made later staging attempts fail until it was removed by hand.

## Preparing updates window

In full interactive mode, the Preparing updates window opens only when `WorkflowStageUpdates` or `WorkflowBackgroundPatchClosedApps` is enabled. With both off, earlier builds opened the window and left it on screen over the pending-updates dialog.

`WorkflowBackgroundPatchClosedApps` is still enabled by default, so the window still appears on a normal interactive run. Pending-apps Install Now still skips the window.

See [Full Interactive](InteractiveMode-2#background-patch-closed-apps-update-staging-version-36).
