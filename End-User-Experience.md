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
`<string>Text to display within the banner (defaults to AppTitle)</string>`\
`<key>BannerHeight</key>`\
`<integer>points</integer>`

See [BannerImage, BannerTitle, and BannerHeight](Configure-Settings#bannerimage) on the Configure Settings page for full details on each key.
