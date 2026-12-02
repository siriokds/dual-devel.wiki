**English** · [Italiano](https://github.com/siriokds/dual-devel/wiki/Copiare-file)

## Copy to the other panel

Say you want to copy a batch of photos to a USB drive. Open the originals in one panel and the drive’s `Foto` folder in the other.

1. In the source panel, select the photos. Press **Space** to toggle the selection on the current row and move down, or **⌘-click** to toggle a photo with the mouse.
2. Press **F5** or choose **File ▸ Copy…**. The **Copy** dialog shows the number of items when you select several and fills in the folder from the other panel. Check the destination before you continue.
3. Click **OK** to start the copy.

## When a file already exists

If the destination already contains a file with the same name, Dual shows its path and asks what to do.

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/copy-overwrite-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/copy-overwrite-dark.png" alt="Confirm File Overwrite dialog for IMG_0001.jpg on the USB drive, with a checkbox to apply the answer to the remaining conflicts" width="85%">
</picture>
</p>

- **Keep Both** keeps the existing file and saves the incoming copy under a different name.
- **No** skips this file. **Yes** replaces the file at the destination.
- **Cancel** stops the copy operation.

Check **Do the same for all the next ones** before answering. **Choose once, and Dual applies your answer to the remaining conflicts of the same type during that copy.**

Say you’re copying 20 photos and five already exist in `Foto`. Choose **Keep Both** with the box checked. Dual keeps both versions of all five photos and copies the other fifteen as usual.
