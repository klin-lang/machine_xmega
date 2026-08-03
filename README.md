# machine_atmel

Atmel/Microchip AVR port of a MicroPython-shaped **`machine`** API for
[Klin](https://github.com/klin-lang/klin).

Not a MicroPython port. No GC, no hidden heap — Pin configures ATxmega PORT
registers explicitly via MMIO (byte `DIRSET` / `OUTSET` / …).

Decision / catalog: [Klin issue 061](https://github.com/klin-lang/klin/blob/main/issues/061-micropython-machine-api.md).

## Status

| API | Status |
|---|---|
| `Pin` (`pin_out` / `pin_in`, `high` / `low` / `toggle` / `set` / `value`) | MVP (`@v0.1.0`) |
| `Pwm`, `Uart`, … | later |
| megaAVR (328P/2560) | → [`machine_avr`](https://github.com/klin-lang/machine_avr) |
| tinyAVR / AVR Dx | later (different IO) |

Target family for addresses: **ATxmega128A1U**-class PORT map
(`PORTA` @ `0x0600`, stride `0x20`). No runtime chip detect.

XMEGA-A1U Xplained LED0 = **PORTR.0** (active low).

## Requirements

- [Klin](https://github.com/klin-lang/klin) compiler (`klin` or `dart run path/to/bin/klin.dart`)
- For board images: `avr-gcc` + device CRT / linker for your ATxmega part

## Layout

```text
machine_atmel/           # module machine_atmel (directory package)
  version.kl             # version() → 1
  pin.kl
  pin_test.kl            # skipped on import
examples/blink_xmega/    # PORTR.0 toggle (emit-c)
```

## Usage — Pin

```klin
import "github/klin-lang/machine_atmel" machine

fn main() {
    let led = machine.pin_out(machine.Port.R, 0)
    while true {
        led.toggle()
    }
}
```

```sh
klin get github/klin-lang/machine_atmel@v0.1.0
```

## Examples

```sh
cd examples/blink_xmega
make emit KLIN=/path/to/klin/bin/klin.dart
# → out/blink.c
```

Linking a flashable ELF needs your board’s startup and linker script
(avr-gcc device pack / ASF / custom CRT). This package only owns the Pin MMIO.

## Tests

```sh
dart run /path/to/klin/bin/klin.dart test machine_atmel/
```

## License

MIT
