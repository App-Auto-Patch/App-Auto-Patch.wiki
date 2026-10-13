# Installation Labels Overview:

When using App Auto-Patch, app labels are employed to define the behavior of installations and updates. These labels ensure a tailored approach to your App Auto-Patch deployment. Here's a breakdown of the label categories:

# Required

### Functionality
These labels mandate installation regardless of their current status on the computer. 
### Use Case
Ideal for essential software that should be consistently available across all computers. For example, ensuring that an organizational app (i.e. Microsoft Company Portal) is installed and kept up-to-date. Even if a user uninstalls it, App Auto-Patch will reinstall on the next run, ensuring compliance with your standards. 

# Ignored

### Functionality
Labels in this category instruct App Auto-Patch from interacting with installed applications. 
### Use Case
Perfect for situations where certain software should be left untouched by App Auto-Patch. This enables you to manage updates through alternative methods or preserve specific configurations without interference. 

# Optional

### Functionality
These labels direct App Auto-Patch to update only if the corresponding software is already installed on the computer and is not up to date. 
### Use Case
Suited for software that is not mandatory but should be updated when present. The best example use-case is the following:\
* Adding a specific set of apps to OptionalLabels that you would like to check if installed and needs an update\
**&**
* Setting IgnoredLabels to `*` to ignore everything but the labels that are in OptionalLabels

This can be easier if you only want to check for an update a specific set of apps, rather than adding a huge list of IgnoredLabels to the configuration


# Priority Rules

Both `Optional` and `Required` labels take precedence over `Ignored` labels. 

This flexibility allows a nuanced control, enabling the use of wildcards in `Ignored` labels for broad exclusions, while still specifying certain applications, that would otherwise be ignored, for updates using the `Optional` label. 

As of 3.7.0, wildcard and array-form label preferences are normalized before use:

- `IgnoredLabels="*"` remains a single wildcard rather than expanding into every Installomator label.
- Required labels cannot be removed by an ignored wildcard.
- Parentheses, quotes, and commas from plist array output are not interpreted as label names.
- Discovery no longer changes shell parsing in a way that can bypass ignored-label checks.

## Excluded Background Labels (Version 3.7+)

`ExcludedBackgroundLabels` is different from `IgnoredLabels`:

| | Ignored Labels | Excluded Background Labels |
| --- | --- | --- |
| Discovered and reported | No | Yes |
| Fully silent/background update | No | No |
| Interactive Install Now | No | Yes |
| Hard deadline | No | Yes |
| Wildcards | Yes | Yes |

Use Excluded Background Labels for apps that should remain visible but require explicit user/admin installation—for example, version-sensitive runtimes such as Java, Node, or Python.

```xml
<key>ExcludedBackgroundLabels</key>
<string>amazoncorretto* node python</string>
```

CLI:

```shell
sudo appautopatch --excluded-background-labels="amazoncorretto* node python"
```

`--reset-labels` clears Excluded Background Labels along with Required, Optional, and Ignored labels.

## Label names and aliases (Version 3.7.1+)

Configure the fragment filename (`microsoftvisualstudiocode`), not only a name that appears in the label header.

As of 3.7.1, if a configured name has no `labels/<name>.sh` file, AAP reads the case header and stores the filename instead:

| Configured name | Stored filename |
| --- | --- |
| `visualstudiocode` | `microsoftvisualstudiocode` |
| `codex` | `chatgpt` |

This applies to `RequiredLabels`, `OptionalLabels`, `IgnoredLabels`, and `ExcludedBackgroundLabels`. An exact filename still wins. `basictex.sh` exists, so `basictex` stays `basictex` even though another label also lists that name. Wildcards such as `*` are left as written.

Discovery also reads a header that names more than one label on a single line, such as `chatgpt|codex)`. Before 3.7.1 those fragments were skipped with no log entry, so an optional `chatgpt` label was never queued.

As of 3.7.6, discovery queues the case name when the fragment filename is not itself a case name. `missiveapp.sh` is queued as `missive`. When the filename is one of the case names, that filename is still used: `bracketsio`, `chatgpt`, and `microsoftvisualstudiocode`.

`swiftdialog`, `dialog`, and `appautopatch` are added to `IgnoredLabels` automatically. Discovery and background patching do not install those labels. App Auto-Patch itself is updated only by the [self-update check](Self-Update-Function).

With this approach, App Auto-Patch empowers you to strike a balance between enforcing essential software installations, preserving specific configurations, and selectively updating non-essential software as needed. 

## Reset Labels
If you need to clear out any labels stored in the local configuration profile, you can use the `--reset-labels` command line trigger. 