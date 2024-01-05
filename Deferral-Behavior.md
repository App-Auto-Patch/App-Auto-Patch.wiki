# App Auto-Patch: Deferrals

A key feature of App Auto-Patch is its deferral system, which allows end-users to postpone updates. This page will discuss App Auto-Patch's deferral behavior, configurable through several variables.

![alt text](https://github.com/robjschroeder/App-Auto-Patch/blob/976797289b43a75a8bdc40553046f47438817695/Images/AAP-Deferral.png "AAP-Deferrals") 

## Deferral Configuration

### maxDeferral

- Function: Determines the number of times a user can defer updates
- Usage: If the default value of `Disabled` is not changed then no deferral option is presented to the user. In this mode, App Auto-Patch will continue to patch applications after discovery. When this variable is configured to an integer, it represents the permissible number of deferrals allowed to the user to postpone updates. 

### deferralTimer

- Function: Defines the duration given to the user to respond to the deferral prompt. 
- Usage: The timer starts when the deferral prompt is displayed, ticking down the allotted time for the user's decision. 

### deferralTimerAction

- Function: Specifies the action taken after the deferral timer expires. 
- Usage: The default value for this configuration is `Defer`. If the user does not respond within the timer period, the action will be the same as if the user had deferred. This will count against the user's `maxDeferral` allotment. The value can be changed to `Continue` where the update process will proceed if no response is received within the timer period. 

## Deferral Data Management

### AppAutoPatchDeferrals.plist

The details of deferral usage can be found in the `AppAutoPatchDeferrals.plist`.

## User Experience

### Control and Flexibility
The deferral feature offers users control over the update process, allowing them to defer updates to a more convenient time. 

## Benefits

### Minimized Disruption
By allowing deferrals, App Auto-Patch minimizes disruptions to the user's workflow. 

### Customization
The flexibility to configure deferral settings caters to diverse user preferences and work environments. 

***

The deferral system in App Auto-Patch enhances its usability and user-friendliness. By allowing customized deferral options, the application accommodates the varying needs of Mac users, ensuring software updates are managed efficiently without compromising user convenience. 

App Auto-Patch deferrals currently do utilize a launch daemon, the script will need to be re-run to process remaining deferrals and updates. If you would like to use a more automated workflow, check out [AAP Activator](AAP-Activator)