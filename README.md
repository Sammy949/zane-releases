# Zane

Draw on your screen without leaving it. Zane is Hausa for a drawing.

Press `Ctrl+Alt+Space` and the screen you're on holds still so you can draw on it. Press `W` for a blank page with no edges. Press `Esc` and you're back where you were, with the sketch kept.

![Zane marking up a screen: a ring around one line, an arrow, and a note](zane.png)

## Get it

**[Download Zane for Windows](https://github.com/Sammy949/zane-releases/releases/latest/download/Zane-Setup.exe)** (Windows 10 or 11, 64-bit)

The installer shows you how Zane works, and lets you try the pen before you install anything.

Zane isn't code-signed yet, so Windows may warn you the first time. Choose **More info**, then **Run anyway**. It installs just for you and never needs an administrator.

### Linux

For GNOME on Wayland, the default on Ubuntu and Fedora. Zane gives itself the shortcut the first time it opens.

- **Ubuntu, Debian, Pop!_OS:** [Zane.deb](https://github.com/Sammy949/zane-releases/releases/latest/download/Zane.deb), then `sudo apt install ./Zane.deb`
- **Fedora:** [Zane.rpm](https://github.com/Sammy949/zane-releases/releases/latest/download/Zane.rpm), then `sudo dnf install ./Zane.rpm`
- **Anything else:** [Zane.AppImage](https://github.com/Sammy949/zane-releases/releases/latest/download/Zane.AppImage), then `chmod +x Zane.AppImage` and open it

Open Zane once from your apps, allow it to see the screen when asked, and `Ctrl+Alt+Space` works from then on. On other desktops, add a keyboard shortcut yourself that runs `zane --pressed`. Linux copies don't update themselves yet: a new version is a new download.

### Mac

For Macs with Apple silicon (M1 and later), macOS 12 or newer. Free, and a beta.

[Zane.dmg](https://github.com/Sammy949/zane-releases/releases/latest/download/Zane.dmg): open it and drag Zane into Applications. Zane isn't notarized by Apple yet, so the first time macOS says it can't check it. Open **System Settings**, **Privacy & Security**, and choose **Open Anyway**. When asked, let Zane record the screen, then open it again. `Control+Option+Command+Space` works from then on. Mac copies don't update themselves yet: a new version is a new download, and macOS asks about the screen again.

## Good to know

- **Your sketches stay on your computer**, in a folder called `Zane` inside your user folder. A sketch made on your screen keeps a picture of that screen with it. You can turn that off in settings.
- **Updates come by themselves** on Windows. Once a day Zane asks GitHub whether there's a newer version. Nothing about you or your sketches is sent. You can turn that off in settings too.
- **To remove it:** Windows settings, Apps, Zane. On Linux, your app store, or `sudo apt remove zane` / `sudo dnf remove zane`. On a Mac, drag Zane from Applications to the Bin. Your sketches stay.

This repository only holds the releases. Something wrong, or missing? [Open an issue](https://github.com/Sammy949/zane-releases/issues).
