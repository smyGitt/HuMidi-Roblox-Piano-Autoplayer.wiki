# Getting started

This page shows you around HuMidi and walks you through playing your first song.

## The first song

1. **Open a MIDI file.** Click the folder icon at the top right. HuMidi only opens `.mid` files. Piano-only files work best, but files with other instruments work too.
2. **Pick the tracks.** A window asks which tracks to play. Drum tracks are off by default. See [Loading Songs and Tracks](Loading-Songs-and-Tracks).
3. **Wait for the light.** The round light at the bottom left turns green with a check mark when the song is ready.
4. **Click into Roblox.** Open your Roblox piano and click on it so it can receive keys.
5. **Press play.** Use the play button at the bottom, or the playback hotkey (F6 by default). A short countdown gives you time to switch windows.

## The tour

### The sidebar

![The sidebar open](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/sidebar.jpg)

The strip on the left is the menu. Move your mouse over it and it opens to show names. It has six pages:

| Page | What it is for |
| --- | --- |
| Playback | Loading a song and changing how it plays. It has three tabs: Info, Playback and Humanize. |
| Visualizer | Watching the notes and the keyboard. |
| Translator | Playing and exporting virtual piano sheets. |
| Settings | The app settings. |
| Debug | The log, for when something goes wrong. |
| About | Licenses and credits. |

At the bottom there is a link to the Discord server.

If the window is short, the sidebar gets a small scroll bar so every page stays reachable.

### The file bar

The bar at the top of every page shows the loaded song and how many tracks it has. It has three buttons:

| Button | What it does |
| --- | --- |
| Save (floppy disk) | Saves the song. It is greyed out until a song is ready. See [Saves](Saves). |
| Open (folder) | Opens a different MIDI file. |
| Clear (cross) | Unloads the song and anything made for it, like the pedal. |

### The bottom bar

![The Info tab with the bottom bar](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/info-tab.jpg)

The bar at the bottom controls playback:

- The **slider** is the song's timeline. Drag it to jump to another moment.
- The **play / pause** button starts, pauses and resumes the song.
- The **stop** button stops it.
- The two **skip** buttons jump to the start or the end.
- The **arrows** button at the right makes the window small. See below.
- The **status light** at the left shows where the song is.

| Light | Meaning |
| --- | --- |
| Red | No song is loaded. |
| Yellow circle | A song is loaded, but it is not ready yet. |
| Yellow spinning ring | HuMidi is working (making notes or the pedal). |
| Green check | Ready to play. |

If you turn on Show Status Text in Settings, the light also shows a word: NO MIDI, NO PEDAL, GEN PEDAL or READY. You can also hold your mouse over the light to see the word.

The buttons stay greyed out until the song is ready. This stops you from pressing play before there is anything to play.

### The mini player

![The mini player](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/mini-player.jpg)

Press the arrows button at the right of the bottom bar, or press **Ctrl+K**, to shrink HuMidi to a thin strip. The strip keeps the file bar, the timeline, the play buttons and the time. This is handy for keeping HuMidi on screen while you play in Roblox. Press the arrows again, or Ctrl+K, to get the full window back. HuMidi remembers the size of the full window and of the strip.

Pair this with **Always on Top** and **Opacity** in [Settings](Settings-Reference) to keep a see-through player on top of the game.

### The Apply bar

Some changes, like humanize settings or the tempo, change the notes themselves. When you change one, a bar slides up at the bottom that says your changes are not in the song yet.

![The Apply bar](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/humanize-all-on.jpg)

- **Apply** makes the song again with your new settings.
- **Discard** goes back to the settings the song was made with.

## What to do next

- Make the song sound human: [Humanization](Humanization)
- Add a pedal: [Sustain Pedal and PedalAI](Sustain-Pedal-and-PedalAI)
- Keep the song for later: [Saves](Saves)
- Change how HuMidi looks: [Themes](Themes)
