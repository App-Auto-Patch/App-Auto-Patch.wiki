# App Auto-Patch v3.6.0

<!-- markdownlint-disable-next-line first-line-heading no-inline-html -->
[<img align="left" alt="App Auto Patch" src="https://github.com/robjschroeder/App-Auto-Patch/blob/976797289b43a75a8bdc40553046f47438817695/Images/AAPLogo.png" width="128" />](https://techitout.xyz/app-auto-patch)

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

## New in 3.6.0
* [Background Patch Closed Apps](Workflows#background-patch-closed-apps-version-36) - Silently install updates for closed apps immediately after discovery, before any dialog is shown
* [Update Staging](Workflows#update-staging-version-36) - Pre-download pending updates so installs are nearly instantaneous once approved
* [Discovery Frequency](Configure-Settings#discoveryfrequency) - Skip re-scanning installed apps within a configurable time window, with a [`--force-discovery`](Command-Line-Options#--force-discovery) CLI trigger to bypass it
* [Ignore DND Apps](Configure-Settings#ignorednndapps) - Exclude specific apps from Focus/Do-Not-Disturb display-sleep-assertion detection
* [Banner Image Support](Configure-Settings#bannerimage) - Show a custom banner image, URL, colour, or gradient at the top of dialogs in place of the plain text title
* ["Install Now" Confirmation](InteractiveMode-2#install-now-confirmation-version-36) - A confirmation prompt (with its own countdown) before the deferral dialog's "Install Now" button triggers the install workflow
* [Version Details in Patch Dialogs](InteractiveMode-1#interactive-update-process) - See each app's current and new version underneath its name in the deferral/hard-deadline dialogs
* [Update Queue Reporting](Reporting) - A new `xyz.techitout.appAutoPatchReport.plist` report tracks currently-queued apps in a Munki-style `ItemsToInstall` array for third-party reporting/inventory tools, including a [Root3 Support App](https://github.com/root3nl/SupportApp) extension example
* [Verbose Log Retention](Logs#persistent-one-time-verbose-log) - The verbose log is now archived instead of cleared every run, matching the main log's rotation behavior
* [PKG Deployment](Deployment-Methods) - A signed & notarized `.pkg` installer is now attached to every release, as an alternative to deploying the raw script

See the [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/CHANGELOG.md) for the full list of 3.6.0 changes and fixes.

## Requirements

Although App Auto-Patch can be run completely silently, it is recommended that swiftDialog be installed on computers for end-user dialog. Below is a list of requirements that App Auto-Patch will confirm while starting the script:
- Script must be run as root
- Finder and Dock processes are running (as of Version 3.6.0, AAP waits up to 2 minutes for the Dock to become active before proceeding, ensuring a full user session is established) - skipped as of 3.6.1 for fully-silent runs (`InteractiveMode 0`, or the `--workflow-install-now-silent` trigger), which are expected to run unattended with no user session ever active (e.g. lab/kiosk Macs)
- The computer is not logged into a system account
- Computer is running macOS 12 Monterey or later
- Dialog is installed, and the minimum required version is met if an interactive level is desired

## Getting Started

[Getting Started Wiki Page](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Getting-Started)

[<img alt="App Auto Patch" src="https://github.com/robjschroeder/App-Auto-Patch/blob/6a7ace89d2f4fc6641b1829f04950bbf3401b6f1/Images/AAP-Demo.gif" />](https://techitout.xyz/app-auto-patch)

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