# Humanization

A song played by a computer is perfect. Every note starts exactly on time, lasts exactly as long as written, and both hands move together. That is why it sounds like a robot.

HuMidi's humanization makes small changes to the song so it sounds like a real person is playing. You choose which changes to use and how big they are.

![The Humanize tab with everything on](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/humanize-all-on.jpg)

You find all of this on the **Humanize** tab of the Playback page. It has three cards.

With every switch off (the default), the tab looks like this:

![The Humanize tab with everything off](https://raw.githubusercontent.com/wiki/smyGitt/HuMidi-Roblox-Piano-Autoplayer/images/humanize-page.jpg)

## How it works

- Every setting has its own **switch** and, where it makes sense, its own **amount**.
- The changes are **random**, and HuMidi picks new random values every time you press **Apply**. The same song sounds a little different each time you make it.
- HuMidi plays the **left hand and the right hand separately**, so the two hands can differ from each other like a real player's hands.
- The changes happen when the song is made, not while it plays. That is why a change brings up the [Apply bar](Getting-Started#the-apply-bar).
- Every card has a **Reset** button. It puts that card back to its defaults.

## General settings

| Setting | Default | What it does |
| --- | --- | --- |
| Humanize all | off | One switch that turns every humanize feature on or off. The amounts you picked stay. |
| Simulate Hands | off | Decides which hand plays each note by looking at whole chords. |
| Chord Roll | off | The notes of a chord start a tiny bit apart, like a real hand. |

**Humanize all** shows as on only when every feature below is on.

**Simulate Hands.** Every note has to be given to a hand. With the switch off, a note goes to the left hand if it is lower than middle C and to the right hand if it is not, one note at a time. With the switch on, HuMidi looks at each chord and gives the whole chord to one hand, so chords stay together. Hand Drift and some pedal styles use these hands. Notes that you gave to a hand in the track window keep that hand.

**Chord Roll.** A real hand cannot press a whole chord in the same instant. With this on, the notes in a chord start a few thousandths of a second apart, usually from the bottom up, and sometimes from the top down.

## Timing and feel

| Setting | Range | Default |
| --- | --- | --- |
| Vary Timing | on / off | off |
| Timing variance | 0 to 0.1 s | 0.01 s |
| Vary Articulation | on / off | off |
| Articulation | 50% to 100% | 95% |
| Tempo Sway | on / off | off |
| Sway intensity | 0 to 0.1 s | 0.015 s |
| Invert Sway | on / off | off |

**Vary Timing.** Each chord starts a little early or a little late, by a random amount. Timing variance is how big the difference can be. A small number sounds tidy. A big number sounds loose, like a beginner.

**Vary Articulation.** Real players do not hold every note for its full length. This setting holds each chord for a slightly different share of its written length. The Articulation number is the top of that share. A lower number sounds short and bouncy (staccato). A higher number sounds smooth and connected (legato). Notes never get shorter than a tiny minimum, so they always make a sound.

**Tempo Sway.** A person does not keep a perfectly steady speed. With this on, the speed moves a little as the song goes, in smooth arcs over each part of the song. Sway intensity is how far it moves. HuMidi uses less sway in fast parts and more in slow parts.

**Invert Sway.** Turns that around, so fast parts sway more and slow parts sway less. You can only use it while Tempo Sway is on.

## Hands and imperfection

| Setting | Range | Default |
| --- | --- | --- |
| Hand Drift | on / off | off |
| Drift carry-over | 0% to 100% | 25% |
| Mistake Chance | on / off | off |
| Mistake percentage | 0% to 10% | 0.5% |

**Hand Drift.** Each hand slowly gets a little out of time, on its own. Whenever both hands play at the same moment, HuMidi pulls them back toward each other. Drift carry-over is how much of the drift is kept each time. At 0% the hands are put back together at every shared moment. At 100% they are never pulled back, so the drift keeps growing. The default, 25%, lets the hands wander a little and then come back.

This needs notes in both hands. A song with only one hand has nothing to pull the hand back, so the drift just builds up.

**Mistake Chance.** Sometimes a note is played on a key next to the right one. Mistake percentage is how often that happens. The wrong key is one or two semitones away from the right one. The visualizer shows the key that was really pressed.

## Some starting points

These are only suggestions. Try your own.

| Feel | Try |
| --- | --- |
| Neat and careful | Vary Timing at 0.005 s, Vary Articulation at 95%, everything else off. |
| Natural | Humanize all on, with the default amounts. |
| Loose and playful | Vary Timing at 0.03 s, Vary Articulation at 85%, Tempo Sway at 0.04 s, Hand Drift at 50%, Mistake Chance at 1%. |

## How settings affect each other

- **Timing settings add up.** Vary Timing, Chord Roll, Hand Drift and Tempo Sway all move notes in time. For a very tight sound, keep Timing variance small and leave Hand Drift off.
- **Simulate Hands changes more than hands.** Hand Drift and the Adaptive, Rhythmic and Harmonic pedals use the hands, so changing it changes them too.
- **The pedal can follow the humanized notes or not.** See Generate Pedal Events Before Humanizing in [Sustain Pedal and PedalAI](Sustain-Pedal-and-PedalAI).

## Where to find the numbers

Every range and default is also in the [Settings Guide](Settings-Reference). The ideas behind these settings are described in [How HuMidi Works](How-HuMidi-Works).
