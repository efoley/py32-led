# py32-led

Firmware and tooling for a custom PY32F002A board (PY32F002AW15U6TR).

## Project Structure

```
py32-led/
├── firmware/           # C firmware for PY32F002A
│   ├── Makefile        # Configured: MCU_TYPE=PY32F002Ax5, FLASH_PROGRM=pyocd
│   ├── rules.mk        # Build rules (GCC + ARM Cortex-M0+)
│   ├── User/            # Application code (main.c = LED blink on PA0)
│   ├── Libraries/       # Puya HAL/LL drivers, CMSIS, linker scripts
│   └── Misc/            # pyocd config, jlink scripts
├── src/py32_led/       # Python tooling (pyocd flashing, etc.)
└── pyproject.toml
```

## Prerequisites

- ARM GCC toolchain: `sudo apt-get install gcc-arm-none-eabi`
- Python dependencies (pyocd, cmsis-pack-manager): `uv sync`
- PY32 CMSIS pack: `uv run pyocd pack install py32f002a`

## Build & Flash

```sh
make -C firmware          # build
make -C firmware flash    # build + flash via pyocd
```
