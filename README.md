# Render Power Manager 1.1.0

![Render Power Manager cover](resources/render-power-manager-cover.png)

Inspired by [Hangover](https://990adjustments.com/hangover), Erwin Santacruz’s Cinema 4D render notification plugin, which has not received updates for modern Cinema 4D versions. Render Power Manager deliberately focuses on its core idea: saving energy by putting the computer to sleep or shutting it down after rendering.

## Features

- Automatic Sleep or Shut Down after rendering in Picture Viewer or after the entire Render Queue.
- Keeps Windows awake while an armed render is in progress.
- Native Windows dialogs for the during-render notice and the 30-second countdown.
- Cancel the scheduled power action without stopping the render.
- Reliable detection of very short Render Queue jobs, including repeated runs.
- Windows notifications with the plugin icon for completed, failed or manually stopped renders with a power action selected.
- A small, bounded log for diagnostics, stored next to the plugin.

## Installation

1. Download the Windows x64 ZIP from [Releases](https://github.com/VitalSkib/Render-Power-Manager-for-Cinema-4D/releases/latest).
2. Close Cinema 4D and extract `Render Power Manager.xdl64` into a `Render Power Manager` folder in your Cinema 4D user plugins directory. Replace any older version.
3. Start Cinema 4D.

## Usage

![Render Power Manager in the Render menu and Render Settings](resources/render-power-manager.png)

1. The **Render Power Manager On/Off** entry in the **Render** menu toggles the visibility of the settings tab. On means it is visible; Off means it is hidden.
2. In **Render Settings** (`Ctrl+B`), select **Output**, then open the **Render Power Manager** tab.
3. Choose **Sleep** or **Shut Down** under **After Render**, or choose **Off** to leave the computer running.
4. Save your open scenes and start **Render to Picture Viewer** (`Shift+R`) as usual.

While an armed render is running, the notice offers **OK** to hide it or **Cancel** to cancel the power action while rendering continues. The notice also hides automatically after a short time.

The plugin keeps Windows awake during rendering. When the render ends, a notification and a 30-second countdown appear. You can cancel the power action in the countdown or switch **After Render** to **Off**. Manually stopping the render cancels the scheduled action. After Render starts at Off when the plugin initializes the active render preset.

The notice and countdown use native Windows TaskDialog. Dialog Modernizer can give them a modern appearance when installed; it is optional.

## Render Queue

Select **Sleep** or **Shut Down** in the active scene's After Render setting before starting the native Render Queue. One action applies to the entire queue, including projects with different render engines. Rendering continues through failed jobs where Cinema 4D permits it. The countdown starts after all active jobs reach a completed or failed status. Stopping the queue or leaving unfinished jobs cancels the action.

## Render errors

Common English-language Cinema 4D output-path and file-write warnings are handled automatically. The plugin records the error, releases its Windows wake request and starts the countdown once rendering has ended. If a different warning prevents Cinema 4D from reporting completion, the scheduled action may not run. Unsaved scenes can block a power action, and Windows may also ask you to close other applications before shutdown.

## Compatibility

- Cinema 4D 2027.1.0 or later, Windows 11 x64. Tested on Cinema 4D 2027.1.1.
- Standard, Physical, Redshift and Arnold checked during development.
- Supports local Picture Viewer renders and the native Render Queue. macOS and Team Render have not been tested.

## Changes in 1.1.0

- Replaced both custom Cinema 4D dialogs with native Windows TaskDialog.
- Preserved OK, Cancel, the notice timeout and the 30-second countdown.
- Fixed missed completion of very short Render Queue jobs, including reruns of an already completed job.
- Disabling a completed queue entry without rendering does not start a countdown.

The dialog and short-queue changes were checked in Cinema 4D 2027.1.1 using a SAFE build with real power actions disabled. The normal release was compiled from the same plugin source; actual shutdown and sleep were not executed during this update.

## License

Freeware. Free for personal and commercial use. The source code is closed and all other rights are reserved. The plugin is provided as is, without warranty.