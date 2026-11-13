# App Auto-Patch v3.7.7

<!-- markdownlint-disable-next-line first-line-heading no-inline-html -->
[<img align="left" alt="App Auto Patch" src="https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Images/AAPLogo.png" width="128" />](https://github.com/App-Auto-Patch/App-Auto-Patch)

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

## What's New

Changes for each release, newest first, are on [What's New](What's-New).

## Requirements

Although App Auto-Patch can be run completely silently, it is recommended that swiftDialog be installed on computers for end-user dialog. Below is a list of requirements that App Auto-Patch will confirm while starting the script:
- Script must be run as root
- Interactive workflows use Finder/Dock when a user session is available. Fully silent runs skip this dependency. As of 3.6.3, other runs wait briefly and continue headlessly when no user logs in instead of exiting.
- The computer is not logged into a system account
- Computer is running macOS 12 Monterey or later
- Dialog is installed, and the minimum required version is met if an interactive level is desired

## Getting Started

[Getting Started Wiki Page](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Getting-Started)

[<img alt="App Auto Patch" src="https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Images/AAP-Demo.gif" />](https://github.com/App-Auto-Patch/App-Auto-Patch)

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