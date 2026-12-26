# ADC-Controlled Scrolling Text

Reads a potentiometer on ADC channel 0 and uses the value to move the word
"Hamasa" across a 16x2 LCD. Turning the pot changes where the text sits, which
makes it a quick check that the ADC reading and the LCD both work.

## Hardware

- Potentiometer (or other 0-5 V source): ADC0.
- 16x2 LCD: `HLCD` driver pins.
- Target: AVR ATmega32 at 8 MHz.

## Structure

- `Main.c` — initialises DIO, LCD and ADC, then reads ADC0 and redraws the text
  at `value / 100` on the top line.
- `MADC_Config.h`, `MADC_Interface.h`, `MADC_Private.h`, `MADC_Program.c` — ADC
  driver (10-bit, polled).
- `HLCD/` — LCD driver.
- `MDIO/` — DIO driver used by the LCD driver.
- `BIT_MATH.h`, `STD_Types.h` — copies at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `ADC.mp4` — demo video.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c HLCD/HLCD_program.c MADC_Program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
