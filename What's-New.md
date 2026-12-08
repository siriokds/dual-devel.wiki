<p align="center"><b>Release notes, newest first.</b></p>

<p align="center"><sub><a href="#2110--december-8-2026">2.11.0</a> &nbsp;·&nbsp; <a href="#2102--december-2-2026">2.10.2</a> &nbsp;·&nbsp; <a href="#2101--december-2-2026">2.10.1</a> &nbsp;·&nbsp; <a href="#2100--december-2-2026">2.10.0</a> &nbsp;·&nbsp; <a href="#290--november-28-2026">2.9.0</a> &nbsp;·&nbsp; <a href="#283--november-25-2026">2.8.3</a> &nbsp;·&nbsp; <a href="#282--november-24-2026">2.8.2</a> &nbsp;·&nbsp; <a href="#281--november-23-2026">2.8.1</a> &nbsp;·&nbsp; <a href="#280--november-22-2026">2.8.0</a> &nbsp;·&nbsp; <a href="#270--november-20-2026">2.7.0</a> &nbsp;·&nbsp; <a href="#262--november-18-2026">2.6.2</a> &nbsp;·&nbsp; <a href="#261--november-16-2026">2.6.1</a> &nbsp;·&nbsp; <a href="#260--november-15-2026">2.6.0</a> &nbsp;·&nbsp; <a href="#250--november-12-2026">2.5.0</a> &nbsp;·&nbsp; <a href="#241--october-30-2026">2.4.1</a> &nbsp;·&nbsp; <a href="#240--october-30-2026">2.4.0</a> &nbsp;·&nbsp; <a href="#235--october-27-2026">2.3.5</a> &nbsp;·&nbsp; <a href="#230--october-25-2026">2.3.0</a> &nbsp;·&nbsp; <a href="#220--october-25-2026">2.2.0</a> &nbsp;·&nbsp; <a href="#210--october-23-2026">2.1.0</a> &nbsp;·&nbsp; <a href="#200--october-19-2026">2.0.0</a></sub></p>

---

## 2.11.0 — December 8, 2026

### 🎵 Dual now plays with Dual Player!

