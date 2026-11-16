# How HuMidi works

This page explains the main systems inside HuMidi in plain words. It says what each system does and what it is called, not how it is coded.

## About the credit

The systems on this page were designed and written for HuMidi by smyGitt. They are HuMidi's own work: the humanization engine, the hand model, the song sections, the PedalAI pedal system with its threshold curves, the playback engine and the save system.

Like all software, HuMidi uses well-known ideas, like a type of neural network, a bell curve, and a classic way to split numbers into two groups. This page names them where they are used. What is original is the way HuMidi puts them together and uses them: the design, the settings, the curve system and the code. HuMidi is released under the MIT license, so the rules for copying and sharing are in the license text.

## The path of a song

When you open a song, it goes through these steps:

1. **Reading.** HuMidi reads the notes, the tempo and the time signature from the MIDI file.
2. **Tracks and hands.** You pick the tracks. HuMidi gives every note to the left or the right hand.
3. **Sections.** HuMidi splits the song into sections, like phrases.
4. **Humanizing.** HuMidi makes small, random changes to the notes, using your settings.
5. **Pedal.** HuMidi makes the sustain pedal, using the pedal style you picked.
6. **Check.** HuMidi checks that every key press is a real piano key.
7. **Playing.** HuMidi presses the keys at the right moments, and the Visualizer shows them.

Steps 1 to 6 happen when the song is made (when you press OK or Apply). Step 7 happens when you press play.

## The humanization engine

The humanization engine does the changes on the [Humanize tab](Humanization). Each effect uses a simple idea from math, and HuMidi combines them:

| Effect | The idea behind it |
| --- | --- |
| Timing variance | Random changes drawn from a **bell curve (Gaussian distribution)**. Most changes are small and big ones are rare. |
| Articulation | Each note is held for a slightly different share of its length. |
| Chord roll | Notes of a chord are staggered by a few thousandths of a second. |
| Tempo sway | A smooth **sine curve** over each section of the song. |
| Hand drift | Each hand wanders by a small random step at a time (a **random walk**), and is pulled back when both hands play together. |
| Mistakes | A small chance for each note to move to a neighbouring key. |

Every setting has its own switch. You can use one, a few or all of them.

## The hand model

HuMidi plays the left and right hand separately. A note can get its hand from your track choice, from its pitch, or from **Simulate Hands**, which decides for each chord. The hands are used by hand drift, by the left hand pedal styles and by the Visualizer.

## Song sections

HuMidi looks at the song and splits it into **sections**, by the silences in it or by its bars. For each section it works out how fast and how connected the music is. Tempo sway and the Rhythmic and Harmonic pedals use the sections.

## The sustain pedal

HuMidi has five pedal styles. See [Sustain Pedal and PedalAI](Sustain-Pedal-and-PedalAI).

- **Adaptive, Rhythmic and Harmonic** are rule based. They look at the bass notes, the gaps and the intervals between notes.
- **PedalAI** is a trained model, explained next.

## PedalAI

PedalAI is the pedal system that smyGitt designed and trained for HuMidi.

- **The model.** It is a **bidirectional LSTM**, a type of neural network that reads a whole sequence forward and backward. Here the sequence is the song, seen as a roll of notes in time.
- **The training.** It was trained on public piano data that is credited on the [About page](About-and-Licenses).
- **The output.** For every moment, a score for how much the pedal should be down.
- **Runs inside HuMidi.** The model runs inside the app, on your computer. It does not need the internet. It was checked to give the same numbers as the original training code.

### Threshold curves

The score becomes pedal presses with two lines, **On** and **Off**. In HuMidi, these lines are **curves** that can change during the song, so different parts of a song can have different settings. This is HuMidi's own system.

- HuMidi makes the curves automatically. It looks at the score in a moving window along the song and uses **Otsu's method**, a classic way to find the best split between a low group and a high group of numbers.
- You can edit the curves in the curve editor, and see the result right away.
- The curves are saved with the song.

## The playback engine

The playback engine presses the keys at the right moments. It supports pause, resume, stop and jumping to any moment. It has a real keyboard driver for each system:

- **Windows and macOS.** HuMidi presses keys the normal way.
- **Linux.** HuMidi makes a virtual keyboard, which works on X11 and Wayland.

It also keeps track of its own key presses, so your hotkeys are never set off by HuMidi itself.

## The key map

The key map turns the notes of the song into the keys of the Roblox piano. It supports the 61-key piano and the 88-key piano. A note that is out of range is moved up or down by whole octaves until it fits.

## The input check

Before anything is played, HuMidi checks every key press. Only piano keys and the two pedal actions are allowed. See [Safety and Privacy](Safety-and-Privacy).

## The save system

Saves keep the finished song, so it can be played without making it again. HuMidi writes a save into a temporary file first and then moves it into place. If the program stops in the middle of saving, there is either no save or a complete save, never a broken one. See [Saves](Saves).

## The sheet translator

The sheet translator turns virtual piano sheets into notes and notes into sheets. See [Sheet Translator](Sheet-Translator).

## What HuMidi is built with

HuMidi is a desktop app. The window is made with web technology (React and TypeScript), and the engine is written in Rust. They are put together with a framework called Tauri. Because of this, HuMidi is small and fast, and it runs on Windows, macOS and Linux with the same code. See [About and Licenses](About-and-Licenses) for the full list.

## Where to learn more

- Every setting: [Settings Guide](Settings-Reference)
- What changed over time: [Version History](Version-History)
