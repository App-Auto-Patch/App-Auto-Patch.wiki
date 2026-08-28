# Deployment Methods

App Auto-Patch can be deployed one of two ways: as a **pre-built, signed & notarized `.pkg` installer**, or as the **raw `.zsh` script**. Both methods result in the exact same installed copy of App Auto-Patch running from `/Library/Management/AppAutoPatch` - the only difference is how that first copy gets onto the Mac.

| | PKG Deployment | Script Deployment |
|---|---|---|
| Best for | Most deployments | Advanced/custom deployments |
| Requires script customization? | No | Yes, if needed |
| Signed & Notarized | Yes | N/A (raw script, not a signed binary) |
| MDM payload type | Package | Script |
| Works with Intune/Mosyle out of the box | Yes | No - see [Intune, Mosyle, & other MDMs](Deployment‐Intune‐Mosyle‐Etc) |

## Option 1: PKG Deployment

Starting with version 3.6.0, every [GitHub Release](https://github.com/App-Auto-Patch/App-Auto-Patch/releases) includes a ready-to-deploy `AppAutoPatch-X.X.X.pkg` installer as a release asset, built, code-signed, notarized, and stapled automatically by App Auto-Patch's CI pipeline.

Package improvements after 3.6.0:

- **3.6.1:** The distribution declares both Intel and Apple silicon host architectures, so Apple silicon Macs are no longer incorrectly prompted to install Rosetta.
- **3.6.2:** The package exposes the real short version and full build version instead of `0`, allowing Intune and other MDM systems to compare and replace releases correctly. The package identifier is unchanged, so existing detection rules continue to match.

This is the recommended option **as long as you don't need to make any customizations directly to the script or its default values**.

### How it works
The `.pkg` is a lightweight installer that doesn't put any files in place itself. Instead, its postinstall script stages the unmodified App-Auto-Patch-via-Dialog.zsh script to a temporary location and runs it. From there, App Auto-Patch's own built-in self-install logic takes over exactly as it always has - installing itself to `/Library/Management/AppAutoPatch`, registering its LaunchDaemon, and (depending on your managed configuration) kicking off the first discovery/patching workflow.

### Steps
1. Download the latest `AppAutoPatch-X.X.X.pkg` from the [Releases page](https://github.com/App-Auto-Patch/App-Auto-Patch/releases).
2. Deploy it with your MDM as a standard **Package** payload (or install manually with `sudo installer -pkg AppAutoPatch-X.X.X.pkg -target /`).
3. Configure App Auto-Patch via a [managed configuration profile](Configure-Settings) - the same profile keys and command-line triggers apply regardless of which deployment method you use.

### Limitations
Because the pkg always stages the unmodified script from this repo, this option is **not** suitable if you need to:
- Modify the script's hard-coded defaults (e.g. `appAutoPatchFolder`)
- Run a locally-patched or forked copy of the script

If you need any of the above, use Script Deployment instead.

## Option 2: Script Deployment

This is the original deployment method: download the `App-Auto-Patch-via-Dialog.zsh` script directly and deploy/run it with your MDM (or manually). This method is best suited for **advanced deployments** where you need to make customizations to the script itself or its default values, since you're working directly with an editable copy of the script rather than a packaged installer.

### How it works
The script contains built-in self-install logic: any time it's run from outside its canonical install folder (`/Library/Management/AppAutoPatch`), it automatically copies itself there, registers its LaunchDaemon, and relaunches itself from that location. This means you only need to deploy/run the script once per Mac - after that, App Auto-Patch runs itself via its LaunchDaemon going forward.

### Steps
1. Download the latest `App-Auto-Patch-via-Dialog.zsh` from the [repo](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/App-Auto-Patch-via-Dialog.zsh):
   ```shell
   curl -o ~/Downloads/App-Auto-Patch-via-Dialog.zsh https://raw.githubusercontent.com/App-Auto-Patch/App-Auto-Patch/main/App-Auto-Patch-via-Dialog.zsh
   ```
2. (Optional, advanced) Edit the script to change any hard-coded defaults you need to customize.
3. Deploy/run the script with your MDM (as a **Script** payload) or manually:
   ```shell
   sudo chmod a+x ~/Downloads/App-Auto-Patch-via-Dialog.zsh
   sudo ~/Downloads/App-Auto-Patch-via-Dialog.zsh
   ```
4. Configure App Auto-Patch via a [managed configuration profile](Configure-Settings) - the same profile keys and command-line triggers apply regardless of which deployment method you use.

### A note on Intune, Mosyle, and other MDMs
Some MDMs (notably Intune and Mosyle) run scripts in a way that prevents App Auto-Patch's self-install logic from detecting its own location correctly, which causes the self-install to fail. If you're using one of these MDMs and want to use Script Deployment rather than the pkg, see [Deploying App Auto-Patch via Intune, Mosyle or other MDMs](Deployment‐Intune‐Mosyle‐Etc) for workarounds. The [PKG Deployment](#option-1-pkg-deployment) option above avoids this issue entirely, since it uses a standard package install rather than a raw script execution.

## Which one should I use?

* **Use PKG Deployment** if you're deploying App Auto-Patch as-is and configuring it entirely through a managed configuration profile or CLI triggers - this covers the vast majority of deployments.
* **Use Script Deployment** if you need to modify the script itself (e.g. change hard-coded defaults, run a custom fork), or if you have an existing script-based deployment workflow you'd like to keep using.
