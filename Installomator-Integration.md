# Installomator Integration

At the core of App Auto-Patch is its integration with the [Installomator](https://github.com/Installomator/Installomator) project, which plays a crucial role in comparing the versions of installed applications against what is the latest available releases, and then helps to facilitate the update process. 

Utilizing Installomator's capabilities, App Auto-Patch efficiently helps to keep installed applications on Macs up-to-date. 

## Version Comparison
- Current vs Latest Version: App Auto-Patch uses Installomator to find the latest version of the app label for each application installed on the Mac, then compares the two versions to determine whether an update is necessary. 

## Updating Applications
- Seamless Batch Updating: Easily update applications to the latest version with minimal effort for all installed applications at once. 

## Blocking Process Action
Installomator has a built-in function for handling blocking processes, such as an app being open. You can configure this by adding the `BLOCKING_PROCESS_ACTION=` to the `InstallomatorOptions` variable. The `BLOCKING_PROCESS_ACTION` variable controls the behavior of the script when it finds a blocking process running. The default value is `tell_user`. BLOCKING_PROCESS_ACTION prompts use AppleScript popups for interact with the user.

`BLOCKING_PROCESS_ACTION` is ignored if an app has an updateTool variable because closing the app is not necessary. The update tool handles notifying the user. However if `INSTALL=force` is set, then updateTool is not used.

### Available Options

* `ignore`: continue even when blocking processes are found.
* `silent_fail`: Exit script without prompt or installation.
* `prompt_user`: Show a user dialog for each blocking process found, user can choose "Quit and Update" or "Not Now". When "Quit and Update" is chosen, blocking process will be told to quit. Installomator will wait 30 seconds before checking again in case Save dialogs etc are being responded to. Installomator will abort if quitting after three tries does not succeed. "Not Now" will exit Installomator.
* `prompt_user_then_kill`: show a user dialog for each blocking process found, user can choose "Quit and Update" or "Not Now". When "Quit and Update" is chosen, blocking process will be terminated. Installomator will abort if terminating after two tries does not succeed. "Not Now" will exit Installomator.
* `prompt_user_loop`: Like prompt-user, but clicking "Not Now", will just wait an hour, and then it will ask again. WARNING! It might block the MDM agent on the machine, as the script will not exit, it will pause until the hour has passed, possibly blocking for other management actions in this time.
* `tell_user`: (Default) User will be showed a notification about the important update, but user is only allowed to Quit and Continue, and then we ask the app to quit. This is default.
* `tell_user_then_kill`: User will be showed a notification about the important update, but user is only allowed to Quit and Continue. If the quitting fails, the blocking processes will be terminated.
* `kill`: kill process without prompting or giving the user a chance to save.
If any process was closed, Installomator will try to open the app again, after the update process is done.

## Additional Installomator Options
You can find all of the available Installomator options in the [Installomator Wiki](https://github.com/Installomator/Installomator/wiki/Configuration-and-Variables)


***
App Auto-Patch, powered by Installomator, is an essential tool for Mac Admins seeking a hassle-free way to manage and update their users' Mac applications. Its combination of automated discovery, intelligent version comparison, and easy updating process makes it a valuable asset for maintaining the health and security of Mac computers. 