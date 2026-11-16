# Safety and privacy

This page explains what HuMidi checks, what it connects to, and what it keeps on your computer.

## What HuMidi connects to

HuMidi has one internet connection: the **update check**. It asks GitHub if there is a newer version. It only does this if you turn on "Automatically check for updates", or when you press **Check Now**. See [Installing HuMidi](Installing-HuMidi).

Everything else stays on your computer. Opening songs, making notes, making the pedal and saving all work without internet. HuMidi has no account, no sign-in and no ads.

The update check never installs anything. When there is a new version, it only shows a window with links to GitHub and SourceForge.

## What HuMidi does to your computer

HuMidi plays by pressing keys. That is its job. It presses the keys of the Roblox piano and the spacebar for the pedal.

On Linux, the hotkeys work by reading your keyboard (see [Hotkeys](Hotkeys)). HuMidi only uses it to find its own hotkeys. You can turn this off in Settings.

## Safe loading

A save file or a sheet could, in theory, be edited by someone to press other keys. HuMidi stops this with an **input check**.

Before HuMidi loads a save, makes notes from a MIDI file, or starts playing, it checks every key press. Only these are allowed:

- Presses and releases of the piano keys that HuMidi itself uses.
- The two pedal actions, down and up.

If anything else is in a file, HuMidi stops and shows a **Load blocked** window with the first thing it found. The song that was loaded stays as it was.

A normal MIDI file cannot do this, because every key comes from HuMidi's own key map. The check is for save files from other people.

## Privacy of your files

- **Log path hiding.** The Debug log shows only file names, not full paths, by default. This is the **Redact file paths** switch in Settings, then Privacy. Leave it on before you share a log. See [Debug and Logs](Debug-and-Logs).
- **Where your data is.** Saves, settings and themes are in your HuMidi folder and in the folders you choose. HuMidi does not upload them.
- **Open source.** All the code is on [GitHub](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer), so you can read exactly what HuMidi does.

## Downloading safely

Only download HuMidi from the [GitHub releases page](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases) or from [SourceForge](https://sourceforge.net/projects/humidi-roblox-piano-autoplayer/). A copy from anywhere else could be changed.

## Roblox rules

HuMidi is not made by or connected to Roblox. Follow the rules of any game or experience you play in.
