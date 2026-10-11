# What's New in App Auto-Patch 3.7.2

Changes in 3.7.3 are on [What's New in 3.7.3](What's-New-in-3.7.3).

This page summarizes the user-facing changes in **3.7.2**. For the full history, see the repository [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/3.7.2/CHANGELOG.md). Earlier releases are on [What's New in 3.7.1](What's-New-in-3.7.1).

There are no new required settings. Discovery-only runs still do not install anything until `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` is set to `true`.

## New managed preference key

| Key | Purpose |
| --- | --- |
| `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` | When `true`, a discovery-only run installs updates for apps that are not open. Default `false`. [Scheduled Discovery](Scheduled-Discovery-and-User-Driven-Patching#background-patch-closed-apps-version-372) |

```xml
<key>WorkflowDiscoveryOnlyBackgroundPatchClosedApps</key>
<true/>
```

This key does not change `WorkflowBackgroundPatchClosedApps`. That key still applies only to the normal interactive workflow.

The profile manifest is version 6 and includes this key.

## Discovery-only background patching

Scheduled discovery and `--workflow-discovery-only` can silently install updates for apps that are not open. Open apps, blocked apps, and anything in `ExcludedBackgroundLabels` stay in the pending-apps report. There is still no deferral dialog, and the regular patch cycle is not marked complete.

Notifications follow the same silent-updated, silent-and-queued, and apps-queued settings as a normal run.

Leave the new key unset or `false` to keep the 3.7.0 and 3.7.1 behavior: discover and notify, and wait for the user to start an install. [Full details](Scheduled-Discovery-and-User-Driven-Patching)

## LaunchDaemons

* If `xyz.techitout.aap` or `xyz.techitout.aap.pendingAppsDialogTrigger` is disabled in launchd, AAP enables it before loading. A disabled override survives a reinstall, and `launchctl bootstrap` otherwise fails with `Bootstrap failed: 5: Input/output error`.
* `com.apple.quarantine` is removed from those plists and their helper scripts after they are written. macOS 27 will not load a LaunchDaemon that still has the quarantine flag.
* A failed load is written to `aap.log`. Earlier builds discarded the `launchctl` error.
* A run from the installed folder loads `xyz.techitout.aap` when that job is not currently loaded.

See [Getting Started](Getting-Started#launchdaemons).

## Uninstall

`--uninstall` unloads and removes `xyz.techitout.aap.pendingAppsDialogTrigger` along with the other LaunchDaemons. It already removed `xyz.techitout.aap` and the legacy Install Now daemon.
