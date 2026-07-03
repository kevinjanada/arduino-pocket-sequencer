# Pocket Sequencer — Build Plan

A self-contained 8-step chiptune sequencer on the Uno. Plays its own sound, no PC needed. Battery-powered.

## Goal recap

- 8 steps, 5 notes (C major pentatonic: C, D, E, G, A)
- 8-bit square wave audio (chiptune aesthetic)
- Pattern programmable live via buttons
- Battery-powered, pocket form factor
- ~3-5 sessions of work, builds on your existing button/LED/Timer skills

## Hardware

### Parts list

| Component | Value | Qty | Source |
|---|---|---|---|
| Tactile button | 6×6 mm | 10 | Same shop as caps |
| LED | 3 mm or 5 mm | 8 | Same shop |
| Resistor | 220 Ω | 8 | LED series resistors |
| Resistor | 1 kΩ | 1 | PWM lowpass filter (substitutes for 4.7 kΩ) |
| Resistor | 10 kΩ | 1 | LM386 gain setting (optional) |
| Cap ceramic | 10 nF | 1 | PWM smoothing (confirmed) |
| Cap ceramic | 100 nF | 2 | Decoupling (1× MCU, 1× LM386) |
| Cap electrolytic | 220 µF | 2 | AC coupling (1× LM386 IN, 1× speaker) |
| Speaker | 8 Ω, 0.5 W | 1 | Same shop |
| LM386 audio amp module | 5V | 1 | Online (AliExpress) or local electronics |
| 6×AAA battery holder | wire leads | 1 | Same shop (replaces 9V battery + snap) |
| AAA battery | 1.5V alkaline | 6 | Convenience store |
| Slide switch | 1P2T (3-pin), ≥200 mA | 1 | On/off (e.g., SS12F15 4mm) |
| Breadboard | 830 tie-points | 1 | — |
| Jumper wires | M-M, M-F | lots | — |

Note: LM386 module is the only part likely not at the local shop. Buy online (~Rp 5-15k).

### Pin allocation

This is a self-contained project. Pin allocation is fixed as below; modify the code if you change pin roles.

| Pin | Function | Notes |
|---|---|---|
| D2 | Step 1 button | Pull-up, button to GND |
| D3 | Step 2 button | |
| D4 | Step 3 button | |
| D5 | Step 4 button | |
| D6 | Step 5 button | |
| D7 | Step 6 button | |
| D8 | Step 7 button | |
| D9 | Step 8 button | |
| D10 | Mode button (cycle note) | |
| D11 | **Audio PWM (Timer2 OC2A)** | Audio out (only timer-PWM pin not in the button range) |
| D12 | Start/Stop button | |
| D13 | Built-in LED + status | Heartbeat indicator |
| A0-A5 | LEDs (8 step indicators) | Each drives one LED + 220Ω to GND |
| A6, A7 | (free, analog-only) | Reserved for future use |
| 5V | Power rail | From battery via switch |
| GND | Common ground | |

Note: D11 is used for audio PWM because it's the only timer-PWM pin not in the button range (D2-D9). The sequencer doesn't need SPI.

### Audio signal chain

```
            +5V
             |
             |
  D11 PWM ---+---[1kΩ]---+---[10nF]--- GND
  (Timer2)               |
                         +---[220µF]---+--- LM386 IN
                                          |
                                          +---[100nF]--- GND  (decoupling)
                                          |
                                          +---[10kΩ]--- LM386 GAIN pin  (skipped in v1)
                                          |
                                      LM386 OUT
                                          |
                                          +---[220µF]--- speaker (+)
                                                             |
                                                          speaker (-)
                                                             |
                                                            GND
```

Cutoffs:
- 10nF + 1kΩ lowpass: ~16 kHz (removes most 62 kHz PWM carrier, ~12 dB attenuation; audio up to ~10 kHz passes)
- 220µF + LM386 input (~10kΩ): 0.07 Hz (full audio passes)
- 220µF + 8Ω speaker: 90 Hz (preserves bass down to 90 Hz)
- LM386 gain: 20× (default, no cap on GAIN pin). v1 skips the GAIN cap; can add 10kΩ + 220µF later for 200× gain if too quiet.

### Why 1kΩ instead of 4.7kΩ

The 4.7kΩ would give a 3.4 kHz cutoff (kills more carrier, but muffles highs). With only 220Ω/1kΩ/10kΩ available, two options:

| R | C | Cutoff | Trade |
|---|---|---|---|
| 1 kΩ | 10 nF | **16 kHz** | Bright sound, ~12 dB carrier attenuation, some 62 kHz hiss (chiptune-like) |
| 10 kΩ | 10 nF | 1.6 kHz | Muffled sound, ~32 dB carrier attenuation, very clean but dull |

**Picked 1kΩ**: chiptune benefits from brightness, 12 dB carrier attenuation is acceptable, harmonics in audio content up to 10 kHz pass through. If buzz is too noticeable in v1, swap to 10kΩ + 10nF in v2.

### Power chain

```
6×AAA holder ---[red/+]---[switch]---+--- 5V rail (MCU, LM386 VCC, button pull-ups)
                  [black/-]-----------+--- GND
```

6 × 1.5V AAA = 9V. Holder's red wire = +, black wire = −. Slide switch (1P2T) wired so one position = ON, the other = OFF (unused throw left floating or tied to GND).

The Uno's onboard 5V regulator handles 9V → 5V. Don't bypass it for this project. Battery life: ~8-15 hours (AAA ~1000-1200 mAh vs 9V battery ~550 mAh).

## Code structure

5 modules, ~250-400 lines total bare-metal AVR C.

### 1. `main.c`
- Initialize all modules
- Main loop: poll buttons, update pattern, drive audio
- Heartbeat LED

