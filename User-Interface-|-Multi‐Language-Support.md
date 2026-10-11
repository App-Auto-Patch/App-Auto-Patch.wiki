App Auto-Patch 3.2 adds Multi-language support with the ability to add multiple language entries to be used when running on Macs with different languages set in the users settings. If a user has a different language set but there is no matching entry in the AAP configuration profile, it will default to the static english values within the script.

Many of the dialog elements are pieces of a more complete string that's created by combining multiple elements and variables such as app counts, deferral counts days and dates, etc.

To make the process of creating additional language elements, the Configuration Profile Manifest has been updated to enable adding these entries. 

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/3f1041b2479386f364732010831ab8c281611015/Images/AAP-Language%20Support-Dialog%20Elements.png)

Here is an example of how the Deferral Dialog looks with a Spanish language entry:
![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/31ee176784715008e343a74d3ee233e1fdeb8c5d/Images/AAP-Defferal%20Dialog%20Spanish.png)

### Configuration Options

To add dialog elements for additional languages, you can add the following keys under the `userInterface:dialogElements` key.
### Language code
* `language` (Ex: `en`): This is required in order to match the dialog elements with the language set on the users Mac
### Language for the defer button in dialogs when the deferral is sometime today
* `display_string_defer_today_button` (Ex: `Defer`)
### Language for the defer button in dialogs when the deferral time is tomorrow
* `display_string_defer_tomorrow_button` (Ex: `Defer Until Tomorrow`)
### Language for the defer button in dialogs when the deferral time is in the future.
* `display_string_defer_future_button` (Ex: `Defer Until`)
### Language for various deferral timer durations.
* `display_string_minutes` (Ex: `Minutes`)
* `display_string_hour` (Ex: `Hour`)
* `display_string_hours` (Ex: `Hours`)
* `display_string_and` (Ex: `and`)
* `display_string_days` (Ex: `days`)
* `display_string_times` (Ex: `times`)
* `display_string_there_are` (Ex: `There are`)
#### Language for the App Discovery dialog
* `display_string_discovery_message` (Ex: `Analyzing installed apps`)
* `display_string_discovery_action_message` (Ex: `Analyzing`)
* `display_string_discovery_progress` (Ex: `Scanning`)
#### Language for the Staging / Background-Patch progress dialog (Version 3.6+)
Shown under `InteractiveMode 2` when `WorkflowStageUpdates` or `WorkflowBackgroundPatchClosedApps` is enabled, before the deferral/hard-deadline dialog appears. As of 3.7.3 it is not shown when both are off.
* `display_string_staging_message` (Ex: `Preparing updates`)
* `display_string_staging_progress` (Ex: `Staging`)
* `display_string_silent_patch_progress` (Ex: `Installing`; the app name is appended)
#### Language for the Deferral Dialog with Deferrals
* `display_string_deferral_button1` (Ex: `Continue`)
* `display_string_deferral_button2` (Ex: `Defer`)
* `display_string_deferral_infobox1` (Ex: `Deferral available until`)
* `display_string_deferral_infobox2` (Ex: `out of`)
* `display_string_deferral_infobox3` (Ex: `deferrals remaining`)
* `display_string_deferral_message_01` (Ex: `You can **Defer** the updates or **Continue** to `)
* `display_string_deferral_message_02` (Ex: `application(s) that require updates:`)
* `display_string_deferral_unlimited` (Ex: `No deadline date and unlimited deferrals`)
* `display_string_deferral_selecttitle` (Ex: `Defer updates for:`)
#### Language for the Current/New Version subtitles (Version 3.6+)
Shown under each app listed in the deferral and hard deadline dialogs' patch lists.
* `display_string_version_current` (Ex: `Current Version:`)
* `display_string_version_new` (Ex: `New Version:`)
#### Language for the "Install Now" Confirmation Dialog (Version 3.6+)
Shown when the user clicks `Install Now` on the deferral dialog, before the install workflow actually proceeds. Timeout is controlled by `DialogTimeoutConfirmInstall`.
* `display_string_confirminstall_message` (Ex: `Are you sure you want to install updates now? This will close the applications listed.`)
* `display_string_confirminstall_button1` (Ex: `Yes, Install Now`)
* `display_string_confirminstall_button2` (Ex: `No, Go Back`)
* `display_string_confirminstall_countdown` (Ex: `Continuing automatically in`)
* `display_string_confirminstall_countdown_suffix` (Ex: `seconds…`)
#### Language for the Pending Apps Dialog (Version 3.7+)
* `display_string_pendingapps_button_later` (Ex: `Later`)
#### Language for Discovery/Staging Dismissal (Version 3.7+)
* `display_string_preparationdismissed_message` (Ex: `The App Auto-Patch preparation window was closed. You can keep the workflow running in the background or stop App Auto-Patch until its next scheduled run.`)
* `display_string_preparationdismissed_button1` (Ex: `Keep Running`)
* `display_string_preparationdismissed_button2` (Ex: `Stop App Auto-Patch`)
#### Language for Patching Progress Dismissal (Version 3.7+)
* `display_string_dialogdismissed_message` (Ex: `The App Auto-Patch window was closed, but updates are still running in the background.`)
* `display_string_dialogdismissed_button1` (Ex: `Show Progress`)
* `display_string_dialogdismissed_button2` (Ex: `Continue in Background`)
#### Language for Banner Notifications (Version 3.7+)
The `{count}` and `{remaining}` placeholders are replaced at runtime.
* `display_string_notification_silent_updated` (Ex: `App Auto-Patch has updated {count} application(s) in the background.`)
* `display_string_notification_apps_queued` (Ex: `{count} application(s) require updates.`)
* `display_string_notification_silent_and_queued` (Ex: `{count} application(s) were updated in the background. {remaining} open application(s) remain queued.`)
* `display_string_notification_button_install` (Ex: `Install Now`)
* `display_string_notification_button_dismiss` (Ex: `Dismiss`)
#### Language for the Deferral Dialog with NO deferrals remaining
* `display_string_deferraldeadline_button1` (Ex: `Continue`)
* `display_string_deferraldeadline_button2` (Ex: `Max Deferrals Reached`)
* `display_string_deferraldeadline_infobox` (Ex: `Updates will automatically install after the time`)
* `display_string_deferraldeadline_message_deadline` (Ex: `application(s) that require updates\n\n You have `)
* `display_string_deferraldeadline_message_deadline` (Ex: `application(s) that require updates\n\n You have `)
#### Language for the Patching dialog
* `display_string_patching_button1` (Ex: `Done`)
* `display_string_patching_checking` (Ex: `Checking`)
* `display_string_patching_progress` (Ex: `Processing`)
* `display_string_patching_infobox_computer_name` (Ex: `**Computer Name:**`)
* `display_string_patching_infobox_macos_version` (Ex: `**macOS Version:**`)
* `display_string_patching_infobox_updates` (Ex: `Updates:`)
* `display_string_patching_message` (Ex: `Updating the following apps`)
#### Language for Patching Complete Dialog
* `display_string_complete_progress` (Ex: `Updates Complete!`)
#### Language for the All apps up to date Dialog
* `display_string_uptodate_button1` (Ex: `Close`)
* `display_string_uptodate_message` (Ex: `All apps are up to date.`)
### Langauge for the Help Message
* `display_string_help_message_intro` (Ex: `If you need assistance, please contact`)
* `display_string_help_message_telephone` (Ex: `Telephone`)
* `display_string_help_message_email` (Ex: `Email`)
* `display_string_help_message_help_website` (Ex: `Help Website`)
* `display_string_help_message_computer_info` (Ex: `Computer Information`)
* `display_string_help_message_operating_system` (Ex: `Operating System`)
* `display_string_help_message_serial` (Ex: `Serial Number`)
* `display_string_help_message_dialog` (Ex: `Dialog`)
* `display_string_help_message_started` (Ex: `Started`)
* `display_string_help_message_script_version` (Ex: `Script Version`)
