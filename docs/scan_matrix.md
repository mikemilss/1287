# ScanMatrix (`src/scan_matrix.{h,cpp}`)

Event-driven scanning across an 8×12 cell matrix using the multiplexers and `RFIDManager`. Maintains a `CardInfo` cache and card event counters.

## Class: `ScanMatrix`

### Construction

- `ScanMatrix(MultiplexerManager* mux, RFIDManager* rfid)`

### Lifecycle

- `void initialize()` — Clear cache and reset indices; logs configuration.
- `void update()` — Event-driven step: scan current cell, update cache/events, move or dwell.
- `void startNewCycle()` — Begin a full pass; sets `currentCellIndex` to 0 and selects first cell.
- `bool isCycleComplete() const`

### Cell Scanning

- `ScanResult scanCurrentCell()` — Uses `currentCellIndex`.
- `ScanResult scanCell(int cellIndex)` — Validates index, selects cell, calls `scanCardFast()`.
- `void moveToNextCell()` — Increment index and select next cell.

### Cache Access and Matrix Ops

- `const CardInfo& getCardInfo(int cellIndex) const`
- `bool isCardPresent(int cellIndex) const`
- `bool hasCardChanged(int cellIndex) const`
- `void clearCardCache()`
- `int findCardsInMatrix() const` — Count present cards.

### Timing and Events

- `unsigned long getCycleStartTime() const`
- `uint32_t getCardsDetected() const`
- `uint32_t getCardsRemoved() const`
- `uint32_t getCardChanges() const`
- `void resetStatistics()`

### Debug/Diagnostics

- `void printPerformanceMetrics() const`
- `void printCardEvents() const`
- `void printMatrixState() const`
- `void printCardMatrix() const`

## Event Model

- If a card is found (or changed), ScanMatrix dwells on that cell ~1000 ms for stable reading before moving on.
- Errors skip the cell and advance to the next.
- On completing a full pass, prints a concise summary and optional list of cards.

## Usage Example

```cpp
MultiplexerManager mux; RFIDManager rfid; ScanMatrix matrix(&mux, &rfid);
mux.initialize(); rfid.initialize(); matrix.initialize();

// loop()
matrix.update();

// Access cache
int idx = mux.getCurrentCellIndex();
if (matrix.isCardPresent(idx)) {
  const CardInfo& info = matrix.getCardInfo(idx);
  // use info.uid / info.uidLength
}
```

## Notes

- `scanCell()` is validated and selects the appropriate mux addresses.
- Cache is updated only when reads succeed; errors do not alter cache.