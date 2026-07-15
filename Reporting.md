# Reporting

App Auto-Patch (Version 3.6+) maintains a dedicated report file tracking every currently-queued (pending) app, intended for consumption by third-party reporting, inventory, or end-user-facing tools.

## The Report PLIST

Every time a label is added to the update queue during discovery, App Auto-Patch writes an entry for it to:

`/Library/Management/AppAutoPatch/xyz.techitout.appAutoPatchReport.plist`

This file tracks every currently-queued app under an `ItemsToInstall` array, formatted to be compatible with tools that already know how to ingest Munki's `ManagedInstallReport.plist` (e.g. `display_name` and `version_to_install` keys), such as the pattern used by [SupportCompanion's `MunkiApps.swift`](https://github.com/macadmins/SupportCompanion/blob/main/SupportCompanion/Helpers/MunkiApps.swift).

Each entry in `ItemsToInstall` records:

| Key | Description |
|---|---|
| `name` | The Installomator label name |
| `display_name` | The application's display name |
| `installed_version` | The currently-installed version, if known |
| `version_to_install` | The new version available |
| `date_discovered` | Timestamp of when the update was first discovered |

An app's entry is automatically removed from `ItemsToInstall` as soon as it's successfully patched, whether that happens silently ([Background Patch Closed Apps](Workflows#background-patch-closed-apps-version-36)) or via user-approved install - so the report always reflects the true, current set of pending updates. The array is fully rebuilt whenever a new discovery pass runs (i.e. it isn't cleared on runs where discovery is skipped due to [Discovery Frequency](Workflows#discovery-frequency-version-36)).

## Root3 Support App Extension Example

![alt](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/9112d1cdab79e53c4e5d4276616e41dfa872f762/Images/AAP-Root3%20SupportApp%20Extension.png)

App Auto-Patch includes a ready-to-deploy example integration for the [Root3 Support App](https://github.com/root3nl/SupportApp), located in the repo at `Resources/SupportApp-Extension/`. It adds a tile to the Support App showing the number of pending updates, with a choice of two scripts for what happens when the tile is clicked (its `Action`) - pick whichever fits your environment.

See the Support App wiki for background on the underlying mechanisms these scripts use: [Extensions](https://github.com/root3nl/SupportApp/wiki/Extensions), [Privileged Scripts](https://github.com/root3nl/SupportApp/wiki/Privileged-Scripts), [Configuration](https://github.com/root3nl/SupportApp/wiki/Configuration).

### Scripts

* **`aap_pending_updates.zsh`** - Reads the report PLIST above and counts the entries in `ItemsToInstall`, then writes a display string (e.g. `"3 Updates Pending"` or `"Up to Date"`) and a warning badge flag to the Support App's Extension preference keys (domain `nl.root3.support`). Intended to run via the Extension item's `OnAppearAction`, so the count is refreshed every time the Support App popover appears. Treats a missing report PLIST (e.g. before AAP's first discovery run) as zero pending updates. Used alongside either `Action` script below.

Two options for the tile's `Action` - only one is needed:

* **`aap_pending_apps_dialog.zsh`** - Shows a swiftDialog list of the pending apps first (app icon, name, and a "Current Version → New Version" subtitle for each, read straight from the report PLIST - no fresh discovery scan), with only "Install Now"/"Later" buttons - no deferral timer or menu. "Install Now" kicks off `appautopatch --workflow-install-now` in the background; either button then re-runs `aap_pending_updates.zsh` to refresh the count. If there are zero pending apps when clicked, shows a brief "You're all up to date!" message instead of the list. Reads the same managed/local preferences App Auto-Patch itself uses to build its own dialogs - `DialogIcon`, `UseOverlayIcon`, [Banner Image](End-User-Experience#banner-image-version-36) options, `AppTitle`, `DialogOnTop`, and the existing `display_string_version_current`/`display_string_version_new`/`display_string_there_are`/`display_string_deferral_button2` [language overrides](User-Interface-%7C-Multi%E2%80%90Language-Support) - so its appearance and wording stay consistent with App Auto-Patch's own dialogs. Best if you want end users to see what's pending and have a chance to back out before anything happens.
* **`aap_install_now.zsh`** - Skips straight to running `appautopatch --workflow-install-now` (bypassing any deferral), with no pending-apps list or confirmation dialog first, then re-runs `aap_pending_updates.zsh` to refresh the count once the run completes. App Auto-Patch's own patching dialogs (deferral, hard-deadline, progress, etc.) still appear as normal once the workflow starts - see [Notes](#notes) below. Best if you'd rather have the tile act as a single-click "patch now" button.

All scripts default to reading/writing against AAP's default install folder (`/Library/Management/AppAutoPatch`) and expect to be deployed together to `/Library/Management/AppAutoPatch/SupportApp/` - both paths are overridable via variables at the top of each script.

### Deployment

1. Deploy `aap_pending_updates.zsh` and whichever `Action` script you chose to the same folder on each Mac, owned by `root` with `755` permissions (a Support App Privileged Script requirement).
2. Add a Support App Configuration Profile (preference domain `nl.root3.support`) containing a single `Extension` item that sets `OnAppearAction` (refresh the count) to `aap_pending_updates.zsh`, and `Action`/`ActionType` to whichever script you chose above.
3. **Important:** per Support App's requirements, the `Action` and `OnAppearAction` paths **must** be set via a Configuration Profile - values set locally via `defaults write` (e.g. while testing in Configurator Mode) are not honored for Privileged Scripts.

### Example Configuration Profile snippet

This example uses `aap_pending_apps_dialog.zsh` as the `Action` - swap in `aap_install_now.zsh` if you prefer that option instead.

```xml
<dict>
    <key>Items</key>
    <array>
        <dict>
            <key>Type</key>
            <string>Extension</string>
            <key>ExtensionID</key>
            <string>aap_pending_updates</string>
            <key>Title</key>
            <string>App Updates</string>
            <key>Subtitle</key>
            <string>Update Now</string>
            <key>Symbol</key>
            <string>waveform.path.ecg</string>
            <key>ActionType</key>
            <string>PrivilegedScript</string>
            <key>Action</key>
            <string>/Library/Management/AppAutoPatch/SupportApp/aap_pending_apps_dialog.zsh</string>
            <key>OnAppearAction</key>
            <string>/Library/Management/AppAutoPatch/SupportApp/aap_pending_updates.zsh</string>
        </dict>
    </array>
</dict>
```

Combine with the rest of your Support App configuration profile's `Rows` array - see Support App's [Configuration](https://github.com/root3nl/SupportApp/wiki/Configuration#rows) page for the full `Rows`/`Row`/`Items` structure.

### Notes

* `--workflow-install-now` displays all of AAP's normal dialogs to the end user (deferral/hard-deadline, patching progress, etc.), regardless of `InteractiveMode` - it does not patch silently in the background. See [Workflow Install Now](Workflows#workflow-install-now-self-service) for details. This also means an app already open when "Install Now" is clicked from `aap_pending_apps_dialog.zsh` will still prompt the user to close it, the same as any other AAP-driven patch run.
* `aap_pending_apps_dialog.zsh`'s "Later" button text can optionally be customized via a new managed preference key, `display_string_pendingapps_button_later` (added alongside AAP's other `dialogElements` language overrides in the Profile Manifests) - defaults to "Later" if not set. This key isn't used by App Auto-Patch itself, only by this example script.
* All scripts are self-contained and only need the variables at the top edited if you've customized AAP's install folder or deployed the scripts somewhere other than the suggested default path.
* The full README, alongside all scripts, is available in the repo at [`Resources/SupportApp-Extension/`](https://github.com/App-Auto-Patch/App-Auto-Patch/tree/main/Resources/SupportApp-Extension).
