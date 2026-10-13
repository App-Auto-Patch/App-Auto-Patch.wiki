With version 3.5.0, App Auto-Patch now has two methods for comparing versions between the installed app and the new version from Installomator.
There is also new functionality to enable/disable the Installomator Fallback if appNewVersion is not available via Installomator

## Version Comparison Method
* ### IS_AT_LEAST
This comparison method is the new default. It uses the `is-at-least` function to check if the currently installed version "is at least" the publicly available version from Installomator. This means if the installed version is the same or newer than the publicly available, it will be considered up to date and not be added to the queue to be patched.

* ### EQUAL_TO
This uses the original comparison method to check if the currently installed version is equal to the publicly available version from Installomator. This means both versions need to match in order to be considered up to date. If the publicly avaialble version is newer or older, it will be considered not up to date and added to the queue. This can cause applications to be downgraded if the publicly available version is older than what is installed

### Managed Configuration Option
`<key>VersionComparisonMethod</key>`\
`<string>IS_AT_LEAST,EQUAL_TO</string>`

The key is case-sensitive. Use `VersionComparisonMethod` exactly as shown. The Jamf Application & Custom Settings schema was corrected in 3.6.1 after an older lowercase definition caused schema-configured values to be ignored.

## Skip Pre-Update Verification

Before version comparison, AAP normally validates the installed application
with Gatekeeper (`spctl`) and its Team ID. If a valid app intermittently fails
that local check and disappears from the queue, 3.7.0 adds:

```xml
<key>SkipPreUpdateVerification</key>
<true/>
```

This skips only the discovery pre-check. Installomator still validates the
downloaded update. See [Installomator Integration](Installomator-Integration#skip-pre-update-verification-version-37).

## Version Comparison Installomator Fallback
Some installomator labels do not have logic available to pull the publicly available version, or the existing logic could fail. In those cases, Installomator Debug mode can be used to download the publicly available version of the app and use the download to determine the version and do the comparison. This can increase runtime depending on the download size and is not always 100% accurate

As of 3.7.5, a failed version lookup is unknown. The timestamped warning from the helper is not compared, queued, stored, or shown as the new version.

### Managed Configuration Option
`<key>VersionComparisonInstallomatorFallback</key>`\
`<true/> | <false/>`