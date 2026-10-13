# What's New in App Auto-Patch 3.7.4

Changes in 3.7.5 are on [What's New in 3.7.5](What's-New-in-3.7.5).

This page summarizes the user-facing changes in **3.7.4**. For the full history, see the repository [CHANGELOG](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/3.7.4/CHANGELOG.md). Earlier releases are on [What's New in 3.7.3](What's-New-in-3.7.3).

There are no new settings.

## Install dialog while an app is closing

When an update needs an open app to quit, the install list row shows **Closing...** as soon as that app is found. Earlier builds left the row on **Downloading...** for the whole quit, including a staged installer that had already finished copying.

`tell app to quit` does not return while a save dialog is open. The status changes before that call, so the row does not stay on the download progress while the user is saving.

After the app is told to quit, the wait checks once a second and continues as soon as the app has closed. It still waits up to 30 seconds so a save dialog can be answered.

This applies to `quit`, `quit_kill`, `prompt_user`, `prompt_user_then_kill`, `prompt_user_loop`, and `tell_user` / `tell_user_then_kill`. `kill` still closes the app without that wait.

App Auto-Patch applies this by rewriting the local `Installomator.sh` when Installomator is installed or refreshed.

See [Update Staging](Workflows#update-staging-version-36) and [Blocking Process Action](Installomator-Integration#blocking-process-action).
