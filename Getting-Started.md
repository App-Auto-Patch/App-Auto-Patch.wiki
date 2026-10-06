The best way to get started with App Auto-Patch is to test it locally via the command line. This allows you to try different options and view the log as the workflow runs, and enable debug-mode to prevent any app updates from occurring.

# Choose a Deployment Method
App Auto-Patch can be deployed one of two ways:
1. **PKG Deployment** - A pre-built, signed & notarized `.pkg` installer, attached to every [GitHub Release](https://github.com/App-Auto-Patch/App-Auto-Patch/releases). Use this as long as you don't need to make any customizations directly to the script or its default values.
2. **Script Deployment** - The original deployment method: download and deploy/run the `.zsh` script directly. Good for advanced deployments where you need to make customizations to the script or its default values.

See the [Deployment Methods](Deployment-Methods) page for a full explanation of both options, including step-by-step instructions for each.

The steps below use Script Deployment, since it's the quickest way to test AAP locally via the command line.

# Testing App Auto-Patch Locally
1. Download the main version of AAP from the releases page
2. Give the downloaded AAP script file the appropriate execute permissions: `sudo chmod a+x ~/Downloads/App-Auto-Patch-via-Dialog.zsh`
3. APP must run with root permissions, and the debug mode is enabled with the `--debug-mode` option: `sudo ~/Downloads/App-Auto-Patch-via-Dialog.zsh --debug-mode`
4. The AAP script automatically installs itself and the necessary components anytime it's run from outside the working folder /Library/Management/AppAutoPatch/
5. After AAP installs itself, it automatically starts the workflow in debug mode, and the dialog for analyzing applications should appear.
6. Once installed, you can use AAP like any other built-in command-line tool. To test a workflow again or try different options, simply start with `sudo appautopatch` followed by any other options in the Terminal.

# Getting Started Tips
* When AAP runs, it maintains a settings file similar to a regular application. For example, you only need to use the `--debug-mode` option once. After that, every time you run `sudo appautopatch`, it remains in debug-mode until you disable it via the `--debug-mode-off` option
* To test deferral appearance without discovery, installation, or schedule changes, use `sudo appautopatch --preview-deferral-dialog`.
* You can list all possible AAP options by using the `appautopatch --usage` option. You can also open your default browser to this wiki by using the `appautopatch --help`
* If you want to disable AAP without uninstalling it, use `sudo appautopatch --workflow-disable-relaunch --reset-defaults` in the Terminal.
* If you want to uninstall AAP, you can do so by running `sudo appautopatch --uninstall`. As of 3.7.1 this also removes staged downloads in `/private/tmp/AAPStage`. A symlink at that path is removed and is not followed. As of 3.7.2 it also unloads and removes the `xyz.techitout.aap.pendingAppsDialogTrigger` LaunchDaemon.

# LaunchDaemons
Install writes `/Library/LaunchDaemons/xyz.techitout.aap.plist` and `/Library/LaunchDaemons/xyz.techitout.aap.pendingAppsDialogTrigger.plist`. As of 3.7.2:

* If launchd has either label set to `disabled`, AAP runs `launchctl enable` before loading it. A disabled override survives a reinstall, and `launchctl bootstrap` otherwise fails with `Bootstrap failed: 5: Input/output error`.
* `com.apple.quarantine` is removed from those plists and their helper scripts. macOS 27 will not load a LaunchDaemon that still has the quarantine flag.
* A failed load is written to `aap.log`. Earlier builds discarded the `launchctl` error.

# Configuration Profiles
* Managed Configuration: If you use a managed configuration from your MDM, the configuration profile gets stored in `/Library/Managed Preferences/xyz.techitout.appAutoPatch.plist`
* Local Configuration: All settings, options, and information used by App Auto-Patch get stored in a local configuration profile in the install folder. If you are using a Managed configuration, those options get pulled from the Managed profile and are also populated in the local profile. 
  * The default location and filename are `/Library/Management/AppAutoPatch/xyz.techitout.appAutoPatch.plist`

# [Logs](Logs)
The App Auto Patch script logs all activity. The logs are located at `/Library/Management/AppAutoPatch/logs/aap.log` by default. You can produce detailed logs to assist in troubleshooting by running with `--verbose-mode`. Once done troubleshooting, you can disable verbose mode with `--verbose-mode-off`\
As of 3.7.0, `/Library/Management/AppAutoPatch/logs/aap_verbose.log` is written only while Verbose Mode is enabled. It contains the full regular + verbose transcript, while `aap.log` always remains regular output only.

# Managed Login Item Configuration Profile
For macOS 13 and later, consider deploying a managed login item configuration profile to prevent end-users from disabling the App Auto Patch LaunchDaemon. There is an [Managed-Login-Item-Example-Configuration-Profile](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Resources/App%20Auto-Patch%20Managed%20Login%20Item%20Example.mobileconfig) in the Resources folder