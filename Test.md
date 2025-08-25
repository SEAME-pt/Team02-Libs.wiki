# Team02 Libs (submodule)

This repository is the shared libraries submodule for the larger Team02 project. It contains reusable communication stacks and peripheral drivers used across services and firmware.

- Languages: C++17 (static library)
- Build systems: Bazel (primary, with Catch2 tests) and CMake (monolithic static lib)
- Targets: Linux (Jetson/ARM64, x86_64). Arduino support via PlatformIO in a dedicated folder.

---

## Repository layout

- Communication/
  - I2C/ — I2C wrapper around Linux i2c-dev
  - CAN/ — CAN interface (SocketCAN; legacy SPI/MCP2515 work-in-progress)
- Peripherals/
  - INA219/ — Current/voltage sensor driver
  - PCA9685/ — 16‑channel PWM/servo controller driver
  - Arduino/ — Arduino examples (e.g., SpeedSensor) and support scripts
- docs/ — guidelines, ADRs, diagrams, and test instructions
- tests/ — CI/Docker assets for running coverage reports
- MODULE.bazel — Bazel Bzlmod module definition (brings Catch2)
- CMakeLists.txt — builds a single static library `Libs`

Each module has:
- include/ — public headers
- src/ — implementation
- tests/ — Catch2 unit tests with Bazel BUILD files

---

## Using this as a Git submodule

Add to your parent repository (example path `libs`):

```bash
git submodule add git@github.com:SEAME-pt/Team02-Libs.git libs
git submodule update --init --recursive
```

- CMake parent: add `add_subdirectory(libs)` and link against target `Libs`.
- Bazel parent (Bzlmod): in the parent, depend on the module `team02_libs` (version `0.1`). For local development, use Bazel's module override flag:
  - `bazel build --override_module=team02_libs=./libs //...`
  - Then reference targets as `@team02_libs//Communication/I2C:I2C`, etc.

Note: The Linux headers used by I2C and CAN require building on Linux. On macOS/Windows, use Docker or a Linux container/VM for builds and tests.

---

## Build and test

### Bazel (recommended)

- Run all tests:

```bash
bazel test //...
```

- Per-module tests:
  - I2C: `bazel test //Communication/I2C/tests:i2c_tests`
  - CAN: `bazel test //Communication/CAN/tests:can_tests`
  - INA219: `bazel test //Peripherals/INA219/tests:ina219_tests`
  - PCA9685: `bazel test //Peripherals/PCA9685/tests:pca9685_tests`

- Coverage (from docs/RunTests.md):

```bash
sudo apt-get install -y lcov
bazel coverage --test_output=all --combined_report=lcov //...
genhtml -o coverage_report bazel-out/_coverage/_coverage_report.dat
# Open coverage_report/index.html
```

- Docker helper (optional): use `tests/run_tests.sh` to build and extract a `coverage_report/` via containerized runs.

### CMake (static library)

This top-level CMake builds a single static library `Libs` that aggregates all sources:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

Link in your CMake project:

```cmake
add_subdirectory(libs)
# your target
target_link_libraries(your_app PRIVATE Libs)
```

Notes:
- The project sets `CMAKE_CXX_STANDARD 17` and adds `-Wall -Wextra -Werror`.
- An option `LIBS_TEST_MODE` exists but is currently commented; some tests use mock hooks via `TEST_MODE`.

---

## Modules overview (APIs)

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

## Arduino example (PlatformIO)

`Peripherals/Arduino/SpeedSensor` contains an Arduino UNO example that publishes speed (uses `coryjfowler/mcp_can`). A `platformio.ini` is provided but includes absolute paths; adjust `include_dir` and `src_dir` to your local workspace or open the project directly from that folder in PlatformIO.

Quick start in that folder:

```bash
pio run -e uno
pio run -e uno -t upload
```

---

## Contributing and guidelines

- General guidelines: `docs/guidelines/GeneralGuidelines.md`
- Clang tooling: `docs/guidelines/clang-install-guidelines.md`
- Project rules: `docs/rules/MainRule.json`, `docs/rules/DevRule.json`
- Diagrams and ADRs live under `docs/diagrams` and `docs/adr`

Please keep module includes in `include/`, implementation in `src/`, and add Catch2 tests in `tests/` with a `BUILD` file mirroring existing ones.

---

## Notes and caveats

- Linux-only headers are required for I2C and CAN. Use Docker when building on macOS/Windows.
- SocketCAN (`can0`, `can1`, …) must be set up on the target system to exercise CAN runtime paths.
- Coverage generation may require non-root shell depending on environment.
