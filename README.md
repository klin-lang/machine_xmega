# machine_xmega

**ATxmega** port of a MicroPython-shaped **`machine`** API for
[Klin](https://github.com/klin-lang/klin).

Formerly published as `machine_atmel` (repo renamed; GitHub redirects).

Not a MicroPython port. No GC, no hidden heap — Pin / buses configure
ATxmega PORT / TC / USART / TWI / SPI / ADC / DAC MMIO explicitly.
Power-reduction (`PR`) bits are cleared in the matching factory.

For classic **megaAVR** (ATmega328P / 2560), see
[`machine_avr`](https://github.com/klin-lang/machine_avr).

Decision / catalog: [Klin issue 061](https://github.com/klin-lang/klin/blob/main/issues/061-micropython-machine-api.md).

## Status

| API | Status |
|---|---|
| `Pin` | ✅ `pin_out` / `pin_in` |
| `Pwm` | ✅ TCC0 (`pwm_out` + `remap`) |
| `Rc` | ✅ servo helper on `Pwm` (`rc_out`) |
| `Uart` | ✅ USARTC0 (`uart_out` + `remap`) |
| `I2c` | ✅ TWIC master (`i2c_out`) |
| `Spi` | ✅ SPIC master soft NSS (`spi_out` + `remap`) |
| `Adc` | ✅ ADCA 12-bit (`adc_out`) |
| `Dac` | ✅ DACB 12-bit (`dac_out`) |
| `Signal` / `I2S` / `RTC` / `Timer` / `WDT` / `SDCard` / `USBDevice` | ⏳ later |

`version()` is `2` (`@v0.2.0`).

Target family: **ATxmega128A1U**-class (`PORTA` @ `0x0600`, stride `0x20`).
Clocks and pin remap are explicit. No runtime chip detect.

## Requirements

- [Klin](https://github.com/klin-lang/klin) compiler
- For board images: `avr-gcc` + device CRT / linker for your ATxmega part

## Layout

```text
machine_xmega/
  version.kl             # version() → 2
  pin.kl / pwm.kl / rc.kl / uart.kl / i2c.kl / spi.kl / adc.kl / dac.kl
examples/blink_xmega/ … dac_pb2/
```

## Usage

```klin
import "github/klin-lang/machine_xmega" machine

fn main() {
    let led = machine.pin_out(machine.Port.R, 0)
    let pwm = machine.pwm_out(machine.Port.C, 0, 0, 1, 0, 32000000)
    pwm.freq(1000)
    pwm.duty_u16(32768)

    let u = machine.uart_out(machine.Port.C, 3, machine.Port.C, 2, 0, 32000000, 115200)
    let dac = machine.dac_out(machine.Port.B, 2, 0)
    dac.write_u12(2048)
    led.toggle()
}
```

```sh
klin get github/klin-lang/machine_xmega@v0.2.0
```

## Examples

```sh
cd examples/pwm_pc0   # also: rc_pc0, uart_pc3, i2c_pc0, spi_pc7, adc_pa0, dac_pb2
make emit KLIN=/path/to/klin/bin/klin.dart
```

## Tests

```sh
dart run /path/to/klin/bin/klin.dart test machine_xmega/
```

## License

MIT
