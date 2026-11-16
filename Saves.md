# Saves

A save keeps a finished song, so you can play it later without making it again. This matters most for songs where PedalAI takes a while, because the pedal is kept in the save.

## Saving a song

![The save window](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/save-dialog.jpg)

1. Get the song ready (green light).
2. Click the **Save** (floppy disk) button in the file bar, or use the save hotkey (Ctrl+S by default, see [Hotkeys](Hotkeys)).
3. Type a name. HuMidi fills in a name for you, made of the song's name and the date and time.
4. Click **Save**.

HuMidi checks the name first. It does not accept a name that is empty, that has characters a file name cannot have, that is reserved by the system, or that already exists. If something is wrong, the window stays open and tells you.

If the pedal has not been made yet, HuMidi makes it first, so the save always has a complete song. A small "Saving..." window with a spinner shows while it works. This can take a while if you use PedalAI and have not made the pedal events yet.

A save contains:

- The finished song, as it would be played, with your humanize settings in it.
- The pedal, and for PedalAI the threshold curves.
- The settings it was made with, like the tempo and the key layout.
- The name of the MIDI file it came from.

## Where saves go

HuMidi keeps saves in a folder called `saves`. You can pick another folder in Settings, then Files, under **Save Directory**. The saves list reads from that folder.

## The Saved Songs list

![The Info tab](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/info-tab.jpg)

The Info tab of the Playback page shows your saves, the most recently used first. Each card shows the name, the song and when you last used it.

- The **refresh** button reads the folder again.
- The **all saves** button opens the full list.
- Click a card to open the Load Save window with that save already selected.

How many cards show here is set in Settings, then Display, under **Max visible saves**. The full list always shows all of them.

## Loading a save

The Load Save window has two parts. On the left, the saves are grouped by the MIDI file they came from. On the right, you see the details of the one you picked: its name and time, its playback settings, and its humanize settings.

| Button | What it does |
| --- | --- |
| **Load** | Plays the save exactly as it was saved. It does not make anything again, so it is quick. |
| **Load and Edit** | Opens the original MIDI file with the settings of the save, so you can change the pedal or any setting. It needs the MIDI file to still be there. If it cannot open it, HuMidi tells you why. |
| **Rename** | Gives the save a new name. |
| **Delete** | Deletes the save, after asking you to confirm. |
| **Cancel** | Closes the window. |

## Safe loading

HuMidi checks every save before it loads. A save can only contain real piano key presses and pedal presses. If a file has anything else in it, HuMidi refuses to load it and shows a "Load blocked" window. See [Safety and Privacy](Safety-and-Privacy).

## Tips

- Save after the pedal looks right. Then you never have to wait for it again.
- Use Load and Edit when you want to change a song you already saved, like using a different pedal style.
