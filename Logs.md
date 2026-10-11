App Auto-Patch generates logs while running to help identify what happened during each run, which can aid troubleshooting.

There are two log streams:

## Main Log
The main log is stored in the logs folder within the AAP install folder\
Default: `/Library/Management/AppAutoPatch/logs/aap.log`
### Standard Logging
A standard set of logging gets stored in the main log which contains information about what takes place during each run

As of 3.7.3, the console-user status lines are written here. Earlier builds checked a log-folder variable that is never set, so a root run printed them to the terminal and left the console user's account details out of the verbose log.

As of 3.7.1, each line starts with a fixed `YYYY-MM-DD HH:MM:SS` timestamp. Earlier builds used a weekday and month abbreviation, which followed the process locale, so the same log could mix German (`Mi. Sep. 16`) and English (`Wed Sep 16`) when one run was a LaunchDaemon and another was started from Terminal.

As of 3.7.0, verbose entries are never written to the main log. This keeps `aap.log` focused on ordinary workflow status even when Verbose Mode is enabled.

## Verbose Mode (Version 3.7+)

Default: `/Library/Management/AppAutoPatch/logs/aap_verbose.log`

`aap_verbose.log` is written **only** when `VerboseMode` is enabled. When enabled, it contains the complete transcript: regular workflow messages plus detailed `[VERBOSE]` entries. When disabled, AAP performs no writes to this file.

Enable or disable it with:

```shell
sudo appautopatch --verbose-mode
sudo appautopatch --verbose-mode-off
```

Or use the `VerboseMode` managed preference.

Version 3.7 also:

- Prevents duplicate verbose entries
- Tags lines with the AAP script name rather than an internal logging function
- Caches host/script identity and reuses open log file descriptors
- Removes high-frequency per-tick swiftDialog update logging

The verbose log continues the rotation introduced in 3.6.0: once it exceeds
`appAutoPatchVerboseLogArchiveSize` (default 10,000 KB), it is moved into
`logs-verbose-archive`, capped at 10 archives.

Because verbose output is no longer captured when Verbose Mode is off, enable it before reproducing an issue that requires detailed diagnostics.
