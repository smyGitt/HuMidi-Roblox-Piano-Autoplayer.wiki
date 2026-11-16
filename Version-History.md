# Version history

What changed in each version of HuMidi, newest first. Each version number links to its release page, where you can download it.

## [2.1.3](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v2.1.3), Linux and themes

- **Linux.** HuMidi runs on Linux, with a `.deb` and a `.rpm`. It was tested on Mint and Fedora, on X11 and on Wayland. The hotkeys work on Wayland too.
- **Themes with pictures.** Themes can carry their own picture, with zoom and X and Y controls in the theme editor. Hatsune Miku was redone and Kasane Teto was added as a built-in theme.
- **Settings.** Every setting shows which platforms it works on. The long hint texts moved behind small info icons, and the settings use the full width of the window.
- **Humanize and Translator pages.** They were reorganized. Each humanize section has its own Reset button. Sheets can be saved as text files from the import page and the export page.
- **Visualizer.** Saves that you load now show their pedal in the Visualizer.
- **Smaller things.** The bottom buttons are round and glow when you point at them. The program is called HuMidi on every system. The Saving window warns you when PedalAI has to make the pedal first. The Debug page got a side panel. Pop-up windows no longer get cut off at the edge. The Open buttons in Settings work.
- **macOS.** The app is signed, so Apple silicon Macs stop saying it is "damaged".

## [2.1.2](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v2.1.2), PedalAI retrained

The pedal model was retrained on the credited datasets, along with a round of bug fixes.

## [2.1.1](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v2.1.1), hotkey fix and threshold curves

Fixed the hotkey problem. Added editable pedal threshold curves.

## [2.1.0](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v2.1.0), rewrite in Rust and React

HuMidi was rebuilt from Python on React and Rust, which made it lighter, faster and smaller. Added PedalAI, a trained model that makes the sustain pedal, with thresholds you can change. Added macOS support.

## [2.0](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v2.0), humanization and performance

A set of separate controls for velocity, articulation and timing variance, and a hand drift system with a decay setting. Added presets for saving and loading playback settings, a transpose slider, an update checker and theme customization. The engine was also tightened up.

## [1.3](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v1.3), overlay and visualization

Added the interactive timeline, which can jump through a song. Added the overlay mode, with adjustable window opacity and an always-on-top switch, and hotkeys you can change, so HuMidi can run in the background while you play.

## [1.2](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v1.2), logic and settings

Added saved settings that load when the program starts and save when you press play. Added an option to invert the tempo sway. The window was rearranged, the humanize settings were tuned and the pedal logic got better.

## [1.1](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/v1.1), performance and theory

Fixed bugs in playback and added 88-key support. Improved the look and the speed. The logic was reworked to follow music theory, which made it more accurate.

## [1.0](https://github.com/smyGitt/HuMidi-Roblox-Piano-Autoplayer/releases/tag/Release), the GUI release

The first major release. It turned a hard-to-use command line script into a program with a window, where you switch options on and off, load files and play with a click.

## Notes

- For the full details of each release, open its release page.
