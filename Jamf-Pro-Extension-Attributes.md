# Jamf Pro Extension Attributes

Extension Attributes for App Auto-Patch are available under [`Resources/Jamf-EA`](https://github.com/App-Auto-Patch/App-Auto-Patch/tree/main/Resources/Jamf-EA).

## AAP-LatestPatches

Reports recent AAP patch receipts for Jamf inventory.

The 3.6.3/3.7.0 version was hardened to avoid stalling `jamf recon`:

- It no longer uses a NUL-delimited `read` with process substitution.
- It always emits a `<result>` block, including when no receipts exist.
- It discovers receipt files through a temporary listing that is cleaned up before exit.

Administrators using an older copy of this Extension Attribute should replace it with the current repository version.