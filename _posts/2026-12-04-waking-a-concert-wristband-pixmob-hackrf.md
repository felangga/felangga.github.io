---
title: "Waking a Concert Wristband: Reverse Engineering the PixMob Tourmaline with a HackRF"
date: 2026-12-04 09:00:00 +07:00
categories:
- Radio
- Reverse Engineering
tags:
- HackRF
- SDR
- OOK
- 433 MHz
- PixMob
- YD2UFV
layout: post
toc: true
---

Concert LED wristbands usually end up in a drawer. The battery still has charge, the LEDs still work,
but once the show is over nobody can light them again, because the thing that controls them is not a
button on the band. It is a transmitter somewhere at the side of the stage. I happen to own one PixMob
band marked `TOURMALINE v0.5.4` and one idle HackRF One, so I went looking for a way to make it light
up on demand.

What makes it interesting is that PixMob publishes nothing about any of this. Every number in this
post came from reading the chip inside the band, measuring, and firing signals at it until it
responded.

## The hardware

- PixMob Tourmaline v0.5.4, model `W-4-RGB-*`, part of the Waveband 4 line
- HackRF One, a radio that can both receive and transmit from 1 MHz to 6 GHz
- A Linux laptop

A HackRF is roughly a sound card for radio waves. Software produces whatever waveform you want and
the hardware puts it on the air. It is not a powerful transmitter, and that matters later.

## First lesson: read the crystal, do not guess the band

My first guess was wrong. I assumed 915 MHz, because the same product line sold in the United States
runs there. It does not work that way.

Inside the band there is a small metal can, a crystal, printed **27.13827 MHz**. A crystal is the
heartbeat of a radio: from that number the receiver chip derives the frequency it can actually hear.
The arithmetic is simple:

```
carrier = (crystal x 16) - 330 kHz
        = 434.2123 MHz - 0.33 MHz
        = 433.92 MHz
```

![Where 433.92 MHz comes from](/assets/img/pixmob-hackrf/01-frekuensi.png)

The 330 kHz offset is not arbitrary. The receiver, a CMT2210LH, is a superheterodyne: it mixes the
incoming signal against an internal oscillator, and the difference always lands near that number.
What matters here is that the transmitter has to sit exactly on **433.92 MHz**. Being 100 kHz off
puts you outside the chip's receive window.

The other multiples make no sense with this crystal. Times 32 gives 868 MHz, which belongs to the
European variant with a different crystal. Times 35 gives 949 MHz, outside every free band. Only the
times 16 path lands on a legal frequency.

## The waveform: on and off

There is no clever modulation here. The carrier is simply switched on and off following a bit
pattern. This is **OOK, on-off keying**, the oldest and cheapest way to move data over radio.

![Signal shape and message layout](/assets/img/pixmob-hackrf/02-sinyal.png)

Each bit lasts **510 microseconds**, sent LSB first, no Manchester coding, no sync word. One message
is two `0xAA` preamble bytes followed by nine payload bytes.

The payload is the interesting part:

| Byte | Meaning |
|---|---|
| D0, D8 | integrity check, two halves of a checksum |
| D1 | almost always 0 |
| G, R, B | colour, 6 bits each |
| D5, D6 | motion: slow fade, blink, rise |
| 0 | unused |

Colour is stored in 6 bits, not 8. That means a slider value of 255 maps to 63, and the dimmest few
steps emit no visible light at all.

The awkward part is D0 and D8. They are check bytes and nobody has published the polynomial behind
them. Get either wrong and the band stays dark even though the frame looks perfectly clean on a
scope. For my experiments I reused payloads that other people had already captured and proven,
rather than inventing my own.

## Firing it from the laptop

The chain: payload becomes a symbol table, symbols become a bit stream, bits become a waveform, the
waveform goes to the HackRF.

```bash
hackrf_transfer -t frame.iq8 -f 433920000 -s 4000000 -a 1 -x 47
```

Every argument matters:

- `433920000` the carrier
- `4000000` sample rate, fine enough for a 510 microsecond bit
- `-x 47` gain inside the HackRF, valid range 0 to 47
- `-a 1` extra amplifier on

## Three things that cost me the most time

None of these were about frequency.

**1. The band forgets its colour after 120 milliseconds.** Once 120 ms pass without a new frame, the
LED goes dark. You cannot send one command and walk away. It has to be repeated continuously. If your
script sends one burst, exits, and the next process starts 200 ms later, you get lit, dark, lit,
which looks exactly like a wrong frequency. The fix is streaming samples into a FIFO so a single
`hackrf_transfer` process runs uninterrupted.

**2. The band sleeps, and it sleeps deeply.** For two minutes after the battery is inserted the
receiver is fully live. After that it sleeps and wakes for only 250 ms every 30 seconds. So a freshly
powered band is the easy window. Later, you need to transmit continuously for at least 30 seconds to
land on a wake window by luck.

**3. Out-of-range gain fails silently.** I started with `-x 62`, because that was the largest number I
saw in an example. libhackrf rejects anything above 47:

```c
if (value > 47) { return HACKRF_ERROR_INVALID_PARAM; }
```

It is not clamped to 47. The call fails, the gain stays at zero, and `hackrf_transfer` ignores the
return value and transmits anyway. The only thing lighting the band at that point was the extra
amplifier. Switching to a valid `-x 47` was what finally put real power on the air.

One more: not every valid payload looks like "on". The `fade` animations end black and stop there, so
the band appears dead while it is actually waiting for the next command. For a plain "stay lit" job,
use `blink`.

## The power is small, and that is expected

HackRF One is not a transmitter. Per the specs, from 10 MHz to 2 GHz the absolute maximum is roughly
5 to 15 dBm, and it falls as frequency rises. At 433 MHz with full gain you get somewhere around 10
to 30 milliwatts. The stock antenna is equally modest.

The practical result is that the band has to be close, and the two antennas should be parallel. For
real distance you need an external amplifier, and if you add one, add a low-pass filter too, because
a square-wave signal from an SDR is rich in harmonics.

On legality: 433.92 MHz sits in the 70 cm band, and in Indonesia that band is open to licensed radio
amateurs. I transmitted as YD2UFV, at power far below the limit of the licence class.

## Result

The band lights up, and its colour and blink pattern can be changed from the laptop. What was a dead
piece of plastic and metal is now a small controllable pixel.

## What is still open

- **D0 and D8 are unsolved.** Until the checksum is cracked, I can only replay payloads that were
  captured from real hardware. Inventing new colour and motion combinations is not possible yet. That
  is a brute-force job for another day.
- **Group ID.** Waveband products split an audience into groups so different sections of a stadium
  can light separately. It is not obvious where the group lives in this nine byte payload, and my
  band answers every command, which suggests the field is in a byte I have not touched.
- **Range.** An external amplifier and a better antenna would move that 30 milliwatt figure two
  digits up. That is a separate project, and it needs filtering.
