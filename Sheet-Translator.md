# Sheet Translator

Many Roblox pianos use "virtual piano sheets". These are lines of letters and numbers that match the keys of the in-game piano. The Translator page works with them in two directions:

- **Import** turns a sheet into a song that HuMidi can play.
- **Export** turns the song you loaded into a sheet.

![The Import tab](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/translator-import.jpg)

The page has two tabs, **Import** and **Export**. Each one is a big text box with a row of buttons under it. HuMidi remembers which tab you used, your text, the format and the BPM.

## Reading a sheet

| In the sheet | It means |
| --- | --- |
| A letter or number | One key. A capital letter or a symbol means the key is pressed with Shift. |
| `[abc]` | A chord. The keys inside the square brackets start together. |
| A space | Moves to the next note or chord. |
| A dash `-` | Makes the note before it last longer. |

Example: `[to] y [ui] o` is a chord, a note, a chord and a note.

## Import

1. Paste or type a sheet into the box.
2. Check the **format**. Right now the format is "Virtual Piano".
3. Set the **BPM**, which is how fast the sheet plays.
4. Click **Play Sheet**.

HuMidi turns the sheet into notes and plays them. The notes go through the same steps as a MIDI file, so the settings on the [Humanize tab](Humanization), the 88-key switch and the pedal settings all apply.

The **Humanize** switch on this page does not change anything yet. The sheet always uses your Humanize tab settings.

The small **save** button next to Play Sheet saves the sheet you typed as a text file.

If the sheet has no notes that HuMidi can read, nothing plays. Letters that are not keys are skipped.

## Export

1. Load a song and get it ready (green light).
2. Open the Export tab and click **Generate Sheet**.
3. The sheet shows up in the box. Use the buttons under it:

| Button | What it does |
| --- | --- |
| Copy | Copies the sheet to your clipboard. |
| Save | Saves the sheet as a `.txt` file. The name starts as the song's name. |

If no song is ready, the page asks you to load a MIDI file first.

### What export leaves out

Export uses the notes of the song as it is, before humanizing. Sheets have no way to write a rest, so the sheet is made by placing the notes one after another at the song's tempo. That means:

- Gaps between notes are lost.
- Playing the sheet back is close to the song, but not the same.

## Tips

- To send a song to a friend who uses sheets, export it and paste the sheet into a message.
- To check a sheet from the internet, import it and press Play Sheet. The Visualizer shows what HuMidi plays.
