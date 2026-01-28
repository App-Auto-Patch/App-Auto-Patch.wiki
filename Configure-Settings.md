App Auto-Patch can be configured via command line, your own custom script, or an MDM configuration profile. 

# Configure via Command Line or Script

The `AAP` script automatically installs itself and its necessary components anytime it's run from outside its working folder /Library/Management/AppAutoPatch. This installation is acceptable for most administrators so there is not a configurable option to modify this default path. However, because `AAP` is a `bash` script, you can easily modify the `appAutoPatchFolder="/Library/Management/AppAutoPatch"` parameter via any text editor before running or deploying App Auto-Patch.

After installation, `AAP` maintains a settings file similar to that of a regular application. This means that many `AAP` options passed in via command line or script are automatically saved the first time you use them. For example, you only need to use the `--debug-mode` option once. After that, every time you run `AAP` it remains in debug mode until you disable it. To disable debug mode you use the `--debug-mode-off` option.

The `AAP` settings file default location is /Library/Management/AppAutoPatch/xyz.techitout.appAutoPatch.plist. While you can technically edit this settings file directly, you should avoid this and simply use the built-in `AAP` options.

# Reset Local App Auto-Patch Settings or Labels

Delete all locally saved options or labels, returning them to their default settings, reset deferrals, reset patching completion status.

Command option examples:
`--reset-defaults`
`--reset-labels`

### Additional Command Line Triggers
Various command line triggers are described throughout the wiki. You can find a list of all available command line triggers at the following page: [Command Line Options](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Command-Line-Options)

# MDM Configuration Profile
If there are specific `AAP` options you plan to set "permanently" then it is recommended to deploy these settings via a MDM configuration profile. This also ensures that these settings are enforced. In other words, if a specific AAP option is deployed via a MDM configuration profile then it cannot be ignored or changed via local command options. 

The preference domain for App Auto-Patch is `xyz.techitout.appAutoPatch` The following are the options available to configure via MDM:

### AppTitle
* Allows you to customize the name of App Auto-Patch to something else
* Data Type: String
* Example: App Auto-Patch

### ConvertAppsInHomeFolder
* Remove apps in the '/Users/*' folder and install them to the default path
* Options [ TRUE (default) | FALSE ]
* Data Type: String

### DaysUntilReset
* The number of days until patching completion status is changed to False
* Data Type: Integer
* Example: 7

### DeadlineCountFocus
* Number of deferrals allowed for incidents such as Active Display Assertions, Focus/DND mode. This type of deferral will be done silently and no prompts will be displayed for the user. Deferral time set by `DeferralTimerFocus`
* Data Type: Integer
* Example: 3

### DeadlineCountHard
* Number of deferrals allowed by the end-user
* Data Type: Integer
* Example: 3

### DeferralTimerDefault
* The number of minutes to defer until the next update workflow attempt if a user chooses not to install updates
* Data Type: Integer
* Example: 1440

### DeferralTimerError
* Amount of time in Minutes that AAP will defer if any errors are detected throughout the process
* Data Type: Integer
* Example: 60

### DeferralTimerFocus
* Amount of time in Minutes that AAP will defer for Focus/DND/Display Assertions. Requires the use of `DeadlineCountFocus`. If no DeferralTimerFocus is set it will default to DeferralTimerDefault
* Data Type: Integer
* Example: 60

### DeferralTimerMenu
* Allows you to provide multiple deferral time options instead of the default of one day
* Data Type: String
* Example: 30,60,90,480,720,1440,2880 (minutes,minutes,etc...)

### DeferralTimerWorkflowRelaunch
* Amount of time in minutes until AAP is relaunched after a workflow
* Data Type: Integer
* Example: 1440

### DialogIcon
* Sets a custom icon for specific dialogs, such as the deferral dialog
* Data Type: String\
**Configuration profile example:**\
`<key>DialogIcon</key>`\
`<string>Filepath|URL</string>`
![DialigIconExample](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Images/Icon%20Examples.png)

### DialogOnTop
* Forces the AAP dialogs to stay on top of all other windows
* Options: [ TRUE | FALSE (default) ]
* Data Type: String

### DialogTimeoutDeferral
* Time in seconds given to the user to respond to deferral prompt if enabled
* Data Type: Integer
* Example: 300

### DialogTimeoutDeferralAction
* What happens when the deferral timer expires
Options: [ Defer | Continue ]
* Data Type: String

### IgnoreAppsInHomeFolder
* Ignore apps found in '/Users/*'. If an update is found in '/Users/*' and variable is set to `false`, the app will be updated into the application's default path
* Options: [ TRUE | FALSE (default) ]
* Data Type: String

