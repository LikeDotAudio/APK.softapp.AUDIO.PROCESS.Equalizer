# Parametric Equalizer — user manual

## Purpose
It is the equalizer of each channel. It has a low shelf, a mid peak and a high shelf. A wider panel can add free bands. There is one unit for each pad.

This repository holds the tile and a notice page. The effect itself is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Use the APK.audio portal. The page takes its colors from the portal.
- Lower your monitor level before you change an effect.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

There are three ways to open the effect:
- Click the tile. It opens the desk window (route `#/equalizer`).
- Click the desktop icon `Parametric Equalizer`. It opens the faceplate alone.
- Open `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/eq` for the whole Sampler with the faceplate.

## How to operate
CAUTION: A large level or gain value can make loud sound. Start at a low monitor level.

1. Open the tile `Parametric Equalizer` on the Launch Pad.
2. Set `LO FREQ`, then set `LOW`.
3. Set `MID FREQ` and `MID Q`, then set `MID`.
4. Set `HI FREQ`, then set `HIGH`.
5. Read the graph to check the shape.

## The screen
The faceplate, from the Mixer page (`OS/Mixer/index.html?fx=eq`):

![Parametric Equalizer faceplate drawn by the Sampler](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Equalizer-faceplate.png)

- A response graph from 20 Hz to 20 kHz.
- Sliders: `LOW`, `LO FREQ`, `MID`, `MID FREQ`, `MID Q`, `HIGH`, `HI FREQ`.

The notice page of this repository, which a browser shows if you open the folder:

![Notice page of AUDIO.PROCESS.Equalizer](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Equalizer-pointer-page.png)

The notice page has a link to the Sampler and a `?` button. Press `F1` to read the inputs, outputs and controls.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| A band has no effect | A very small gain builds no filter | Set more gain |
| A console trim does not move the graph | No broker on a local address, or wrong pad | Check the topic `APK.audio/Gui/DrumKit/<pad>/eq/<key>` |
| The notice page has no colors | You opened the file from disk | Open it through the portal |
| The tile opens a notice and not the effect | The `route` key is missing or wrong | Set `route` to `#/equalizer` in `display.json` |

## Limits
- This repository has no audio engine. It cannot process sound alone.
- The effect settings stay in the browser. Another browser does not see them.
