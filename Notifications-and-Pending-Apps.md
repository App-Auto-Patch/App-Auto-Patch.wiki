# Notifications and Pending Apps

App Auto-Patch 3.7.0 can notify users about background activity and give them a fast, explicit path to install queued updates.

## Banner notifications

AAP uses non-persistent swiftDialog banner notifications for three outcomes:

| Type | When it appears |
| --- | --- |
| Silent Updated | Closed apps were updated silently |
| Apps Queued | Discovery found updates that remain queued |
| Silent and Queued | Some apps updated silently and others remain queued |

Queued notifications include **Install Now** and **Dismiss**. Install Now opens the [Pending Apps Dialog](#pending-apps-dialog). As of 3.7.1, that click no longer stalls after startup: the pending-apps LaunchDaemon starts the dialog without unloading itself.

### Notification preferences

`ShowNotificationsAll` is the master switch and defaults to `true`. When it is true, all notification types are enabled and the individual settings are ignored.

```xml
<key>ShowNotificationsAll</key>
<true/>
```

For per-type control, first disable the master switch:

```xml
<key>ShowNotificationsAll</key>
<false/>
<key>ShowNotificationsSilentUpdated</key>
<false/>
<key>ShowNotificationsAppsQueued</key>
<true/>
<key>ShowNotificationsSilentAndQueued</key>
<false/>
```

Each individual key defaults to `false`.

CLI options:

```shell
--show-notifications-all
--show-notifications-all-off
--show-notifications-silent-updated
--show-notifications-silent-updated-off
--show-notifications-apps-queued
--show-notifications-apps-queued-off
--show-notifications-silent-and-queued
--show-notifications-silent-and-queued-off
```

`--show-notifications` and `--show-notifications-off` remain aliases for the master setting.

The earlier `ShowNotifications` preference is read as `ShowNotificationsAll`
for compatibility. A legacy local key is removed after migration.

### Approving swiftDialog notifications

Deploy a `com.apple.notificationsettings` profile that allows notifications from:

- `au.csiro.dialog.notifier.banner`
- `au.csiro.dialog.notifier.alert`
- `au.csiro.dialog` for compatibility with swiftDialog 3.0 and earlier

The notifier helper bundle IDs are used by swiftDialog 3.1 and later.
When AAP runs from its root LaunchDaemon, it hands notification delivery to the
logged-in console user's session.

## Pending Apps Dialog

The Pending Apps Dialog reads the existing `ItemsToInstall` array from the [AAP report plist](Reporting#the-report-plist). It does not perform discovery, so it appears quickly and reflects the queue from the most recent scan.

```shell
sudo appautopatch --pending-apps-dialog
```

The dialog shows:

- Application icon and display name
- Installed version
- Available version
- **Install Now** and **Later**

If the report contains no pending apps, AAP displays a brief up-to-date message.

### Install Now behavior

Install Now:

1. Installs exactly the labels shown from `ItemsToInstall`.
2. Continues inside the current AAP process rather than launching another copy.
3. Does not run a fresh discovery.
4. Skips pre-staging because the queue is expected to have already been staged when staging is enabled.
5. Skips Background Patch Closed Apps because the user has approved the install.
6. Goes directly to the standard installation progress dialog.

The intent survives an AAP restart or temporary network deferral.

### Later and schedule preservation

Later leaves a valid existing `NextAutoLaunch` unchanged. It does not replace a short deferral with the default timer or monthly-cadence date. If no usable future schedule exists, AAP creates a safe future schedule so the LaunchDaemon cannot immediately reopen the workflow every minute.

The same schedule-preserving behavior applies to `--preview-deferral-dialog`.

### Language and appearance

The dialog uses AAP's configured title, icon/banner, Help message, version strings, and on-top behavior. The Later button can be localized with:

```text
display_string_pendingapps_button_later
```

Default: `Later`.

## Root3 Support App

The Support App extension's `aap_pending_apps_dialog.zsh` is now a thin launcher for:

```shell
appautopatch --pending-apps-dialog
```

The dialog and installation logic live in the main AAP script, so the Support App action, banner notification, and manual CLI trigger all use the same queue and behavior.

For deployment details, see [Reporting](Reporting#root3-support-app-extension-example).

## Previewing the deferral dialog

Use this one-shot trigger to verify banners, icons, language strings, and layout with sample apps:

```shell
sudo appautopatch --preview-deferral-dialog
```

Neither button installs anything, discovery does not run, and `NextAutoLaunch` is preserved.
