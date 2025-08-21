# RFIDManager (`src/rfid_manager.{h,cpp}`)

Non-blocking management of the PN532 reader over I2C. Provides fast scanning, reconnection, and diagnostics.

## Class: `RFIDManager`

### Construction

- `RFIDManager()`
- `~RFIDManager()`

### Initialization and Connection

- `bool initialize()` — Allocate `Adafruit_PN532`, begin, verify firmware, configure.
- `bool reconnect()` — Attempt to re-establish connection (cooldown ~5s).
- `void checkConnection()` — Periodic health-check (every ~10s).
- `bool testConnection()` — Returns `true` if PN532 responds.
- `bool getFirmwareVersion()` — Query PN532; prints version once.

### Reading (non-blocking)

- `ScanResult scanCard()` — Guarded by timing; calls `scanCardFast()`.
- `ScanResult scanCardFast()` — Try read; updates last UID and returns `SCAN_*`.
- `bool getLastUID(uint8_t* uid, uint8_t& uidLength) const` — Copy last UID if valid.

### State, Stats, and Metrics

- `bool getInitialized() const`
- `bool getConnected() const`
- `uint32_t getTotalReads() const`
- `uint32_t getSuccessfulReads() const`
- `uint32_t getErrors() const`
- `uint32_t getTimeouts() const`
- `float getSuccessRate() const`
- `void resetStatistics()`

### Diagnostics and Errors

- `void printDiagnostics() const`
- `void handleError(const char* errorMessage)`
- `void incrementError()` / `void incrementTimeout()`

## Usage Example

```cpp
RFIDManager rfid;
if (!rfid.initialize()) {
  // handle init failure
}

// Loop: fast non-blocking scan
ScanResult res = rfid.scanCardFast();
if (res == SCAN_CARD_FOUND || res == SCAN_CARD_CHANGED) {
  uint8_t uid[UID_BUFFER_SIZE];
  uint8_t uidLen = 0;
  if (rfid.getLastUID(uid, uidLen)) {
    Serial.print("UID: ");
    for (uint8_t i = 0; i < uidLen; i++) Serial.printf("%02X", uid[i]);
    Serial.println();
  }
}
else if (res == SCAN_ERROR) {
  // consider rfid.reconnect() in an error path
}
```

## Notes

- Timing guards prevent blocking: minimum `SCAN_DELAY_MS` between reads.
- `getLastUID()` only returns data if the last read was valid.
- Connection is considered healthy when `getFirmwareVersion()` succeeds.