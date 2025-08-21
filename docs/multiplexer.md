# Multiplexer and MultiplexerManager (`src/multiplexer.{h,cpp}`)

Controls two HP4067-based multiplexers: rows (0–7) and columns (0–11), plus a common enable pin.

## Class: `Multiplexer`

Controls a single device identified by `muxNum` (1 for rows, 2 for columns).

### Construction

- `Multiplexer(int muxNum)`

### Methods

- `void initialize()` — Configure control pins and set initial address 0.
- `void setAddress(int address)` — Set channel; validates by mux role.
- `int getCurrentAddress() const`
- `bool isValidAddress(int address) const`
- `void printStatus() const`

## Class: `MultiplexerManager`

High-level control of both multiplexers and common enable.

### Construction

- `MultiplexerManager()`

### Methods

- `void initialize()` — Initialize both muxes and set EN HIGH (disabled), then select `(0,0)`.
- `void selectCell(int row, int col)` — Select cell; auto-enables after setting.
- `void selectCellByIndex(int cellIndex)` — Linear index 0–95.
- `int getCurrentRow() const`, `int getCurrentCol() const`, `int getCurrentCellIndex() const`
- `int nextCell()` — Advance to next index (wraps).
- `void enableAll()`, `void disableAll()`, `bool getEnabled() const`
- `bool isValidCell(int row, int col) const`, `bool isValidCellIndex(int idx) const`
- `void indexToRowCol(int idx, int& row, int& col) const`, `int rowColToIndex(int row, int col) const`
- `void printCurrentSelection() const`

## Usage Example

```cpp
MultiplexerManager mux;
mux.initialize();

// Select row 3, column 10
mux.selectCell(3, 10);

// Iterate over all cells
for (int idx = 0; idx < MATRIX_TOTAL_CELLS; ++idx) {
  mux.selectCellByIndex(idx);
  delayMicroseconds(MUX_SETTLE_TIME_US);
}
```

## Notes

- EN is active LOW: `enableAll()` drives `MUX_COMMON_EN_PIN` LOW.
- `Multiplexer` S3 pin is used only for columns (MUX2). For rows, S3 is tied to GND.