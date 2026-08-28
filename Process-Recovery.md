# Process Recovery

App Auto-Patch 3.7.0 adds process supervision so a hung or abandoned run cannot block future LaunchDaemon activity indefinitely.

## Runtime markers

AAP maintains:

- `/var/run/aap.pid` — PID of the active AAP process
- `/var/run/aap.heartbeat` — active PID, timestamp, and current workflow phase

`aap-starter` verifies both process identity and heartbeat age before deciding whether to skip a duplicate launch or recover a stale run.

## Stale process timeout

```xml
<key>StaleProcessTimeoutSeconds</key>
<integer>3600</integer>
```

- Default: `3600` seconds (one hour)
- `0`: disables timeout-based stale-process killing; dead and reused PID cleanup remains enabled
- Non-zero values below `300` are raised to `300`

When the heartbeat exceeds the timeout, `aap-starter`:

1. Confirms the PID still identifies an AAP process.
2. Sends `TERM` to the AAP process tree.
3. Waits for a graceful exit.
4. Sends `KILL` to any remaining processes.
5. Restores the pre-discovery report backup if discovery was interrupted.
6. Clears stale runtime/dialog files and launches a replacement.

If a stale PID belongs to another process, AAP removes the stale markers without signaling that process.

## Duplicate-instance prevention

Process identity recognizes AAP whether it was launched by the installed entry point, `/usr/local/bin/appautopatch`, an interpreter, or `sudo appautopatch`.

Startup also searches for another live AAP instance that has lost its runtime markers and terminates it before claiming ownership. This prevents two simultaneous workflows and duplicate deferral dialogs.

## Administrative stop

Use:

```shell
sudo appautopatch --stop
```

This gracefully terminates the active AAP process tree, cleans up its dialogs/runtime files, restores an interrupted discovery report, and preserves or creates a safe future `NextAutoLaunch`.

When automatic relaunch is disabled, the disabled state remains intact. In [scheduled-discovery mode](Scheduled-Discovery-and-User-Driven-Patching), `--stop` also disarms a one-shot request and restores its interrupted schedule.

## Discovery and staging Dock Quit

`DialogQuitHandlingDiscoveryStaging` controls what happens when a user quits the Dock icon or presses Command-Q during discovery/staging:

| Value | Behavior |
| --- | --- |
| `PROMPT` | Ask Keep Running or Stop App Auto-Patch (default) |
| `CONTINUE` | Continue in the background without prompting |
| `STOP` | Stop at the next safe label boundary |

```xml
<key>DialogQuitHandlingDiscoveryStaging</key>
<string>PROMPT</string>
```

Stop is suppressed when a hard deadline is due or Install Now is active.

Quitting other windows is handled separately:

- Deferral dialog: AAP reopens it; quitting does not install updates.
- Patching dialog: AAP offers Show Progress or Continue in Background.

## Stalled staging downloads

Staging downloads include a curl no-data timeout. If no bytes are transferred for the configured internal limit, the download fails instead of leaving AAP blocked forever. The normal error-deferral and scheduling behavior then applies.

## Troubleshooting

Check:

```shell
sudo cat /var/run/aap.pid
sudo cat /var/run/aap.heartbeat
sudo tail -100 /Library/Management/AppAutoPatch/logs/aap.log
```

The heartbeat's last field identifies the workflow phase. If a run is healthy and waiting on a user dialog, AAP continues refreshing the heartbeat so that intentional user wait time is not mistaken for a hang.

Use `--stop` instead of manually deleting runtime files. Removing only the PID file can leave the original process running while allowing a second instance to launch.
