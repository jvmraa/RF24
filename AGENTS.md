# RF24

Optimized high-speed C++ driver for the nRF24L01(+) 2.4 GHz wireless transceiver.
It targets Arduino, Linux single-board computers (Raspberry Pi, BeagleBone, generic
SPIDEV/MRAA hosts), and exposes optional Python bindings (`pyRF24`).

## Cursor Cloud specific instructions

This is an embedded hardware driver library. The Cloud VM is a generic x86-64 Linux
host with **no nRF24L01 radio, no SPI bus (`/dev/spidev*`) and no GPIO
(`/sys/class/gpio`)**, so the relevant dev workflow is building the Linux `librf24`
shared library and the Linux example programs, not talking to real hardware.

### Build / run the Linux library and examples

Standard commands (see `Makefile`, `examples_linux/Makefile`):

- Configure for a hardware-less host: `./configure --driver=SPIDEV`
  (driver auto-detection returns empty without `/dev/spidev*`, so `--driver` must be
  passed explicitly here). This writes `Makefile.inc` (gitignored).
- Build + install the shared lib: `make` then `sudo make install`
  (installs headers to `/usr/local/include/RF24` and `librf24.so*` to `/usr/local/lib`).
  The examples `#include <RF24/RF24.h>` and link `-lrf24`, so `make install` is
  required before building them.
- Build an example: `cd examples_linux && make gettingstarted`.

### Known caveats (pre-existing, not environment issues)

- Only `examples_linux/gettingstarted` compiles under the `SPIDEV` driver. The other
  three default programs use RPi/bcm2835-only pin macros
  (`RPI_V2_GPIO_P1_15`, `BCM2835_SPI_SPEED_8MHZ`) or hit a `std::data` ambiguity under
  modern C++17 (`transfer.cpp`). These are repo/compiler-era issues, not setup gaps.
- `pyRF24` (Python bindings) does not build against modern Boost 1.83 / C++17: the
  2016-era Boost.Python headers conflict with the standard library (`tuple_size`).
  Treat it as optional/out of scope unless the code is updated.

### Running without hardware

Running an example directly aborts at `can't open device` because there is no
`/dev/spidev0.0`. To exercise the full driver end-to-end (init, `printDetails()`,
`write()`), an nRF24L01+ SPI emulator can be `LD_PRELOAD`ed to intercept the SPIDEV
`ioctl`/GPIO sysfs calls. This is a test-harness technique only; no repo code changes
are needed and there is no committed emulator in this repo.
