App Auto-Patch can be configured via command line, your own custom script, or an MDM configuration profile. 

# Configure via Command Line or Script

The `AAP` script automatically installs itself and its necessary components anytime it's run from outside its working folder `/Library/Management/AppAutoPatch`. This installation is acceptable for most administrators so there is not a configurable option to modify this default path. However, because `AAP` is a zsh script, you can modify the `appAutoPatchFolder="/Library/Management/AppAutoPatch"` parameter via any text editor before running or deploying App Auto-Patch.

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

### BannerImage
* Displays a custom banner (image, URL, solid colour, or gradient) across the top of the Deferral, Hard Deadline, and Patching dialogs, in place of the plain text title. Uses swiftDialog's `--bannerimage` option under the hood. Leave unset to keep the standard text title. Activating a banner image hides the standard dialog icon, per swiftDialog's own behavior. Not available on the compact discovery-scan or "all apps up to date" mini dialogs, which are too small to display a banner.
* Data Type: String
* Example: `/path/to/banner.png` or `https://example.com/banner.png` or `colour=#454657` or `gradient=#000000,#454657`

**Configuration profile example:**\
`<key>BannerImage</key>`\
`<string>Filepath|URL|colour=#hex|gradient=colour,colour</string>`

### BannerTitle
* Optional text shown inside the banner set by `BannerImage`. Leave it unset for no overlaid title—for example, when the image already contains title text.
* Data Type: String
* Example: App Auto-Patch

### BannerHeight
* Overrides swiftDialog's default banner height, in points. Optional; only applies when `BannerImage` is configured.
* Data Type: Integer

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

### DialogTimeoutConfirmInstall
* Time in seconds given to the user to respond to the "Install Now" confirmation prompt shown when they click `Install Now` on the deferral dialog. If the timer runs out without a response, `AAP` proceeds with the install by default. This confirmation only applies to the deferral dialog - the hard-deadline dialog is unaffected, since it offers no choice to begin with.
* Data Type: Integer
* Default: 15
* Example: 15

### DiscoveryFrequency
* Skips the app-discovery (scanning) phase on subsequent runs within this configurable time window (in hours). Useful when a user defers multiple times in a day - `AAP` won't re-scan every app each time, saving runtime, bandwidth, and system resources. Set to `0` to always run discovery. Can be bypassed for a single run using the [`--force-discovery`](Command-Line-Options) CLI trigger.
* Data Type: Integer
* Default: 24
* Example: 24

**Configuration profile example:**\
`<key>DiscoveryFrequency</key>`\
`<integer>24</integer>`

### IgnoreAppsInHomeFolder
* Ignore apps found in '/Users/*'. If an update is found in '/Users/*' and variable is set to `false`, the app will be updated into the application's default path
* Options: [ TRUE | FALSE (default) ]
* Data Type: String

### IgnoreDNDApps
* A comma-separated list of app names to exclude from Focus/Do-Not-Disturb display-sleep-assertion detection. Useful for background utilities that permanently hold a display assertion (e.g. Logi Options+, Amphetamine) so they don't indefinitely block interactive patching from proceeding. App names must match exactly as reported by macOS (including spaces).
* Data Type: String
* Example: Logi Options+,Amphetamine

**Configuration profile example:**\
`<key>IgnoreDNDApps</key>`\
`<string>App1,App2,App3</string>`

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

### MonthlyPatchingCadenceEnabled
* Determines if Monthly Patching Cadence is enabled [See more info...](Monthly-Patching-Cadence)
* Data Type: Boolean `<true/> | <false/>`

### MonthlyPatchingCadenceOrdinalValue
* Week of the month you want AAP to be scheduled
* Data Type: String
* Options: `first|second|third|fourth|fifth|final`

### MonthlyPatchingCadenceWeekdayIndex
* Day of the week you want AAP to be scheduled
* Data Type: String
* Options:`sunday|monday|tuesday|wednesday|thursday|friday|saturday`

### MonthlyPatchingCadenceStartTime
* Local time you want AAP to be scheduled
* Data Type: String
* Example: `09:00:00`

### OptionalLabels
* A space-separated list of optional Installomator labels. Labels in this category are only included if the app exists on the end-users device and will install if an update is available. **Does Not Support Wildcards**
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
* Leave blank, or set to `hide`, to omit this line from the Help Message entirely (as of 3.6.1, leaving it blank/unconfigured has the same effect as `hide` - previously it displayed a placeholder value)

### SupportTeamName
* For the Support Team details that display in the Help Message
* Data Type: String
* Example: Company Support Team

### SupportTeamPhone
* For the Support Team details that display in the Help Message
* Data Type: String
* Example: 555-867-5309
* Leave blank, or set to `hide`, to omit this line from the Help Message entirely (as of 3.6.1, leaving it blank/unconfigured has the same effect as `hide` - previously it displayed a placeholder value)

