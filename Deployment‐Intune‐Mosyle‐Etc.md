# Deploying App Auto-Patch via Intune, Mosyle or other MDM's

## Problem:
Intune and Mosyle handles macOS script execution a little differently which prevents certain variables from populating properly such as the `BASH_SOURCE`. As a result, the logic built in to App Auto-Patch to install itself will fail when running the script from Intune or Mosyle. This may affect other MDM's as well. You'll notice that the /Library/Management/AppAutoPatch folder will get created but the appautopatch script will not be in the folder. If that is the case, you will need to pre-load the script to a local temporary folder and execute it from that location instead of from the MDM.

## Solution:
There are multiple ways to handle deploying App Auto-Patch this way:

### Option 1: Use the official PKG installer (recommended)

Starting with version 3.6.0, every [GitHub Release](https://github.com/App-Auto-Patch/App-Auto-Patch/releases) includes a ready-to-deploy, signed & notarized `AppAutoPatch-X.X.X.pkg` installer. Since this is a standard package rather than a raw script execution, it sidesteps the Intune/Mosyle script-execution problem described above entirely - no custom packaging or postinstall script required.

* Download the latest `AppAutoPatch-X.X.X.pkg` from the [Releases page](https://github.com/App-Auto-Patch/App-Auto-Patch/releases).
* Deploy it with Intune, Mosyle, or your MDM of choice as a standard macOS package/PKG payload.

See the [Deployment Methods](Deployment-Methods) page for more details on this option, including its limitations (it's not suitable if you need to customize the script itself or its default values - use Option 2 below instead in that case).

### Option 2: Use the [AAP-Intune-Installer script](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/AAP-Intune%20MDM%20Configuration/AAP-Intune-Installer.zsh)

There is a script in the GitHub repo that can be used in the macOS Scripts section of Intune which performs the following steps: 
* If an instance of App Auto Patch is already installed, the AAP-Intune-Installer performs a version check. If it matches, it exits
* If App Auto Patch is not already installed or the version doesn't match, the AAP-Intune-Installer will download the AAP script from GitHub, perform a hash check to make sure its valid, and run it to perform the install of App Auto-Patch

Here is an example of setting up the script in Intune:

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/359e4ad6766c8653375deb1b5055bcd01c9abb3b/Images/AAP-Intune-Installer-Script.png)

Once this script runs on your Macs, it will install App Auto-Patch and start running it based on the settings you have configured. 

## Mosyle integration (Version 3.7+)

Beyond deployment compatibility, AAP 3.7.0 recognizes Mosyle from the enrollment profile's `ServerURL`. When detected, AAP:

- Prefers the Mosyle Self Service icon for dialog overlays when available.
- Includes a **View in Mosyle** device link in Slack and Teams webhook output.
- Maps Business enrollment hosts (`biz-*`) to `https://mybusiness.mosyle.com` and other Mosyle enrollments to `https://my.mosyle.com`. Override with `MosyleConsoleURL` / `--mosyle-console-url=` if your console host differs.

See [Configure Settings](Configure-Settings#mosyleconsoleurl) for the optional override key.

