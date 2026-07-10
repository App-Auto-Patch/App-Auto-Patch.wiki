App Auto-Patch generates logs while running to help identify what happened during each run, which can aid troubleshooting.

There are two different types of logging options for the main log in addition to a verbose log:

## Main Log
The main log is stored in the logs folder within the AAP install folder\
Default: `/Library/Management/AppAutoPatch/logs/aap.log`
### Standard Logging
A standard set of logging gets stored in the main log which contains information about what takes place during each run

### Verbose Logging
If Verbose Mode is enabled, detailed verbose logging is added to the main log which can be extremely helpful with troubleshooting\
Verbose can be enabled/disabled via the command-line trigger\
`--verbose-mode | --verbose-mode-off`

## Persistent One-Time Verbose Log
This log does not require verbose mode to be enabled. This log will always contain the most recent run's verbose logs. This can be helpful if an issue occurs that you need to troubleshoot, but did not have verbose mode enabled.\
Default: `/Library/Management/AppAutoPatch/logs/aap_verbose.log`

As of Version 3.6.0, this log is no longer cleared at the beginning of every run. Instead, it's archived (matching the existing rotation behavior of the main log) once it grows past `appAutoPatchVerboseLogArchiveSize` (default: 10,000 bytes), with archives stored in `logs-verbose-archive` and capped at 10 files to prevent unbounded disk usage.