### SupportTeamWebsite
* For the Support Team details that display in the Help Message
* Data Type: String
* Example: support.company.com
* Leave blank, or set to `hide`, to omit this line from the Help Message entirely (as of 3.6.1, leaving it blank/unconfigured has the same effect as `hide` - previously it displayed a placeholder value)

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
* As of 3.6.2, AAP validates Jamf Self Service/Self Service+ paths and extracted `.icns` data before use. It falls back to the application's default icon, or renders without an overlay if no valid icon exists. Verbose Mode records each selection step.

### MosyleConsoleURL
* Optional override for the Mosyle admin console host used in Slack, Teams, and Google Chat **View in Mosyle** device links. The enrollment `ServerURL` on the Mac (for example `https://biz-1234.mosyle.com`) is the MDM check-in endpoint, not the console admins log into. See [Webhooks](Webhooks#mosyle).
* If unset, AAP maps Business enrollments (`biz-*` or `*business.mosyle*`) to `https://mybusiness.mosyle.com` and other Mosyle enrollments to `https://my.mosyle.com` (Manager/Education).
* Data Type: String
* Example: https://mybusiness.mosyle.com

**Configuration profile example:**\
`<key>MosyleConsoleURL</key>`\
`<string>https://mybusiness.mosyle.com</string>`

### WebhookFeature
* Determines if webhooks are sent when patching completes. See [Webhooks](Webhooks).
* Options: [ FALSE (default) | ALL | FAILURES ]
* `ALL` sends after every completed run. `FAILURES` sends only when the run recorded errors.
* Data Type: String

### WebhookURLSlack
* Slack incoming webhook URL. Used when `WebhookFeature` is `ALL` or `FAILURES`. See [Webhooks](Webhooks#slack).
* Data Type: String
* Example: https://hooks.slack.com/services/...

### WebhookURLTeams
* Microsoft Teams incoming webhook URL. Used when `WebhookFeature` is `ALL` or `FAILURES`. See [Webhooks](Webhooks#microsoft-teams).
* Data Type: String
* Example: https://outlook.office.com/webhook/...

### WebhookURLGoogleChat
* Google Chat incoming webhook URL, added in 3.7.1. Used when `WebhookFeature` is `ALL` or `FAILURES`. See [Webhooks](Webhooks#google-chat).
* Sends the same status, serial number, user, labels, errors, and MDM device link as the Slack and Teams webhooks
* Data Type: String
* Example: https://chat.googleapis.com/v1/spaces/SPACE/messages?key=KEY&token=TOKEN

### WorkflowBackgroundPatchClosedApps
* Under `InteractiveMode` `1` or `2`, silently installs updates for any app that isn't currently open, immediately after discovery and before any dialog is shown to the user. Apps that are open are left in the queue and presented to the user as before, so they can choose when to close them. If every pending update is resolved silently, no dialog appears at all. `InteractiveMode 0` is unaffected - it already installs everything silently regardless of whether an app is open.
* Options: [ TRUE (default) | FALSE ]
* Data Type: Boolean

**⚠️ Note:** This key is enabled by default. If you are not ready for `AAP` to silently patch closed apps, explicitly set this key to `FALSE`.

**Configuration profile example:**\
`<key>WorkflowBackgroundPatchClosedApps</key>`\
`<true/>`

### WorkflowDisableAppDiscovery
* Disables the discovery of applications that require patching. If a list of labels from a previous discovery exists, AAP will use that list for the workflow
* Options: [ TRUE | FALSE ]
* Data Type: String

### WorkflowDisableRelaunch
* Disable the automatic relaunch of AAP after the current workflow successfully completes
* Options: `<true/>` `<false/>`
* Data Type: Boolean

### WorkflowScheduledDiscovery
* When paired with `WorkflowDisableRelaunch=true`, keeps headless discovery/report refreshes scheduled using `DiscoveryFrequency` while suppressing automatic patch prompts and installations. See [Scheduled Discovery and User-Driven Patching](Scheduled-Discovery-and-User-Driven-Patching).
* Options: `<true/>` `<false/>`
* Data Type: Boolean
* Default: `false`

### WorkflowDiscoveryOnlyBackgroundPatchClosedApps
* When `true`, a discovery-only run silently installs updates for apps that are not open. Open apps stay in the pending-apps report. Default `false` keeps discovery-only from installing anything. This does not change `WorkflowBackgroundPatchClosedApps`. See [Scheduled Discovery and User-Driven Patching](Scheduled-Discovery-and-User-Driven-Patching#background-patch-closed-apps-version-372).
* Options: `<true/>` `<false/>`
* Data Type: Boolean
* Default: `false`

**Configuration profile example:**\
`<key>WorkflowDiscoveryOnlyBackgroundPatchClosedApps</key>`\
`<true/>`

### WorkflowStageUpdates
* Pre-downloads pending updates to a local staging folder before the user is ever prompted, making the actual install nearly instantaneous once approved. Staging always runs first (ahead of `WorkflowBackgroundPatchClosedApps` and the user dialog), and later steps reuse the staged installer instead of downloading it a second time. Outdated or stale staged files are cleaned up automatically.
* Options: [ TRUE | FALSE (default) ]
* Data Type: Boolean

**Configuration profile example:**\
`<key>WorkflowStageUpdates</key>`\
`<false/>`

# Version 3.7 Settings

### BusinessHours
* Weekday windows during which interactive discovery, dialogs, and patching are blocked. Format: `DAY:hh:mm-hh:mm`, comma-separated; repeat a day for multiple windows. Empty/unset means always allowed. See [Business Hours](Business-Hours).
* Data Type: String
* Example: `MON:09:00-17:00,TUE:09:00-17:00`

### BusinessHoursAllowDiscovery
* During Business Hours, run discovery and refresh reporting, then exit without dialogs or silent patching.
* Data Type: Boolean
* Default: `false`

### BusinessHoursSilentDuring
* During Business Hours, run discovery and silently patch closed apps; keep open/blocked apps queued and show no dialogs. Takes priority over `BusinessHoursAllowDiscovery`.
* Data Type: Boolean
* Default: `false`

### BusinessHoursRespectHardDeadline
* When true, Business Hours remains enforced after a hard deadline. When false, an overdue hard deadline bypasses Business Hours.
* Data Type: Boolean
* Default: `false`

### DialogQuitHandlingDiscoveryStaging
* Action when a user quits the discovery or staging Dock icon: `PROMPT`, `CONTINUE`, or `STOP`. Stop is unavailable after a hard deadline or during Install Now. See [Process Recovery](Process-Recovery#discovery-and-staging-dock-quit).
* Data Type: String
* Default: `PROMPT`

### ExcludedBackgroundLabels
* Space-separated Installomator labels (wildcards supported) that remain discoverable/reportable but are excluded from fully silent and Background Patch Closed Apps runs. Interactive Install Now and hard deadlines can still update them.
* Data Type: String
* Example: `amazoncorretto* node python`

### GitHubAPIAuthEnabled
* Authenticates requests to `api.github.com` for a higher rate limit. Managed preferences only.
* Data Type: String (`TRUE` / `FALSE`)
* Default: `FALSE`

### GitHubAPIToken
* GitHub personal access token used when `GitHubAPIAuthEnabled` is true. Prefer a fine-grained token with Contents: Read access to repositories AAP queries. Managed preferences only; never copied into the local plist or logs. Startup fails validation if authentication is enabled without a token.
* Data Type: String

### PatchScriptTimeoutSeconds
* Maximum runtime for each managed pre/post patch hook.
* Data Type: Integer
* Default: `300`

### PostPatchScript
* Absolute path to a managed post-patch hook under `/Library/Management/AppAutoPatch/Hooks/`. See [Pre/Post Patch Scripts](Workflows#prepost-patch-scripts-version-37).
* Data Type: String

### PostPatchScriptFailAction
* Action if the post-patch hook fails or times out: `ABORT` or `CONTINUE`.
* Data Type: String
* Default: `CONTINUE`

### PrePatchScript
* Absolute path to a managed pre-patch hook under `/Library/Management/AppAutoPatch/Hooks/`. See [Pre/Post Patch Scripts](Workflows#prepost-patch-scripts-version-37).
* Data Type: String

### PrePatchScriptFailAction
* Action if the pre-patch hook fails or times out: `ABORT` or `CONTINUE`.
* Data Type: String
* Default: `ABORT`

### ShowDockIcon
* Shows AAP workflow windows in the Dock when supported by swiftDialog. Deferral and installation windows display pending/remaining badges.
* Data Type: Boolean
* Default: `true`

### ShowNotificationsAll
* Master switch for all AAP banner-notification types. When true, individual notification keys are ignored. See [Notifications and Pending Apps](Notifications-and-Pending-Apps).
* Data Type: Boolean
* Default: `true`

### ShowNotificationsAppsQueued
* Enables only queued-app notifications when `ShowNotificationsAll=false`.
* Data Type: Boolean
* Default: `false`

### ShowNotificationsSilentAndQueued
* Enables the combined silent-updated/remaining-queued notification when `ShowNotificationsAll=false`.
* Data Type: Boolean
* Default: `false`

### ShowNotificationsSilentUpdated
* Enables silent-update completion notifications when `ShowNotificationsAll=false`.
* Data Type: Boolean
* Default: `false`

### SkipPreUpdateVerification
* Skips the local Gatekeeper (`spctl`) / Team ID check during discovery. Use when intermittent pre-check failures wrongly exclude installed apps; Installomator still performs post-download validation.
* Data Type: Boolean
* Default: `false`

### StaleProcessTimeoutSeconds
* Number of seconds before an unchanged heartbeat is considered stale. `0` disables timeout-based killing; dead/reused PID cleanup still applies. Non-zero values below 300 are raised to 300. See [Process Recovery](Process-Recovery).
* Data Type: Integer
* Default: `3600`