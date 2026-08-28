# App Auto-Patch: Silent Operation Mode

## Overview

App Auto-Patch is designed to streamline the process of identifying and updating installed software. This wiki page focuses on the end-user experience when App Auto-Patch's `interactiveMode` is set to `0` or Completely Silent mode, where both the discovery of installed applications and the updating process occur without user interaction. 

## Configuring this option

This option can be configured via MDM using the `interactiveMode` Key or the `--interactiveMode` command-line trigger

`<key>InteractiveMode</key> <integer>0</integer>`

`--interactiveMode=0`

## Silent Discovery and Updating

### Process Overview
In Completely Silent mode, App Auto-Patch operates discretely in the background. It automatically scans the Mac for installed applications and checks for available updates. When an update is found, App Auto-Patch via Installomator will attempt to download and install it, ensuring that the software is up-to-date without requiring user interaction. 

### User Experience
Users benefit from a seamless and uninterrupted workflow, as App Auto-Patch manages updates without displaying prompts via swiftDialog. This feature is especially advantageous in environments where maintaining productivity and reducing distractions is crucial. 

As of 3.6.1/3.6.2, fully silent runs do not wait for Finder/Dock or install/check swiftDialog. They can run on lab, kiosk, or other Macs where no user session has ever become active.

Version 3.7 can optionally send a non-persistent completion notification after silent updates. Control this with `ShowNotificationsAll` or `ShowNotificationsSilentUpdated`; see [Notifications and Pending Apps](Notifications-and-Pending-Apps).

Apps listed in `ExcludedBackgroundLabels` remain discoverable and reportable but are skipped in this mode. See [Excluded Background Labels](Populating-App-Labels#excluded-background-labels-version-37).

### Handling Open Applications via BLOCKING_PROCESS_ACTION
Installomator's handling of open applications requiring updates is governed by the `BLOCKING_PROCESS_ACTION` parameter, set via the `InstallomatorOptions` managed preference key. In Completely Silent mode, any option that would show a user-facing prompt (`prompt_user`, `prompt_user_then_kill`, `prompt_user_loop`, `tell_user`, `tell_user_then_kill`) has no one to respond to it, so `ignore`, `silent_fail`, or `kill` are typically the most appropriate choices for this mode.

See the full, canonical list of `BLOCKING_PROCESS_ACTION` options and their behavior on the [Installomator Integration](Installomator-Integration#blocking-process-action) page.