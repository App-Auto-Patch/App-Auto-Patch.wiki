# What's New in App Auto-Patch 3.7.5

This page summarizes the user-facing changes in **3.7.5**. For the full history, see the repository [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/3.7.5/CHANGELOG.md). Earlier releases are on [What's New in 3.7.4](What's-New-in-3.7.4).

There are no new settings.

## Failed version lookups

When an Installomator version helper fails, its timestamped warning is no longer used as the publicly available version. The lookup is treated as unknown, so AAP does not compare, queue, store, or display the warning as a version.

See [Version Comparison Methods](Version-Comparison-Methods#version-comparison-installomator-fallback).

## Versions in the install log

`aap.log` records the installed version and the version being installed for a silent background patch and for a normal install. A value that was not found is logged as `unknown`.

```text
[INFO] Silent background patch attempt for lowprofile: old version 1.2.0, new version 1.3.0
[INFO] Installing lowprofile: old version 1.2.0, new version 1.3.0
```

The staged-installer line uses the same version text. The installed version comes from discovery. The version being installed comes from discovery, or from the staged `.version` file when discovery was skipped.

See [Logs](Logs#versions-recorded-at-install-version-375).

## Verbose log per run

With `VerboseMode` on, `aap_verbose.log` holds only the current run. At the start of the next verbose run, the previous verbose log is copied to `logs-verbose-archive` as `aap_verbose_YYYY-MM-DD-HHMMSS.log`. The time is when that previous run last wrote. The archive keeps the 10 newest files. `VerboseMode` off leaves `aap_verbose.log` untouched.

See [Logs](Logs#verbose-mode-version-37).

## Separate webhooks for background and user-facing installs

A background patch sends its own webhook listing only the apps that installed successfully in the background. The status is **Success: Background update(s)**. Apps that were open or failed are left out of that notice.

The later user-facing webhook lists only the apps that installed successfully in that session. If every queued app was patched in the background, that second notice is not sent.

Both notices use the existing Slack, Teams, and Google Chat webhook URLs. `WebhookFeature` set to `FAILURES` still does not send a success notice.

See [Webhooks](Webhooks#background-and-user-facing-installs-version-375).
