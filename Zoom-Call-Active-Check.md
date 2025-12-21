Even though you can configure Focus deadlines ([Count](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Count-Deadlines#focus-count-deadline) & [Days](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Days-Deadlines#focus-days-deadline)), it's possibly for a user to start a Zoom call after they have chosen to install updates now. 

This additional check runs when `AAP` reaches any of the Zoom app labels and, if the user is in an active call, skips updating, preventing the app from being killed. This is useful when setting `BLOCKING_PROCESS_ACTION=kill` which prevents any user prompts before force-quitting an app.

## Managed Configuration Options
`<key>ZoomCallActiveCheck</key>`<br /> 
`<true/> | <false/>`

## Command Line Trigger Options
`--zoom-call-active-check-enabled`\
`--zoom-call-active-check-disabled`