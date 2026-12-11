# #OS for Mac

Installers and in-app updates for **#OS for Mac** by callmejo. This repo holds only the app download, never code or data.

## Install

1. Open **[Releases](https://github.com/joyaljohnson/os-mac-releases/releases/latest)** and download **OS-mac.dmg**.
2. Open it and drag **OS** into **Applications**.
3. Open OS. The first time, macOS blocks it (no Apple developer account): go to **System Settings → Privacy & Security** and click **Open Anyway**.
   If macOS says the app is damaged, run this in Terminal, then open OS again:
   ```
   xattr -dr com.apple.quarantine /Applications/OS.app
   ```

After that, #OS checks this repo on launch and every 6 hours, and shows **Restart to update** when a new version is out. You can also use **#OS › Check for Updates…**.

Needs a Mac with Apple silicon (M1 or later) and macOS 13 or later.
