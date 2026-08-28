# App Auto-Patch: Silent Discovery, Interactive Patching Mode

## Overview

App Auto-Patch is designed to streamline the process of identifying and updating installed software. This wiki page focuses on the end-user experience when App Auto-Patch's `interactiveMode` is set to `1` or Silent Discovery, Interactive Patching mode, where the discovery of installed applications is silent and the updating process provides real-time feedback.

## Configuring this option

This option can be configured via MDM using the `interactiveMode` Key or the `--interactiveMode` command-line trigger

`<key>InteractiveMode</key> <integer>1</integer>`

`--interactiveMode=1`

## Silent Discovery of Installed Applications
### Process Overview
In this mode, App Auto-Patch discreetly scans the Mac to identify all installed applications. This process occurs in the background, ensuring no disruption to the user's workflow. 

### User Experience
Users will not notice the discovery process, as it is designed to run silently without any notifications or prompts. This feature is particularly beneficial for maintaining an uninterrupted work environment. 

## Background Patch Closed Apps (Version 3.6+)
Immediately after discovery, and before any dialog is shown, App Auto-Patch silently installs updates for any application that isn't currently open (`WorkflowBackgroundPatchClosedApps`, enabled by default). Only applications that are still open and require an update are added to the dialog below - if every pending update can be resolved silently, no dialog appears at all. [Learn more](Workflows#background-patch-closed-apps-version-36).

In 3.7.0, apps in `ExcludedBackgroundLabels` remain in discovery/reporting but are not installed during this background phase. A notification can summarize silently updated apps or open apps that remain queued. See [Notifications and Pending Apps](Notifications-and-Pending-Apps).

## Interactive Update Process
### Update Notification
Once the discovery process is complete, App Auto-Patch presents a list of applications that require updates. This list is displayed in an easy-to-understand dialog, providing users with clear information about which applications are out-of-date. 

![alt text](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/a3c796d9cf67333ea58feb804f9d43059f70c57f/Images/AAP-Patching.png "AAP-Patching")

### Iterative Update Process
- Applications to Update: Users are provided a list of applications that need updates, showing each app's current and new version underneath its name (Version 3.6+). 
- Feedback During Updates: As each application is updated, the user receives real-time feedback. This includes information such as the current application being updated, update progress and the status of each application's update.
- Completion Notification: Upon completion of each update, users are notified, allowing them to keep track of the updates that have been successfully installed. 

## User Experience Benefits
- Transparency: Users are kept informed about the applications being updated and the progress of each update. 
- Efficiency: App Auto-Patch streamlines the update process, saving users time and effort in manually checking and updating each application. 


App Auto-Patch in `interactiveMode` set to `1` offers a user-friendly, efficient, and transparent way of managing application updates on Mac computers. It balances the convenience of silent discovery with the assurance of interactive feedback during the update process, enhancing the overall user experience. 
