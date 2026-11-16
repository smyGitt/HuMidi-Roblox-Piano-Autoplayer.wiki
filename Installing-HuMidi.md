# Installing HuMidi

You can get HuMidi from the [GitHub releases page](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/latest) or from [SourceForge](https://sourceforge.net/projects/humidi-roblox-piano-autoplayer/). SourceForge picks the right file for your computer.

Only download HuMidi from those two places.

## Which file do I need?

| System | File | Notes |
| --- | --- | --- |
| Windows | `.exe` installer | Run it and follow the steps. |
| macOS | `.dmg` | Open it and drag HuMidi to Applications. |
| Linux (Debian, Ubuntu, Mint) | `.deb` | Install it with your software tool or `sudo apt install ./file.deb`. |
| Linux (Fedora and others that use rpm) | `.rpm` | Install it with your software tool or `sudo dnf install ./file.rpm`. |
| Linux (anything else) | `.AppImage` or `.tar.gz` | Needs a one-time setup, see below. |

## Windows

Run the installer. After that, HuMidi is in your Start menu. Roblox and HuMidi have to be open on the same computer.

## macOS

Open the `.dmg` and drag HuMidi to Applications. The app is signed, so macOS should not say it is "damaged".

HuMidi plays by pressing keys for you, so macOS has to allow it to control your computer (the Accessibility permission). If it is not allowed yet, HuMidi tells you when you press play. Allow it in System Settings, then try again.

## Linux

The `.deb` and `.rpm` set everything up for you. They install two things:

- A rule that lets you, the person at the computer, use a virtual keyboard, which HuMidi needs to press keys.
- A rule that lets HuMidi read your keyboard, which the hotkeys need (see [Hotkeys](Hotkeys)).

After installing, you may need to log out and back in once.

HuMidi works on both X11 and Wayland. It uses a virtual keyboard to press keys, so it works the same on both.

If you use the AppImage or the `.tar.gz`, the setup is not done for you. Run this once, then start HuMidi:

```bash
sudo modprobe uinput && sudo chmod 0666 /dev/uinput
```

If playback fails on Linux, HuMidi shows a window that tells you how to get access.

## Build it yourself

You need Node.js and Rust, plus the [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your system. Then, in the project folder:

```bash
npm ci
npm run tauri build
```

The installer ends up in `src-tauri/target/release/bundle`.

## Updates

HuMidi can check for a new version when it starts. This is off by default, and on a new install HuMidi asks you once. You can change it any time in Settings, then System, then "Automatically check for updates". The **Check Now** button checks right away.

When there is a new version, a window offers you GitHub or SourceForge. HuMidi never downloads or installs anything by itself.

## Where HuMidi keeps your files

Your saves, settings and themes are kept in a HuMidi folder. On Linux and macOS it is `.humidi` in your home folder. You can change where saves and themes go in Settings, then Files.

## Uninstalling

Remove HuMidi the normal way for your system. Your saves and themes stay in the HuMidi folder until you delete it yourself.
