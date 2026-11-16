# Hotkeys

Hotkeys let you control HuMidi with your keyboard while another window, like Roblox, is in front. You do not have to click back into HuMidi.

![The Hotkey settings](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/settings-hotkey.jpg)

## The two hotkeys

| Hotkey | Default | What it does |
| --- | --- | --- |
| **Playback Toggle** | F6 | Starts the song. While a song plays, it pauses it. When it is paused, it continues. |
| **Save Playback** | Ctrl+S | Saves the song, like the Save button. A name window opens. See [Saves](Saves). |

There is also **Ctrl+K**, which makes the window small or big again. That one only works while HuMidi is in front. See [the mini player](Getting-Started#the-mini-player).

## Changing a hotkey

1. Go to Settings, then the **Hotkey** page.
2. Click **Change** next to the hotkey you want to change. It says "Listening...".
3. Press the key or keys you want.

HuMidi remembers your choice the next time you open it.

## They work in other windows

The hotkeys work even when HuMidi is not in front. This is the whole point of them. HuMidi plays by pressing keys, and it knows to ignore the keys that it presses itself. That means playing a song never sets off your hotkeys by accident.

The hotkeys also work when HuMidi is in front, so you can press them there too.

## On Linux

On Linux, HuMidi reads the keyboard directly so the hotkeys work in every window, including on Wayland. This is shown as **Always listen to keys (Linux)** on the Hotkey page, and it is on by default.

The trade-off is that HuMidi can see every key you press while it is open. HuMidi only uses it to find its hotkeys.

If you turn it off, HuMidi uses an older method that only works on X11.

The `.deb` and `.rpm` packages set up the permissions for this. See [Installing HuMidi](Installing-HuMidi).

## On macOS

HuMidi needs the Accessibility permission to press keys. See [Installing HuMidi](Installing-HuMidi).

## If a hotkey does nothing

- Make sure a song is ready (green light). The playback hotkey needs a song to play.
- On Linux, check that "Always listen to keys" is on.
- Some games take over the keyboard. If you pick a key that the game uses, change the hotkey to another key.
- Look at the [Debug page](Debug-and-Logs) for messages.
