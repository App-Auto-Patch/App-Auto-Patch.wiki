# Webhooks

When patching finishes, App Auto-Patch can POST a result to Slack, Microsoft Teams, and Google Chat. Each configured URL receives the same notice. An empty URL is skipped.

As of 3.7.5, a background patch and a later user-facing install are separate notices. See [Background and user-facing installs](#background-and-user-facing-installs-version-375).

Google Chat support was added in 3.7.1. Slack and Teams have been available since earlier 3.x releases.

## When a message is sent

`WebhookFeature` controls delivery:

| Value | Behavior |
| --- | --- |
| `FALSE` | No webhook is sent. This is the default. |
| `ALL` | Send after a successful background patch, and after a completed user-facing install, including a run with no errors. |
| `FAILURES` | Send only when the run recorded one or more errors. |

```xml
<key>WebhookFeature</key>
<string>ALL</string>
```

Command line:

```shell
sudo appautopatch --webhook-feature-all
sudo appautopatch --webhook-feature-failures
sudo appautopatch --webhook-feature-off
```

## Background and user-facing installs (Version 3.7.5)

A silent background patch sends its own webhook as soon as that step finishes. The status is **Success: Background update(s)**. The label list is only the apps that installed successfully. Apps that were open or failed stay out of that notice.

The completion webhook then lists only the apps that installed successfully in the user-facing session. It does not repeat the background successes. If every queued app was patched in the background, that second notice is not sent.

Both notices use the Slack, Teams, and Google Chat URLs already configured, so they arrive as two messages. `WebhookFeature` set to `FAILURES` still does not send a success notice.

## What the message contains

Each service gets:

- Status (success or completed with errors)
- Serial number and model
- Console user
- Labels that were patched, and any errors. As of 3.7.5, a background notice lists only apps that installed in the background, and the later notice lists only apps that installed in the user-facing session.
- App Auto-Patch version and macOS version
- A **View in …** link for the MDM that manages the Mac, when AAP can build one

Slack also includes the Installomator version. Google Chat uses a `cardsV2` card. If no MDM link can be built, the Google Chat card is still sent and the device button is left off.

## Slack

Managed preference: `WebhookURLSlack`

```xml
<key>WebhookURLSlack</key>
<string>https://hooks.slack.com/services/...</string>
```

```shell
sudo appautopatch --webhook-url-slack="https://hooks.slack.com/services/..."
```

## Microsoft Teams

Managed preference: `WebhookURLTeams`

```xml
<key>WebhookURLTeams</key>
<string>https://outlook.office.com/webhook/...</string>
```

```shell
sudo appautopatch --webhook-url-teams="https://outlook.office.com/webhook/..."
```

## Google Chat

Added in 3.7.1. Managed preference: `WebhookURLGoogleChat`

Use a Google Chat incoming webhook URL.

```xml
<key>WebhookURLGoogleChat</key>
<string>https://chat.googleapis.com/v1/spaces/SPACE/messages?key=KEY&amp;token=TOKEN</string>
```

```shell
sudo appautopatch --webhook-url-google-chat="https://chat.googleapis.com/v1/spaces/SPACE/messages?key=KEY&token=TOKEN"
```

## Device links

The **View in …** button opens the admin console for the MDM AAP detected:

| MDM | Link |
| --- | --- |
| Jamf Pro | Computer search for this serial number |
| Intune | This Mac when the Intune device ID is in the local logs; otherwise the macOS devices list |
| JumpCloud | Devices list |
| Workspace ONE | Devices list on the enrolled server |
| Mosyle | This device in the Mosyle admin console |

### Mosyle

The enrollment `ServerURL` (for example `https://biz-1234.mosyle.com`) is the MDM check-in host. It does not open the admin console. As of 3.7.1, Business enrollments (`biz-*` or `*business.mosyle*`) link to `https://mybusiness.mosyle.com`. Other Mosyle enrollments link to `https://my.mosyle.com`.

Set `MosyleConsoleURL` when that mapping is wrong for your tenant. The same host is used for Slack, Teams, and Google Chat.

```xml
<key>MosyleConsoleURL</key>
<string>https://mybusiness.mosyle.com</string>
```

```shell
sudo appautopatch --mosyle-console-url="https://mybusiness.mosyle.com"
```

## Example

Send every completed run to Slack and Google Chat, and send Teams only if you also set that URL:

```xml
<key>WebhookFeature</key>
<string>ALL</string>
<key>WebhookURLSlack</key>
<string>https://hooks.slack.com/services/...</string>
<key>WebhookURLGoogleChat</key>
<string>https://chat.googleapis.com/v1/spaces/SPACE/messages?key=KEY&amp;token=TOKEN</string>
```
