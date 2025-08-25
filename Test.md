# Team02 Libs (submodule)

This repository is the shared libraries submodule for the larger Team02 project. It contains reusable communication stacks and peripheral drivers used across services and firmware.

- Languages: C++17 (static library)
- Build systems: Bazel (primary, with Catch2 tests) and CMake (monolithic static lib)
- Targets: Linux (Jetson/ARM64, x86_64). Arduino support via PlatformIO in a dedicated folder.

---

## Technical Highlights

- Language: C++17; outputs a static library.
- Builds: Bazel (primary) with Catch2 tests; CMake static lib; coverage via lcov/genhtml.
- Targets: Linux (x86_64, ARM64/Jetson); Arduino UNO via PlatformIO (SpeedSensor example).
- Interfaces: I²C via linux i2c-dev; CAN via SocketCAN (linux/can.h, linux/can/raw.h). Legacy MCP2515 SPI code present but disabled.
- Drivers: INA219 (voltage/current sensing), PCA9685 (16‑channel PWM/servo).
- Repo layout: Communication/{I2C,CAN}, Peripherals/{INA219,PCA9685,Arduino}, docs, tests, CMakeLists.txt, MODULE.bazel, platformio.ini.
- Submodule integration: 
  - CMake: add_subdirectory(libs) and link target Libs.
  - Bazel (Bzlmod): reference @team02_libs targets; use --override_module=team02_libs=./libs for local dev.
- Notes: Requires Linux headers (linux/i2c-dev.h, linux/can.h); ensure SocketCAN (can0+) is configured; PlatformIO paths in platformio.ini may need adjustment.

## Repo Structure
```
Team02-Libs/
├── Communication/
│   ├── I2C/           # I2C wrapper (include/, src/, tests/)
│   └── CAN/           # CAN wrapper (SocketCAN) and tests
├── Peripherals/
│   ├── INA219/        # INA219 driver (include/, src/, tests/)
│   ├── PCA9685/       # PCA9685 driver (include/, src/, tests/)
│   └── Arduino/       # Arduino examples (e.g., SpeedSensor) + scripts
├── docs/              # ADRs, guidelines, diagrams, and this wiki
├── tests/             # Dockerfiles/scripts for CI and coverage
├── CMakeLists.txt     # Builds static library: Libs
├── MODULE.bazel       # Bzlmod config (Catch2, Python rules)
└── platformio.ini     # PlatformIO config for Arduino example
```

---

## Overview

- I2C (`Communication/I2C`)
  - Class: `I2C`
  - Key methods: `init(string dev)`, `getFd()`, `writeByte(addr, reg, val)`, `writeMessage(addr, buffer)`, `readByte(addr)`, `readRegister(addr, reg, out)`
  - Backend: Linux `/dev/i2c-*` via `i2c-dev` ioctl

- CAN (`Communication/CAN`)
  - Class: `CAN`
  - Key methods: `init(string iface)`, `writeMessage(id, data*, len)`
  - Backend: SocketCAN (`linux/can.h`, `linux/can/raw.h`). Legacy SPI/MCP2515 code is present but disabled.

- INA219 (`Peripherals/INA219`)
  - Class: `INA219`
  - Key methods: `init(I2C*, addr)`, `readVoltage(reg)`
  - Depends on `I2C`

- PCA9685 (`Peripherals/PCA9685`)
  - Class: `PCA9685`
  - Key methods: `init(shared_ptr<I2C>, addr)`, `setPWMFreq(hz)`, `setPWM(ch, on, off)`, `setDutyCicle(ch, pulse)`, `setGPIO(ch, on)`
  - Depends on `I2C`

---

## Guidelines

- General guidelines: `docs/guidelines/GeneralGuidelines.md`
- Clang tooling: `docs/guidelines/clang-install-guidelines.md`
- Project rules: `docs/rules/MainRule.json`, `docs/rules/DevRule.json`
- Diagrams and ADRs live under `docs/diagrams` and `docs/adr`

## Notes

- Linux-only headers are required for I2C and CAN. Use Docker when building on macOS/Windows.
- SocketCAN (`can0`, `can1`, …) must be set up on the target system to exercise CAN runtime paths.
- Coverage generation may require non-root shell depending on environment.
