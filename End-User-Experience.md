# End User Experience

## Interactive Mode
The end user experience will differ based on how you configure App Auto-Patch, please select an `interactiveMode` setting below to view details on how each affect the end user experience: 

* [Completely Silent](InteractiveMode-0)
* [Silent Discovery, Interactive Patching](InteractiveMode-1)
* [Full Interactive](InteractiveMode-2)

## Dialog Icon
You can set a custom icon for specific dialogs, such as when deferral options are presented. By default, the AAP logo will be used
**Command option example:**\
`--dialog-icon-option=filepath|URL`

**Configuration profile example:**\
`<key>DialogIcon</key>`\
`<string>Filepath|URL</string>`

## Banner Image
As an alternative to the standard plain text title, you can configure a custom banner across the top of the Deferral, Hard Deadline, and Patching dialogs. The banner can be an image, a URL to an image, a solid colour, or a gradient. Configuring a banner image hides the standard dialog icon shown in the top corner, since swiftDialog reserves that space for the banner itself.

The banner is **not** shown on the compact discovery-scan dialog or the standalone "all apps up to date" dialog, since both use a smaller layout that isn't a good fit for a banner - those two dialogs always show the plain text title regardless of this setting.

**Configuration profile example:**\
`<key>BannerImage</key>`\
`<string>Filepath|URL|colour=#hex|gradient=colour,colour</string>`\
`<key>BannerTitle</key>`\
`<string>Optional text to display within the banner</string>`\
`<key>BannerHeight</key>`\
`<integer>points</integer>`

See [BannerImage, BannerTitle, and BannerHeight](Configure-Settings#bannerimage) on the Configure Settings page for full details on each key.

Leave `BannerTitle` unset when the banner image already contains title text. AAP does not overlay `AppTitle` as a fallback.

## Dock Icon and Quit Behavior (Version 3.7+)

When swiftDialog 3.0 or later is installed, AAP workflow windows appear in the Dock by default:

```xml
<key>ShowDockIcon</key>
<true/>
```

The deferral icon shows the number of pending updates. During installation, the badge counts down as apps complete. Disable it with `ShowDockIcon=false` or `--show-dock-icon-off`.

Quitting a Dock icon does not automatically approve installation:

- **Deferral:** AAP reopens the dialog.
- **Patching:** The user chooses Show Progress or Continue in Background.
- **Discovery/staging:** Follows `DialogQuitHandlingDiscoveryStaging` (`PROMPT`, `CONTINUE`, or `STOP`; default `PROMPT`).

Stop is not offered after a hard deadline is due or while Install Now is active. See [Process Recovery](Process-Recovery#discovery-and-staging-dock-quit).

Every interactive AAP window includes the minimize button.

## Banner Notifications (Version 3.7+)

AAP can display non-persistent notifications after silent updates or when apps remain queued. Queued notifications provide Install Now and Dismiss; Install Now opens a review dialog rather than immediately closing applications.

See [Notifications and Pending Apps](Notifications-and-Pending-Apps).

## Pending Apps Dialog (Version 3.7+)

The Pending Apps Dialog lists the current report queue with icons and version details, without waiting for discovery. Install Now proceeds directly to that queue's installation; Later preserves the existing schedule.

Trigger it with:

```shell
sudo appautopatch --pending-apps-dialog
```

## Previewing the Deferral Dialog (Version 3.7+)

```shell
sudo appautopatch --preview-deferral-dialog
```

This displays sample apps using the current title, banner, icon, language, and sizing preferences. It does not run discovery, install apps, or modify `NextAutoLaunch`.

## Preparation Progress (Version 3.7+)

Under `InteractiveMode 2`, staging and Background Patch Closed Apps use a determinate progress bar. The dialog shows the current app, icon, and queued-app count rather than an indeterminate animation.
