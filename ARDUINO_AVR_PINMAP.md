# Arduino Uno → ATmega328P Pin Mapping (D2–D9)

Mapping between **Arduino digital pin numbers** (the labels on the Uno's
right-side header) and the **AVR register-level pins** (port + bit) you
manipulate in bare-metal C.

## Quick reference

| Arduino pin | AVR port bit | PINx macro | DDRx macro | PORTx macro |
|---|---|---|---|---|
| D2 | PD2 | `PIND2` | `DDD2` | `PORTD2` |
| D3 | PD3 | `PIND3` | `DDD3` | `PORTD3` |
| D4 | PD4 | `PIND4` | `DDD4` | `PORTD4` |
| D5 | PD5 | `PIND5` | `DDD5` | `PORTD5` |
| D6 | PD6 | `PIND6` | `DDD6` | `PORTD6` |
| D7 | PD7 | `PIND7` | `DDD7` | `PORTD7` |
| **D8** | **PB0** | `PINB0` | `DDB0` | `PORTB0` |
| **D9** | **PB1** | `PINB1` | `DDB1` | `PORTB1` |

Note the split at D8: D2–D7 live on **port D**, D8–D9 jump to **port B**.

## Why the split

The ATmega328P DIP-28 physical pinout looks like this (Uno R3):

```
                  +-\/-+
            PC6  1|    |28  PC5 (AI 5)
      (D 0) PD0  2|    |27  PC4 (AI 4)
      (D 1) PD1  3|    |26  PC3 (AI 3)
      (D 2) PD2  4|    |25  PC2 (AI 2)
   PWM+ (D 3) PD3  5|    |24  PC1 (AI 1)
      (D 4) PD4  6|    |23  PC0 (AI 0)
            VCC  7|    |22  GND
            GND  8|    |21  AREF
            PB6  9|    |20  AVCC
            PB7 10|    |19  PB5 (D 13)
   PWM+ (D 5) PD5 11|    |18  PB4 (D 12)
   PWM+ (D 6) PD6 12|    |17  PB3 (D 11) PWM
      (D 7) PD7 13|    |16  PB2 (D 10) PWM
      (D 8) PB0 14|    |15  PB1 (D 9) PWM
                  +----+
```

The Uno PCB maps headers to chip pins in the order PD0, PD1, PD2 … PD7,
then PB0, PB1 … PB5. The split is forced by the chip's physical layout:

- **PD0, PD1** (chip pins 2, 3) → Arduino D0, D1 (hardware UART: RX, TX)
- **PD2–PD7** (chip pins 4–6, 11–13) → Arduino D2–D7
- **PB6, PB7** (chip pins 9, 10) → 16 MHz crystal, **not exposed**
- **PB0–PB5** (chip pins 14–19) → Arduino D8–D13
- **PC0–PC5** (chip pins 23–28) → Arduino A0–A5

The mapping is a PCB design choice (which chip pin goes to which header),
not a property of the 328P itself. The 328P doesn't know "Arduino pin 8".

## Physical header locations

Looking at the Uno with the USB jack on the left:

**Right header** (digital pins, top to bottom):
```
D0(RX)  D1(TX)  D2  D3(~)  D4  D5(~)  D6(~)  D7
  D8    D9(~)  D10(~) D11(~) D12  D13   GND   AREF
```

D8 is the 9th hole, D9 is the 10th. They're clustered just below D7.

**Left header** (power + analog, top to bottom):
```
NC  IOREF  RESET  3.3V  5V  GND  GND  VIN
  A0  A1  A2  A3  A4(SDA)  A5(SCL)
```

## Bare-metal usage (input button with pull-up)

For each pin, you need three things:
1. Set DDR bit to 0 → input mode
2. Set PORT bit to 1 → enable pull-up
3. Read PIN bit to detect press (1 = idle, 0 = pressed)

**Single pin (D2):**
```c
DDRD  &= ~(1 << DDD2);   // PD2 = input
PORTD |=  (1 << PORTD2); // pull-up on
// later, in the loop:
if (!(PIND & (1 << PIND2))) { /* pressed */ }
```

**All 8 buttons (D2–D9), compact:**
```c
// Port D: D2-D7 (bits 2-7)
DDRD  &= ~0xFC;          // 0xFC = 0b11111100 = bits 2-7
PORTD |=  0xFC;

// Port B: D8-D9 (bits 0-1)
DDRB  &= ~0x03;          // 0x03 = 0b00000011 = bits 0-1
PORTB |=  0x03;

// Read any pin:
if (!(PIND & (1 << PIND3))) { /* D3 pressed */ }
if (!(PINB & (1 << PINB0))) { /* D8 pressed */ }
```

**All 8 buttons, with macros for readability:**
```c
// Direction: input
DDRD &= ~((1 << DDD2) | (1 << DDD3) | (1 << DDD4) |
          (1 << DDD5) | (1 << DDD6) | (1 << DDD7));
DDRB &= ~((1 << DDB0) | (1 << DDB1));

// Pull-ups
PORTD |= (1 << PORTD2) | (1 << PORTD3) | (1 << PORTD4) |
         (1 << PORTD5) | (1 << PORTD6) | (1 << PORTD7);
PORTB |= (1 << PORTB0) | (1 << PORTB1);
```

## Source of truth

The mapping is defined in three places, in order of authority:

1. **Arduino Uno R3 schematic** (PDF) — the physical PCB traces
   `https://docs.arduino.cc/resources/schematics/A000066-schematic.pdf`
2. **Arduino core `pins_arduino.h`** — C version, runtime lookup tables
   `/home/kevin/.arduino15/packages/arduino/hardware/avr/1.8.8/variants/standard/pins_arduino.h`
   - ASCII chip pinout: lines 87–106
   - `digital_pin_to_port_PGM[]`: lines 150–171
   - `digital_pin_to_bit_mask_PGM[]`: lines 173–194
3. **ATmega328P datasheet Section 1** (pinout) — the chip-side pin labels
   `Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf` (in this repo)

## Extended mapping (for reference)

If you later need pins beyond D2–D9:

| Arduino | AVR | Special function |
|---|---|---|
| D0 | PD0 | UART RX |
| D1 | PD1 | UART TX |
| D2 | PD2 | INT0 |
| D3 | PD3 | INT1, PWM, T1 (timer1 ext clk) |
| D4 | PD4 | T0 (timer0 ext clk) |
| D5 | PD5 | PWM, OC0B (timer0) |
| D6 | PD6 | PWM, OC0A (timer0) |
| D7 | PD7 | |
| D8 | PB0 | ICP1 (timer1 input capture) |
| D9 | PB1 | PWM, OC1A (timer1) |
| D10 | PB2 | PWM, OC1B, SPI SS |
| D11 | PB3 | PWM, OC2A, SPI MOSI |
| D12 | PB4 | SPI MISO |
| D13 | PB5 | SPI SCK, built-in LED |
| A0–A5 | PC0–PC5 | ADC input, also digital 14–19 |
| A6, A7 | ADC6, ADC7 | analog only (TQFP/MLF packages, not on Uno) |

## Don't trust the formula

There's no `arduino_pin = some_function(avr_port, avr_bit)` shortcut.
The mapping is **conventional, not derivable from the chip**. Always
look it up. The Uno's mapping is the convention, set by the PCB layout.
