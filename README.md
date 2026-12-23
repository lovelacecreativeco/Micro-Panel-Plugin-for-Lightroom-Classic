# Micro Panel Plugin for Lightroom Classic

> Unofficial. Not made, endorsed or supported by Blackmagic Design or Adobe.
>
> Built on [ra100's micro-color-panel-controller](https://github.com/ra100/micro-color-panel-controller), which worked out how to talk to the
> panel. See [Credits](#credits).

Use the DaVinci Resolve Micro Color Panel in Lightroom Classic, and change what every
knob, ring, trackball and key does in a visual editor.

![The layout editor: a picture of the panel with each control's Lightroom job on it, and the selected knob's options on the right](docs/images/editor.png)

[Install](#install) · [Use it](#use-it) · [Change what a control does](#change-what-a-control-does) · [Layers](#layers) · [Settings](#settings) · [Troubleshooting](#troubleshooting)

## Status

Used with the real panel over USB and Bluetooth in Lightroom Classic 16.1 on Windows 11. Not
tried yet: macOS, and every mask command.

## Install

Needs Lightroom Classic 11 or newer and Python 3.9 or newer. Download this repository with
**Code > Download ZIP** and unpack it somewhere permanent, or clone it.

1. In Lightroom: **File > Plug-in Manager > Add**, and choose `MicroPanel.lrplugin` in this
   folder. Leave it here: the plug-in starts `start-bridge.cmd` next to it.
2. The bridge starts with Lightroom. The first start takes a few seconds and needs internet
   access to install `hidapi` into a private `.venv`. It has no window; the Plug-in Manager
   shows whether it is running and has **Start bridge** and **Stop bridge** buttons.
3. Open the editor from **File > Plug-in Extras > Edit panel layout**.

The panel keeps its normal driver, so Resolve still works. While Resolve is the front
window the bridge ignores the panel, and it lets go of the panel when Lightroom and the
editor are closed. To quit the bridge itself, use
**File > Plug-in Extras > Stop panel bridge**; it stays off until you start it or restart Lightroom.

## Use it

1. Connect the panel by USB-C or Bluetooth and open a photo in Lightroom's **Develop** module.
2. Turn a knob. The first one on the left is Blacks, the next is Exposure.
3. Roll a trackball to color the shadows, midtones or highlights. Turn the ring around it for
   their brightness.
4. Push a knob to reset its slider.

The picture at the top of this page is the default layout. The small text is what is printed
on the panel, the bold text is what it does in Lightroom:

| Control | Does |
|---|---|
| Trackballs, rings | Color grading wheels: shadows, midtones, highlights; rings set luminance |
| Knobs, left to right | Blacks, Exposure, Whites, Contrast, Texture, Clarity, Vibrance, Shadows, Highlights, Saturation, Temperature, Tint |
| Push a knob | Reset that slider |
| Shift Down (hold) | Everything moves at a fifth of the speed |
| Shift Up (hold) | Second set: tone curve, Dehaze, sharpening, noise, vignette, grain, straighten |
| OFFSET | Rings become Temperature, Tint, Exposure; right ball is the global wheel |
| USER | Color mixer on the first eight knobs; PLAY / WIPE / GRAB STILL pick hue, saturation, luminance |
| LOOP | Knobs adjust the selected mask |

## Change what a control does

Open the editor from **File > Plug-in Extras > Edit panel layout**. The two dots at the top
turn green when the panel and Lightroom are connected.

1. Click a control in the picture, or just touch it on the panel.
2. Choose its new job on the right. Type in **Search** to find a slider or command.
3. That's it. Changes save by themselves and work right away. **Undo** takes them back.

| Knobs and rings: a slider | Keys: a command, reset, preset or layer |
|---|---|
| <img src="docs/images/assign-knob.png" width="350" alt="Options for a knob, with Dehaze chosen from the list of sliders"> | <img src="docs/images/assign-key.png" width="350" alt="Options for a key, with Copy develop settings chosen from the list of commands"> |
| **Pushing** sets what a push of the knob does. **Speed** is for this control only. | **Nudge slider** moves a slider by a fixed step. **Preset** applies a Develop preset by name. |

A trackball can be a color wheel or move two sliders at once:

<img src="docs/images/assign-trackball.png" width="350" alt="Options for a trackball, set to the shadows color wheel">

Use **Manage** to keep several layouts, or to export one and share it.

## Layers

A layer gives the same controls a second job, like a Shift key. Here the color mixer layer puts
one color on each of the first eight knobs. Dimmed controls work as they do in Base:

![The Mixer: Hue layer in the editor, with a color's hue on each of the first eight knobs](docs/images/layer-mixer.png)

To make your own:

1. Click **+ Add layer** and give it a name.
2. Click each control that should change, then **Change it on this layer**.
3. Go back to **Base**, click the key that should turn the layer on, and choose **Layer**.
4. Pick your layer, and whether it is on **While held** or **Press on, press off**.

<img src="docs/images/assign-layer.png" width="350" alt="Options for the Shift Up key, set to turn on the Shift Up layer while held">

A held layer wins over a switched-on layer, which wins over Base.

## Settings

Click **Settings** at the top right of the editor. Worth setting once:

- **Speeds.** Set knobs, rings and balls to taste. Every assignment also has its own speed.
- **Trackball direction.** Right and up on the ball move right and up on the wheel. Reverse
  or swap the axes if you prefer another feel.
- **Indicator lights.** Only the two shift keys are known. *Indicator lights* steps through
  the others and learns each one when you press the key that is lit.

<img src="docs/images/settings.png" width="480" alt="The Settings window: speeds, key brightness, trackball direction and indicator lights">

Layouts and settings are JSON files in `~/.micro-panel-lightroom`, with `bridge.log`.

## Troubleshooting

- **Nothing happens.** Open the editor at http://127.0.0.1:37463. The line at the top shows
  whether the panel and Lightroom are connected, and the last error.
- **Is it just the battery?** The level is at the top of the editor and in the Plug-in
  Manager. Lightroom shows a warning at 20, 10 and 5 percent, and says when
  charging is complete.
- **The editor does not open.** Click **Start bridge** in the Plug-in Manager.
- **Movement is jerky over Bluetooth.** Move the panel closer to the computer, or use the
  USB-C cable, which is always the smoothest.
- **Lightroom stays disconnected.** Restart Lightroom.
- **After updating these files**, restart Lightroom, and choose **Stop panel bridge** first.

## Limits

- Lightroom Classic only. The cloud-based Lightroom has no plug-in SDK for this.
- Sliders respond in the Develop module only; that is an SDK rule.
- Paste leaves crop, transform, healing, masks and lens blur alone.
- The SDK cannot report the current before/after view, so if you change it with the
  mouse the before/after keys may need a second press.
- MIDI2LR can stay installed; it uses other ports.

## How it works

```
panel --USB/Bluetooth HID--> bridge (Python) --localhost TCP--> MicroPanel.lrplugin (Lua, Lightroom SDK)
                               |
                               +-- layout editor at http://127.0.0.1:37463
```

The Lightroom SDK has no USB access, so a small background program reads the panel and
the plug-in applies the changes through `LrDevelopController`, `LrSelection` and friends.

## Development

`python tests/demo.py` runs the editor against a simulated Lightroom, no hardware needed. The
pictures above were taken that way.
Tests (`pip install pytest lupa hidapi`, then `python -m pytest tests`) run the real plug-in
code in Lua 5.1 and replay `tests/data/davinci_interaction_capture.pcapng` through the whole chain.
See [PROTOCOL.md](PROTOCOL.md) for the panel's reports.

## Credits

- **[ra100](https://github.com/ra100/micro-color-panel-controller)** reverse-engineered the panel and published the notes and the USB recording
  this plug-in was built from. The recording in `tests/data` is theirs. For Blender, or to
  build something else for the panel, start there.
- The plug-in, bridge and layout editor were written for this project with help from Claude.

## License

[MIT](LICENSE). The USB recording is by ra100, also MIT: see [tests/data](tests/data/README.md).

DaVinci Resolve and Blackmagic Design are trademarks of Blackmagic Design Pty Ltd. Adobe,
Lightroom and Photoshop are trademarks of Adobe Inc. They are used here only to say what this
works with.
