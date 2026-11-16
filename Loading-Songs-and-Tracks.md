# Loading songs and tracks

The Playback page is where you open a song and choose how it plays. It has three tabs:

| Tab | What it has |
| --- | --- |
| **Info** | Your saved songs, and the list of loaded parts. |
| **Playback** | Pedal style, transpose, options, tempo and the PedalAI card. |
| **Humanize** | All the settings that make the song sound human. See [Humanization](Humanization). |

HuMidi remembers which tab you had open.

## Opening a song

Click the folder icon in the file bar at the top of any page. HuMidi opens files that end in `.mid` or `.midi`. In Settings, then Files, you can choose which folder the file picker starts in.

What HuMidi reads from the file:

- The notes, with their timing and how hard they were pressed.
- The tempo, including tempo changes during the song.
- The time signature, which HuMidi uses to find the bars of the song.

You can also open a song by loading a [save](Saves) or by typing a sheet into the [Sheet Translator](Sheet-Translator).

## Choosing the tracks

![The Select Tracks window](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/track-selection.jpg)

A MIDI file is made of tracks, like the parts in a band. After you open a file, the Select Tracks window shows them.

| Column | What it means |
| --- | --- |
| Play | Tick it to play the track. |
| Track Name | The name inside the file. |
| Instrument | The instrument the file asks for. |
| Notes | How many notes the track has. |
| Hand Assignment | Which hand plays the track. |

Drum tracks are not ticked by default, because drums cannot be played on a piano.

**Hand Assignment** has three choices:

- **Auto-Detect.** HuMidi decides which hand plays each note. This is the right choice for most songs.
- **Left Hand.** Every note in the track goes to the left hand.
- **Right Hand.** Every note in the track goes to the right hand.

The hands matter because [humanization](Humanization) treats each hand on its own, and some pedal styles follow the left hand.

Click **OK** and HuMidi makes the notes. The status light turns yellow while it works. If you want to change the choice later, use the Edit Selection button in the loaded parts panel (below).

## The Info tab

![The Info tab](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/info-tab.jpg)

**Saved Songs** lists the songs you saved. See [Saves](Saves).

**Loaded Parts** is the thin panel on the right edge. Move your mouse over it to open it. It shows:

- A **Pedal** card with how many pedal events there are.
- A card for each track you picked, with its notes and its hand.
- An **Edit Selection** button that opens the Select Tracks window again.

## The Playback tab

![The Playback tab with a pedal](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/pedalai-card.jpg)

This tab has four cards.

### Performance

- **Pedal Style.** How the sustain pedal works. See [Sustain Pedal and PedalAI](Sustain-Pedal-and-PedalAI).
- **Generate Pedal Events Before Humanizing.** Whether the pedal follows the written notes or the humanized ones.
- **Transpose.** Moves the song up or down by semitones. It does not work yet.

### Options

- **88-Key Layout.** Use the bigger 88-key piano instead of the 61-key one. If a note does not fit the piano you picked, HuMidi moves it by whole octaves until it does, so no note is lost.
- **Countdown.** A short "Get ready, 3, 2, 1" before playback starts.
- **Release Spacebar at Start.** Lets go of the spacebar when playback starts. Use it if the pedal got stuck.
- **Debug Output.** Saved, but it does not do anything yet.

### Tempo

The Tempo slider changes the speed of the song from 10% to 500%. 100% is the normal speed. The two boxes beside it show the speed the song was written at (Previous BPM) and the speed it will play at (Resulting BPM). You can type a BPM into the second box and HuMidi sets the slider for you.

### PedalAI thresholds

This card is for the PedalAI pedal. It is explained on [Sustain Pedal and PedalAI](Sustain-Pedal-and-PedalAI).

## Every setting, with ranges and defaults

See the [Settings Guide](Settings-Reference).

## Resetting

Each card has a small Reset button that puts that card back to its defaults. In Settings, then System, **Reset All Settings** puts back every playback and humanize setting at once.