The audio part has been split out of Dual and
[moved into Dual Player](https://github.com/siriokds/dual-devel/wiki/Connect-an-RC-player),
a separate app: F3 on a music file plays it there.

Dual Player plays audio files (WAV, AIFF, MP3, FLAC, M4A), tracker modules (MOD, XM, IT, S3M),
the music of the Amiga, AdLib (with sixteen more formats: Digital-FM, Surprise! Adlib Tracker,
XMS-Tracker and others), Commodore 64 and Atari ST, that of consoles (NES, SNES, Mega Drive, Game
Boy and others) and MIDI.

Dual no longer loads, checks or updates audio plugins: in Settings audio is a single group, Audio,
with the External RC player and the VST plug-ins.

### More new in Dual

1. **🌐 Network Disks… (Go, ⌘K):** connects and disconnects network shares without going through
   the Finder, with the same list of favourite servers as the Mac.
2. **⏏️ Eject on network disks too**, in the disks menu. The disks icon turns green with a network
   disk mounted as well.
3. **📦 Archives: more of them open, and Compress makes more of them**
   - **Before:** a lone `.gz`, `.bz2` or `.xz` did not open, and `.jar`, `.ipa`, `.tbz`, `.txz` and
     the like opened only with their own app.
   - **Now:** Return enters them, and the lone compressed file is copied out with F5. An archive
     inside an archive opens with its app instead of showing an empty folder.
   - **Limitation:** read only.
   - **Compress** also creates 7z, tar, tar.gz, tar.bz2 and tar.xz, besides ZIP.
4. **⌘Return like F3 (on the Mac):** opens the file in Dual's viewer, without the function keys.
5. **📋 A file's path in Change Directory:** pasting a path that goes down to the file, Dual goes to
   its folder, puts the cursor on the file and opens it like F3. It also works from the path bar
   and from "Paste path from clipboard".
6. **🖼️ Choose the icons of image and music files** (Settings ▸ General ▸ Panels): the viewer ones
   (the photo, the note: as before), always the system ones (the icon of the app that opens the
   file), or the viewer ones only where no app opens that type (instead of the blank sheet).

### Fixes

- Files with accented names inside a 7z or a `.jar` now show up.
- The panel on a detached network disk no longer keeps the old listing.
- **Files dragged from the Finder onto a panel:** Dual copies when the system asks for a copy (⌥,
  or from another disk); before, it always offered to move. And after a copy the Finder no longer
  takes the icon back.

### Good to know

- **The configuration file changes.** The new AdLib extensions are added to the F3 rule only where
  missing, those Dual Player does not play leave the default rules, and the icons of image and music files stay the viewer ones: a choice already made
  stays. The previous Dual reads it but no longer saves it.

---

## 2.10.2 — December 2, 2026

### Fixes

- **🏷️ Folders with a Mac drawing, such as Documents, take the tag's colour too**
  - **Before:** in 2.10.1 a folder such as Documents, coloured in the Finder with a tag, stayed light blue.
  - **Now:** it has the colour of the tag and its drawing, as in the Finder, and updates by itself. A folder
    with its own image keeps it.
  - **Limitation:** Mac only; not on network disks and servers, nor in the tabs.

---

## 2.10.1 — December 2, 2026

A release for the **Finder's tags**.

### Fixes

- **🏷️ Coloured folders and tagged files, as in the Finder**
  - **Before:** a folder coloured in the Finder with a tag was light blue in Dual, and tagged files
    looked like all the others.
  - **Now:** the folder has the colour of its last tag, and the file a dot of that colour at the bottom
    right of its icon, on iCloud too. The symbol and the emoji of "Customize Folder…" show as well. When
    a tag changes in the Finder, the panel updates by itself; a folder with its own image keeps it.
  - **Limitation:** Mac only; not on network disks and servers, nor in the tabs. In a folder with a
    great many tags some rows take their colour a moment later.

---

## 2.10.0 — December 2, 2026

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/panels-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/panels-dark.png" alt="Dual's window: two panels side by side, each with its folder" width="100%">
</picture>
<br><sub>Dual 2.10.0 &nbsp;·&nbsp; the pictures follow your GitHub theme, dark or light</sub>
</p>

A release for **clearer menus**, for **working even without the panels window** and for **Dual
working together with the Mac**: the Dock, notifications, the Finder, Share and Spotlight.
**30 changes.**

<div align="center">
<table>
<tr>
<td width="25%" align="center"><b>30</b><br><sub>changes</sub></td>
<td width="25%" align="center"><b>18</b><br><sub>UI</sub></td>
<td width="25%" align="center"><b>8</b><br><sub>macOS&nbsp;integration</sub></td>
<td width="25%" align="center"><b>4</b><br><sub>UI&nbsp;fixes</sub></td>
</tr>
</table>
</div>

### UI

1. **🗂️ The menu bar reorganised:** File, Edit, View, Go, Tools, Window and Help replace Left,
   Commands, Options and Right.

   <table>
   <tr><td width="90"><b>Before</b></td><td><code>Left</code> &nbsp; <code>Commands</code> &nbsp; <code>Options</code> &nbsp; <code>Right</code></td></tr>
   <tr><td width="90"><b>Now</b></td><td><code>File</code> &nbsp; <code>Edit</code> &nbsp; <code>View</code> &nbsp; <code>Go</code> &nbsp; <code>Tools</code> &nbsp; <code>Window</code> &nbsp; <code>Help</code></td></tr>
   </table>

2. **🍎 The Dual menu (on the Mac):** updates, Permissions…, Temporary Files… and Settings… are there,
   as in the other Mac apps.
3. **⌨️ The Finder's keys in the menus:** ⌘F Find Files, ⇧⌘G Change Directory…, ⌘⌫ Delete.
4. **🏷️ Windows named after their item:** every window has the name of the menu item that opens it.
5. **Save Panels Window and Restore Default Panels Window** are in the Window menu.
6. **🪟 Closing the panels window without quitting**
   - **Before:** closing the panels window quit Dual.
   - **Now:** in Settings ▸ General, with "Closing the panels window quits Dual" turned off, the
     window closes and Dual stays open with its other windows. Window ▸ Panels Window (⌘0) or a click
     on the Dock reopens it where it was: the same tabs, the same folders, the cursor and the chosen
     files.
   - **Limitation:** Mac only; by default closing still quits. With an operation running or a
     question open the window doesn't close.
7. **The window bar like Safari's tabs:** each window with its icon, the one in front highlighted,
   long names shortened in the middle, "Close all" on the right.

   <p align="center">
   <picture>
   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/window-bar-light.png">
   <img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/window-bar-dark.png" alt="The window bar: one pill per open window, the one in front highlighted, Close all on the right" width="100%">
   </picture>
   <br><sub>The window bar, at the bottom of the panels</sub>
   </p>

8. **Windows follow the operations:** if you delete, move or rename an open file, Find Files updates
   its rows, the image viewer moves to the next picture, text, Markdown and PDF change title or
   close, Get Info closes.
9. **🔎 Find Files is a window of its own:** it stays open when you close the panels and ⌘F opens it
   even without them. With "Allow only one Find Files window" turned off (Settings ▸ General), ⌥F7
   opens a new search each time.

   <p align="center">
   <picture>
   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/find-files-light.png">
   <img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/find-files-dark.png" alt="The Find Files window with five results" width="82%">
   </picture>
   <br><sub>Find Files, in its own window</sub>
   </p>

10. **🧰 More commands on the Find Files results:** Get Info, Copy as Pathname, Attributes and Change
    Case.
11. **🔍 Compare Directories in Detail** (Tools): the two folders side by side as a tree, aligned by
    name, with the differences in colour (ochre changed, red gone, green added) and an empty row where
    one side is missing. Focus, Open, F3 and F4 on the chosen row.

    <p align="center">
    <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/compare-in-detail-light.png">
    <img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/compare-in-detail-dark.png" alt="Compare Directories in Detail: two trees side by side, differences in colour, empty rows where one side is missing" width="100%">
    </picture>
    <br><sub>Compare Directories in Detail</sub>
    </p>

12. **📋 Copy Path to Other Panel (⌘.)**
    - **Before:** ⌘. took the panel you are in to the other panel's folder.
    - **Now:** ⌘. takes the other panel to the folder you are in (Go ▸ Copy Path to Other Panel, and
      at the bottom of the drives menu). As Other Panel is still there, in the same menus.
    - **Limitation:** As Other Panel no longer has a key: choose it from the menu.
13. **The panel no longer jumps:** after Paste (and New Folder, Rename, Compress) the panel no longer
    jumps to center the new file: it scrolls only when needed to show it.
14. **Connected servers in green:** in the drives menu a connected server stays in its place, with
    its name in green; while a server is connected the drives icon is green too.
15. **The full path in Split and Multi-Rename,** shortened in the middle, with an icon to copy it.
16. **Short boxes** are as wide as their value.
17. **An ✕ to clear** where an empty box means something (the fallback folder, the folder on the
    server).
18. **"Choose…"** for a path is the same in every window.

### macOS integration

19. **📊 Progress in the Dock:** while Dual copies, moves or deletes, its Dock icon shows a bar that
    fills up: in the system colour while it works, orange when it waits for an answer, red when there
    are errors.

    <div align="center">
    <table>
    <tr>
    <td width="33%" align="center"><img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/dock-working.png" alt="Dual's Dock icon with a blue progress bar" width="112"><br><sub><b>Working</b></sub></td>
    <td width="33%" align="center"><img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/dock-waiting.png" alt="Dual's Dock icon with an orange progress bar" width="112"><br><sub><b>Waiting for an answer</b></sub></td>
    <td width="33%" align="center"><img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/dock-errors.png" alt="Dual's Dock icon with a red progress bar" width="112"><br><sub><b>Errors</b></sub></td>
    </tr>
    </table>
    </div>

20. **🔔 Notifications when a job ends**
    - **Before:** to know whether a copy had finished you had to go back to Dual.
    - **Now:** if you are in another app, a notification tells you when the job has finished, when it
      finished with errors or when it waits for your answer; clicking the notification brings you
      back to Dual.
    - **Limitation:** end-of-job notifications come only for jobs that last more than 10 seconds.
21. **⚙️ Settings ▸ Notifications:** choose which notifications you get and after how many seconds; a
    button opens System Settings, where the Mac allows them.

    <p align="center">
    <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/settings-notifications-light.png">
    <img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/settings-notifications-dark.png" alt="The Notifications page of the settings: three switches and the seconds" width="60%">
    </picture>
    <br><sub>Settings ▸ Notifications</sub>
    </p>

22. **🧭 The Dock icon menu:** right-clicking Dual's icon shows the open windows, the panels window and
    the latest folders; a folder opens the panels there, even with the window closed.
23. **📤 Share…** in the right-click menu and in the File menu: sends files with AirDrop, Mail,
    Messages and the other apps, as in the Finder, even from an archive or a server (Dual downloads
    them first).
24. **📁 Progress in the Finder:** while Dual copies a folder, the Finder shows the progress on the
    destination folder.
25. **🔦 Spotlight mode in Find Files**
    - **Before:** Find Files looked through the folders one by one.
    - **Now:** with "Spotlight mode" on it uses the Mac's index: by name in a fraction of a second,
      and also the text inside documents and images.
    - **Limitation:** it finds only what Spotlight has indexed (not hidden folders, not servers); the
      options Spotlight cannot do are turned off.

    <p align="center">
    <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/find-spotlight-light.png">
    <img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/find-spotlight-dark.png" alt="Find Files with Spotlight mode turned on: the options Spotlight cannot do are greyed out" width="82%">
    </picture>
    <br><sub>Spotlight mode on: what the index cannot do is turned off</sub>
    </p>

26. **☕ No sleep during long jobs**
    - **Before:** during a long copy the Mac could go to sleep and stop it.
    - **Now:** while Dual works (copy, move, extract, delete, compress) it keeps the Mac awake until it
      is done; if the job is long the window says so: "Long job, preventing sleep". Turn it off in
      Settings ▸ File Operations ▸ "Prevent sleep during long operations".
    - **Limitation:** Mac only. Closing the lid, choosing Sleep from the Apple menu or a low battery
      still put it to sleep; the display turns off as usual.

### UI fixes

27. **The Mac's blue ring** is back in the boxes of the windows: you see at once where you are typing.
28. With a viewer or another window in front, the panel items are greyed out and keys like F8 no
    longer act on the files of the panel underneath.
29. There is a single Window menu (before, there was also an English "Window") and it lists the open
    windows.
30. In the dark theme the selected row of a list stays readable when the list does not have the focus
    (before, black text on dark grey, for example in Find Files with a menu open).

### Good to know

- The configuration file moves to version 30 (closing the panels window, the Find Files window,
  notifications, sleep); your choices stay. An earlier version of Dual still reads it, but no longer
  saves it.
- The settings file (`settings.json`) moves to version 3, for Spotlight mode. If you go back to an
  earlier version of Dual, the changes you make to the settings are not saved.

---

## 2.9.0 — November 28, 2026

A release for **moving around like in the Finder** and for **keeping temporary data in order**.

### New

- **⬅️ Back and Forward with the mouse side buttons:** they go back and forward in the panel under
  the pointer. The menus have Back and Forward (⌘[ and ⌘]), enabled only when there is somewhere to
  go.
- **⌨️ The Finder's keys:** ⇧⌘G opens Go to Folder, ⇧⌘H goes to the Home folder, ⌥⌘C copies the
  path of the chosen items. Also ⇧⌘T opens Terminal in the panel's folder, ⇧⌘C copies the folder's
  path and ⇧⌘V takes the panel to a copied path.
- **🧹 Temporary data under control**
  - **Before:** opening files from archives and servers left temporary copies that grew as long as
    Dual stayed open.
  - **Now:** the copies live in a space with a limit (1 GB) and always leave a margin free on the
    disk; when room is needed, the ones you haven't used for the longest go first. From **Dual ▸ Free
    Disk Space Used by Dual…** you see how much they take, which they are and what happened, and you
    delete them yourself.
  - **Limitation:** a file larger than the available space doesn't open: Dual says so and suggests
    copying it to the disk first.
- **🌐 Files downloaded from the Internet**
  - **Before:** you couldn't see which files the Mac would stop when opening them.
  - **Now:** an orange @ after the permissions marks them; with the right click, "Unblock" removes
    the block, after a question that explains what it means.
  - **Limitation:** Mac only.
- **💻 The terminal you prefer:** in Settings ▸ General you choose which terminal opens folders.

### Improvements

- The menus have icons, like the Mac's.
- Confirmation questions have a new look, the same for all of them, with the icon on the left.
- Cancel and Close are always at the bottom right, in every window.
- Extract to the other panel works also when the other panel is inside an archive or on a server.
- About and the operation windows drag without stutter.
- Folders open faster, especially large ones.
- The attributes column is tidier.
- The drives menu is clearer: "Macintosh HD" and "Home".
- The Go to Folder box widens to show the whole path.
- Deleting several non-empty folders takes one question: with "Do the same for all the next ones",
  as in copying, the others don't ask again.
- On a disk without a Trash, Enter no longer deletes for good: Cancel is the default. The same for
  overwriting without a protected copy (nearly full disk), which now asks once with "Do the same
  for all the next ones".
- A file too large inside an archive or on a server no longer opens after a long wait: Dual says
  right away how large it is.

### Good to know

- If you go back to an earlier version of Dual, the changes you make to the settings are not saved.

---

## 2.8.3 — November 25, 2026

### Fixes

- Copying, moving, deleting, measuring or changing the attributes of **thousands of files** at
  once no longer says "the place is not responding": before, with many files the operation didn't
  start.
- With many files the copy window shows the percentage and the time left right away, instead of
  "-- %" for almost the whole copy.

---

## 2.8.2 — November 24, 2026

A release for **Mac permissions done right**.

### New

- **🔐 The permissions window**
  - **Before:** if you told macOS "Don't Allow" for Desktop, Documents or Downloads, Dual could no
    longer open them and only said "operation not permitted": macOS never asked again.
  - **Now:** at first launch a window explains what they are for and asks, with a switch per folder
    and **Allow All**; from **Dual ▸ Permissions…** you turn them on and off any time (turning a denied
    one back on brings macOS's question back). A permission denied in the panel says why and leads
    there.
  - **Limitation:** Mac only; external and network drives and Full Disk Access are changed in System
    Settings (the error window leads there).

### Fixes

- Opening a protected folder never allowed before, macOS's question now comes before the read: no
  more "not responding" while you read it.
- Dual's icon without the white corners.

---

## 2.8.1 — November 23, 2026

A release for **browsing a folder on a server or inside an archive as if it were on the Mac**.

### New

- **🖼️ ← → walk the real folder, also on a server or inside an archive**
  - **Before:** F3 on a picture or a song on a server (FTP, SFTP, Dropbox) or inside a ZIP opened
    only that file: the title said "(1/1)" and ← → did not move.
  - **Now:** the image viewer and the audio player walk **the real folder**: the title shows the
    right place (for example "photo5.jpg (5/12)"), ← → move at once and say "Downloading…", the file
    arrives when the arrows stop, and **the next one is already there**, so it feels like a folder
    on the Mac. The copies stay while Dual is open (up to 256 MB, `CopyCacheMB` in settings.json)
    and go away when it closes.
  - **Limitation:** the bar of the "Downloading" window does not move yet on the first file.

### Fixes

- Dual's temporary files are in its own Caches folder, and cleaning up after a crash never holds
  Dual back, not even with a network disk that does not answer.

---

## 2.8.0 — November 22, 2026

A release for working with **iCloud Drive and Dropbox like in the Finder**, and for seeing the
**Info** of a file without leaving Dual.

### New

- **☁️ Files in the cloud, as in the Finder**
  - **Before:** in iCloud Drive and Dropbox folders you could not tell which files were really on
    the Mac. Opening or copying a cloud-only file stopped Dual for a moment without saying
    anything, and the copy failed the first time with "Source changed during the operation".
  - **Now:** cloud-only files have the **cloud mark** at the end of the name column, as in the
    Finder, and so do the folders that contain them. In iCloud Drive you also see when a file is
    **downloading** or **uploading**. Opening (F3, F4, Return) or copying (F5, F6) a cloud-only
    file first shows **"Downloading…"** in the middle of Dual, with Cancel, then opens or copies it,
    the first time. The right-click menu has **Download Now** and **Remove Download** right after
    Open With, as in the Finder. Dual never downloads anything on its own: Info, counts and
    previews leave in the cloud what is there.
  - **Limitation:** the Finder's "Keep Downloaded" is not there: macOS does not offer it to other
    apps. Tried with iCloud Drive and Dropbox; OneDrive uses the same way but is not tried. Mac only.
- **🗂️ iCloud Drive as a root**
  - **Before:** iCloud Drive was a long folder in Library (`~/Library/Mobile Documents/…`).
  - **Now:** the drives menu opens it as **`icloud://<your name>/`**, with the blue "icloud" tag in
    the bar; the path is typed and completed like that in Change Folder too, and Copy Path gives
    the real folder.
- **ℹ️ Dual's Info**
  - **Before:** Option+Return, ⌘I and Get Info opened the Finder's window (which does not open in
    Pro).
  - **Now:** a Dual window opens for a file, a folder or a disk (also by clicking the disk space):
    a folder shows at once the last size saved by the Finder and Dual recounts it slowly; **Dig Deeper…**
    and **Show…** (Dual's viewer on the file).
- **💾 Free space like the Finder:** the bar and the drives menu show free space as the Finder
  does, including what macOS frees on its own when needed.
- **🔖 Servers with a short address:** every entry in Servers and Cloud has an address made from its
  name (for example `ftps://my_site/`), with its tag in the bar; at the top of a server's Activity
  a fixed row says which one you are on.

### Fixes

- Copying an iCloud or Dropbox file that was only in the cloud no longer says "Source changed
  during the operation" the first time.
- Going back with Backspace, the cursor on the previous folder is no longer half hidden under the
  scroll bar: it is fully visible, centred when needed.
- Return on a link to a folder that contains it (in /Volumes "Macintosh HD") goes where it points,
  without a path that grows forever.
- A copy or move whose files are gone no longer creates the destination folder.
- Calculate Occupied Space on a single item says its name; Info writes "1 byte".

### Also in the update of the same evening (build 31277)

- **Network disks:** Rename (F2) on a network disk or an exFAT stick no longer says "(45) Operation
  not supported"; copying to a network disk no longer asks "Network disk without name check";
  copying and moving between two folders of a network disk is no longer refused; Move (F6) inside
  the same share is instant (the server renames, Dual no longer copies and deletes through the Mac),
  symbolic links are copied, and a new ZIP can be created there.
- Move (F6) of a locked file no longer leaves two copies: Dual says why it cannot move it and offers
  **Copy Instead**.
- The Errors window says which job it is about and that it is Dual's ("Copy: errors — Dual"),
  shows the paths as you opened them (`icloud://…`), and is in the window bar.
- With hidden files off, on the Mac the panels also hide what the Finder hides (`~/Library`,
  `/Volumes`…); Settings ▸ Panels ▸ "Hidden are" goes back to the dot only.
- **The configuration file moves to version 27** (what is hidden); your choices stay, and the copy
  from before stays beside them. Dual 2.8.0 build 31253 still reads it, but no longer saves it.

---

## 2.7.0 — November 20, 2026

A release for reading the panels **at a glance**, and for opening **Dropbox without the Dropbox
app**.

### New

- **🌡️ Sizes at a glance: the compact view on by default**
  - **Before:** every size had the same colour, so finding the bigger files meant reading the
    digits one by one; the compact view was off by default and rounded up ("1.0 MB" even for a
    file of 1,048,558 bytes, which is not a megabyte).
  - **Now:** the compact view is **on by default**, also when you update (⌘L, or Left ▸ Compact
    View, goes to the classic view and back). Sizes have **four colours, like a temperature
    scale**: bytes and folders grey, KB blue, MB green, GB red. Below 65,536 bytes you see the exact
    number; above, one decimal, **cut, never rounded up** (1,048,558 bytes is "1023.9 KB"). **Exact
    sizes have a dot in front**: "·8192", "·512 KB", "·1 MB", "·32 MB" (the powers of two from
    8,192 bytes to 32 MB) and the classic floppy disks ("·360 KB", "·720 KB", the Amiga's
    "·880 KB", "·1440 KB", the SF-7000's "·160 KB"). The classic view has the colours and the dot
    too, on the full bytes. The selected row is a touch lighter than the others (darker in light
    themes), so it stands out even with a theme that gives it the same background.
  - **Limit:** the colours and the dot are in the panels; the copy and space-used windows still
    write KiB and MiB. The 65,536-byte threshold and the list of sizes with the dot can only be
    changed by hand, in the `settings.json` file.
- **📅 Short dates, seconds always**
  - **Before:** the compact view wrote the date with a two-digit year and the time without
    seconds.
  - **Now:** the Date says **"Today"**, then day and month in letters (**"3 Nov"**) for a year,
    then "26/03/25"; the column is right-aligned, so the dates all end together. The Time always
    has its seconds and stays a column of its own, sorted on its own.
- **☁️ Dropbox without the Dropbox app**
  - **Before:** Dual showed Dropbox only through the Dropbox app, as one of its folders.
  - **Now:** Commands ▸ **Servers and Cloud…** (was "FTP/SFTP Servers…"): **+** opens "New
    connection" with the tiles SFTP, FTP with TLS, FTP and **Dropbox**, and while you type the name
    you already see how it will look in the list. In a Dropbox entry, **Sign In to Dropbox…** opens
    the Mac's sign-in window: you type your password to Dropbox, not to Dual, and the permission
    stays in the Keychain. **Connect** opens your Dropbox in the panel and you work in it as on a
    server: copy both ways (big files in pieces), rename, delete, make folders, open with F3.
    **Sign Out** withdraws the permission at Dropbox. The drives menu and the sheet show Dropbox's
    official logo.
  - **Limit:** you need **an app key of your own**: Dual carries none, so you never depend on
    someone else's account. It is done once: "**How to Get It…**", on the entry's page, opens the
    step-by-step guide (in English and Italian) to register your app on Dropbox's console; then type
    the key in the "App key" field.
- **Change Case redone:** beside each choice, the example on the file's name, live.
- **🎨 Z80 assembly in colour** in F3 (`.asm`, `.z80`, `.a80`, as sjasmplus writes it), with the
  dual-syntax plugin 1.2. Dual now asks for 1.2: if you have 1.1, the plugins window says it needs
  updating (or, in the Terminal, `brew update && brew upgrade dual-syntax`).

### Fixes

- **On FTP and SFTP servers and on Dropbox:**
  - Change Case said "Nothing changed" and the file could be left with a hidden
    `.dual-rename-…` name.
  - Renaming by changing only the case, on a server that does not tell cases apart, could delete
    the file; on Dropbox it asked to overwrite it.
  - After a new folder, a copy or a rename the cursor stayed where it was: now it goes to the
    result.
  - The right-click menu has Delete, Open With, Paste and New (before, on the empty space,
    everything was off).
- **"Open with the text editor" on servers:** in the Activities the file names show and are
  coloured, and saving from the editor gives the file's name instead of a temporary path.
  Quitting Dual or disconnecting with a server file still open in the editor now warns you:
  before, the changes made afterwards were lost without a word.

### Changes

- **KB of 1024 by default:** sizes are counted by 1024 and called KB, MB and GB, as on Windows
  and on the Amiga. The Finder's count by 1000 is in Settings ▸ Panels ▸ "Sizes and free space".
  If you had already chosen it, choose it again there: in the file it cannot be told from the old
  default.
- **The Appearance page holds only what its example shows**, and the example shows the chosen
  columns (Name, Size, Date, Time). Tabs moved to Panel Bar, scroll bars to Panels, the language
  to General.
- **The configuration file moves to version 26** (KB of 1024) and the servers file to version 2
  (the Dropbox entries); your choices and your servers stay, and the copy from before stays
  beside them. Dual 2.6.2 still reads them, but no longer saves them.

---

## 2.6.2 — November 18, 2026

A release for the eyes: **eleven colour themes** one click away and, if you want them, **more
rows in the panels**.

### New

- **🎨 Colour themes: Dual changes its look with one click**
  - **Before:** to change Dual's colours you touched the 22 colours of the Colors page one by one.
  - **Now:** in Options ▸ Configuration… (⌘,) ▸ **Appearance** there are two menus, **Dark theme**
    and **Light theme**, one per mode: switching mode never touches the theme chosen for the other.
    Nine dark themes: **Dual Dark** (the usual one), **Passenger Dark**, **Passenger Solution**,
    **Passenger · contrasto Dual**, **Grafite**, **Eza SiRioKD**, **Eza SiRioKD Hi Contrast**,
    **Mojito** and **Inchiostro Dark**. Two light ones: **Dual Light** and **Inchiostro Light**,
    with even rows. While you choose, the **Example** on the right of the page shows a piece of a
    panel in the theme's colours at once, before OK. The window's title bar takes the colour of what
    lies right below it, so window and theme match. If you then touch a colour on the Colors page,
    the menu says "Custom". The three Passenger themes come from the colours of the Passenger app
    (MIT licence, credited in About).
  - **Limitation:** the theme colours panels, headers, bars and the drive menu; dialogs, icons,
    the permission letters and the code colours in F3 stay as they were. OK keeps the choice while
    Dual is open: to find it again next time, **Options ▸ Save Configuration** (or "Save
    configuration on exit").
- **📏 More rows in the panels: the space between rows applies at once**
  - **Before:** "Space between rows" was there, but it was read only at start; and since OK does
    not save, changing it never had any effect.
  - **Now:** Appearance ▸ **Rows and scroll bars** ▸ **Space between rows**: at OK the rows of both
    panels change at once, the top row stays on top and the cursor in view. The default is 3; with
    **0**, with the system font, rows go from 22 to 16 points: **more than a third more rows** in
    the same panel.
  - **Limitation:** like the themes, to keep it next time use Options ▸ Save Configuration.
- **The Appearance page redone:** in sections (Colors, Tabs, Fonts, Rows and scroll bars,
  Language) with the labels in a column; Mode (Follow OS, Light, Dark) and Language are buttons in
  view instead of drop-down menus; fonts are chosen from a menu of the installed ones, the system
  font first, with the Style beside it (before, the name was typed by hand); the Italian and English
  texts rewritten.

### Changes

- **"Full row selection" removed** from the settings: the panels never read it, the cursor always
  spans the whole row.
- **The configuration file moves to version 25** (it now holds the theme chosen for each mode);
  your choices stay, and the copy of the previous file stays beside it. Dual 2.6.1 still reads it,
  but no longer saves it.

---

## 2.6.1 — November 16, 2026

### Fixes

- **The drive menu and the recent folders menu open under their button with two screens too.**
  With Dual on a screen other than the main one, they opened on the other screen.

---

## 2.6.0 — November 15, 2026

### New

- **Edit a text file on an FTP or SFTP server with your own text editor**
  - **Before:** F4 on a file of an FTP or SFTP server opened a copy that stayed on the Mac: the changes never went
    back to the server.
  - **Now:** right-click on a server file ▸ **Open with the Text Editor**. Dual downloads it,
    checks from its content that it is text (`.htaccess`, `.conf`, PHP, `Makefile` count, not only
    `.txt`) and opens it in your text editor. **Every time you save, the file goes back to the
    server by itself**, and the upload shows up (⬆) in the Activities of the panel on the server. Saving many times
    never builds a queue: two quick saves make one upload, and saving continuously sends about one
    upload every 3 seconds, always with the last save. If someone else changed the file on the
    server in the meantime, Dual asks: Replace or Don't Send. Disconnecting the server (⏏) stops
    following its files (with a question if one is still being sent). The editor is chosen in
    Configuration ▸ Editor (F4) ▸ "Text editor for server files"; by default the system's app for
    text (TextEdit, unless you changed it).
  - **Limitation:** the item opens one file at a time (not several files selected together, nor a
    folder), but all the files opened this way are followed; F4 on a server works as before; a file
    that isn't text doesn't open this way.
- **FTP and SFTP servers in the drives menu:** in the Cloud section, after the system's cloud
  places, the servers of your address book that aren't connected; choosing one connects to it,
  and once connected it moves to Servers, with its ⏏. Every server shows the icon of its protocol:
  a coloured square with "FTP" (green for SFTP, blue for FTPS, grey for plain FTP), and a small S
  where it sits in the name, top left for SFTP, bottom right for FTPS.
- **Terminal programs in the F3/F4 rules:** the new start mode **Open in Terminal** opens a
  terminal program (like texa or vim) on the file in a Terminal window, which closes by itself when
  the program ends well (after an error it stays open, to read it). **Find…**, next to Choose…,
  looks for a terminal program by name and writes its whole path (`/opt/homebrew/bin/texa`). The
  three start modes are named after what they do: Open the App, Start the Process … without a
  Window, Open in Terminal.

### Changes

- **Two operations no longer write the same file on an FTP or SFTP server at the same time:** the second one
  says "Another operation is writing this file on the server: try again when it has finished",
  doesn't touch the file and can be retried. It also holds between two copies of Dual open on the
  same Mac.
- **F3/F4 when the program isn't there:** Dual says in words which program is missing and where to
  change it, with the title View or Edit; Choose… in the rules lists the apps that open those
  files, with their icons and the default one first.
- **The settings file moves to version 24** (the new text editor entry and the Open in Terminal
  mode are written in it); your choices stay, and a copy of the previous file is kept beside it.
  Dual 2.5.0 can still read it, but no longer saves it.
- **The MCP server page is gone** from Settings, with its Integration group.

### Fixes

- **Copying or moving an app over an older version of it**
  - **Before:** Dual treated an app like any folder: it asked whether to merge it with the one
    already there, then asked file by file; the result was a mixed app (the new files with the
    leftovers of the old one) that no longer started. A move with a skipped file left two broken
    apps, and a copy cancelled halfway left half an app.
  - **Now:** an app, a Pages document, a Photos library are copied and moved as one item, as with
    the Finder. If it is already there, Dual asks "Do you want to overwrite?" as for a file (also
    inside a folder being merged). The new one is prepared hidden beside it and takes the old one's
    place only when all of it has arrived; with a file that can't be read, Skip or Cancel the old
    one stays as it was. When moving, the original goes away only afterwards. Retry failed retries
    the whole app.
  - **Limitation:** to an FTP or SFTP server, or a Windows network disk, an app that contains links
    doesn't arrive (links can't be written there): Dual says so with an error and leaves nothing
    half done. Moving an app over an old one on the same disk copies it instead of renaming it, so
    a large app takes a while. A file copied into an opened app goes in as into a folder.
- **Deleting an app:** Dual asked "the folder is not empty, delete it?"; now a single confirmation,
  as for a file.
- **Commands while the path is being edited:** with the panel bar open as text, Configuration,
  About, F1, Servers and Quit were ignored; now they close the bar and start.

---

## 2.5.0 — November 12, 2026

### New

- **Edit the path as text:** a click on the empty space after the path (or the text-cursor
  icon, off by default, in Settings ▸ Appearance ▸ Panel Bar) turns the whole panel bar into a field with the full path selected; Enter goes there,
  Esc or ✕ cancel, a wrong path stays in red with the reason in the status bar. While you
  type, the subfolders that start that way appear under the field, with the part already
  typed in bold: Tab completes as in a shell, ↑ ↓ choose, Enter or a click goes there.
- **Copy the folder's path with one click:** the two-sheets icon in the panel bar copies the
  path of the folder shown; the icon turns into a checkmark for a moment. Right-click on the
  path still copies an intermediate piece.
- **Compact view of the columns (Left or Right ▸ Compact View, ⌘L):** two-digit year
  (from 2000 on: older dates keep the whole year, so 1970 does not read 2070),
  short sizes with one decimal ("1.3 KB"), time without seconds; folders sized with
  Ctrl+Q get shorter too. It applies to both panels, the status bar stays in full. Off by
  default, the choice is remembered on quit.
- **Keyboard shortcuts sheet (Help ▸ Keyboard Shortcuts, F1):** Dual's keys grouped by
  topic, read from the real ones.
- **Move between selected rows (⌘↓ ⌘↑; ⌘← ⌘→ for the first and the last):** the cursor
  jumps to the next or previous selected row and wraps around at the ends; the selection
  doesn't change. With the cursor on a selected row the status bar says which one
  ("selection 2 of 5"). Handy to check a selection before F5 or F8, also after selecting
  with a mask or Compare Directories. Also in the Edit menu (Go to Next, Previous, First,
  Last Selected).
- **Smarter quick search:** typing jumps as before to the first name that starts that way;
  if none does, it goes to the first name that contains it ("rust" finds "dual-rust"), and it
  ignores accents ("perche" finds "perché", also as macOS stores it); the matching letters are
  softly highlighted. It can be turned off in
  Settings ▸ Panels to search like before.
- **Coloured, aligned permissions, like eza in the Terminal:** the permissions column uses a
  fixed-width font, so the letters line up, and each letter has its colour (`r` yellow, `w`
  red, `x` green, dashes dimmed, the owner's in bold). Colours follow the light and dark
  theme; it can be turned off in Settings ▸ Panels.
- **The Name column fits the panel:** a very long name no longer pushes Size and Date out of
  view: the column narrows so they stay visible, and names that don't fit are shortened in
  the middle like the Finder, keeping the end, the dot and the extension
  (`report-fin…0012.pdf`). Drag the column's border in the header to widen or narrow it; a
  double click makes it automatic again. It can be turned off in Settings ▸ Panels.
- **The drives menu knows your folders, from macOS:** favorites are Dual's own or the
  Finder's, your choice (Settings ▸ General, "Favorites"), one list at a time: by default
  Dual's, and the first time your Finder sidebar favorites are copied into them (then they are
  yours: the trash removes them from Dual only); with the Finder's, the menu says "Finder
  Favorites" and adding or removing changes the Finder sidebar; "Most Used" shows up to five folders you've used most these days
  (as macOS records them, without folders you only pass through); "Recents ▸" shows the
  folders macOS saw you use last; the system folders (Desktop, Documents… Trash) move into a
  "System Folders ▸" submenu. Dual asks the system and keeps no statistics of its own. In all these menus the right side shows
  the folder's whole path, with your home folder written as `~`.
- **What's New in Dual (Help ▸ What's New in Dual):** the notes from the version you had to
  this one. At the first start after an update it opens by itself, once; it can be turned off
  in Settings ▸ General. New menu items carry a "New" badge until you use them, and the first
  time you select more than one row the status bar suggests ⌘↓ and ⌘↑.
- **Hex view, a new one (F3):** selecting characters also selects their bytes (and the
  other way round), there is a cursor among the bytes, and the whole file is read even
  beyond 50 MB.
- **Find bytes with `*`** (viewer and Find Files): `*` stands for 0 to 16 bytes,
  `DE AD * BE EF`.
- **Code colours for Makefile, Dockerfile and CMakeLists.txt too** (with the dual-syntax
  1.1.0 plugin).

### Changes

- **Dual is now signed with its own certificate** (free, not Apple's paid one). With this
  version macOS may ask once more for access to folders (Documents, Desktop, Downloads) or to
  the Keychain, or Full Disk Access may need to be ticked again; with the next updates it
  won't ask again. Nothing to install: it opens as before.
- **Save Configuration no longer changes the start folders.**
  - **Before:** saving a setting during the day also saved the folders open at that moment,
    so the two start folders you chose were lost.
  - **Now:** Save Configuration and Save Window keep the start folders saved before; the new
    **Options ▸ Save Paths** sets the current folders of the two panels as start folders.
    With "Save on exit" on, quitting saves the folders too, as before.
- **The Recent and Favorites button in the panel bar is off by default,** also for those who
  update (the copy-path icon takes its place); recent folders and favorites stay in the drives
  menu, and the button comes back from Settings ▸ Appearance ▸ Panel Bar.
- **After an operation, only items that fully succeeded leave the selection:** a folder
  with a skipped file, or an interrupted job, stays selected.
- **The status bar tightens by itself:** with a long name, first the permissions become
  numbers as `chmod`'s (`755`), then the name is shortened in the middle keeping its
  extension: type, date, time and permissions stay whole.
- **Sizes set to "Automatically" have one decimal:** 1343 bytes is "1.3 KB", no longer
  "2 KB"; 1,000,001 bytes is "1.0 MB", no longer "2 MB".
- **The Settings window** is sized from the screen height, always 16:10: on a wide screen
  it is no longer huge.
- **Code colours in the text viewer are now a plugin, dual-syntax** (tree-sitter, the
  same colours as before). The plugin check offers it like the Markdown and WebP ones;
  without it, code files open in one colour and everything else works the same.
- **Dual is about 20 MB lighter:** the grammars of the 16 languages now live in the
  plugin, not inside the app.
- **Requires macOS 26 or later** (it was macOS 13).

### Fixes

- **Two operations on the same item:** while a move or a delete is running, Multi-Rename,
  Change Case, Change Attributes, Calculate Occupied Space, Add to Zip, Split File, Merge
  Files and New no longer start on its files: a message says to wait or to cancel it.
- **Copying and moving from a FAT or exFAT stick**
  - **Before:** moving a folder to the Mac lost the files' Finder tags and comments, and
    copying it brought the hidden `._` files along.
  - **Now:** tags and comments arrive, the `._` files don't, as with the Finder.
- **Find Files:** a name typed on the keyboard (`café*`, `caf?.txt`) also finds the files
  whose accent is written the other way (old Mac disks, ZIPs made on a Mac).
- **Compare Directories:** "café" with its accent written in two different ways on the two
  sides is the same file, not two entries "only on the left" and "only on the right".
- **A disk unplugged while a panel is inside it**
  - **Before:** the panel could stay stuck on the lost disk; the volumes folder showed
    "the disk is not there".
  - **Now:** a single message, with OK, saying where the panel goes: to a local disk,
    never to the volumes folder, which opens again. One question per disk, inside a ZIP
    too.
  - **Limitation:** network paths keep Retry and Close Path, even when the share
    disappears.
- **Questions no longer stay behind the Dual window**
  - **Before:** coming back to Dual from another app, a question (during a copy, for
    example) could stay behind the main window, with the operation waiting for it.
  - **Now:** the window asking the question follows Dual: in front and with the keyboard
    when you come back, behind other apps while you use them. This holds for every such
    window, two stacked ones included.
- **A copy interrupted by Dual closing unexpectedly** no longer leaves temporary files
  behind: they are removed on the next start.
- **Inside an archive, at the end of an operation,** the cursor lands on the right name
  and the selection really clears; a panel on disk with the same path is no longer
  touched.
- **JSON and XML viewers:** the arrow keys move off the closing row of an open node.
- **Shift+F8** no longer stays queued while the panel waits for a slow disk.
- **Change Attributes:** unticking "Include subdirectories" restores the octal number too,
  which stayed `---`.
- **Archives that are too big no longer open**
  - **Before:** an archive with hundreds of thousands of entries was read whole: a ZIP
    with 500,000 entries took 390 MB and almost a second, and could not be interrupted;
    with millions of entries the Mac went into swap.
  - **Now:** an archive with more than 100,000 entries, or with a list of entries larger
    than 64 MB, stops while it is being read: a message with OK says why, the archive is
    closed and the panel stays where it was. It counts the list of entries, not the file
    size: a big ZIP with a few films opens as before. All formats: ZIP, 7z, RAR, tar, ISO…
  - **Limitation:** a tar.gz has no list of entries: to show it, it is read from start to
    end, so a big one with few files still takes time (Interrupt stops it).
- **A crafted XML no longer locks up the viewer**
  - **Before:** an XML of a few lines with entities that call one another (the "billion
    laughs") kept the viewer working without end, up to a few GB of memory; even a 30 MB
    entity took almost 6 seconds.
  - **Now:** it is refused at once, with a message saying why. Ordinary entities read as
    before.
  - **Limitation:** an XML that declares its own entities is read with libxml2's default
    limits: at most 256 levels and 10 MB for an attribute or a CDATA section.
- **Cmd+C on a huge node in the JSON and XML viewers**
  - **Before:** the copy wrote the whole node; a deeply nested 200 KB JSON, indented,
    became GBs of memory.
  - **Now:** over 64 MB nothing is copied and a message says why.
- **Searching a large JSON for a common letter**
  - **Before:** the search kept every place it found: "e" in a 1 GB JSON meant about
    100 million places, more than 1.5 GB of memory.
  - **Now:** it stops at the first 1,000,000 places; the bar says the results come only
    from the first part of the file. On an 87 MB file, "e" takes 54 ms instead of 140.
- **An invalid JSON larger than 64 MB**
  - **Before:** Dual tried to repair it like a small one, working on several copies of the
    whole file: a broken 4 MB JSON on one line already took 77 MB.
  - **Now:** over 64 MB it is not repaired: a message with OK says why, and the list shows
    the error and where the file breaks. Smaller files are repaired as before.
- **Cmd+Q no longer quits Dual at once**
  - **Before:** with the text viewer in front, or right after the last text viewer closed
    while the main window was not active, Cmd+Q quit Dual straight away, without the exit
    window, even with a copy running (left half done).
  - **Now:** Cmd+Q always goes through the exit window, from every window.
- **A large file on a single line in the text viewer**
  - **Before:** a 20 MB file on one line (a minified JSON) opened after about 7 seconds
    with the spinning wheel.
  - **Now:** a line over 64 KB is shown up to its first 256 KB, with word wrap on for that
    file; the title says so. It opens at once. In hexadecimal the whole file is shown.
- **JSON and XML with millions of nodes**
  - **Before:** the tree kept 27 bytes for every node with no limit: a 300 MB JSON made of
    `[0,0,0…]` grew to about 4 GB.
  - **Now:** over 10 million nodes (about 270 MB) the tree does not open: a message says
    why and offers to open the file as text.

---

## 2.4.1 — October 30, 2026

### Fixes

- **Find Files opens on the Dual window**, on its display (Cmd+F, Alt+F7). With two
  displays it opened on the main one even with Dual on the other.

### New

- **Settings ▸ General ▸ "Where Find Files, viewers and the player open":** centered on
  the Dual window (the default), or where you last left them, remembered for each kind of
  window and brought back onto a display that is connected.

---

## 2.4.0 — October 30, 2026

### New

- **M4A in the audio player:** F3 on an `.m4a` (AAC or Apple Lossless, the Mac's
  standard music files) or an `.m4b` audiobook plays it in the usual player, with
  title, artist and album when the file has them, and seeking on the bar.
- **Drive menu:** a submenu opens when the mouse rests on the whole row, not only on
  ▶, and moving diagonally toward it no longer switches to another row.
- **Drive menu with the keyboard,** as in Open Salamander: arrows between rows, Enter
  chooses, → opens the submenu, a drive letter jumps to it.
- **Cmd+F opens Find Files** on the Mac too. Inside a viewer it still searches the page.
- **Options ▸ Save Configuration** is right under Settings…, both with the Mac symbols.
- "Recents ▸" in the drive menu has the clock icon, white like the other symbols.
- **Passwords in the Keychain** carry the server name ("Dual: <server>") and follow it
  when the server is renamed. Entries saved earlier keep "Dual" until saved again.
- About Dual names the author in full: Saverio Russo.

### Fixes

- Copying to an exFAT stick no longer asks "Unverified publish… network disk".

---

## 2.3.5 — October 27, 2026

### New

- **The audio player redesigned** in the style of the copy window: the song title and
  its details in a column, a large clock with the length and the time left, and **bars
  that move with the music** (bass on the left, treble on the right). Sound, formats
  and keys are unchanged; on pause the bars fall and stop.
- **About Dual** is now a cracktro: an ASCII logo, pages that change by themselves
  with a dither, shadowed letters, and AdLib music (ORK.RAD) when the AdLib plug-in is
  installed.
- **FTP and SFTP on by default:** "FTP/SFTP Servers…" is in the Commands menu with no
  setup. To turn them off, write `"ServersEnabled": false` in `settings.json`.

### Servers (FTP and SFTP)

- **Many small files much faster** to the server (201 files: from 11 to about 5
  seconds), and **Delete on the server ten times faster**, with no question per item.
- **"Remaining" is right** with many small files too.
- Activities also record Delete, New Folder, New File, Rename and Calculate Space.
- A server path in the bar is no longer cut at the end.
- Quitting Dual with a server connected no longer ends badly.

### Fixes

- Amiga module titles show their real characters (they showed "�").
- Esc in the player no longer plays the Mac "bonk".

---

## 2.3.0 — October 25, 2026

### New

- **New Copy, Move, Extract and Delete windows**, one window for all of them: the
  percentage in large type, time elapsed and **time remaining**, a single bar, bytes and
  files done, the **speed of the last few seconds** with its line (no longer the average
  since the start), the current folder and the latest file. While Dual is still counting,
  "-- %" and a striped bar. The buttons never move.
- **An error no longer stops everything:** Dual skips the file, notes it and goes on. The
  red line says how many, "Errors…" opens the list; after 10 seconds without input Dual
  asks what to do (Retry, Skip, Skip all, Cancel). At the end, if there were errors, the
  window stays open with **Retry failed**, which redoes only those, each in its place.
- **Delete counts first:** deleting also shows the percentage and the time remaining.
- **Two operations on the same files don't start together:** Dual says which operation
  is already using that path.

### Servers (FTP and SFTP, for those who turned them on)

- **Activity** below a server panel: in Dual's language, the time with milliseconds in
  blue, readable wrapped lines, short paths; copies to and from the server with ⬆ ⬇,
  bytes, time, speed and errors; lines can be selected and copied.
- **Sturdier copies:** if the line drops Dual reconnects patiently and resumes files
  where they were, checking the last piece; Cancel stops at once even a server that
  doesn't answer. While waiting, the copy window says "retrying in … s".

---

## 2.2.0 — October 25, 2026

### New

- **More languages in colour:** TOML, Bash (also zsh and `.command`), Lua, TypeScript and
  TSX, JSON (also `.jsonc` and **Jupyter notebooks `.ipynb`**: F3 opens them as coloured
  JSON, ⌥F3 as a tree).
- **Slow or network disks no longer freeze Dual:** folders are read in the background.
  When a folder is late, the panel shows it is waiting: after a second "Reading…" with
  Stop, after 20 seconds "does not answer" with Try Again. Keys pressed meanwhile are not
  lost. The drive menu also says which disk is not responding, and Dual no longer waits
  for the disks at startup.
- **A folder that cannot be opened says so** in a centred window, with the reason and
  Try Again.
- **Operation windows** (copy, move, extract, split, merge) stay above Dual's window.
  Cancel, the red button and Cmd+. stop at once, and the window says "Stopping…" until
  the operation has stopped. Esc asks before stopping.
- **Quitting Dual:** Cmd+Q, Dual ▸ Quit, the red button and the Dock all go the same
  way. With operations running, the "Quitting Dual" window appears: you can cancel them
  all, look at them one by one or not quit, and Dual quits by itself when they finish.
- **Calculate Occupied Space redone:** a new window with the counts growing live
  (folders, files, size) and a clearer result.
- **Find Files works like a panel:** the results are used like the files of a panel (F2,
  Cmd+A, Cmd+X, F3, F4, F8…).
- **A destination folder that does not exist:** in Copy, Move, Split and Merge Dual asks
  whether to create it.
- **New File and Edit (⇧F4)** also in the Edit menu.
- **Add to ZIP onto an archive that already exists:** Dual asks whether to **add** the
  files into the archive or **overwrite** it, like Open Salamander. When overwriting, the
  old archive stays intact until the new one is ready.
- **Files edited from inside a ZIP go back in:** open a file of a ZIP with F4 or Enter,
  change it and save it; when you leave the archive Dual offers to update it (Update
  All, Ignore, Copy Elsewhere), like Open Salamander. The same before another operation
  on that archive and when quitting. For read-only archives (7z, RAR…) Dual warns before
  opening that changes do not go back in.
- **Settings ▸ Confirmations:** two new items, for the Add to ZIP question and for the
  warning when leaving an archive with files open.

### Fixed

- Add to ZIP replaced a file with the same name without asking.
- A file edited with F4 inside a ZIP stayed in the temporary copy and the changes were
  lost.
- Cmd+Q and Dual ▸ Quit quit at once, even with operations running.
- A plain click cleared the selection; now it keeps it, as in Salamander. Dragging a row
  that is not selected takes only that row, and the selection stays.
- Cmd+C, Cmd+X, Cmd+V and Cmd+A in a text field acted on the files instead of the text.
- Merge read pieces inside an archive wrongly, and could choose one of the pieces as the
  file to create.

---

## 2.1.0 — October 23, 2026

### New

- **Code in colour in the text viewer:** C, C++, C#, Rust, Python, JavaScript, HTML, CSS,
  PHP, SQL and Markdown, with their own colours for keywords, strings, comments and
  functions. JavaScript inside HTML and the code in Markdown blocks too. In Markdown every
  part stands out: headings, quotes, lists, tables. Files over 5 MB and minified ones stay
  plain, so they open at once.
- **⌥F3 opens the viewer you choose:** every rule in Settings ▸ Viewers also has an
  "Alternate Viewer". By default, coloured text for Markdown, HTML, JSON and XML (F3 shows
  them laid out), hex for the rest.
- **Viewer names say what they are:** Internal … Viewer (Dual's own), Plugin: … (through
  a plugin), External App, Default Browser.
- **A larger Settings window** (three quarters of the screen), with rule columns of the
  same width.

### Fixed

- Viewers open on the screen Dual is on: with two monitors they could end up on the
  other one.
- When a monitor is unplugged, Dual's window and the open viewers come back to a visible
  screen.
- Without Dual 1's settings, or after Reset Configuration, F3 and F4 get Dual's default
  rules.

---

## 2.0.0 — October 19, 2026

### Why a 2.0

Dual 2 is Dual rewritten from scratch in **Rust**. On the outside it is the Dual you
know: two panels, the same keys, the same dialogs. The difference is inside.

- **Safer by construction.** In Rust, the memory errors that crash a program, or worse,
  make it write where it shouldn't, are stopped by the compiler before the app even
  exists. The C code that remains (the archive, SVG and audio plugin libraries) sits
  behind small, checked bridges.
- **Memory and CPU under control.** Big files are read in pieces instead of loaded whole,
  searching big files uses every core and stops the moment you ask, and a network disk
  that stops answering doesn't freeze the window. Measured on the same machine:
  - reading a folder of 100,101 entries: **75 ms** instead of 259;
  - Ctrl+Q over 100,000 files: **80 ms** instead of 219;
  - searching bytes in a 2 GB file: **6.4 MB** of memory instead of 2.15 GB;
  - common blocks between two 50 MB files: **55 MB** instead of 902;
  - opening an 87 MB JSON file: **under a second**, with a 135 MB index, where it used
    to take about 2.4 GB.
- **Every write is protected.** A file is written beside its destination and takes its
  place only when complete: a crash or an unplugged disk never leaves a half-written
  file. Whatever a crash leaves behind is cleaned up on the next launch.
- **A crash leaves a note.** If Dual ever falls over, the next launch has a small diary
  (never more than 1 MB) saying where and what you were doing.
- **Up-to-date libraries.** Archives move from libarchive 3.7.7 to 3.8.10: two years of
  fixes, security ones included.

**Switching from 1.4.6 is safe and reversible.** Put `Dual.app` where the old one was.
On the first launch Dual 2 copies your configuration, recent folders and favorites into
its own folder (`~/Library/Application Support/dual-rust`). It never writes a single byte
into 1.4.6's files. To go back, put the old `Dual.app` back: everything is where you
left it. The first launch needs "Open Anyway", and macOS asks again for access to your
folders, because to macOS this is a new app.

### New

**Tabs**

- **Several folders open in each panel**, each with its own Back/Forward history,
  cursor and selection. A new tab opens on the same folder in three ways: ⌘T (Ctrl+T),
  the New Tab icon in the panel bar (two squares with a +, before the recents button),
  or the **+** at the end of the strip. Close it with its ×; the last tab of a panel
  stays.
- **The tab strip** appears above both panels as soon as one has two tabs, and goes away
  when they are back to one each. It is low, 30 points, adjustable in Configuration ▸
  Appearance: the × and + grow with it.
- **Where you copy from and where it goes:** a blue line on the active tab of the panel
  you are in, a red one on the tab that will receive F5 and F6.
- **Choosing a tab re-reads it,** like ⌘R: you find it up to date, with the cursor and
  selection you left. Hidden tabs are not watched, so they cost nothing until you bring
  them back.
- For now tabs are not kept across restarts: you start again with one per panel.

**The panel bar and the menus**

- **The bar your way**, in Configuration ▸ Appearance ▸ Panel Bar: remove the
  Back/Forward block, the New Tab icon or the recents-and-favorites button, and choose
  how the disk space shows (nothing, free only, or free / total). What you remove leaves
  room for the path. The drive menu sections live on the same page.
- **Recents from the drive menu too:** under Favorites there is "Recents ▸". It opens
  beside it, right or left depending on the room on screen, with the last 10 folders.
  The recents button shows at most 10 as well.
- **The empty space after the path no longer opens the recents**: the hand cursor shows
  only over the path pieces, so a stray click opens nothing.

**Copying, moving, deleting**

- **The overwrite question is shorter:** Yes, No, Keep Both (a copy with a free name
  beside it), Cancel, and a "Do the same for all the next ones" box that applies the
  answer to every file that follows. Keys: Y yes, N no, B keep both, T the box; A
  (overwrite all) and K (skip all) work as before, and are written beside the box.
- **"The folder already exists" has the same shape:** Merge (the default), Keep Both,
  Skip, Cancel and the box for all. For example, after an extraction with a doubled
  folder (`name/name/file`): cut the inner one, paste one level up, Merge, and you are
  left with `name/file`.
- **Two places outside the local disk don't copy to each other:** if source and
  destination are both inside an archive or on a network share, a message says so and
  nothing starts. One of the two on the Mac's own disk is enough.
- **The Recycle Bin has two modes**, in Configuration ▸ Recycle Bin: everything to the
  Recycle Bin (the default) or everything deleted at once. Shift+F8 always does the
  opposite.

**Configuration**

- **You save when you want.** What you change, in Configuration or from the menus
  (theme, language, panel folders), stays in memory. It reaches the disk with Options ▸
  Save Configuration; the window size and position with Options ▸ Save Window; or
  everything on quit, if you turn on "Save configuration on exit" (off by default). OK
  in Configuration confirms the choices, Cancel puts everything back as it was before
  you opened it.
- **The settings 1.4.6 saved without using now work:**
  - *regional sorting*: accented letters sit next to the others, not at the end;
  - *natural number sorting*: `file2` before `file10`;
  - *newer items on top*: the first click on Date puts them first;
  - *directories with extensions*: off, sorting by Ext keeps directories by name;
  - *how names show*: as stored, all upper or all lower case (the real name doesn't
    change);
  - *how sizes show*: in bytes, KB, MB or automatically;
  - *the confirmation before deleting*, and *a second one for each non-empty folder*;
  - *overwriting without asking*;
  - *the fallback folder* a panel goes to when its own can't be reached any more (empty:
    Home);
  - *a single Dual instance*.
- **All in English or all in Italian:** pick the language from Options ▸ Language or
  Configuration ▸ Appearance, or follow the system. Switching changes the texts and the
  menus at once, the app menu included.

**Multi-Rename, Split and Join**

- **One Multi-Rename** instead of Advanced Rename and Multi-Rename, with an Easy and an
  Advanced view: Advanced shows more controls, the result is the same. You build the
  rename from steps that read like sentences: remove, replace, add text, number, change
  case, change extension; in Advanced also name from a template, wildcards and regular
  expressions. The preview highlights what changes and says why a row can't be renamed;
  hovering a step shows the rows it touches. Then the names change **all or none**: swaps
  and chains like `a → b, b → a` work too.
- **Split and Join can make recovery files (PAR2).** Tick "Recovery files" and pick the
  redundancy: before starting Dual tells you how many parts it could rebuild and how
  much space everything takes. On join, a damaged or missing part is repaired first.
  They are standard PAR2 files, readable by MultiPar and par2cmdline too.
- **Join finds the series itself:** start from any piece, Dual finds the rest, tells you
  which are missing and asks whether to join what is there or fill the gaps with zeros.
- **A bar of open windows** under the panels: one button per viewer, player or search,
  to bring it forward or close it, plus "Close All". Multi-Rename, Split and Join no
  longer block the panels while open.

**Viewers and search**

- **JSON and XML for big files:** an 80 MB file shows its first nodes after a few
  megabytes and keeps growing while it is read. Search covers the whole file using every
  core, highlights the words and opens the branches that lead to them.
- **Find Files is quicker:** results arrive without flicker, Stop stops at once, the size
  sits beside the name and long paths are shortened in the middle.
- **Pixel art opens sharp:** an image smaller than 320 × 320 pixels (an emulator
  screenshot, an MSX or Spectrum screen) opens without blur.

**Everything else**

- **Long paths shortened the smart way, everywhere:** the panel bar keeps the last
  folders whole, then the start if there is room (`/Users/…/me/project`), and a click on
  `…/` goes to the last hidden folder. Hovering a piece, the status bar says where the
  click would take you. The same rule applies in the drive and recents menus and in Find
  Files.
- **A folder that won't open says why**, with macOS's own message in your Mac's
  language. 1.4.6 simply didn't move.
- **Ctrl+\ goes to the root in steps:** first the root of the archive or USB stick you
  are in, then Home, then `/`.
- **Plugin updates explain themselves:** the script speaks the app's language, "Restart"
  lights up only when everything is done, and a plugin that no longer opens is
  reinstalled.
- **A new face:** Dual's icon in Ferris's colours, an arrow for the `..` row and a little
  house with an open door for Home, the same in the panels and the menus.

### 1.4.6 problems fixed

- A second Dual no longer deletes the first one's temporary files.
- A broken symbolic link no longer looks like a free name.
- Ctrl+F2 changes only the dates you tick, not every other file's.
- JSON search covers the whole file, not just the rows already built.
- Mixed-content XML, images in Markdown, PDFs with a space or `#` in the name: they open.
- The text viewer settings (tabs, word wrap, font) take effect.
- Compare Files no longer mistakes text with accents for a binary file, and has no
  50 MB limit any more.
- SID, Amiga, tracker and AdLib subsongs switch again with ◀ ▶.
- Restarting after a plugin update really restarts.

### Not in 2.0 yet

- SF7 floppy images, and an archive inside an archive.
- The MCP server and headless mode.
- Icons beside the names in Find Files results.
- Windows and Linux: like 1.4.6, Dual 2 runs on Macs with Apple silicon.
