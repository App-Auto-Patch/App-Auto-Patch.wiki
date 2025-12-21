## Workflow Install Now (Self Service)
After the discovery phase, this workflow will bypass any deferral workflows and will proceed to the installation phase. This is ideal for a self-service policy that can be triggered by running `sudo appautopatch --workflow-install-now`

All dialogs will display with this workflow, ignoring the `interactiveMode` setting

Command option example:<br />
`--workflow-install-now`

## Workflow Install Now Silent (Version 3.2+)
Similar to the `--workflow-install-now` function, but does not display any dialogs from `App Auto-Patch`. Installomator dialogs will need to be controlled separately via [BLOCKING_PROCESS_ACTION](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Installomator-Integration#blocking-process-action) using the `InstallomatorOptions` key. 
This function can be run using `sudo appautopatch --workflow-install-now-silent`

Command option example:<br />
`--workflow-install-now-silent`

## Workflow Install Now Patching Status Action
This function determines if Patching Completion Status should be set to `TRUE` when using the `--workflow-install-now` option. The available options are `NEVER` , `ALWAYS` , `SUCCESS`. By default this is set to `SUCCESS` so the Patching Completion Status is set to TRUE only if all patching is successful and there are no errors

Command option example - NEVER:<br />
`--workflow-install-now-patching-status-action-never`

Command option example - ALWAYS:<br />
`--workflow-install-now-patching-status-action-always`

Command option example - SUCCESS:<br />
`--workflow-install-now-patching-status-action-success`

Configuration profile example:<br />
`<key>WorkflowInstallNowPatchingStatusAction</key>`<br />
`<string>SUCCESS</string>`


## Disable Automatic Relaunch
Disable the automatic relaunch of `AAP` after the current workflow successfully completes.\
This also prevents the relaunch of `AAP` after the initial install, allowing you to perform an install without scanning for app updates.

Command option example:<br />
`--workflow-disable-relaunch`

Command option disable example:<br />
`--workflow-disable-relaunch-off`

Configuration profile example:<br />
`<key>WorkflowDisableRelaunch</key>`<br />
`<true/>`

As a default, if the AAP workflow completes, `AAP` automatically relaunches every 24 hours. Additionally, every time `AAP` starts up it also checks for settings deployed via configuration profile.

While the `--workflow-disable-relaunch` option disables this behavior, you can also adjust the timing of the automatic relaunch via the `--deferral-timer-workflow-relaunch option`.

## Disable App Discovery
Can be used to disable the app discovery phase which can be beneficial with testing.

Command option example:<br />
`--workflow-disable-app-discovery`

Command option disable example:<br />
`--workflow-disable-app-discovery-off`

Configuration profile example:<br />
`<key>WorkflowDisableAppDiscovery</key>`<br />
`<true/>`