# Monthly Patching Cadence (e.g., Patch Tuesday)

When Monthly Patching Cadence is enabled, as soon as patching completes successfully, AAP will automatically schedule the next day configured by the cadence. This will ignore settings configured for `PatchWeekStartDay`. You will want to configure `DaysUntilReset` to match any configured Days or Count deadline. For example, if you have `DaysDeadlineHard` set to 5, `PatchWeekStartDay` should match. 

As of 3.6.1, an early manual run, reinstall, or upgrade no longer replaces an already-correct future monthly date with the ordinary workflow relaunch timer after that cycle has completed.

As of 3.7.0, monthly-cadence launch dates are moved out of configured [Business Hours](Business-Hours).

The following keys will need to be configured:

**Monthly Patching Cadence Enabled:**<br />
Determines if Monthly Patching is enabled<br />
`<key>MonthlyPatchingCadenceEnabled</key>`<br />
`<true/> | <false/>`

**Monthly Patching Cadence Ordinal Value:**<br />
Week of the month you want AAP to be scheduled<br />
`<key>MonthlyPatchingCadenceOrdinalValue</key>`<br />
`<string>first|second|third|fourth|fifth|final</string>`

**Monthly Patching Cadence Weekday Index:**<br />
Day of the week you want AAP to be scheduled<br />
`<key>MonthlyPatchingCadenceWeekdayIndex</key>`<br />
`<string>sunday|monday|tuesday|wednesday|thursday|friday|saturday</string>`

**Monthly Patching Cadence Start Time:**<br />
Local time you want AAP to be scheduled<br />
`<key>MonthlyPatchingCadenceStartTime</key>`<br />
`<string>09:00:00</string>`

### Example:
If you wanted to set your monthly cadence to schedule for the Second Tuesday at 9:00 AM, you would configure the following keys:<br />

`<key>MonthlyPatchingCadenceEnabled</key>`<br />
`<true/>`<br />
`<key>MonthlyPatchingCadenceOrdinalValue</key>`<br />
`<string>second</string>`<br />
`<key>MonthlyPatchingCadenceWeekdayIndex</key>`<br />
`<string>tuesday</string>`<br />
`<key>MonthlyPatchingCadenceStartTime</key>`<br />
`<string>09:00:00</string>`<br />