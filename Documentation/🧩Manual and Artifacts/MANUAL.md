# Chorus & Flanger — user manual

## Purpose
It widens the stereo image of the tape echo returns. It is an insert inside each of the four tape delays. There is no flanger. There are four units, one in each tape delay.

This repository holds the tile and a notice page. The effect itself is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Use the APK.audio portal. The page takes its colors from the portal.
- Lower your monitor level before you change an effect.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

There are three ways to open the effect:
- Click the tile. It opens the desk window (route `#/chorus`).
- Click the desktop icon `Chorus & Flanger`. It opens the faceplate alone.
- Open `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/chorus` for the whole Sampler with the faceplate.

## How to operate
CAUTION: A large level or gain value can make loud sound. Start at a low monitor level.

1. Open the tile `Chorus & Flanger` on the Launch Pad.
2. Click a `DLY` tab to select a delay.
3. Click button `1`, `2`, `3` or `4`.
4. Hold more than one button for a combined mode.
5. Click `OFF` to bypass.

## The screen
The faceplate, from the Mixer page (`OS/Mixer/index.html?fx=chorus`):

![Chorus & Flanger faceplate drawn by the Sampler](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Chorus-faceplate.png)

- Tabs `DLY 1` to `DLY 4` select the delay that holds the chorus.
- Buttons: `OFF`, `1`, `2`, `3`, `4`.
- Two or more buttons together give more modes. There are no knobs.

The notice page of this repository, which a browser shows if you open the folder:

![Notice page of AUDIO.PROCESS.Chorus](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Chorus-pointer-page.png)

The notice page has a link to the Sampler and a `?` button. Press `F1` to read the inputs, outputs and controls.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| The sound does not change | No signal goes into the selected delay | Raise a delay send on a channel |
| The width is gone in mono | The design cancels in mono | This is correct |
| The notice page has no colors | You opened the file from disk | Open it through the portal |
| The tile opens a notice and not the effect | The `route` key is missing or wrong | Set `route` to `#/chorus` in `display.json` |

## Limits
- This repository has no audio engine. It cannot process sound alone.
- The effect settings stay in the browser. Another browser does not see them.
