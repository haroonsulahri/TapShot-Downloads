# TapShot for Mac

[**Download TapShot 1.2.3 for macOS**](https://github.com/haroonsulahri/TapShot-Downloads/releases/download/v1.2.3/TapShot-1.2.3.zip)

Capture a screenshot with a trackpad tap. Draw, highlight, crop or add text, then switch apps and paste. TapShot copies each finished edit and keeps the editor open.

Requires macOS 13 or later and a supported trackpad. The ZIP includes a universal app for Apple Silicon and Intel Macs.

## Gestures

| Tap | Action |
|---|---|
| **3 fingers at the bottom edge** | Drag over the area to copy it and show a small preview |
| **⇧ Shift + 3 fingers at the bottom edge** | Copy and open the editor immediately |
| **⌥ Option + 3 fingers at the bottom edge** | Screenshot → clipboard **and** saved to Downloads |
| **3 fingers near the top edge** | Paste with ⌘V. Select text first to replace it in an editable field. |
| **4 fingers**, tap or slide down (towards you) | Copy (⌘C) |
| **5 fingers** | Copy the text in a screen area you select (OCR) |

The bottom edge is the part of the trackpad nearest you. Finger counts can be changed in the menu
(**Fingers**); turn off **Fingers ▸ Screenshot ▸ Only at Bottom of Trackpad** to give the screenshot
its own finger count. No BetterTouchTool, no subscription.

## Install

### Download

1. Download the **TapShot** ZIP from [Releases](https://github.com/haroonsulahri/TapShot-Downloads/releases/latest) and unzip it.
2. Quit any running copy of TapShot. Move **TapShot.app** to **Applications** and open it.
3. This build is self-signed and has not been notarized by Apple. If macOS blocks it, review
   [Apple’s guidance](https://support.apple.com/en-us/102445) before deciding whether to open it.

### Updates

Install 1.2.0 or newer manually once. After that, TapShot checks the public GitHub
release feed daily. Use **Check for Updates…** in the menu bar to check now. Save any
open screenshot edits before choosing to install and relaunch. Turn off **Automatically
Check for Updates** to check only on demand. Update checks contact GitHub and do not
send screenshots or clipboard contents.

Starting with 1.2.2, scheduled updates show a small banner in the top-right corner even
when the menu bar icon is hidden. Choose **View Update** to open the installer or
**Remind in 1 Hour** to snooze the banner. The reminder does not change your icon setting.

## Permissions

System Settings → Privacy & Security:

| Permission | Needed for |
|---|---|
| **Screen & System Audio Recording** | Screenshots, copying text from the screen |
| **Accessibility** | Paste and copy (sends ⌘V / ⌘C), three-finger-drag handling |
| **Files and Folders → Downloads** | Only when saving screenshots (asked once) |

If a gesture does nothing, open the TapShot menu: missing permissions show an **Allow…** item.

## Draw on a screenshot

TapShot copies the screenshot immediately. Click the small bottom-right preview to edit
or click × to dismiss it. The preview disappears after six seconds of inactivity.
Use the arrows to browse recent captures before the preview closes. The latest copy stays
on the clipboard and any editor you opened stays open.

Hold Shift during the tap to open the editor directly. Turn on **Edit After Capture** for
this behavior on every shot. With both **Show Messages** and **Edit After Capture** off,
a normal tap copies without a preview. Each completed edit updates the clipboard.
Switch apps and paste with ⌘V at any time. The editor stays open while you work.

Choose **Pen**, **Highlighter**, **Arrow**, **Rectangle** or **Circle**, then pick a colour and width.
Drag an arrow from its tail to the target. Drag between opposite corners for a rectangle or oval.
Hold Shift while dragging to make a square or a perfect circle.

Choose **Text (Aa)** and click where the label should start. Type in the field below the
toolbar and adjust the colour and font size (8–96 pt). Press Return to place the label.
Click a label with Text to edit it again. Use a separate label for each line.

Choose **Select and move** (the four-way arrow at the left of the toolbar), then drag a label,
arrow, rectangle or oval to reposition it. Click an object to select it and change its colour.
Drag either end of an arrow to change its length or direction. Drag a corner to resize a rectangle,
oval or text label. Hold Shift to make a square or circle. For text you can also choose a font size.
Click empty space to deselect. Each change can be undone. Handles stay out of the exported image.

Drag **Eraser** over a mark to remove the whole stroke or label. Drag **Crop** around the area to keep. Use ⌘Z to undo or ⇧⌘Z to redo.

**Copy** (⌘C) copies the current image again. **Save & Copy** (⌘S) saves a new PNG
in Downloads. Neither button closes the editor. Option or Always Save saves the original
capture. Use ⌘S to keep a file with your edits. Close the window with ⌘W when finished.
The clipboard holds only the latest copy. Closing the window ends the editing session.

## Tips

- With **Show Messages** enabled, a copy gesture shows **Copying…** immediately, followed by **Copied** or **Nothing to copy**.
- If the top-edge paste tap clears a selection, TapShot tries to restore it in the same editable field before sending ⌘V. If the original selection can no longer be confirmed, select the text again and retry. Apps that do not expose a selection through Accessibility use normal ⌘V behavior.

- Choose **Hide Menu Bar Icon…** → **Hide Icon** to keep using gestures with the icon hidden.
  TapShot remembers this choice across launches. To restore the icon, open **TapShot** from
  Spotlight or Finder while it's running. If TapShot was closed, open it twice.
- A tap is a quick touch and lift, without sliding.
- A 3-finger tap in the middle of the trackpad does nothing, so stray taps never paste. To paste from
  anywhere above the screenshot zone, turn off **Fingers ▸ Paste ▸ Only at Top of Trackpad**.
- macOS uses the same 4-finger slide down for App Exposé. Turn that off in System Settings → Trackpad →
  More Gestures → App Exposé, or both happen.
- To copy with taps only, turn off **Fingers ▸ Copy ▸ Also Slide Down**. If stray taps copy, turn on
  **Double Tap** there.
- Copy sends ⌘C; if the app ignores it, TapShot presses the app's Edit ▸ Copy, then reads the selected
  text directly. *Nothing to copy* means no selection was found.
- If 3-finger taps open a Look Up popup, turn off *Look up & data detectors → Tap with three fingers*
  (System Settings → Trackpad → Point & Click).
