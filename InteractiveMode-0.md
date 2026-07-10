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

### Handling Open Applications via BLOCKING_PROCESS_ACTION
Installomator's handling of open applications requiring updates is governed by the `BLOCKING_PROCESS_ACTION` parameter, set via the `InstallomatorOptions` managed preference key. In Completely Silent mode, any option that would show a user-facing prompt (`prompt_user`, `prompt_user_then_kill`, `prompt_user_loop`, `tell_user`, `tell_user_then_kill`) has no one to respond to it, so `ignore`, `silent_fail`, or `kill` are typically the most appropriate choices for this mode.

See the full, canonical list of `BLOCKING_PROCESS_ACTION` options and their behavior on the [Installomator Integration](Installomator-Integration#blocking-process-action) page.