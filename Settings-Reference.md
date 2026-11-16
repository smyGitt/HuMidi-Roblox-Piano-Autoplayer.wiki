# Settings guide

This page explains every setting in HuMidi 2.1.3: what it does, how far it can go, and what it starts as. It follows the app: Playback, then Humanize, then Settings.

**Who made it.** The humanization system, the PedalAI pedal system with its changing threshold curves, the left and right hand system, the tempo sway and the save system were all designed and written for HuMidi by smyGitt. They are HuMidi's own work. Some parts use well-known ideas, like a type of neural network or a classic way of splitting values into two groups. Those ideas are named where they show up. How HuMidi puts them together and uses them is HuMidi's own design.

A few things that are true everywhere:

- **Default** means what a setting starts as on a new install, and what the Reset buttons put it back to.
- **Apply.** Some settings change the song itself (the notes or the pedal). When you change one, an Apply / Discard bar shows up. The song only updates when you press Apply.
- **Hands.** HuMidi plays the left hand and the right hand separately, like a real player.

## Pages

- [Playback tab](#playback-tab)
- [Humanize tab](#humanize-tab)
- [Settings tab](#settings-tab)
- [How the settings work together](#how-the-settings-work-together)
- [Things that do not work yet](#things-that-do-not-work-yet)

---

## Playback tab

![The Playback tab](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/playback-page.jpg)

More about this tab: [Loading Songs and Tracks](Loading-Songs-and-Tracks).

### Performance

| Setting | Range | Default |
| --- | --- | --- |
| Pedal Style | None, PedalAI, Adaptive, Rhythmic, Harmonic | PedalAI |
| Generate Pedal Events Before Humanizing | on / off | on |
| Transpose | -24 to 24 | 0 |

**Pedal Style** picks how the sustain pedal (the spacebar) is used.

- **None.** No pedal at all.
- **PedalAI.** HuMidi's smart pedal. See [PedalAI](#pedalai-and-the-threshold-curves) below.
- **Adaptive.** Follows the left hand and lifts and presses the pedal when the notes change in a way that would sound muddy.
- **Rhythmic.** Presses the pedal along with the rhythm of the left hand.
- **Harmonic.** Changes the pedal when the bass note changes.

**Generate Pedal Events Before Humanizing.**
- On: the pedal is made from the notes as they are written. The pedal stays on the beat, even if the notes are played a bit early or late.
- Off: the pedal is made from the notes after they are made less perfect, so it follows them.

**Transpose** is supposed to move the whole song up or down. It does not work yet. See [Things that do not work yet](#things-that-do-not-work-yet).

The Reset button on the card puts all three back to their defaults.

### Options

| Setting | Default |
| --- | --- |
| 88-Key Layout | off |
| Countdown | on |
| Release Spacebar at Start | off |
| Debug Output | off |

- **88-Key Layout.** Off uses the normal 61-key piano. On uses the bigger 88-key piano. If a note is too high or too low for the piano you picked, HuMidi moves it up or down by whole octaves until it fits, so no note gets lost. The visualizer changes with this setting too.
- **Countdown.** Counts down ("Get ready, 3, 2, 1") before the song starts, so you have time to click into Roblox.
- **Release Spacebar at Start.** Lets go of the spacebar when the song starts. Turn it on if the pedal got stuck from an earlier run.
- **Debug Output.** It is saved, but it does not do anything yet.

### Tempo

| Setting | Range | Default |
| --- | --- | --- |
| Tempo | 10% to 500% | 100% |

Changes how fast the song goes. 100% is normal speed, 50% is half speed and 200% is double speed. The box called Previous BPM shows how fast the song was written, and Resulting BPM shows how fast it will play. You can also type the BPM you want into Resulting BPM.

### PedalAI and the threshold curves

PedalAI is HuMidi's own pedal system. It was trained by smyGitt for HuMidi. It uses a bidirectional LSTM, which is a kind of neural network that looks at a whole song, both forward and backward, to understand it. For every moment of the song, it gives a score for how much the pedal should be down.

Then two lines decide what the pedal does:

- **On line (green).** When the score goes above this line, the pedal goes down.
- **Off line (red).** When the score goes below this line, the pedal comes up.

**Threshold curves.** In most programs, a line like this would be one fixed number. In HuMidi the lines are curves that change as the song goes on. A calm part and a busy part can use different settings. HuMidi makes the curves for you automatically for every song. It uses Otsu's method, which is a classic way to split values into a low group and a high group, and it uses it over small stretches of the song one after another, so the curves follow the song. After that you can change them yourself in the curve editor: add points, drag them around, zoom in, and watch the pedal-down parts update right away. The curve system, the way the automatic curves are made, and the live preview are all HuMidi's own design.

What is on the card:

- **Generate pedal events / Regenerate.** Makes the pedal again with the current curves. You need a Pedal Style that is not None.
- **Edit curves.** Opens the curve editor.
- **Reset.** Brings back the automatic curves.
- **Statistics.** Shows the average, shortest and longest time the pedal is held, and how many times it is pressed per minute.
- **Warnings.** Show up when the pedal is pressed too much or held for too long.

The curves are saved with the song. Reset All Settings does not touch them.

---

## Humanize tab

![The Humanize tab](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/humanize-all-on.jpg)

More about this tab: [Humanization](Humanization).

Humanize is what makes a song sound like a real person is playing it. These settings change the song itself, so they use the Apply bar. Each card has its own Reset button.

### General settings

| Setting | Default |
| --- | --- |
| Humanize all | off |
| Simulate Hands | off |
| Chord Roll | off |

- **Humanize all.** One switch for everything. It is only on when every humanize feature is on. Switching it on or off changes them all at once. The amounts you picked stay.
- **Simulate Hands.** Decides which hand plays each note. Off: every note goes to the left or right hand depending on how high or low it is. On: HuMidi looks at each chord and gives the whole chord to one hand. Hand Drift and the Adaptive, Rhythmic and Harmonic pedals use this.
- **Chord Roll.** The notes in a chord start a tiny bit apart, usually from the bottom up, like a real hand pressing keys, instead of all at the exact same moment.

### Timing & feel

| Setting | Range | Default |
| --- | --- | --- |
| Vary Timing | on / off | off |
| Timing variance | 0 to 0.1 s | 0.01 s |
| Vary Articulation | on / off | off |
| Articulation | 50% to 100% | 95% |
| Tempo Sway | on / off | off |
| Sway intensity | 0 to 0.1 s | 0.015 s |
| Invert Sway | on / off | off |

- **Vary Timing.** Each chord starts a little early or a little late. It is random and it is different every time you press Apply. Timing variance is how big the difference can be.
- **Vary Articulation.** Notes are not always held for their full length. Lower numbers sound short and bouncy. Higher numbers sound smooth and connected.
- **Tempo Sway.** The speed of the song moves a little bit, like a person speeding up and slowing down without noticing. Sway intensity is how much. HuMidi changes the amount depending on how fast or slow each part of the song is.
- **Invert Sway.** Flips how the sway treats fast and slow parts. You can only use it when Tempo Sway is on.

### Hands & imperfection

| Setting | Range | Default |
| --- | --- | --- |
| Hand Drift | on / off | off |
| Drift carry-over | 0% to 100% | 25% |
| Mistake Chance | on / off | off |
| Mistake percentage | 0% to 10% | 0.5% |

- **Hand Drift.** Each hand slowly gets a little out of time with the other one. Whenever both hands play together, they are pulled back toward each other. Drift carry-over is how much of the drift stays each time. 0% keeps the hands together, and bigger numbers let them drift further apart.
- **Mistake Chance.** Sometimes a note is played on the key next to it instead. Mistake percentage is how often that happens. The visualizer shows the key that was really played.

---

## Settings tab

The Settings tab has five pages: Display, Files, Hotkey, System and Privacy. Small info icons next to a setting explain it.

### Display

![The Display page](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/settings-display.jpg)

**Window**

| Setting | Range | Default |
| --- | --- | --- |
| Always on Top | on / off | off |
| Opacity | 20% to 100% | 100% |
| Show Status Text | on / off | off |

- **Always on Top.** Keeps HuMidi in front of your other windows. It does not work on Wayland.
- **Opacity.** Makes the window see-through. On Linux it only makes the window darker.
- **Show Status Text.** Shows words next to the status light at the bottom.

**Visualizer**

| Setting | Default |
| --- | --- |
| Show Timeline | on |
| Horizontal Scrolling | on |
| Show Piano | on |
| Show Piano Pedal | on |
| Switch to Visualizer on Play | on |

- **Show Timeline.** Shows the notes. If both Show Timeline and Show Piano are off, the Visualizer tab is turned off.
- **Horizontal Scrolling.** On: notes move sideways. Off: notes fall from the top.
- **Show Piano.** Shows the keyboard under the notes.
- **Show Piano Pedal.** Shows when the pedal is down on the keyboard.
- **Switch to Visualizer on Play.** Jumps to the Visualizer when a song starts.

**Saved Songs**

| Setting | Range | Default |
| --- | --- | --- |
| Max visible saves | 1 to 100 | 20 |

How many saves show in the Saved Songs list. The Load Save window always shows all of them.

**Appearance**

| Setting | What it is |
| --- | --- |
| Theme | Midnight, Light, Hatsune Miku, Kasane Teto, and themes you make |
| Customize... | Opens the theme editor |

In the theme editor you can make, rename, delete, import and export themes. A theme has colors, and it can also have a picture for the bottom bar. You can zoom the picture as much as you like (like 1.1x or 6.7x) and move it with the X and Y boxes. If you change a built-in theme, HuMidi makes a copy for you.

### Files

![The Files page](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/settings-files.jpg)

| Setting | What it is |
| --- | --- |
| Save Directory | The folder where your saved songs are kept |
| MIDI Directory | The folder the file picker opens in |
| Themes File | The file that holds your own themes. Browse moves it. |

Each row has an Open button (opens the folder) and a Browse button (picks a new place).

### Hotkey

![The Hotkey page](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/settings-hotkey.jpg)

More about hotkeys: [Hotkeys](Hotkeys).

| Setting | Default |
| --- | --- |
| Playback Toggle | F6 |
| Save Playback | Ctrl+S |

Press Change, then press the keys you want. The hotkeys work even when you are in another window, like Roblox. Playback Toggle starts the song, or pauses and resumes it. Save Playback saves the song.

**Always listen to keys (Linux).** On by default, and only on Linux. HuMidi reads your keyboard directly so the hotkeys work in every window, even on Wayland. The downside is that HuMidi can see every key you press. If you turn it off, HuMidi uses an older method.

### System

![The System page](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/settings-system.jpg)

| Setting | Range | Default |
| --- | --- | --- |
| Automatically check for updates | on / off | off |
| Pedal Prompt Threshold | 1 to 200 | 8 |

- **Automatically check for updates.** When HuMidi starts, it checks GitHub for a new version and tells you. It never installs anything by itself. **Check Now** does the same check right away. On a new install, HuMidi asks you once if you want this on.
- **Pedal Prompt Threshold.** It is saved, but it does not do anything yet.
- **Reset All Settings.** Puts every playback and humanize setting back to its default. It does not touch the PedalAI curves or the Settings tab.

### Privacy

![The Privacy page](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/settings-privacy.jpg)

| Setting | Default |
| --- | --- |
| Redact file paths | on |

Shows only file names, not full folder paths, in the Debug log. It is on by default. Keep it on before you share a log with someone. See [Debug and Logs](Debug-and-Logs).

### Platform icons

Next to every setting in the Settings tab are small icons for the systems it works on. A triangle means it works on some systems of that type but not all. A cross means it is not available there.

---

## How the settings work together

- **Hands.** Simulate Hands changes which hand gets which note. Hand Drift and some pedal styles depend on that.
- **Timing settings stack.** Vary Timing, Chord Roll, Hand Drift and Tempo Sway all move notes in time, and they add up. If you want a very tight sound, keep Timing variance small and leave Hand Drift off.
- **Pedal and humanize.** If Generate Pedal Events Before Humanizing is on, the pedal stays on the written beat. Turn it off if you want the pedal to follow notes that were changed a lot.
- **Pedal style and curves.** Only PedalAI has curves. If you pick another pedal style, the curve chart goes away.
- **Reset buttons.** A card's Reset button only changes that card. Reset All Settings changes every playback and humanize setting.

## Things that do not work yet

- **Transpose** does nothing yet.
- **Debug Output** and **Pedal Prompt Threshold** are saved, but they do not do anything yet.
- **Always on Top** does not work on Wayland, and window opacity does not work on Linux.
- HuMidi only opens `.mid` files, and it works best with piano-only files.
