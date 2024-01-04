# AAP Activator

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

