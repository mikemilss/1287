# Integration Guide

This guide shows how to wire up all components, initialize them safely, and run the main loop with a robust state machine.

## Components

- `StateManager` — state tracking
- `RFIDManager` — PN532 I2C management and non-blocking scans
- `MultiplexerManager` — row/column selection and common enable
- `ScanMatrix` — event-driven scanning and cache management
- `DisplayManager` — status and diagnostics

## Minimal Setup

```cpp
#include <Arduino.h>
#include <Wire.h>
#include "config.h"
#include "state_manager.h"
#include "rfid_manager.h"
#include "multiplexer.h"
#include "scan_matrix.h"
#include "display_manager.h"

StateManager state;
RFIDManager rfid;
MultiplexerManager mux;
ScanMatrix matrix(&mux, &rfid);
DisplayManager display(&state, &rfid, &matrix, &mux);

void setup() {
  Serial.begin(115200);
  delay(1000);

  state.initialize();
  state.setState(STATE_INIT);

  Wire.begin(PN532_SDA_PIN, PN532_SCL_PIN);
  Wire.setClock(I2C_FREQUENCY);

  // Initialize PN532 with simple retry
  for (int attempts = 0; attempts < 5; ++attempts) {
    if (rfid.initialize()) break;
    delay(3000);
  }

  mux.initialize();
  matrix.initialize();
  display.initialize();

  state.setState(STATE_SCANNING);
}

void loop() {
  state.updateState();

  switch (state.getCurrentState()) {
    case STATE_SCANNING:
      if (rfid.getConnected()) {
        matrix.update();
      } else {
        state.setState(STATE_ERROR);
      }
      break;

    case STATE_ERROR:
      if (rfid.reconnect()) state.setState(STATE_SCANNING);
      break;

    default:
      break;
  }

  // Periodic UI/diagnostics
  display.update();
  delay(10);
}
```

## Typical Flow

- On startup: initialize I2C, PN532, multiplexers, and matrix; enter `STATE_SCANNING`.
- In the loop: `ScanMatrix::update()` performs one step of event-driven scanning.
- When a card is present, the scanner dwells briefly for stable reading.
- Use `DisplayManager` for human-readable status and `RFIDManager::printDiagnostics()` when needed.

## Tips

- Keep `I2C_FREQUENCY` at 100 kHz for maximum stability.
- Ensure `MUX_SETTLE_TIME_US` is sufficient to avoid crosstalk.
- Prefer `scanCardFast()` when you manage timing externally.