### IgnoredLabels
* A space-separated list of Installomator labels to ignore for the AAP workflow. Supports wilddcards
* Data Type: String
* Example: microsoft* googlechrome*

### InstallomatorOptions
* A space-separated list of options to override default Installomator options (i.e., BLOCKING_PROCESS_ACTION=prompt_user NOTIFY=silent LOGO=appstore)
* Data Type: String
* Example: BLOCKING_PROCESS_ACTION=prompt_user NOTIFY=silent LOGO=appstore

### InstallomatorVersion
* Determines if the AAP script should use the Main (beta) or Release version of Installomator. The version from the Main branch typically includes more recent updates from PR's to fix issues or add new labels. 
* Data Type: String
* Options: [Main (Default) | Release ]

### InteractiveMode
* Data Type: Integer
* Options: 0 (Completely Silent) | 1 (Silent Discovery, Interactive Patching) | 2 (Full Interactive) (default)

### monthly_patching_cadence_enabled
* Determines if Monthly Patching Cadence is enabled [See more info...](Monthly-Patching-Cadence)
* Data Type: Boolean `<true/> | <false/>`

### monthly_patching_cadence_ordinal_value
* Week of the month you want AAP to be scheduled
* Data Type: String
* Options: `first|second|third|fourth|fifth|final`

### monthly_patching_cadence_weekday_index
* Day of the week you want AAP to be scheduled
* Data Type: String
* Options:`sunday|monday|tuesday|wednesday|thursday|friday|saturday`

### monthly_patching_cadence_start_time
* Local time you want AAP to be scheduled
* Data Type: String
* Example: `09:00:00`

### OptionalLabels
* A space-separated list of optional Installomator labels. Labels in this category are only included if the app exists on the end-users device and will force install even if its the latest version. **Does Not Support Wildcards**
* Data Type: String
* Example: 1password8 adobereaderdc amazonchime apparency firefoxpkg vlc zoom

### PatchWeekStartDay
* The day of week to set the start date for a recurring patching cadence
* Data Type: Integer
* Options: 1 through 7 (1=Mon 2=Tue...7=Sun)

### RemoveInstallomatorPath
* Remove Installomator after App Auto-Patch is completed
* Options: [ TRUE | FALSE (default) ]
* Data Type: String

### RequiredLabels
* a space-separated list of Installomator labels that are required, regardless if the app is installed or or the latest version. Supports wildcards.
* Data Type: String
* Example: desktoppr dockutil nudgesuite

### SelfUpdateEnabled
* Determines if AAP will automatically check for updates
* Data Type: Boolean
`<true/> | <false/>`

### SelfUpdateFrequency
* Determines how frequently AAP will automatically check for updates
* Data Type: String
* Options: `daily|weekly|monthly`

### SupportTeamEmail
* For the Support Team details that display in the Help Message
* Data Type: String
* Example: support@company.com

### SupportTeamName
* For the Support Team details that display in the Help Message
* Data Type: String
* Example: Company Support Team

### SupportTeamPhone
* For the Support Team details that display in the Help Message
* Data Type: String
* Example: 555-867-5309

### SupportTeamWebsite
* For the Support Team details that display in the Help Message
* Data Type: String
* Example: support.company.com

### UnattendedExit
* Deterines if the Dialog should automatically close after completion if there is no response from the end-user
* Options: [ TRUE | FALSE (default) ]
* Data Type: String

### UnattendedExitSeconds
* The number of seconds the AAP dialog will automatically close if UnattendedExit is set to TRUE
* Data Type: Integer
* Example: 60

### UseOverlayIcon
* Toggles swiftDialog to use an overlay icon
* Options: [ TRUE (default) | FALSE ]
* Data Type: String

### WebhookFeature
* Determines if Webhooks are sent when patching is completed
* Options: [ TRUE | FALSE ]
* Data Type: String

### WebhookURLSlack
* The Slack Webhook URL to use if `WebhookFeature` is set to TRUE
* Data Type: String
* Example: https://webhook.slack.com/YourSlackWebhookURL

### WebhookURLTeams
* The Teams Webhook URL to use if `WebhookFeature` is set to TRUE
* Data Type: String
* Example: https://webhook.teams.com/YourTeamsWebhookURL

### WorkflowDisableAppDiscovery
* Disables the discovery of applications that require patching. If a list of labels from a previous discovery exists, AAP will use that list for the workflow
* Options: [ TRUE | FALSE ]
* Data Type: String

### WorkflowDisableRelaunch
* Disable the automatic relaunch of AAP after the current workflow successfully completes
* Options: `<true/>` `<faLse/>`
* Data Type: bool