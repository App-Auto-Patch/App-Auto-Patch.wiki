# Monthly Patching Cadence (e.g., Patch Tuesday)

When Monthly Patching Cadence is enabled, as soon as patching completes successfully, AAP will automatically schedule the next day configured by the cadence. This will ignore settings configured for `PatchWeekStartDay`. You will want to configure `DaysUntilReset` to match any configured Days or Count deadline. For example, if you have `DaysDeadlineHard` set to 5, `PatchWeekStartDay` should match. 

The following keys will need to be configured:

**Monthly Patching Cadence Enabled:**<br />
Determines if Monthly Patching is enabled<br />
`<key>monthly_patching_cadence_enabled</key>`<br />
`<true/> | <false/>`

**Monthly Patching Cadence Ordinal Value:**<br />
Week of the month you want AAP to be scheduled<br />
`<key>monthly_patching_cadence_ordinal_value</key>`<br />
`<string>first|second|third|fourth|fifth|final</string>`

**Monthly Patching Cadence Weekday Index:**<br />
Day of the week you want AAP to be scheduled<br />
`<key>monthly_patching_cadence_weekday_index</key>`<br />
`<string>sunday|monday|tuesday|wednesday|thursday|friday|saturday</string>`

**Monthly Patching Cadence Start Time:**<br />
Local time you want AAP to be scheduled<br />
`<key>monthly_patching_cadence_start_time>/key>`<br />
`<string>09:00:00</string>`

### Examaple:
If you wanted to set your monthly cadence to schedule for the Second Tuesday at 9:00 AM, you would configure the following keys:<br />

`<key>monthly_patching_cadence_enabled</key>`<br />
`<true/>`<br />
`<key>monthly_patching_cadence_ordinal_value</key>`<br />
`<string>second</string>`<br />
`<key>monthly_patching_cadence_weekday_index</key>`<br />
`<string>tuesday</string>`<br />
`<key>monthly_patching_cadence_start_time>/key>`<br />
`<string>09:00:00</string>`<br />