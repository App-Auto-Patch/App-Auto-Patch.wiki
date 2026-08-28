# Business Hours

App Auto-Patch 3.7.0 can avoid interactive discovery, dialogs, and patching during configured weekday time windows. These are **blocked** or do-not-disturb windows: outside them, the normal workflow is allowed.

This replaces the earlier `ScheduleWorkflowActive` allow-list design.

## Basic configuration

Use three-letter English day names and the Mac's local 24-hour time. Windows must
start and end on the same day; split an overnight period into two windows:

```xml
<key>BusinessHours</key>
<string>MON:09:00-17:00,TUE:09:00-17:00,WED:09:00-17:00,THU:09:00-17:00,FRI:09:00-17:00</string>
```

Multiple windows on the same day are supported:

```xml
<key>BusinessHours</key>
<string>MON:09:00-12:00,MON:13:00-17:00</string>
```

This leaves noon to 1 p.m. clear for the normal workflow.

For an overnight block from Monday 10 p.m. through Tuesday 6 a.m., use:

```xml
<key>BusinessHours</key>
<string>MON:22:00-23:59,TUE:00:00-06:00</string>
```

An empty or missing `BusinessHours` value means the workflow is always allowed.
Invalid day names, times, or ranges fail startup validation rather than silently
using a partial schedule.

CLI:

```shell
sudo appautopatch --business-hours="MON:09:00-17:00,TUE:09:00-17:00"
```

## Default behavior during Business Hours

With only `BusinessHours` configured, AAP:

1. Does not start interactive discovery, dialogs, or patching.
2. Moves `NextAutoLaunch` to the end of the active blocked window.
3. Clamps user deferrals and monthly-cadence launch dates so they do not land inside a blocked window.

## Allow discovery without patching

`BusinessHoursAllowDiscovery` lets AAP refresh discovery and the pending-app report during the blocked window, then exit without interactive dialogs or silent patching:

```xml
<key>BusinessHoursAllowDiscovery</key>
<true/>
```

This is useful when reporting or a [Support App pending-update tile](Reporting#root3-support-app-extension-example) should stay current during the workday. If queued-app notifications are enabled, AAP can also notify the user after discovery.

CLI:

```shell
sudo appautopatch --business-hours-allow-discovery
sudo appautopatch --business-hours-allow-discovery-off
```

## Silently patch closed apps

`BusinessHoursSilentDuring` keeps discovery and [Background Patch Closed Apps](Workflows#background-patch-closed-apps-version-36) active while suppressing all interactive dialogs:

```xml
<key>BusinessHoursSilentDuring</key>
<true/>
```

During the blocked window:

- Closed apps can update silently.
- Open or otherwise blocked apps remain queued.
- AAP can send a notification summarizing completed and remaining updates.
- No deferral, hard-deadline, staging, or patch-progress window is shown.

`BusinessHoursSilentDuring` takes priority over `BusinessHoursAllowDiscovery`.

CLI:

```shell
sudo appautopatch --business-hours-silent-during
sudo appautopatch --business-hours-silent-during-off
```

## Hard deadlines

By default, an overdue hard deadline bypasses Business Hours so enforcement cannot be postponed indefinitely.

Soft and focus deadlines continue to respect Business Hours.

Set `BusinessHoursRespectHardDeadline` to `true` if Business Hours must remain absolute even after the hard deadline:

```xml
<key>BusinessHoursRespectHardDeadline</key>
<true/>
```

CLI:

```shell
sudo appautopatch --business-hours-respect-hard-deadline
sudo appautopatch --business-hours-respect-hard-deadline-off
```

## Workflows that bypass Business Hours

These explicit or headless workflows are allowed immediately:

- `--workflow-install-now`
- `--workflow-install-now-silent`
- `--pending-apps-dialog`
- `--preview-deferral-dialog`
- `--workflow-discovery-only`
- Scheduled discovery-only mode

The user or administrator deliberately initiated the first four. Discovery-only workflows cannot display patching or deferral UI and are safe to run during a blocked window.

## Combined example

The following configuration blocks interactive work weekdays from 9 a.m. to 5 p.m., still discovers updates, and sends only queued-app notifications:

```xml
<key>BusinessHours</key>
<string>MON:09:00-17:00,TUE:09:00-17:00,WED:09:00-17:00,THU:09:00-17:00,FRI:09:00-17:00</string>
<key>BusinessHoursAllowDiscovery</key>
<true/>
<key>BusinessHoursSilentDuring</key>
<false/>
<key>ShowNotificationsAll</key>
<false/>
<key>ShowNotificationsAppsQueued</key>
<true/>
```

See [Notifications and Pending Apps](Notifications-and-Pending-Apps) for the required notification profile.

## Migration from early 3.7.0 builds

Early 3.7.0 release candidates used `ScheduleWorkflowActive*`, an allow-list
model that was replaced by the blocked-window `BusinessHours*` settings.
Recreate those schedules using the inverse Business Hours windows. Legacy local
`ScheduleWorkflowActive*` keys are removed when managed preferences are applied.
