# Sustain pedal and PedalAI

On a real piano, the sustain pedal lets the notes ring after you let go of the keys. Roblox pianos use the **spacebar** for it. HuMidi presses and releases the spacebar for you.

When and how long to hold the pedal makes a big difference. Too much and the song turns into mush. Too little and it sounds dry. HuMidi has five pedal styles to choose from.

## Choosing a pedal style

Pick the style on the Playback tab, in the Performance card, under **Pedal Style**. The default is PedalAI.

| Style | How it works |
| --- | --- |
| **None** | No pedal at all. |
| **PedalAI** | A trained model listens to the whole song and decides. You can edit its thresholds. |
| **Adaptive** | Follows the left hand. It lifts and presses the pedal when the notes or the harmony would sound muddy, and when there is a gap in the music. |
| **Rhythmic** | Presses the pedal along with the rhythm of the left hand. |
| **Harmonic** | Changes the pedal when the bass note changes. |

PedalAI or Adaptive is recommended. Rhythmic and Harmonic are simple styles that work part by part through the song.

When you choose a style, press **Generate pedal events** on the PedalAI card to make the pedal. The button is greyed out when the style is None, or when the song is not ready yet.

### Generate Pedal Events Before Humanizing

This switch is in the same card. It decides which notes the pedal is made from.

- **On (default).** The pedal is made from the notes as they are written. It stays on the beat, even if the played notes are a little early or late.
- **Off.** The pedal is made from the notes after humanizing, so it follows them.

## PedalAI

![The PedalAI card](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/pedalai-card.jpg)

PedalAI is HuMidi's own pedal system. It was designed and trained for HuMidi by smyGitt. The picture above is the PedalAI card after PedalAI made the pedal for a real MIDI file (a piano piece of about three and a half minutes). The colors follow your [theme](Themes), so yours may look different.

### What you see on the card

- **Statistics box.** The average, shortest and longest time the pedal is held, and how many times it is pressed each minute.
- **Regenerate.** Makes the pedal again, using the current curves.
- **The chart.** The wavy line shows how sure PedalAI is, moment by moment, that the pedal should be down. The shaded stripes are the stretches where the pedal ends up being held down. The two smooth lines are the **On threshold** and the **Off threshold**. The key under the chart shows which color is which.
- **Info icon.** Explains the two thresholds.
- **Pencil icon.** Opens the curve editor.
- **Reset icon.** Puts back the automatic curves.

A warning shows up in the title when something looks wrong:

- **"Pedal chattering detected."** The pedal is pressed too often or for too short a time.
- **"Pedal holds too long or too sparse."** The pedal is pressed too rarely or held for too long.

### The two thresholds

PedalAI gives a score for every moment of the song. The score says how much the pedal should be down.

- When the score goes **above the On line**, the pedal goes down.
- When the score goes **below the Off line**, the pedal comes up.

The Off line is never allowed to go above the On line.

### Threshold curves

In HuMidi, the On and Off lines are not single numbers. They are **curves** that change over the song. A quiet part and a busy part of the same song can use different settings.

HuMidi makes the curves for you. You do not have to touch them. When you want more control, you can edit them.

### The curve editor

![The curve editor](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/curve-editor.jpg)

Click the pencil icon on the PedalAI card to open it. The square dots are the points of the curves.

| Do this | To get this |
| --- | --- |
| Drag a dot | Move it in time and up or down. |
| Double click on a line | Add a new dot there. |
| Right click on a dot | Remove it. |
| Scroll the mouse wheel | Zoom in and out. |
| Drag the background | Move the view when you are zoomed in. |
| Reset zoom button | Show the whole song again. |
| Show exact numbers switch | Show the exact time and value of a dot while you drag it. |

The shaded pedal parts change while you drag, so you can see the result right away. When you are done, close the window and press **Apply**. HuMidi makes the pedal again with your curves.

Your curves are saved with the song. **Reset** on the card brings back the automatic curves from the first time the pedal was made for that song.

### Older saves

Saves from before version 2.1.1 had a single On number and a single Off number. When you load one, HuMidi turns them into two flat lines and shows a short "Older save" notice.

## The other styles

These styles do not use a trained model, so they do not have a chart or curves.

- **Adaptive** is rule based. It starts the pedal at the first low note, and lifts it when there is a gap, or when the next low note would clash with the one before it. It follows the left hand, and uses the right hand if the song has no left hand.
- **Rhythmic** presses the pedal on every left hand chord and lifts it when that chord ends.
- **Harmonic** changes the pedal whenever the bass note changes.

## Tips

- If the pedal sounds muddy or the card shows a warning, try editing the curves, or try Adaptive.
- Use PedalAI for most songs. It is the style that looks at the whole song at once.
- To make the pedal follow a very loose performance, turn off "Generate Pedal Events Before Humanizing".

For how PedalAI is built, see [How HuMidi Works](How-HuMidi-Works).
