# Using RokeDesk X

[Get the Windows installer](https://github.com/RokeSojo/RokeDesk-X/releases/latest/download/RokeDesk-X-Setup-x64.exe) or [run the standalone app](https://github.com/RokeSojo/RokeDesk-X/releases/latest/download/RokeDesk-X.exe). Both use the same local settings and cleanup history. The screenshots here use sample drives and files.

## Check your download

RokeDesk X v1.0 has no digital signature. Windows may warn that the publisher is unknown. A matching SHA-256 checksum tells you the file matches this release. It cannot verify the publisher's identity.

Open PowerShell in the folder containing your download. Run the command for the file you chose.

~~~powershell
Get-FileHash .\RokeDesk-X-Setup-x64.exe -Algorithm SHA256
~~~

~~~powershell
Get-FileHash .\RokeDesk-X.exe -Algorithm SHA256
~~~

Compare the full hash with [SHA256SUMS.txt](https://github.com/RokeSojo/RokeDesk-X/releases/download/v1.0/SHA256SUMS.txt) for v1.0. If the values differ or Windows blocks the app, stop and [contact RokeSojo](mailto:contact@rokesojo.com). Leave Windows security protections enabled.

The standalone EXE needs the Microsoft Edge WebView2 Runtime, which Windows 11 and up-to-date Windows 10 PCs already have. The installer adds it if it's missing.

## Your first cleanup

1. RokeDesk X scans for junk when it opens. **Overview** shows how much it found, your drive and memory use, and what to look at next.
2. Open **Junk Cleaner**. Safe groups start selected. Open a group to check each location, and clear anything you want to keep.
3. Choose **Clean**. Confirmed junk is deleted permanently. Files another program has open are skipped.
4. Every cleanup is listed in **History** with the space it freed.

![Junk Cleaner with two safe groups selected and developer caches left for review](images/junk.png)

Some locations, such as the Windows Update cache, system temp files and Windows logs, need administrator rights. Choose **Restart as admin** in the sidebar to include them.

## Explore PC Brain

The first time you open **PC Brain**, RokeDesk X indexes your internal drives using every CPU core. Progress shows on screen. After that the map opens straight away. Choose **Rescan** to index again.

* Scroll to zoom, drag to move and double-click to zoom in. Press **0** or choose **Fit** to see everything again.
* Click a dot to see its size, file count and share of the drive. **Map inside** adds that folder's full contents to the map.
* The **Live now** panel lists the busiest programs and the files being written. Select a row to jump to it on the map. Choose **Pause live view**, or press **Space**, to stop the live updates.

Live view watches running programs and file changes on your internal drives while PC Brain is open. It reads names, sizes and activity only. Nothing leaves your PC.

![PC Brain with live lines to running programs](images/brain.png)

## Large files and duplicates

**Large Files** lists files over a size you choose, starting in your home folder. **Duplicates** looks in Downloads, Documents, Pictures and Desktop by default and compares file contents, so files with different names can still match.

Both move the files you select to the Recycle Bin. Open the Recycle Bin to restore anything you removed by mistake, or empty it to get the space back.

## Startup apps, tools and installed apps

**Startup Apps** lists programs that launch when you sign in. Switch an item off to stop it starting with Windows. The change applies the next time you sign in. Entries that point to programs that no longer exist are marked as broken.

**System Tools** runs common Windows repairs. Some, such as creating a restore point, need administrator rights. **Check system files** can take 5 to 15 minutes.

**Installed Apps** opens each program's own uninstaller. Follow its steps, then choose **Refresh**.

## Settings and themes

Choose **Settings** to pick one of eight themes: Graphite, Obsidian, Midnight, Pine, Ember, Light, Linen and Ice. You can also change how old temp files must be before they count as junk, the size thresholds for large files and duplicates, and when downloads count as old. Add **Excluded folders** to keep RokeDesk X out of them entirely.

![The theme picker in RokeDesk X Settings](images/themes.png)

## Uninstall

In Windows **Settings**, open **Apps**, find **RokeDesk X** and choose **Uninstall**. If you use the standalone version, close it and remove the EXE.

RokeDesk X keeps its settings and cleanup history in `%APPDATA%\RokeDesk X`. Uninstalling leaves that folder in place, so a reinstall picks up where you left off. Delete the folder if you want them gone.

## Help

For private help, email [contact@rokesojo.com](mailto:contact@rokesojo.com). For a [public bug report](https://github.com/RokeSojo/RokeDesk-X/issues/new), include your Windows version, RokeDesk X version and steps to reproduce the issue. Remove personal names, file paths and private screenshots.

Want a simpler app that suggests what to remove for a space goal? Try [RokeDesk](https://github.com/RokeSojo/RokeDesk).
