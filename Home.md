<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/banner.png" alt="Dual: just another file manager. Two panels, the keyboard first, at home on the Mac." width="100%">
</p>

<p align="center">
  <a href="https://github.com/siriokds/dual-devel/wiki/What's-New"><b>What's New</b></a> &nbsp;·&nbsp;
  <a href="#what-dual-does"><b>What Dual does</b></a> &nbsp;·&nbsp;
  <a href="#the-keys"><b>The keys</b></a> &nbsp;·&nbsp;
  <a href="#at-home-on-the-mac"><b>At home on the Mac</b></a>
</p>

<p align="center"><sub>Mac with Apple silicon &nbsp;·&nbsp; macOS 26 or later &nbsp;·&nbsp; latest version: <a href="https://github.com/siriokds/dual-devel/wiki/What's-New#2100--december-1-2026">2.10.0</a></sub></p>

<br>

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/panels-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/panels-dark.png" alt="Dual's window: two panels side by side, each with its folder" width="100%">
</picture>
<br><sub>Two panels side by side: what you do goes from one to the other &nbsp;·&nbsp; the pictures follow your GitHub theme</sub>
</p>

## What Dual does

Dual is a file manager with **two panels side by side**. You choose files in one panel and copy,
move or compare them with the other, and nearly everything has its key.

<table>
<tr><td width="170"><b>Two panels</b></td><td>Copy (<code>F5</code>) and Move (<code>F6</code>) go from the panel you are in to the other one. Each panel has its own tabs, and Back and Forward through the folders it has visited</td></tr>
<tr><td width="170"><b>View and edit</b></td><td><code>F3</code> shows a file in Dual's own viewers: text with code colours, hex, JSON and XML, images, Markdown, PDF. <code>F4</code> opens it in the editor you chose</td></tr>
<tr><td width="170"><b>Servers and cloud</b></td><td>FTP, FTPS and SFTP servers, Dropbox and iCloud Drive open in a panel like any other folder</td></tr>
<tr><td width="170"><b>Archives</b></td><td>A ZIP opens like a folder: look inside, extract, add files. 7z, RAR and others open to read</td></tr>
<tr><td width="170"><b>Find Files</b></td><td>By name, also with regular expressions, and by content, text or bytes. Spotlight mode asks the Mac's index and answers in a fraction of a second</td></tr>
<tr><td width="170"><b>Compare</b></td><td>Compare Directories, Compare Directories in Detail (the two trees side by side, differences in colour), Compare Files</td></tr>
<tr><td width="170"><b>Tools</b></td><td>Multi-Rename, Split File and Merge Files, Change Attributes, Change Case, Calculate Occupied Space</td></tr>
<tr><td width="170"><b>Music</b></td><td>An audio player of its own, extended by plug-ins</td></tr>
</table>

<table>
<tr>
<td width="50%" align="center" valign="top"><picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/compare-in-detail-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/compare-in-detail-dark.png" alt="Compare Directories in Detail: two trees side by side, differences in colour" width="100%">
</picture><br><sub><b>Compare Directories in Detail</b> — changed, removed, added, row by row</sub></td>
<td width="50%" align="center" valign="top"><picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/find-files-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/find-files-dark.png" alt="The Find Files window with five results" width="100%">
</picture><br><sub><b>Find Files</b> — a window of its own, <code>⌘F</code></sub></td>
</tr>
</table>

<br>

---

## The keys

The function keys do the everyday work, as in the two-panel file managers Dual comes from.

<div align="center">
<table>
<tr>
<td align="center" width="12%"><code>F1</code><br><sub>Keyboard Shortcuts</sub></td>
<td align="center" width="12%"><code>F2</code><br><sub>Rename</sub></td>
<td align="center" width="12%"><code>F3</code><br><sub>View</sub></td>
<td align="center" width="12%"><code>F4</code><br><sub>Edit</sub></td>
<td align="center" width="12%"><code>F5</code><br><sub>Copy</sub></td>
<td align="center" width="12%"><code>F6</code><br><sub>Move</sub></td>
<td align="center" width="12%"><code>F7</code><br><sub>Create Directory</sub></td>
<td align="center" width="12%"><code>F8</code><br><sub>Delete</sub></td>
</tr>
</table>
</div>

The menus carry the Finder's keys too: <code>⌘F</code> Find Files, <code>⇧⌘G</code> Change
Directory…, <code>⌘⌫</code> Delete. <code>F1</code> lists every key, and every command is also in
the menu bar: File, Edit, View, Go, Tools, Window, Help.

<br>

---

## At home on the Mac

<div align="center">
<table>
<tr>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/dock-working.png" alt="Dual's Dock icon with a blue progress bar" width="112"><br><sub><b>Working</b></sub></td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/dock-waiting.png" alt="Dual's Dock icon with an orange progress bar" width="112"><br><sub><b>Waiting for an answer</b></sub></td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/dock-errors.png" alt="Dual's Dock icon with a red progress bar" width="112"><br><sub><b>Errors</b></sub></td>
</tr>
</table>
</div>

<table>
<tr><td width="170"><b>The Dock</b></td><td>While Dual copies, moves or deletes, its icon shows how far it is. A right click on the icon lists the open windows and the latest folders</td></tr>
<tr><td width="170"><b>Notifications</b></td><td>If you are in another app, Dual tells you when a job has finished, when it finished with errors or when it waits for your answer. You choose which ones in Settings ▸ Notifications</td></tr>
<tr><td width="170"><b>The Finder</b></td><td>While Dual copies a folder, the Finder shows the progress on the destination folder. The menus use the Finder's keys</td></tr>
<tr><td width="170"><b>Share…</b></td><td>AirDrop, Mail, Messages and the other apps, from the right-click menu and from the File menu, even for a file inside an archive or on a server</td></tr>
<tr><td width="170"><b>Spotlight</b></td><td>Find Files can search the Mac's index: names, and the text inside documents and images</td></tr>
<tr><td width="170"><b>Light and dark</b></td><td>Colour themes for both, and a window bar like Safari's tabs for the windows you have open</td></tr>
</table>

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/window-bar-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/window-bar-dark.png" alt="The window bar: one pill per open window, the one in front highlighted, Close all on the right" width="100%">
</picture>
<br><sub>The window bar, at the bottom of the panels: one pill per open window</sub>
</p>

<br>

---

<p align="center"><a href="https://github.com/siriokds/dual-devel/wiki/What's-New"><b>What's New</b></a> &nbsp;—&nbsp; the release notes, newest first, with the pictures of the latest version</p>
