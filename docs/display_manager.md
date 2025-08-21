# DisplayManager (`src/display_manager.{h,cpp}`)

Centralized debug/diagnostics output using Serial (controlled by debug macros).

## Class: `DisplayManager`

### Construction

- `DisplayManager(StateManager* state, RFIDManager* rfid, ScanMatrix* scan, MultiplexerManager* mux)`

### Lifecycle

- `void initialize()` — Prints startup info and sets initial timers.
- `void update()` — Periodic status/reporting based on `updateInterval` and `verboseMode`.
- `bool isTimeForUpdate() const`

### Reports

- `void printSystemStatus() const` — High-signal summary with change detection.
- `void printPerformanceReport() const`
- `void printMatrixStatus() const`
- `void printRFIDDiagnostics() const`
- `void printFullReport() const` — Composite report.
- `void printErrorReport() const`
- `void printCardEvents() const`

### Settings

- `void setUpdateInterval(unsigned long interval)`
- `void setVerboseMode(bool verbose)`

### Helpers

- `void printStartupInfo() const`
- `void printSeparator() const`
- `void printHeader(const char* title) const`
- `void printFooter() const`

## Usage Example

```cpp
DisplayManager display(&state, &rfid, &matrix, &mux);
display.initialize();

display.setVerboseMode(false);
display.setUpdateInterval(2000);

// loop() periodic task
if (display.isTimeForUpdate()) {
  display.update();
}
```

## Notes

- Output volume is intentionally filtered to avoid log spam; some methods print only on significant changes.
- Relies on `DEBUG_*` macros controlled by `ENABLE_SERIAL_DEBUG` and related flags.