### 2. `buttons.c` / `buttons.h`
- `buttons_init()` — set DDRx, PORTx for input + pull-up
- `buttons_read()` — return 10-bit mask of pressed buttons
- Debounce in software (50 ms timer)

### 3. `leds.c` / `leds.h`
- `leds_init()` — set DDRx for output
- `leds_set_step(step)` — light step LED, clear others
- `leds_show_pattern(pattern, current_step)` — show active steps dim + current step bright

### 4. `audio.c` / `audio.h`
- `audio_init()` — configure Timer2 for fast PWM on D11 (OC2A)
- `audio_play(freq_hz)` — set OCR2A for given frequency
- `audio_stop()` — silence
- Lookup table: note → frequency (C4=262 Hz, D4=294, E4=330, G4=392, A4=440)

### 5. `sequencer.c` / `sequencer.h`
- `sequencer_init()` — start Timer1 ISR for clock
- `sequencer_start()` / `sequencer_stop()`
- `sequencer_set_bpm(bpm)` — set Timer1 compare value
- Pattern state: 8 bytes, each = note index (0-4) or 0xFF (off)
- `sequencer_set_step(step, note_idx)` — program pattern
- ISR: on tick, advance current step, trigger note

### State machine

```
IDLE  (no playback) ---start press--->  PLAYING
  ^                                       |
  +-----------stop press------------------+
```

While PLAYING:
- Timer1 ISR fires every `step_duration_ms = 60000 / bpm` ms
- On each ISR:
  - `audio_stop()` (silence previous note)
  - Read current step's note from pattern
  - If note != 0xFF: `audio_play(note_freq[note])`
  - `leds_set_step(current_step)`
  - Increment step (mod 8)

While IDLE:
- Mode button cycles note preview (current note in step 0-7)
- Start button: enter PLAYING
- LEDs show pattern (which steps are active)

### Pattern programming

While in IDLE:
- Press step button (D2-D9) → cycle through `OFF → C → D → E → G → A → OFF`
- Each press advances the note for that step
- LED for that step:
  - OFF = dim
  - C, D, E, G, A = bright (color can't differ with single LED, so all bright)
- Press Start/Stop → enter PLAYING, playback from step 0

### BPM control

While in IDLE:
- Hold Mode + press step button → set BPM
  - Step 1 = 60 BPM, Step 2 = 80, Step 3 = 100, Step 4 = 120, Step 5 = 140, Step 6 = 160, Step 7 = 180, Step 8 = 200
- Or: tap-tempo on Mode button (4 taps = 1 bar at tap average)

## Build order (sessions)

| # | Goal | Verifies | Code added |
|---|---|---|---|
| 1 | Timer1 ISR ticks once per second, drives 8 LEDs in sequence (0→1→2→...→7→0) | Clock + LED multiplexing work | `leds.c`, `sequencer.c` (clock only) |
| 2 | 8 step buttons program pattern (off/note), live-edit on LEDs | Pattern memory + UI | `buttons.c`, extend `sequencer.c` |
| 3 | Start/Stop button, BPM select (Mode+step) | Playback state machine | extend `sequencer.c` |
| 4 | Add audio: Timer2 PWM, single square wave, 5-note scale LUT | Sound works | `audio.c` |
| 5 | Wire clock → audio (step tick triggers note) | Full sequencer plays | extend `sequencer.c` |
| 6 | Save pattern to EEPROM, battery + switch + speaker + case | Persistent, portable | EEPROM code, hardware wrap-up |

## Makefile

A standalone `Makefile` will live in this repo. Plan:
- `src/sequencer_main.c` as the firmware entry point
- Build artifact: `firmware-seq.hex`
- Target: `make flash` to compile and flash via `avrdude`

The `Makefile` will be written in a later session when code structure is finalized.

## Learning outcomes

By the end you will have:
- Used Timer1 ISR for timekeeping (you've used Timer0 in delay; this is the next step)
- Used Timer2 fast PWM for audio (new concept: timer as DAC)
- Driven LEDs in a multiplexed/scanned pattern (e.g., charlieplexing or direct)
- Built a state machine (IDLE/PLAYING)
- Used EEPROM for persistence
- Built a complete analog audio chain (PWM → RC → amp → speaker)
- Made a portable, battery-powered device

These skills transfer directly to:
- Any audio synth project (substitute Timer2 PWM with I2S DAC for higher quality)
- Custom MIDI controllers (button matrix + scan ISR + LED feedback)
- Eurorack modules (clock division, trigger generation, sequencers)
- Game consoles (chiptune sound, LED feedback)

## Migration paths (after v1 works)

| v | Feature | Why |
|---|---|---|
| v2 | Multi-waveform (saw, triangle, pulse + ADSR) | Sound design |
| v3 | 16 steps (use shift register 74HC595 for LEDs) | More musical variety |
| v4 | MIDI out (in addition to audio) | Drive softsynths on PC |
| v5 | Port to ATtiny84 or Pro Micro | Smaller board, battery fits in case |
| v6 | 3D-printed case | Pocket form factor |

## Open questions

- LM386 module: from local shop or online? (Most likely online.)
- 6×AAA battery holder + slide switch: at the same shop?
- 8Ω speaker: in stock at the same shop?
- 8 buttons: prefer tactile (clicky) or membrane (silent)?
- 8 LEDs: same color or mixed (one per note)?
- Case: 3D print available, or stick with open breadboard for v1?

Once these are confirmed, I can write the final shopping list with prices in IDR.

## Related docs in this directory

- `README.md` — this doc, sequencer build plan
- `BARE_METAL_BTN2.md` — bare-metal button + serial intro (foundational, completed)
- `ARDUINO_AVR_PINMAP.md` — Arduino-to-AVR pin mapping (foundational, completed)
