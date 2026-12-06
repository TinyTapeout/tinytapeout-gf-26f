<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

A pixel-art cat turns round in the middle of a 640x480 VGA screen while the chip plays a hardstyle-style
beat and a synthesised voice sings a looping melody. Everything is generated on the fly; there is no
frame buffer.

**The cat.** One 36 x 38 pixel-art picture of an orange tabby, 2 bits per pixel (dark brown, brown,
light gold, clear) plus two white eye glints, each pixel drawn as a 12 x 12 block. To turn it, every
frame the chip squeezes the picture sideways by the cosine of the angle: a running sum along each line
works out which picture column each screen pixel shows. For the far half of the turn it shows the
picture mirrored. One turn takes one bar (1.6 s), and only a quarter turn of squeeze values is stored.

**The music.** A loop of the "Oiia Oiia (Spinning Cat)" chiptune: six bars of the lead melody and
drum kit, about 9.6 seconds. A sequencer steps every 6 frames (a 16th note at 150 BPM) through a note
table of up to 128 steps. Each step can start a note and play a kick, snare or hi-hat:

- the lead: a square wave at the note's pitch (the voice can also sing "o", "i" and "a" vowels with
  a hard-synced formant oscillator)
- a kick drum whose pitch drops as it fades, and which makes the cat dip
- a snare and hi-hat made from scrambled oscillator bits

The note table is made from `gen/song.txt` (or a MIDI file) by `gen/make_rom.py`.

**The backgrounds** change every bar: green screen, sparkles on purple, scrolling disco stripes and
flashing checks.

Audio is a PWM signal on `uio[7]`: the mix is compared with the pixel counter, giving a ~98 kHz carrier.

## How to test

1. Plug a Tiny VGA Pmod into the output Pmod (`uo_out`) and a monitor into it.
2. Optionally plug the Tiny Tapeout Audio Pmod into the bidirectional Pmod (`uio`) for sound on `uio[7]`.
3. Set the clock to 25.175 MHz (25 MHz also works on most monitors), then pulse reset.

The song loops when it reaches the end of its note table; the background changes each bar.

## External hardware

- [Tiny VGA Pmod](https://github.com/mole99/tiny-vga) on `uo_out`
- [Tiny Tapeout Audio Pmod](https://github.com/MichaelBell/tt-audio-pmod) on `uio` (optional, for sound)

## Credits

- The OIIA OIIA spinning cat meme. This design is a fan tribute and is not affiliated with its creators.
- The cat picture and the music are based on the 8-bit section of
  [Oiia Oiia in different Bits (Spinning Cat)](https://www.youtube.com/watch?v=CNUCE4oaZnw) by
  músicos cínicos / K0i.
- Inspired by W&W, [OIIA OIIA (Spinning Cat)](https://www.youtube.com/watch?v=IxX_QHay02M).
