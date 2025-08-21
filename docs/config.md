# Configuration and Types (`include/config.h`)

This module defines compile-time configuration constants, enums, and shared structs used across the project.

## Pins and Hardware

- `PN532_SDA_PIN`, `PN532_SCL_PIN`
- `PN532_IRQ_DUMMY`, `PN532_RESET_DUMMY`
- `MUX1_S0_PIN`, `MUX1_S1_PIN`, `MUX1_S2_PIN` (MUX1 S3 is tied to GND)
- `MUX2_S0_PIN`, `MUX2_S1_PIN`, `MUX2_S2_PIN`, `MUX2_S3_PIN`
- `MUX_COMMON_EN_PIN`

## Matrix Dimensions

- `MATRIX_ROWS` = 8
- `MATRIX_COLS` = 12
- `MATRIX_TOTAL_CELLS` = `MATRIX_ROWS * MATRIX_COLS` (96)

## Timings (conservative for stability)

- `SCAN_DELAY_MS`: Inter-scan delay per cell (20 ms)
- `PN532_TIMEOUT_MS`: PN532 read timeout (35 ms)
- `MUX_SETTLE_TIME_US`: HP4067 settling (50 µs)
- `DISPLAY_UPDATE_INTERVAL`: diagnostics update interval (2000 ms)

## I2C

- `I2C_FREQUENCY` = 100 kHz
- `I2C_TIMEOUT_MS` = 100 ms

## Buffer Sizes

- `UID_BUFFER_SIZE` = 7
- `CARD_CACHE_SIZE` = 96

## Debug Macros

- `ENABLE_SERIAL_DEBUG`, `ENABLE_PERFORMANCE_LOG`, `LOG_CARD_EVENTS`, `LOG_ERROR_EVENTS`
- `DEBUG_PRINT`, `DEBUG_PRINTLN`, `DEBUG_PRINTF`

## Enums

- `enum SystemState { STATE_INIT, STATE_SCANNING, STATE_SCAN_CELL, STATE_PROCESS_CARD, STATE_SWITCH_CELL, STATE_UPDATE_DISPLAY, STATE_IDLE, STATE_ERROR }`
- `enum ScanResult { SCAN_NO_CARD, SCAN_CARD_FOUND, SCAN_CARD_CHANGED, SCAN_ERROR }`

## Structs

- `struct CardInfo`
  - `bool present`
  - `uint8_t uid[UID_BUFFER_SIZE]`
  - `uint8_t uidLength`
  - `unsigned long lastSeen`
  - `bool changed`

- `struct PerformanceMetrics`
  - `unsigned long totalScans`
  - `unsigned long successfulReads`
  - `unsigned long errors`
  - `unsigned long lastCycleTime`
  - `float currentFPS`

## Usage

Include `config.h` in modules that need shared types or constants:

```cpp
#include "config.h"
```

These settings are tuned for production stability; adjust only if hardware changes or profiling suggests a safe margin.