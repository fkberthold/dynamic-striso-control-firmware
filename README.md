# A new synthesizer for the Striso

The [Striso](https://www.striso.org) is an instrument that feels how hard you press each key and where your finger sits on it. This is my fork of its firmware, with the built-in synthesizer replaced by one I wrote in [Faust](https://faust.grame.fr).

**[Listen to it](https://raw.githubusercontent.com/fkberthold/dynamic-striso-control-firmware/main/doc/synth-demo.mp3)** (21 seconds). I don't have a Striso anymore, so this is the real synth code running on a computer with scripted finger movements.

## Playing it

- Press harder or softer to change the volume while the note sounds.
- Slide your finger forward or back to change the timbre.
- Slide left or right to bend the pitch.
- Tap a key and it rings like a plucked string.

## How it works

The synth is all in [`synth.dsp`](synth.dsp), about 450 lines.

- **Volume:** a state machine with seven states decides whether a note is starting, held, released or plucked. It works from the pressure and speed of your finger.
- **Timbre:** each note blends a triangle wave with a sawtooth. A little noise softens the start, and lower octaves fill it out.
- **Speed:** the Striso's processor is small, so the wave shapes and curves are looked up from tables instead of calculated for each sample.
- **Drum:** there's also a drum you play by jerking the whole instrument. It still has some static in it.

## Credit

The firmware is the work of Piers Titus van der Torren and the [Striso project](https://github.com/striso/striso-control-firmware). I wrote the synthesizer in `synth.dsp`, apart from the library imports and the inputs it reads from the keys and sensors. The original README follows.

---

[![latest release](https://img.shields.io/github/v/release/striso/striso-control-firmware)](https://github.com/striso/striso-control-firmware/releases/latest)

# Striso Control Firmware

This repository contains the firmware source code for the Striso board MPE MIDI controller. More information can be found on www.striso.org.

## Updating firmware

The latest release can be found on https://github.com/striso/striso-control-firmware/releases/latest.

To update the Striso board firmware plug in the Striso board with the config (square) button pressed, now it should attach as a flash drive. To update the firmware just copy the new .uf2 file to this drive, after which the device automatically reboots. The current firmware version can be found in INFO_FW.TXT, and can be backupped by copying CURRENT.UF2.

The UF2 bootloader can be found on https://github.com/striso/uf2-ChibiOS.

## Build requirements

- gcc-arm-none-eabi
- faust (when synthesizer is modified)
- git (for version number)
- python3 (for uf2 file creation)
