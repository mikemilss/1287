# StateManager (`src/state_manager.{h,cpp}`)

Tracks and reports the system state machine.

## Class: `StateManager`

### Construction

- `StateManager()`

### Lifecycle

- `void initialize()` — Reset counters and set `STATE_INIT`.
- `void updateState()` — Time-based housekeeping; high-level transitions happen in `main.cpp`.
- `void setState(SystemState newState)` — Change state, track transitions, and timestamps.
- `void reset()` — Soft reset to `STATE_INIT` without clearing counters.
- `void handleError(const char* msg)` — Increment error count and enter `STATE_ERROR`.

### Queries

- `SystemState getCurrentState() const`
- `SystemState getPreviousState() const`
- `unsigned long getStateRunTime() const` — Milliseconds since state entry.
- `bool isState(SystemState s) const`
- `bool hasStateChanged() const`
- `bool isInErrorState() const`
- `unsigned long getStateDelay() const` — Recommended loop pacing per state.
- `bool isTimeForStateUpdate() const`
- `uint32_t getStateTransitions() const`
- `uint32_t getErrorCount() const`
- `void incrementErrorCount()`
- `void printCurrentState() const`
- `const char* getStateName(SystemState s) const`

## Usage Example

```cpp
StateManager state;
state.initialize();
state.setState(STATE_INIT);

// loop()
state.updateState();
switch (state.getCurrentState()) {
  case STATE_SCANNING:
    // perform scanning
    break;
  case STATE_ERROR:
    // recovery
    break;
  default:
    break;
}
```

## Notes

- High-level control resides in `main.cpp` switch over `getCurrentState()`.
- Debug output is rate-limited; critical transitions are always logged when `ENABLE_SERIAL_DEBUG` is true.