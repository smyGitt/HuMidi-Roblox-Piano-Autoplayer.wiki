# Debug and logs

The Debug page shows what HuMidi is doing, line by line. It is useful when something does not work, and when you want to ask for help.

![The Debug page](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/debug-log.jpg)

## The log

Every important thing HuMidi does adds a line: opening a file, reading its tracks, making the notes and the pedal, playing, saving, and any errors. Each line has the time and a level:

| Level | Meaning |
| --- | --- |
| INFO | Something HuMidi started doing. |
| OK | Something finished well. |
| WARN | Something went wrong, or looks wrong. |
| DEBUG | Extra detail. |

The log keeps the latest 5000 lines.

## The side panel

Move your mouse over the thin handle on the right edge to open a panel with three cards.

- **Filter.** Show all lines, or only one level. HuMidi remembers your choice. The **Auto-scroll** switch keeps the newest line in view, and it is remembered too.
- **Levels.** How many lines there are of each level.
- **Session Snapshot.** A short summary of what is loaded right now: the file, where it came from, the number of tracks and notes, the length, the pedal, the tempo and the pedal style.

## The buttons

| Button | What it does |
| --- | --- |
| Clear | Empties the log. |
| Copy (two squares) | Copies the lines that you can see to your clipboard. |
| Export Log | Saves the log as a text file. The name starts with `humidi_log_` and has the date and time. |

## Sharing a log

When you ask for help, copy or export the log and add it to your message. By default HuMidi hides the folders in file paths, so only file names show. This is the **Redact file paths** switch in Settings, then Privacy. It is on by default. Check the log before you share it.

## Debug Output on the Playback tab

The **Debug Output** switch in the Options card is saved, but it does not change the log yet.

## What to look for

- A **WARN** line often says exactly what is wrong, like a file that could not be opened.
- If playback does not start, look at the lines right after you press play.
- If a song loads but sounds wrong, the Session Snapshot shows the pedal style and tempo that were used.

See also [Troubleshooting](Troubleshooting).
