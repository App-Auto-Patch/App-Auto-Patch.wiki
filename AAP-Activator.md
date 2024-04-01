# AAP Activator


***

# ** AAP Activator is now built into App Auto-Patch as of version `2.10.0` **

***

The AAP Activator script is designed to complement App Auto-Patch, enhancing its functionality and ensuring efficient patching under specific conditions. This page provides an overview of the script, its configuration variables, and usage guidelines. 

# Compatibility

The AAP Activator script is compatible with App Auto-Patch version `2.0.0` or later. Ensure that you are using the latest versions of App Auto-Patch to ensure seamless integration. 

# Configuration Variables

AAP Activator writes three essential variables to a configuration property list (.plist) file: 

- AAPWeeklyPatching (True|False):
   - Determines if the patching process has been completed for the week
      - `False` triggers the Activator to execute the App Auto-Patch script
      - `True` indicates that the weekly patching is complete and should be skipped
- AAPWeeklyPatchingStatusDate (datetime):
   - Populated with the date/time when the Activator script first executes
   - Used to calculate the days passed since the weekly patching period started
   - Resets to `False` after 7 days, restarting the weekly patching cadence
- AAPActivatorFlag
   - Signal for the App Auto-Patch script to automatically determine if triggered by AAP Activator

# Process & Usage

## Configuration

The AAP Activator utilizes the existing `AppAutoPatchDeferrals.plist` configuration property list file created by the App Auto-Patch script, working seamlessly with or without the deferral workflow. 

## Setup

1. Modify your existing App Auto-Patch Jamf Pro policy (or create a new one):
   - Set Execution Frequency: `Ongoing`
   - Set Trigger to a custom value (i.e., `AppAutoPatch`)
![alt text](https://github.com/robjschroeder/App-Auto-Patch/blob/d2c4471466780f4f52af7e6321155b42973a77c2/Images/AAP-JP-AAPActivator-ModifyPolicy.png "Modifying App Auto-Patch Policy")

2. Upload the script to Jamf Pro, you can make use of the Jamf Pro Script parameters. The current parameter labels are as follows:
   - **Parameter 4:** Script Log Location [ /var/log/com.company.log ] (i.e., Your organization's default location for client-side logs)
   - **Parameter 5:** The custom trigger used to call the App Auto-Patch Jamf Policy [ex: AppAutoPatch ]
   - **Parameter 6:** The number of days until the activator resets the patching status to False [ `integer` ]
   - **Parameter 11:** Debug Mode [ true | false (default) | verbose ] Adds additional logging 
![alt text](https://github.com/robjschroeder/App-Auto-Patch/blob/d2c4471466780f4f52af7e6321155b42973a77c2/Images/AAP-JP-AAPActivator-AddScript.png "AAP Activator Script Parameters")

3. Create a Jamf Pro Policy for AAP Activator. Be sure to set your General Payload as follows: 
   - Execution Frequency: `Once Every Day`
   - Trigger: `Recurring Check-In`
![alt text](https://github.com/robjschroeder/App-Auto-Patch/blob/d2c4471466780f4f52af7e6321155b42973a77c2/Images/AAP-JP-AAPActivator-PolicyGeneral.png "AAP Activator Policy General Payload")

4. The Jamf Pro policy will need to have the AAP Activator script added to the Script payload. Fill the script parameters to make sure you get the desired result of the script.
![alt text](https://github.com/robjschroeder/App-Auto-Patch/blob/d2c4471466780f4f52af7e6321155b42973a77c2/Images/AAP-JP-AAPActivator-PolicyScript.png "AAP Activator Policy Script Payload")

By following these setup instructions, the AAP Activator script seamlessly integrates with the APP Auto-Patch workflow, ensuring efficient and controlled patching of your Mac fleet. 