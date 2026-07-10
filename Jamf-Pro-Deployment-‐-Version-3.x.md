# Getting Started with App Auto-Patch Version 3.x and Jamf Pro

App Auto-Patch can be deployed with Jamf Pro one of two ways - see [Deployment Methods](Deployment-Methods) for a full comparison:
1. **PKG Deployment** - Use the pre-built, signed & notarized `.pkg` installer as long as you don't need to make any customizations directly to the script or its default values.
2. **Script Deployment** - Deploy/run the `.zsh` script directly. Good for advanced deployments where you need to make customizations to the script or its default values.

## Option 1: PKG Deployment

1. Download the latest `AppAutoPatch-X.X.X.pkg` from the [Releases page](https://github.com/App-Auto-Patch/App-Auto-Patch/releases).
2. Upload the pkg to Jamf Pro as a **Package**.
3. Create a policy that installs the package, following the same Trigger/Scope guidance as Option 2, step 4 below.

Continue to step 3 in [Option 2](#option-2-script-deployment) below to create a Configuration Profile - that step is identical regardless of which deployment method you use.

## Option 2: Script Deployment

1. Download the latest App-Auto-Patch-via-Dialog.zsh script to your computer. The latest version can be found here: https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/App-Auto-Patch-via-Dialog.zsh
* If you'd like to use Terminal to download a copy and save it to your Downloads, open the Terminal application and paste the following command: 
```shell
curl -o ~/Downloads/App-Auto-Patch-via-Dialog.zsh https://raw.githubusercontent.com/App-Auto-Patch/App-Auto-Patch/main/App-Auto-Patch-via-Dialog.zsh
```

2. Upload the script to Jamf Pro. Since the script can be configured via MDM Config Profile or Command-Line interface, it's not necessary to name the parameters.

3. Create a Configuration Profile to configure settings using the preference domain `xyz.techitout.appAutoPatch`. You can find an example configuration profile with all available options here: [Managed Configuration Profile Example](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Resources/All-Options-Example-DO-NOT-DEPLOY-xyz.techitout.appAutoPatch.mobileconfig)

You can find a list comparing the 2.x and 3.x options for migrating here: [AAP 3.0 Migration Options](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Resources/App-Auto-Patch%203.0.0-Migration-Options.tsv)

To assist with creating a configuration profile, there are manifest files available for both third-party profile creators and Jamf schema:

[App-Auto-Patch 3.0 Manifest](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Resources/Manifests/xyz.techitout.appAutoPatch-manifest.plist) : Can be used with ProfileCreator or iMazing Profile Editor. We are working on having this added to the ProfileManifests repository so it's automatically available in these applications. 

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/8dbf296c646ff5284f483f37584b4b0ebbfa3f31/Images/AAP-Profile-Editor-Example.png)

[App-Auto-Patch 3.0 Jamf JSON Schema](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Resources/Manifests/xyz.techitout.appAutoPatch-manifest-jamf.json)

You can add this schema to Jamf by creating a new coniguration profile -> Application & Custom Settings -> External Applications -> Add -> Custom Schema -> Add schema -> copy/pasta the JSON or upload the JSON file -> Click Save.
![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/3edaaa397a4ef51eacd1b183403e31a935d05e94/Images/AAP-Jamf%20JSON%20Schema%20-%20Setup.png)

Then you will have all of the options available to configure

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/3edaaa397a4ef51eacd1b183403e31a935d05e94/Images/AAP-Jamf%20JSON%20Schema%20-%20Configure.png)

4. Once you have your script stored in Jamf Pro and your configuration profile created to configure settings, create a policy to deploy/install App-Auto-Patch. 

Since App-Auto-Patch 3.0 installs itself locally, you only need to deploy the script from Jamf Pro once. In this example, we set the Trigger to Recurring Check-In and Execution Frequency to Once per computer

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/40d21e232cd574ee8e0ae162f9c38d07fefe83d5/Images/AAP-JamfPolicy-General.png)

5. The Jamf Pro policy will need to have the App Auto-Patch script added to the Script payload. You don't need to include any parameters, however, you can add any of the command-line triggers that will be used when App Auto-Patch runs. 

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/6b93b1930b0a7d53802c2a040e198e82c04da799/Images/AAP-JamfPolicy-Script.png)

6. Once the policy is deployed, the script will install itself locally to the `/Library/Management/AppAutoPatch` folder and start running with your configured settings. 