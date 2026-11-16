# Visualizer

The Visualizer shows the song as moving notes above a piano keyboard. You can watch the song while it plays, and you can drag through it to see what is coming.

## Two ways to see the notes

**Notes that scroll sideways.** This is the default. The notes move to the left past a line, with one row for every key and a pedal row at the bottom.

![Sideways notes in the Hatsune Miku theme](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/visualizer-horizontal.jpg)

**Notes that fall.** The notes drop down onto the keyboard, like in many piano learning programs.

![Falling notes in the Kasane Teto theme](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/visualizer-falling.jpg)

Change this in Settings, then Display, then Visualizer, with **Horizontal Scrolling**. On is sideways, off is falling.

## What you see

- **The notes.** Each note is a bar. Its length is how long the key is held. The left hand, the right hand and notes without a hand each have their own color. The colors come from your [theme](Themes).
- **The keyboard.** It lights up the keys that are being pressed right now. If you use the pedal, a strip on the keyboard shows when the pedal is down.
- **The line.** The line marks "now". A note reaches it at the moment its key is pressed.
- **Bar lines.** Faint lines mark the bars of the song, using the time signature of the file.

The notes you see are the notes that HuMidi really plays. That means they include your [humanize](Humanization) changes: the small timing changes, the rolled chords, and the wrong keys from Mistake Chance. If you change a humanize setting and press Apply, the Visualizer changes too.

The keyboard follows the **88-Key Layout** switch. With the 61-key piano, a note that is too high or too low is shown on the key that is really pressed, after HuMidi moves it by whole octaves.

## Moving through the song

- Drag on the note area to move through the song. While you drag, the keys and the pedal show what they would look like at that moment. When you let go, HuMidi jumps there.
- The timeline slider at the bottom of the window does the same thing.
- Play, pause and stop work the same way as on every other page. The Visualizer and the bottom bar use the same clock, so they always agree.

## Settings for the Visualizer

In Settings, then Display:

| Setting | Default | What it does |
| --- | --- | --- |
| Show Timeline | on | Shows the notes. |
| Horizontal Scrolling | on | Sideways notes. Off gives falling notes. |
| Show Piano | on | Shows the keyboard. |
| Show Piano Pedal | on | Shows the pedal on the keyboard. |
| Switch to Visualizer on Play | on | Opens this page when a song starts. |

If you turn off both Show Timeline and Show Piano, there is nothing to show, so the Visualizer page is turned off in the menu.

The colors of the notes, the keys and the lines are part of the theme. Each theme has its own set, and the [theme editor](Themes) lets you change them.

## If nothing shows

The Visualizer only shows a song that is ready. Open a song, choose the tracks, and wait for the green light. See [Getting Started](Getting-Started).
