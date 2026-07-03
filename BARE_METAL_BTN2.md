# Bare-metal AVR C — Button 2 → Serial Print

Step-by-step reference for the bare-metal `src/main.c` + `Makefile` exercise.
Target: ATmega328P at 16 MHz, button on PD2, log to USART0 at 9600 baud.

---

## Goal recap

`src/main.c` polls button on pin 2, prints `"button 2 pressed\n"` to USART0
(Serial) at 9600 baud when pressed. Debounce by waiting for release.

---

## Hardware mapping

- Button wired: **PD2** (Arduino digital pin 2) → GND. Uses internal pull-up.
- Active low: not pressed = HIGH (pull-up), pressed = LOW.
- 328P USART0 = pins PD0 (RX) / PD1 (TX). CH340G already wired to these on
  your board.

---

## Step 1: file header includes

In `src/main.c`, top of file, write three lines:

```c
#include <avr/io.h>
#define F_CPU 16000000UL
#include <util/delay.h>
```

Explanation:
- `avr/io.h` → gives you `DDRD`, `PORTD`, `PIND`, `UCSR0B`, `UDR0`, etc. for
  328P (selected later by `-mmcu=atmega328p`).
- `F_CPU` → CPU clock in Hz, used by `_delay_ms()` math. Must match
  `clock=16MHz_external` FQBN.
- `util/delay.h` → gives `_delay_ms(n)` for blocking delays. Not strictly
  required for button-debounce-via-release, but useful for small waits.

---

## Step 2: serial init function

Write a function `serial_init(void)`. Steps to write:

1. Set baud rate register: `UBRR0 = 103;` — because 16 MHz / 16 / 9600 − 1
   = 103. (Baud = 9600.)
2. Enable transmitter: `UCSR0B = (1 << TXEN0);` — bit `TXEN0` enables TX
   pin PD1.
3. Set frame format: 8 data bits, no parity, 1 stop bit:
   `UCSR0C = (1 << UCSZ01) | (1 << UCSZ00);` — bits `UCSZ01` + `UCSZ00`
   = 8-bit mode.

---

## Step 3: serial transmit one char

Write a function `serial_tx(char c)`. Steps:

1. Wait until transmit buffer empty:
   `while (!(UCSR0A & (1 << UDRE0)));` — polls bit `UDRE0` (USART Data
   Register Empty).
2. Write char to data register: `UDR0 = c;`

---

## Step 4: serial print string

Write a function `serial_print(const char *s)`. Steps:

1. Loop `while (*s)` — runs until null terminator.
2. Inside loop: call `serial_tx(*s);` then `s++;`.

---

## Step 5: button pin init (inside `main`)

After `serial_init();`, configure PD2 as input with pull-up. Two lines:

1. `DDRD &= ~(1 << DDD2);` — clears data-direction bit for PD2 → input
   mode. `DDD2` is the bit position macro from `<avr/io.h>`.
2. `PORTD |= (1 << PORTD2);` — sets output/high on PD2 → enables internal
   pull-up resistor.

Logic: input + pull-up = pin reads HIGH idle, goes LOW when button
connects it to GND.

---

## Step 6: main loop

Inside `for (;;)` (infinite loop), write:

1. `if (!(PIND & (1 << PIND2)))` — true when PD2 reads LOW = button
   pressed. `PIND` = input pin register, `PIND2` = bit 2 mask.
2. Inside the `if`, write `serial_print("button 2 pressed\n");`.
3. After print, busy-wait for release: `while (!(PIND & (1 << PIND2)));`
   — spins until pin reads HIGH again. This is your debounce +
   single-trigger.
4. Optional: small delay after release — `_delay_ms(20);` — kills switch
   bounce on release edge.

---

## Step 7: main() wrapper

Scaffold:

```c
int main(void) {
    serial_init();
    /* pin init lines from step 5 */
    for (;;) {
        /* loop body from step 6 */
    }
    return 0;
}
```

Note: `return 0;` is unreachable on 328P (no OS to return to). Compiler
may warn. Ignore or add `__attribute__((noreturn))` later — keep simple
now.

---

## Step 8: Makefile

Create `Makefile` in project root. Minimum you need:

1. Variables you actually use (keep small):
   - `MCU = atmega328p`
   - `F_CPU = 16000000UL`
   - `PORT = /dev/ttyUSB0`
   - `BAUD = 115200`
   - `PROG = arduino`
   - `TARGET = firmware`
   - `SRC = src/main.c`

2. Tool commands:
   - `CC = avr-gcc`
   - `OBJCOPY = avr-objcopy`
   - `AVRDUDE = avrdude`

3. Compile flags (one variable, one line):
   - `CFLAGS = -mmcu=$(MCU) -DF_CPU=$(F_CPU) -Os -Wall -std=c11`

4. Targets (think of them as recipes, run only when dependencies newer
   than target):

   a. `$(TARGET).elf: $(SRC)` → recipe: `$(CC) $(CFLAGS) -o $@ $<`
      - `$@` = target name. `$<` = first dependency. Builds ELF from
        source.

   b. `$(TARGET).hex: $(TARGET).elf` → recipe:
      `$(OBJCOPY) -O ihex -R .eeprom $< $@`
      - Extracts flash-only Intel HEX. `-R .eeprom` strips EEPROM segment
        (not used here).

   c. `flash: $(TARGET).hex` → recipe:
      `$(AVRDUDE) -c $(PROG) -p $(MCU) -P $(PORT) -b $(BAUD) -U flash:w:$<`
      - Uploads HEX to chip via CH340G using Optiboot protocol.

   d. `clean:` → recipe: `rm -f $(TARGET).elf $(TARGET).hex`
      - Removes build artifacts.

   e. `.PHONY: flash clean` — declares `flash` and `clean` as names, not
      files. Forces recipe to run every time.

5. Important Makefile syntax to remember:
   - Recipes (commands under targets) **must** start with a real TAB
     character, not spaces.
   - First target = default goal (running `make` alone builds it). Put
     `all: $(TARGET).hex` at top if you want default to be HEX, or just
     build the chain so the first non-phony target is `$(TARGET).elf`.

---

## Concepts to internalize

- **Register manipulation**: `DDRx` = direction (0=input, 1=output).
  `PORTx` = output value or pull-up enable for inputs. `PINx` = read
  input level.
- **Bit ops**: `|=` sets bit, `&= ~` clears bit, `<<` shifts to position.
- **No `main` library**: bare-metal = your `main` is the entry point,
  called by `crt328p.o` (from avr-libc).
- **USART polling**: no interrupts in this simple version. Polling
  `UDRE0` blocks until ready to send next byte.

---

## Order of typing

1. Write `src/main.c` per steps 1-7.
2. Write `Makefile` per step 8. **TABs only** for recipe lines.
3. Run `make`. Read any warnings (will appear, but build should succeed).
4. Run `make flash`. Expect no errors.
5. Monitor + test button.
