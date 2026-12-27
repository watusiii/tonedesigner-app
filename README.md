# TONEDESIGNER

A modular synth in your browser that writes the Tone.js code for whatever you patch.

![ToneDesigner running: the wave, filter and envelope change, then the code panel opens with the matching Tone.js](media/tonedesigner.gif)

**[Play it now](https://watusi.cloud/tonedesigner)** · [Watch the video](https://youtu.be/-FDBI2K49kI)

## Use it in under a minute

1. Open [watusi.cloud/tonedesigner](https://watusi.cloud/tonedesigner). Or clone this repo and open `index.html`. There is nothing to install, but you need to be online: it loads Tone.js and p5.js from the web.
2. Press the power button.
3. Play notes with your computer keyboard. `A` is C3, `S` is D3, `K` is C4. The black keys are on `W E T Y U`.
4. Drag a knob up or down. Pick another wave. The drawing changes with the sound.
5. Click **CODE**, then **COPY CODE**. That is your patch as Tone.js.

To add a module, click **+** and pick one. To patch, drag from an output to an input. To unplug a cable, click it.

## Use the code

The export is only the sound: the modules and how they connect. It has no keyboard and no triggers, so you add your own. If your patch has an envelope it stays silent until you trigger it:

```javascript
envelope1.triggerAttackRelease("8n");
```

`simple-test.html` is a small page that shows an exported patch working with a keyboard on its own.

## What it's for

- Designing a sound by hand for a website, game or tool that uses Tone.js, then pasting it in.
- Learning how a synth voice is built, with every part drawn in front of you.

## Modules

| Module | What it does |
|---|---|
| VCO | Oscillator: sine, square, saw, triangle |
| NOISE | White, pink or brown noise |
| VCF | Filter: low pass, high pass, band pass, notch |
| ENV/VCA | Attack, decay, sustain, release |
| LFO | Slow wave that moves another module's setting |
| REVERB | Decay and wet |
| EQ8 | 8 band knobs, exported as a 3 band Tone.EQ3 |
| MIXER | 8 channels and a master |

How it is built, and how to add a module: [DEVELOPING.md](DEVELOPING.md).

## Credits

Made by [Watusi](https://watusi.cloud) ([@watusiii](https://github.com/watusiii)).

Sound by [Tone.js](https://tonejs.github.io). Drawings by [p5.js](https://p5js.org). The look is inspired by Teenage Engineering and Nothing.

Contact: laervin.lightray@gmail.com · Support: [Ko-fi](https://ko-fi.com/vivacarta)

## License

MIT
