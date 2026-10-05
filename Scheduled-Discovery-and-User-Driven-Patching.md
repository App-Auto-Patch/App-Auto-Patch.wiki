# Scheduled Discovery and User-Driven Patching

App Auto-Patch 3.7.0 can keep pending-app inventory current without automatically prompting users or installing updates. This supports fleets where users initiate patching from a notification, Support App tile, Self Service item, or another explicit action.

## Configuration

Pair `WorkflowDisableRelaunch` with `WorkflowScheduledDiscovery`:

```xml
<key>WorkflowDisableRelaunch</key>
<true/>
<key>WorkflowScheduledDiscovery</key>
<true/>
<key>DiscoveryFrequency</key>
<integer>24</integer>
```

`WorkflowScheduledDiscovery` defaults to `false` and has an effect only while `WorkflowDisableRelaunch` is true.

## Scheduled discovery behavior

At each `DiscoveryFrequency` interval, AAP runs a headless discovery-only workflow that:

- Scans applications and refreshes `DiscoveredLabels`
- Rebuilds the [pending-app report](Reporting)
- Optionally stages installers when `WorkflowStageUpdates=true`
- When `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` is `true`, installs updates for apps that are not open. This started in 3.7.2 and defaults to `false`. (#283)
- Notifies the user about apps updated in the background, apps still queued, or both, using the same notification settings as a normal run
- Writes the next discovery date and exits

Open or blocked apps, and anything in `ExcludedBackgroundLabels`, stay in the report. The Pending Apps dialog remains the way to install those.

Leave `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` unset or `false` to keep the 3.7.0 and 3.7.1 behavior: discover and notify, and do not install anything until the user starts an install. `WorkflowBackgroundPatchClosedApps` still controls only the normal interactive workflow.

It does **not**:

- Evaluate focus, deferral, or hard-deadline UI
- Display discovery, staging, deferral, or patching dialogs
- Install applications that are open, unless the user later chooses Install Now
- Mark the regular patch cycle complete

Explicit user actions still install normally:

- [Pending Apps Dialog](Notifications-and-Pending-Apps#pending-apps-dialog)
- Queued notification's Install Now action
- Root3 Support App tile
- `--workflow-install-now`
- `--workflow-install-now-silent`

## One-shot discovery-only trigger

Run an immediate headless discovery/report refresh with:

```shell
sudo appautopatch --workflow-discovery-only
```

This is a one-shot request. It preserves the schedule it interrupted and survives an out-of-folder install, LaunchDaemon restart, or transient network deferral.

## Interaction with other settings

### WorkflowDisableAppDiscovery

`WorkflowDisableAppDiscovery=true` remains authoritative. It prevents discovery even if scheduled discovery or `--workflow-discovery-only` is requested.

### DiscoveryFrequency

With a value greater than zero, the next discovery is based on that many hours.

`DiscoveryFrequency=0` traditionally means "discover every workflow." In scheduled-discovery mode, AAP instead uses `DeferralTimerWorkflowRelaunch` with a minimum of two minutes, avoiding a LaunchDaemon loop every 60 seconds.

### Business Hours

Discovery-only workflows bypass [Business Hours](Business-Hours). As of 3.7.2 they can still patch closed apps when `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` is `true`. They do not show a deferral dialog.

### Background patch closed apps (Version 3.7.2)

`WorkflowDiscoveryOnlyBackgroundPatchClosedApps` defaults to `false`. Set it to `true` when a discovery-only run should install updates for apps that are not open:

```xml
<key>WorkflowDiscoveryOnlyBackgroundPatchClosedApps</key>
<true/>
```

Open apps, blocked apps, and `ExcludedBackgroundLabels` stay in the pending-apps report. This key does not change `WorkflowBackgroundPatchClosedApps`.

### Update staging

`WorkflowStageUpdates=true` stages installers after discovery. This is particularly useful for user-driven patching: when a user later approves the Pending Apps Dialog, AAP can reuse the staged installers and proceed directly to installation.

### Notifications

Enable queued-app notifications to tell users when new updates are ready:

```xml
<key>ShowNotificationsAll</key>
<false/>
<key>ShowNotificationsAppsQueued</key>
<true/>
```

See [Notifications and Pending Apps](Notifications-and-Pending-Apps).

## Stopping a run

`sudo appautopatch --stop` disarms a pending one-shot request, restores the schedule it interrupted, and preserves scheduled-discovery mode. Controlled errors and signal exits also write or restore a safe future date so AAP does not retry every minute.

## Recommended user-driven configuration

```xml
<key>WorkflowDisableRelaunch</key>
<true/>
<key>WorkflowScheduledDiscovery</key>
<true/>
<key>DiscoveryFrequency</key>
<integer>24</integer>
<key>WorkflowStageUpdates</key>
<true/>
<key>ShowNotificationsAll</key>
<false/>
<key>ShowNotificationsAppsQueued</key>
<true/>
```

This scans once per day, stages pending updates, and notifies the user. Installation begins only after an explicit action.
