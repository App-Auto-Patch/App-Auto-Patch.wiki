# Deploying App Auto-Patch via Intune, Mosyle or other MDM's

## Problem:
Intune and Mosyle handles macOS script execution a little differently which prevents certain variables from populating properly such as the `BASH_SOURCE`. As a result, the logic built in to App Auto-Patch to install itself will fail when running the script from Intune or Mosyle. This may affect other MDM's as well. You'll notice that the /Library/Management/AppAutoPatch folder will get created but the appautopatch script will not be in the folder. If that is the case, you will need to pre-load the script to a local temporary folder and execute it from that location instead of from the MDM.

## Solution:
There are multiple ways to handle deploying App Auto-Patch this way:

### Option 1: Use a package to deploy the script to a temporary location and a postinstall script to run the script from the temp location.

You can use various package building tools. For this example, I used Jamf Composer

* Download the latest App-Auto-Patch script from this repo
* Copy the script to a temporary folder such as `/var/tmp/AAP`
* Add the file to the package and set the appropriate permissions

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/359e4ad6766c8653375deb1b5055bcd01c9abb3b/Images/AAP-Installer-Package01.png)

* Add a postinstall script to the package which will set the permissions for the script and execute the AAP script

`#!/bin/zsh --no-rcs`

`# Temporary download folder`\
`AAP_TEMP="/var/tmp/AAP"`

`#Install App Auto-Patch`\
`chmod a+x $AAP_TEMP/App-Auto-Patch-via-Dialog.zsh`\
`$AAP_TEMP/App-Auto-Patch-via-Dialog.zsh --reset-defaults --reset-labels`

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/359e4ad6766c8653375deb1b5055bcd01c9abb3b/Images/AAP-Installer-Package02.png)

Build the package and sign if needed. You should be able to use this package to deploy App Auto Patch.


### Option 2: Use the [AAP-Intune-Installer script](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/AAP-Intune%20MDM%20Configuration/AAP-Intune-Installer.zsh)

There is a script in the GitHub repo that can be used in the macOS Scripts section of Intune which performs the following steps: 
* If an instance of App Auto Patch is already installed, the AAP-Intune-Installer performs a version check. If it matches, it exits
* If App Auto Patch is not already installed or the version doesn't match, the AAP-Intune-Installer will download the AAP script from GitHub, perform a hash check to make sure its valid, and run it to perform the install of App Auto-Patch

Here is an example of setting up the script in Intune:

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/359e4ad6766c8653375deb1b5055bcd01c9abb3b/Images/AAP-Intune-Installer-Script.png)

Once this script runs on your Macs, it will install App Auto-Patch and start running it based on the settings you have configured. 

