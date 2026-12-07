![Render Power Manager](splash.svg)

# Render Power Manager 1.0.0

Inspired by [Hangover, the Cinema 4D Render Notification Plugin](https://escruz.myportfolio.com/hangover-cinema-4d-notification-plugin), which stopped receiving updates. Render Power Manager brings back automatic sleep and shutdown after rendering. Email notifications are outside its scope.

## Install

Download the Windows x64 ZIP from Releases. Close Cinema 4D, extract **Render Power Manager.xdl64** into its user plugins folder, and restart. Replace older copies of Render Power Manager before launching.

## Show or hide the tab

The **Render Power Manager** entry at the bottom of Cinema 4D's **Render** menu is a toggle. Click it to show or hide the tab beside **Output** in **Render Settings**. **On** means the tab is visible. **Off** means it is hidden.

![Render menu with the Render Power Manager On toggle](render-menu.png)

## Use

1. Open **Render Settings → Render Power Manager → After Render** and choose **Sleep** or **Shut Down**. The mode resets to **Off** when you open a scene, switch active render presets, or re-enable the plugin. Select Sleep or Shut Down before rendering when you want a power action.
2. Start rendering with Cinema 4D’s **Render to Picture Viewer** command (**Shift+R**).
3. The plugin keeps Windows awake during rendering and for the 30-second countdown. Use **Cancel** or set **After Render** to **Off** to cancel the power action. Save all modified scenes before the countdown ends.

![Render Power Manager tab beside Output, with the After Render options visible](render-settings.png)

Manual render cancellation also cancels the power action.

### Optional: unattended rendering

Cinema 4D’s standard command can wait for you to dismiss a file-write warning. For unattended renders, you can instead open Commander (**Shift+C**) and run **Render to Picture Viewer (Render Power Manager)**. With **Sleep** or **Shut Down** selected, this command checks the output folder and saves a recovery copy of the render scene if it has unsaved changes. Tested frame-write errors are logged and the countdown proceeds without a click. With **Off**, this command uses the standard Picture Viewer launch.

## Compatibility

Developed on Cinema 4D 2027.1.0 for Windows x64. Standard, Physical and Redshift were checked during development. Arnold and newer Cinema 4D builds have yet to be verified. Render Queue power actions are outside this release.

The diagnostic log is **direct-render.log**. Recovery copies are stored in **Recovery** beside the plugin. Windows can pause shutdown to let you close applications with unsaved work.


