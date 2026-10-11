# App Auto-Patch: Full Interactive Mode
## Overview

App Auto-Patch is designed to streamline the process of identifying and updating installed software. This wiki page focuses on the end-user experience when App Auto-Patch's `interactiveMode` is set to `2` or Full Interactive mode, where the discovery of installed applications and the updating process provide real-time feedback.

## Configuring this option

This option can be configured via MDM using the `interactiveMode` Key or the `--interactiveMode` command-line trigger

`<key>InteractiveMode</key> <integer>2</integer>`

`--interactiveMode=2`

## Interactive Discovery of Installed Applications
### Discovery Feedback
Upon launch, App Auto-Patch presents a dialog to the end-user via swiftDialog indicating the start of the discovery process. This ensure that the user is aware that App Auto-Patch is actively scanning for installed applications. 

![alt text](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/a3c796d9cf67333ea58feb804f9d43059f70c57f/Images/AAP-Discovery.png "AAP-Discovery")

If there are no updates found by App Auto-Patch, users will see an additional pop-up letting them know. 

![alt text](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/a3c796d9cf67333ea58feb804f9d43059f70c57f/Images/AAP-AllAppsUpdated.png "AAP-NoUpdates")

### Process Feedback
During the discovery phase, App Auto-Patch provides real-time feedback displaying information about the applications it is scanning and checking for updates. This includes: 
- The application that is currently being evaluated
- The path to the installed application
In the backgound, App Auto-Patch is comparing the application's installed version versus the latest version available with Installomator. 

### User Experience
This interactive approach keeps the user informed and engaged during the discovery process, enhancing transparency and their own experience. 

## Background Patch Closed Apps & Update Staging (Version 3.6+)
Immediately after discovery, App Auto-Patch stages pending updates (`WorkflowStageUpdates`) and silently installs updates for any application that isn't currently open (`WorkflowBackgroundPatchClosedApps`, enabled by default) - both before any further dialog is shown. A small progress dialog stays visible during that step, so you aren't left looking at an empty screen between the discovery dialog closing and the deferral/hard-deadline dialog appearing. As of 3.7.3 the window opens only when at least one of those two options is enabled. With both off, it is not shown. Pending-apps Install Now still skips the window. Only applications that are still open and require an update are added to the dialog below - if every pending update can be resolved silently, no further dialog appears at all. [Learn more](Workflows#background-patch-closed-apps-version-36).

As of 3.7.0, the preparation dialog uses determinate progress by queued-app count and shows the current app/icon while staging or silently patching. Quitting its Dock icon follows `DialogQuitHandlingDiscoveryStaging`; see [Process Recovery](Process-Recovery#discovery-and-staging-dock-quit).

Apps in `ExcludedBackgroundLabels` are not installed during the background phase but remain available for interactive Install Now or hard-deadline installation.

## Interactive Update Process
### Update Notification
Once the discovery process is complete, App Auto-Patch presents a list of applications that require updates. This list is displayed in an easy-to-understand dialog, providing users with clear information about which applications are out-of-date. 

![alt text](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/a3c796d9cf67333ea58feb804f9d43059f70c57f/Images/AAP-Patching.png "AAP-Patching")

### Iterative Update Process
- Applications to Update: Users are provided a list of applications that need updates, showing each app's current and new version underneath its name (Version 3.6+). 
- Feedback During Updates: As each application is updated, the user receives real-time feedback. This includes information such as the current application being updated, update progress and the status of each application's update.
- Completion Notification: Upon completion of each update, users are notified, allowing them to keep track of the updates that have been successfully installed. 

### Install Now Confirmation (Version 3.6+)
Clicking `Install Now` on the deferral dialog now shows a small confirmation prompt before proceeding, so you don't accidentally close your apps and trigger installs with a single click. A short countdown (default 15 seconds, set by `DialogTimeoutConfirmInstall`) shows how long you have to respond - if it runs out, App Auto-Patch proceeds with the install by default. Choosing "No, Go Back" returns to the deferral dialog, which picks its own countdown back up right where it left off.

## Dock Icon and Pending Badge (Version 3.7+)

With `ShowDockIcon=true` (default), the deferral window shows the pending count in its Dock badge and the installation window counts down remaining apps. Quitting the deferral Dock icon reopens the dialog rather than approving installation; quitting patch progress offers Show Progress or Continue in Background.

See [End User Experience](End-User-Experience#dock-icon-and-quit-behavior-version-37).

## User Experience Benefits
- Enhanced Transparency: Keeping users informed at each step builds trust and clarity. 
- Convenience and Control: This mode is ideal for users who initiate App Auto-Patch themselves, offering a balance of automation and user control. 

App Auto-Patch in `interactiveMode` set to `2` offers a comprehensive, user-friendly solution for managing application updates on Mac computers. Providing detailed prompts and real-time progress feedback, `AAP` enhances the end-user experience, making application maintenance both efficient and transparent. 