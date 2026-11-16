# Troubleshooting

## Problems and fixes

### The play button is greyed out
The song is not ready. Open a MIDI file, choose the tracks and click OK, then wait for the green check at the bottom left. See [Getting Started](Getting-Started).

### I press play and nothing happens in Roblox
- Click on the Roblox piano first, so Roblox has the keyboard. HuMidi plays by pressing keys.
- Wait for the countdown to finish. You can turn it off in the Options card.
- Check that the song is ready (green light).
- On **Linux**, HuMidi needs access to a virtual keyboard. If it does not have it, a "Cannot start playback" window tells you what to do. See [Installing HuMidi](Installing-HuMidi).
- On **macOS**, allow HuMidi in the Accessibility settings. See [Installing HuMidi](Installing-HuMidi).

### The notes are wrong or missing
- Check the 88-Key Layout switch. Use it only if the piano has the extra keys.
- Check that you picked the right tracks. Drum tracks make no piano notes.
- Remember that **Mistake Chance** plays some wrong keys on purpose. Turn it off if you do not want that.

### The pedal sounds muddy, or it is pressed too often
Look for a warning on the PedalAI card. Edit the curves, or try the Adaptive style. See [Sustain Pedal and PedalAI](Sustain-Pedal-and-PedalAI).

### The pedal got stuck down
Turn on **Release Spacebar at Start** in the Options card. It lets go of the spacebar every time a song starts.

### The song sounds the same after I changed a setting
Many settings need **Apply**. Look for the bar at the bottom of the window and click Apply.

### The hotkeys do not work
See [Hotkeys](Hotkeys).

### "Load blocked"
A file had something in it that is not a piano key or a pedal press. HuMidi refused to load it. See [Safety and Privacy](Safety-and-Privacy).

### "Cannot open for editing"
Load and Edit needs the original MIDI file. If you moved or deleted it, HuMidi cannot reopen it. Use **Load** instead, or open the MIDI file again by hand.

### The window is blank or empty on Linux
HuMidi already works around the most common cause (some virtual machines). If the window stays empty, try resizing it a little.

### I need more information
Open the [Debug page](Debug-and-Logs) and look at the log. Then ask for help on [GitHub](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/issues) or in the [Discord server](https://discord.gg/bRaXP9gYZN). Add your log, with file paths hidden.

## Things that do not work yet

These are known, and they are on the list to fix:

| What | State |
| --- | --- |
| **Transpose** | The box is there, but it does not change the song yet. |
| **Debug Output** (Options card) | It is saved, but it does not change anything yet. |
| **Pedal Prompt Threshold** (Settings, System) | It is saved, but it is not used yet. |
| **Humanize switch** on the Translator page | It does not change anything. Sheets use the Humanize tab settings. |

## Limits of the systems

| What | Why |
| --- | --- |
| **Always on Top** does not work on Wayland | Wayland does not let an app keep itself above other windows. |
| **Opacity** only dims the window on Linux | The window cannot be see-through on Linux. |
| **Sheet export loses gaps** | A sheet has no way to write a rest. |
| **Only MIDI files** | HuMidi opens `.mid` and `.midi` files. It works best with piano-only files. |
