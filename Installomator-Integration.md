# Installomator Integration

At the core of App Auto-Patch is its integration with the [Installomator](https://github.com/Installomator/Installomator) project, which plays a crucial role in comparing the versions of installed applications against what is the latest available releases, and then helps to facilitate the update process. 

Utilizing Installomator's capabilities, App Auto-Patch efficiently helps to keep installed applications on Macs up-to-date. 
App Auto-Patch uses Installomator to find the latest version of the app label for each application installed on the Mac, then compares the two versions to determine whether an update is necessary. 

App Auto-Patch contains logic to check if Installomator is successfully downloaded and installed during the `AAP` install process. If it fails, `AAP` will retry a total of three (3) times. If all attempts fail, `AAP` will not continue. This will prevent labels from populating incorrectly since the label files are needed for the process.

## Installomator Versions
You can configure which Installomator Branch to use from the Installomator Github Repo by utilizing the 'InstallomatorVersion' MDM key. 

**Configuration profile example:**\
`<key>InstallomatorVersion</key>`\
`<string>Main</string>`

The following options are available for this key:

* `Main`: This is the default option. This uses the latest updates available that have been pushed to the [Main Installomator Branch](https://github.com/Installomator/Installomator/tree/main). This branch is typically updated regularly with new Pull Requests that have been reviewed by the Installomator team to be integrated into the script. When you are looking for the very latest patched application labels, this is the option you will want to use.
* `Release`: This uses the [Release branch](https://github.com/Installomator/Installomator/tree/release) which will be sitting at the latest (non-beta) release version. This should be the safest code to use, but it may not contain the latest fixes to application labels that the Main branch contains.
* `Custom`: This option enables you to use your own custom Installomator fork from GitHub. Instructions for setting the keys to use this option are below:

### Custom Installomator Repo
To use the Custom Installomator option, your custom fork must contain the `installomator.sh` script as well as the all of the fragments label files ([https://github.com/Installomator/Installomator/tree/main/fragments/labels](https://github.com/Installomator/Installomator/tree/main/fragments/labels)). Any updates to labels or additions need to have a matching `fragments/labels/labelname.sh` file to work properly. 

The following are the keys that need to be set for this option:

* `InstallomatorVersion` to `Custom`
* `InstallomatorVersionCustomRepoPath` to the Github Site and Repository name in the following format: `site_name/repo_name`. For example, if my custom fork is located at `https://github.com/TechTrekkie/Installomator`, I would set this key to `techtrekkie/installomator`
* `InstallomatorVersionCustomBranchName` to the name of the branch you want to use in your custom repo. In my example, I would use `main`

As of 3.6.1, custom branch matching is exact. A similarly named branch (for example `dev-apple-ls` when `apple-ls` is configured) is not selected accidentally.

## Label filenames (Version 3.7.1+)

Discovery reads Installomator headers that name more than one label on one line, such as `chatgpt|codex)`. A name you configure that is only an alias is stored as the fragment filename. See [Label names and aliases](Populating-App-Labels#label-names-and-aliases-version-371).

Setapp copies under `/Applications/Setapp/` and `/Users/Shared/Apps/Setapp/` are ignored during discovery. A regular copy in `/Applications` is still patched.

## Skip Pre-Update Verification (Version 3.7+)

During discovery, AAP normally uses a local Gatekeeper (`spctl`) / Team ID check before adding an installed app to the queue. Some valid installed applications fail that check intermittently and can be excluded even though an update is available.

Enable `SkipPreUpdateVerification` to bypass only this local pre-check:

```xml
<key>SkipPreUpdateVerification</key>
<true/>
```

CLI:

```shell
sudo appautopatch --skip-pre-update-verification
sudo appautopatch --skip-pre-update-verification-off
```

This does not disable Installomator's validation of the downloaded update.



## Blocking Process Action
Installomator has a built-in function for handling blocking processes, such as an app being open. You can configure this by adding the `BLOCKING_PROCESS_ACTION=` to the `InstallomatorOptions` variable. The `BLOCKING_PROCESS_ACTION` variable controls the behavior of the script when it finds a blocking process running. The default value is `tell_user`. BLOCKING_PROCESS_ACTION prompts use AppleScript popups for interact with the user.

`BLOCKING_PROCESS_ACTION` is ignored if an app has an updateTool variable because closing the app is not necessary. The update tool handles notifying the user. However if `INSTALL=force` is set, then updateTool is not used.

### Available Options

* `ignore`: continue even when blocking processes are found.
* `silent_fail`: Exit script without prompt or installation.
* `prompt_user`: Show a user dialog for each blocking process found, user can choose "Quit and Update" or "Not Now". When "Quit and Update" is chosen, blocking process will be told to quit. Installomator then waits so Save dialogs can be answered, and aborts if quitting after three tries does not succeed. As of 3.7.4, App Auto-Patch shows **Closing...** on the install row and checks once a second for up to 30 seconds. "Not Now" will exit Installomator. See [Install dialog while an app is closing](#install-dialog-while-an-app-is-closing-version-374).
* `prompt_user_then_kill`: show a user dialog for each blocking process found, user can choose "Quit and Update" or "Not Now". When "Quit and Update" is chosen, blocking process will be terminated. Installomator will abort if terminating after two tries does not succeed. "Not Now" will exit Installomator.
* `prompt_user_loop`: Like prompt-user, but clicking "Not Now", will just wait an hour, and then it will ask again. WARNING! It might block the MDM agent on the machine, as the script will not exit, it will pause until the hour has passed, possibly blocking for other management actions in this time.
* `tell_user`: (Default) User will be showed a notification about the important update, but user is only allowed to Quit and Continue, and then we ask the app to quit. This is default.
* `tell_user_then_kill`: User will be showed a notification about the important update, but user is only allowed to Quit and Continue. If the quitting fails, the blocking processes will be terminated.
* `kill`: kill process without prompting or giving the user a chance to save.
If any process was closed, Installomator will try to open the app again, after the update process is done.

### Install dialog while an app is closing (Version 3.7.4)

As of 3.7.4, App Auto-Patch rewrites the local `Installomator.sh` when it installs or refreshes Installomator. When a blocking app is found, the install list row changes to **Closing...** before the app is told to quit. `tell app to quit` does not return while a save dialog is open, so earlier builds left the row on **Downloading...** for that whole time.

The wait then checks once a second and continues as soon as the app has closed. It still waits up to 30 seconds so a save dialog can be answered. This applies to `quit`, `quit_kill`, `prompt_user`, `prompt_user_then_kill`, `prompt_user_loop`, and `tell_user` / `tell_user_then_kill`. `kill` still closes the app without that wait.

See [What's New in 3.7.4](What's-New-in-3.7.4).

## Installomator Update Disable
The AAP script will automatically check to see if there is a newer version of Installomator on GitHub than what currently exists in the `AAP` working folder. If you do not want Installomator to be automatically updated, you can disable it using the `InstallomatorUpdateDisable` key to `TRUE`

**Configuration profile example:**<br /> 
`<key>InstallomatorUpdateDisable</key>`<br /> 
`<string>TRUE</string>`

## Additional Installomator Options
You can find all of the available Installomator options in the [Installomator Wiki](https://github.com/Installomator/Installomator/wiki/Configuration-and-Variables)


***
App Auto-Patch, powered by Installomator, is an essential tool for Mac Admins seeking a hassle-free way to manage and update their users' Mac applications. Its combination of automated discovery, intelligent version comparison, and easy updating process makes it a valuable asset for maintaining the health and security of Mac computers. 