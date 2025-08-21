# 📚 RFID Matrix 8×12 Scanner - API Documentation

## Table of Contents
1. [Overview](#overview)
2. [Configuration](#configuration)
3. [StateManager](#statemanager)
4. [RFIDManager](#rfidmanager)
5. [MultiplexerManager](#multiplexermanager)
6. [ScanMatrix](#scanmatrix)
7. [DisplayManager](#displaymanager)
8. [Data Structures](#data-structures)
9. [Usage Examples](#usage-examples)
10. [Error Handling](#error-handling)
11. [Performance Optimization](#performance-optimization)

---

## Overview

The RFID Matrix 8×12 Scanner is an ESP32-based system that manages a 96-position RFID antenna matrix (8 rows × 12 columns) using two HP4067 multiplexers and a PN532 RFID module. The system operates in an event-driven mode, detecting card presence/absence in real-time.

### System Architecture
```
┌─────────────────────────────────────────────┐
│                 main.cpp                    │
│              (Coordinator)                  │
└┬─────────┬─────────┬─────────┬─────────┬────┘
 │         │         │         │         │
 ▼         ▼         ▼         ▼         ▼
ScanMatrix RFIDMgr  MuxMgr   Display   Config
│         │         │         │         │
│         │         │         │         │
▼         ▼         ▼         ▼         ▼
96 cells  PN532    HP4067   Serial    .h files
```

---

## Configuration

### Hardware Configuration (`include/config.h`)

#### I2C Settings for PN532
```cpp
#define PN532_SDA_PIN           21      // I2C data pin
#define PN532_SCL_PIN           22      // I2C clock pin
#define PN532_IRQ_DUMMY         -1      // Not used in I2C mode
#define PN532_RESET_DUMMY       -1      // Not used in I2C mode
```

#### Multiplexer Pin Configuration
```cpp
// HP4067 Multiplexer #1 (rows 0-7, S3=GND)
#define MUX1_S0_PIN             4       // Address bit 0
#define MUX1_S1_PIN             5       // Address bit 1
#define MUX1_S2_PIN             15      // Address bit 2
// S3 connected to GND for 8-channel mode

// HP4067 Multiplexer #2 (columns 0-11)
#define MUX2_S0_PIN             18      // Address bit 0
#define MUX2_S1_PIN             19      // Address bit 1
#define MUX2_S2_PIN             23      // Address bit 2
#define MUX2_S3_PIN             25      // Address bit 3

// Common EN pin for both multiplexers
#define MUX_COMMON_EN_PIN       26      // Enable/disable all multiplexers
```

#### Matrix Dimensions
```cpp
#define MATRIX_ROWS             8       // Number of rows
#define MATRIX_COLS             12      // Number of columns
#define MATRIX_TOTAL_CELLS      96      // Total cells (8 × 12)
```

#### Timing Configuration
```cpp
#define SCAN_DELAY_MS           20      // Delay between cell scans
#define PN532_TIMEOUT_MS        35      // PN532 operation timeout
#define MUX_SETTLE_TIME_US      50      // Multiplexer stabilization time
#define DISPLAY_UPDATE_INTERVAL 2000    // Display update interval (ms)
```

#### I2C Configuration
```cpp
#define I2C_FREQUENCY           100000  // 100kHz for stability
#define I2C_TIMEOUT_MS          100     // I2C timeout
```

#### Buffer Sizes
```cpp
#define UID_BUFFER_SIZE         7       // Maximum UID size
#define CARD_CACHE_SIZE         96      // Cache for all matrix cells
```

#### Debug Settings
```cpp
#define ENABLE_SERIAL_DEBUG     true    // Enable serial debug output
#define ENABLE_PERFORMANCE_LOG  true    // Enable performance logging
#define LOG_CARD_EVENTS         true    // Log card events
#define LOG_ERROR_EVENTS        true    // Log error events
```

---

## StateManager

The `StateManager` class handles system state transitions and provides state management functionality.

### Class Definition
```cpp
class StateManager {
    // Public methods
    void initialize();
    void updateState();
    void setState(SystemState newState);
    SystemState getCurrentState() const;
    SystemState getPreviousState() const;
    unsigned long getStateRunTime() const;
    bool isState(SystemState state) const;
    bool hasStateChanged() const;
    bool isInErrorState() const;
    unsigned long getStateDelay() const;
    bool isTimeForStateUpdate() const;
    uint32_t getStateTransitions() const;
    uint32_t getErrorCount() const;
    void incrementErrorCount();
    void reset();
    void handleError(const char* errorMessage);
    void printCurrentState() const;
    const char* getStateName(SystemState state) const;
};
```

### System States
```cpp
enum SystemState {
    STATE_INIT,           // System initialization
    STATE_SCANNING,       // Active matrix scanning mode
    STATE_SCAN_CELL,      // Scanning current cell
    STATE_PROCESS_CARD,   // Processing found card
    STATE_SWITCH_CELL,    // Switching to next cell
    STATE_UPDATE_DISPLAY, // Updating display
    STATE_IDLE,           // Idle mode
    STATE_ERROR           // Error handling
};
```

### Usage Examples

#### Basic State Management
```cpp
#include "state_manager.h"

StateManager stateManager;

void setup() {
    stateManager.initialize();
    stateManager.setState(STATE_SCANNING);
}

void loop() {
    stateManager.updateState();
    
    if (stateManager.isState(STATE_SCANNING)) {
        // Perform scanning operations
        scanMatrix();
    } else if (stateManager.isInErrorState()) {
        // Handle error state
        handleError();
    }
}
```

#### State Monitoring
```cpp
// Check if state has changed
if (stateManager.hasStateChanged()) {
    Serial.printf("State changed from %s to %s\n", 
        stateManager.getStateName(stateManager.getPreviousState()),
        stateManager.getStateName(stateManager.getCurrentState()));
}

// Get state runtime
unsigned long runtime = stateManager.getStateRunTime();
Serial.printf("Current state running for %lu ms\n", runtime);

// Check specific state
if (stateManager.isState(STATE_SCANNING)) {
    Serial.println("System is in scanning mode");
}
```

#### Error Handling
```cpp
// Handle errors
stateManager.handleError("PN532 connection lost");
stateManager.incrementErrorCount();

// Check error count
uint32_t errors = stateManager.getErrorCount();
Serial.printf("Total errors: %u\n", errors);
```

---

## RFIDManager

The `RFIDManager` class handles all RFID operations using the PN532 module.

### Class Definition
```cpp
class RFIDManager {
    // Public methods
    RFIDManager();
    ~RFIDManager();
    bool initialize();
    bool reconnect();
    void checkConnection();
    ScanResult scanCard();
    ScanResult scanCardFast();
    bool getLastUID(uint8_t* uid, uint8_t& uidLength) const;
    bool isLastReadValid() const;
    bool getInitialized() const;
    bool getConnected() const;
    uint32_t getTotalReads() const;
    uint32_t getSuccessfulReads() const;
    uint32_t getErrors() const;
    uint32_t getTimeouts() const;
    float getSuccessRate() const;
    void resetStatistics();
    bool testConnection();
    bool getFirmwareVersion();
    void printDiagnostics() const;
    void handleError(const char* errorMessage);
    void incrementError();
    void incrementTimeout();
};
```

### Scan Results
```cpp
enum ScanResult {
    SCAN_NO_CARD,         // No card found
    SCAN_CARD_FOUND,      // Card found
    SCAN_CARD_CHANGED,    // Card changed
    SCAN_ERROR            // Scan error
};
```

### Usage Examples

#### Basic RFID Operations
```cpp
#include "rfid_manager.h"

RFIDManager rfidManager;

void setup() {
    if (!rfidManager.initialize()) {
        Serial.println("Failed to initialize RFID manager");
        return;
    }
    
    // Test connection
    if (rfidManager.testConnection()) {
        Serial.println("PN532 connection successful");
    }
}

void loop() {
    // Scan for cards
    ScanResult result = rfidManager.scanCard();
    
    switch (result) {
        case SCAN_CARD_FOUND:
            Serial.println("Card detected!");
            // Get card UID
            uint8_t uid[7];
            uint8_t uidLength;
            if (rfidManager.getLastUID(uid, uidLength)) {
                Serial.print("UID: ");
                for (int i = 0; i < uidLength; i++) {
                    Serial.printf("%02X ", uid[i]);
                }
                Serial.println();
            }
            break;
            
        case SCAN_NO_CARD:
            // No card present
            break;
            
        case SCAN_ERROR:
            Serial.println("Scan error occurred");
            break;
    }
}
```

#### Statistics and Diagnostics
```cpp
// Get statistics
uint32_t totalReads = rfidManager.getTotalReads();
uint32_t successfulReads = rfidManager.getSuccessfulReads();
uint32_t errors = rfidManager.getErrors();
float successRate = rfidManager.getSuccessRate();

Serial.printf("Total reads: %u\n", totalReads);
Serial.printf("Successful reads: %u\n", successfulReads);
Serial.printf("Errors: %u\n", errors);
Serial.printf("Success rate: %.2f%%\n", successRate * 100);

// Print diagnostics
rfidManager.printDiagnostics();

// Reset statistics
rfidManager.resetStatistics();
```

#### Connection Management
```cpp
// Check connection status
if (!rfidManager.getConnected()) {
    Serial.println("PN532 disconnected, attempting reconnect...");
    if (rfidManager.reconnect()) {
        Serial.println("Reconnection successful");
    } else {
        Serial.println("Reconnection failed");
    }
}

// Get firmware version
if (rfidManager.getFirmwareVersion()) {
    Serial.println("Firmware version retrieved");
}
```

---

## MultiplexerManager

The `MultiplexerManager` class manages the two HP4067 multiplexers for matrix cell selection.

### Class Definition
```cpp
class MultiplexerManager {
    // Public methods
    MultiplexerManager();
    void initialize();
    void selectCell(int row, int col);
    void selectCellByIndex(int cellIndex);
    int getCurrentRow() const;
    int getCurrentCol() const;
    int getCurrentCellIndex() const;
    int nextCell();
    void enableAll();
    void disableAll();
    bool getEnabled() const;
    bool isValidCell(int row, int col) const;
    bool isValidCellIndex(int cellIndex) const;
    void indexToRowCol(int cellIndex, int& row, int& col) const;
    int rowColToIndex(int row, int col) const;
    void printCurrentSelection() const;
};
```

### Usage Examples

#### Basic Multiplexer Operations
```cpp
#include "multiplexer.h"

MultiplexerManager muxManager;

void setup() {
    muxManager.initialize();
    muxManager.enableAll();
}

void loop() {
    // Select specific cell by coordinates
    muxManager.selectCell(3, 5);  // Row 3, Column 5
    
    // Get current position
    int currentRow = muxManager.getCurrentRow();
    int currentCol = muxManager.getCurrentCol();
    int cellIndex = muxManager.getCurrentCellIndex();
    
    Serial.printf("Current cell: [%d,%d] (index %d)\n", 
        currentRow, currentCol, cellIndex);
    
    // Move to next cell
    int nextIndex = muxManager.nextCell();
    Serial.printf("Next cell index: %d\n", nextIndex);
}
```

#### Cell Index Management
```cpp
// Select cell by index (0-95)
muxManager.selectCellByIndex(42);

// Convert between index and coordinates
int row, col;
muxManager.indexToRowCol(42, row, col);
Serial.printf("Cell 42 is at [%d,%d]\n", row, col);

int index = muxManager.rowColToIndex(3, 6);
Serial.printf("Cell [3,6] has index %d\n", index);

// Validate cell coordinates
if (muxManager.isValidCell(5, 8)) {
    Serial.println("Valid cell coordinates");
}

if (muxManager.isValidCellIndex(95)) {
    Serial.println("Valid cell index");
}
```

#### Multiplexer Control
```cpp
// Enable/disable all multiplexers
muxManager.enableAll();
Serial.printf("Multiplexers enabled: %s\n", 
    muxManager.getEnabled() ? "Yes" : "No");

muxManager.disableAll();
Serial.printf("Multiplexers enabled: %s\n", 
    muxManager.getEnabled() ? "Yes" : "No");

// Print current selection
muxManager.printCurrentSelection();
```

---

## ScanMatrix

The `ScanMatrix` class manages the scanning of the entire 96-cell matrix and tracks card presence.

### Class Definition
```cpp
class ScanMatrix {
    // Public methods
    ScanMatrix(MultiplexerManager* mux, RFIDManager* rfid);
    void initialize();
    void update();
    ScanResult scanCurrentCell();
    ScanResult scanCell(int cellIndex);
    void startNewCycle();
    bool isCycleComplete() const;
    int getCurrentCellIndex() const;
    void moveToNextCell();
    const CardInfo& getCardInfo(int cellIndex) const;
    bool isCardPresent(int cellIndex) const;
    bool hasCardChanged(int cellIndex) const;
    void clearCardCache();
    int findCardsInMatrix() const;
    void printMatrixState() const;
    void printCardMatrix() const;
    unsigned long getCycleStartTime() const;
    uint32_t getCardsDetected() const;
    uint32_t getCardsRemoved() const;
    uint32_t getCardChanges() const;
    void resetStatistics();
    void printPerformanceMetrics() const;
    void printCardEvents() const;
};
```

### Usage Examples

#### Basic Matrix Scanning
```cpp
#include "scan_matrix.h"

MultiplexerManager muxManager;
RFIDManager rfidManager;
ScanMatrix scanMatrix(&muxManager, &rfidManager);

void setup() {
    muxManager.initialize();
    rfidManager.initialize();
    scanMatrix.initialize();
}

void loop() {
    // Update matrix scanning
    scanMatrix.update();
    
    // Check if cycle is complete
    if (scanMatrix.isCycleComplete()) {
        Serial.println("Full matrix scan complete");
        scanMatrix.startNewCycle();
    }
}
```

#### Cell-Specific Operations
```cpp
// Scan specific cell
ScanResult result = scanMatrix.scanCell(25);
switch (result) {
    case SCAN_CARD_FOUND:
        Serial.println("Card found in cell 25");
        break;
    case SCAN_CARD_CHANGED:
        Serial.println("Card changed in cell 25");
        break;
    case SCAN_NO_CARD:
        Serial.println("No card in cell 25");
        break;
}

// Get card information
const CardInfo& cardInfo = scanMatrix.getCardInfo(25);
if (cardInfo.present) {
    Serial.println("Card is present in cell 25");
    Serial.printf("Last seen: %lu ms ago\n", 
        millis() - cardInfo.lastSeen);
}

// Check card presence
if (scanMatrix.isCardPresent(25)) {
    Serial.println("Card detected in cell 25");
}

// Check if card changed
if (scanMatrix.hasCardChanged(25)) {
    Serial.println("Card state changed in cell 25");
}
```

#### Matrix Analysis
```cpp
// Find all cards in matrix
int cardCount = scanMatrix.findCardsInMatrix();
Serial.printf("Total cards in matrix: %d\n", cardCount);

// Print matrix state
scanMatrix.printMatrixState();

// Print visual card matrix
scanMatrix.printCardMatrix();
// Output example:
// [ ][ ][X][ ][ ][ ][ ][ ][ ][ ][ ][ ]
// [ ][ ][ ][ ][ ][X][ ][ ][ ][ ][ ][ ]
// [ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
// ...

// Get current scanning position
int currentCell = scanMatrix.getCurrentCellIndex();
Serial.printf("Currently scanning cell: %d\n", currentCell);
```

#### Statistics and Performance
```cpp
// Get event statistics
uint32_t detected = scanMatrix.getCardsDetected();
uint32_t removed = scanMatrix.getCardsRemoved();
uint32_t changes = scanMatrix.getCardChanges();

Serial.printf("Cards detected: %u\n", detected);
Serial.printf("Cards removed: %u\n", removed);
Serial.printf("Card changes: %u\n", changes);

// Get cycle timing
unsigned long cycleStart = scanMatrix.getCycleStartTime();
unsigned long cycleTime = millis() - cycleStart;
Serial.printf("Current cycle time: %lu ms\n", cycleTime);

// Print performance metrics
scanMatrix.printPerformanceMetrics();

// Print card events
scanMatrix.printCardEvents();

// Reset statistics
scanMatrix.resetStatistics();
```

---

## DisplayManager

The `DisplayManager` class handles all display and reporting functionality.

### Class Definition
```cpp
class DisplayManager {
    // Public methods
    DisplayManager(StateManager* state, RFIDManager* rfid, 
                   ScanMatrix* scan, MultiplexerManager* mux);
    void initialize();
    void update();
    bool isTimeForUpdate() const;
    void printSystemStatus() const;
    void printPerformanceReport() const;
    void printMatrixStatus() const;
    void printRFIDDiagnostics() const;
    void printFullReport() const;
    void setUpdateInterval(unsigned long interval);
    void setVerboseMode(bool verbose);
    void printStartupInfo() const;
    void printErrorReport() const;
    void printCardEvents() const;
    void printSeparator() const;
    void printHeader(const char* title) const;
    void printFooter() const;
};
```

### Usage Examples

#### Basic Display Setup
```cpp
#include "display_manager.h"

StateManager stateManager;
RFIDManager rfidManager;
ScanMatrix scanMatrix(&muxManager, &rfidManager);
MultiplexerManager muxManager;

DisplayManager displayManager(&stateManager, &rfidManager, 
                             &scanMatrix, &muxManager);

void setup() {
    stateManager.initialize();
    rfidManager.initialize();
    muxManager.initialize();
    scanMatrix.initialize();
    
    displayManager.initialize();
    displayManager.setUpdateInterval(5000);  // 5 second updates
    displayManager.setVerboseMode(true);
}

void loop() {
    // Update display if needed
    if (displayManager.isTimeForUpdate()) {
        displayManager.update();
    }
}
```

#### Various Report Types
```cpp
// Print system status
displayManager.printSystemStatus();
// Output example:
// ========================================
// RFID Matrix 8×12 - System Status
// ========================================
// State: SCANNING
// Uptime: 00:05:23
// Current Cell: 42 [3,6]
// Cards in Matrix: 3
// ========================================

// Print performance report
displayManager.printPerformanceReport();
// Output example:
// ========================================
// Performance Report
// ========================================
// Scan FPS: 2.1
// Cycle Time: 456ms
// Success Rate: 98.5%
// Errors: 2
// ========================================

// Print matrix status
displayManager.printMatrixStatus();
// Shows current matrix state with card positions

// Print RFID diagnostics
displayManager.printRFIDDiagnostics();
// Output example:
// ========================================
// RFID Diagnostics
// ========================================
// PN532 Status: Connected
// Firmware: 1.6
// Total Reads: 1247
// Success Rate: 98.5%
// ========================================

// Print full comprehensive report
displayManager.printFullReport();
// Combines all reports into one comprehensive output
```

#### Custom Formatting
```cpp
// Print custom headers and sections
displayManager.printHeader("Custom Report");
displayManager.printSeparator();
Serial.println("Custom content here...");
displayManager.printFooter();

// Print error report
displayManager.printErrorReport();
// Shows recent errors and error statistics

// Print card events
displayManager.printCardEvents();
// Shows recent card detection/removal events

// Print startup information
displayManager.printStartupInfo();
// Shows system initialization information
```

---

## Data Structures

### CardInfo Structure
```cpp
struct CardInfo {
    bool present;                    // Card presence flag
    uint8_t uid[UID_BUFFER_SIZE];   // Card UID array
    uint8_t uidLength;              // UID length
    unsigned long lastSeen;         // Last detection timestamp
    bool changed;                   // Change flag
};
```

### PerformanceMetrics Structure
```cpp
struct PerformanceMetrics {
    unsigned long totalScans;       // Total scan count
    unsigned long successfulReads;  // Successful read count
    unsigned long errors;           // Error count
    unsigned long lastCycleTime;    // Last cycle duration
    float currentFPS;               // Current frames per second
};
```

### Usage Examples

#### Working with CardInfo
```cpp
// Get card information
const CardInfo& cardInfo = scanMatrix.getCardInfo(25);

if (cardInfo.present) {
    Serial.print("Card UID: ");
    for (int i = 0; i < cardInfo.uidLength; i++) {
        Serial.printf("%02X ", cardInfo.uid[i]);
    }
    Serial.println();
    
    unsigned long timeSinceLastSeen = millis() - cardInfo.lastSeen;
    Serial.printf("Last seen: %lu ms ago\n", timeSinceLastSeen);
    
    if (cardInfo.changed) {
        Serial.println("Card state has changed");
    }
}
```

---

## Usage Examples

### Complete System Setup
```cpp
#include <Arduino.h>
#include "config.h"
#include "state_manager.h"
#include "rfid_manager.h"
#include "multiplexer.h"
#include "scan_matrix.h"
#include "display_manager.h"

// Global objects
StateManager stateManager;
RFIDManager rfidManager;
MultiplexerManager muxManager;
ScanMatrix scanMatrix(&muxManager, &rfidManager);
DisplayManager displayManager(&stateManager, &rfidManager, 
                             &scanMatrix, &muxManager);

void setup() {
    Serial.begin(115200);
    delay(1000);
    
    Serial.println("RFID Matrix 8×12 - Initializing...");
    
    // Initialize all components
    stateManager.initialize();
    stateManager.setState(STATE_INIT);
    
    if (!rfidManager.initialize()) {
        Serial.println("Failed to initialize RFID manager");
        stateManager.setState(STATE_ERROR);
        return;
    }
    
    muxManager.initialize();
    scanMatrix.initialize();
    displayManager.initialize();
    
    // Configure display
    displayManager.setUpdateInterval(2000);
    displayManager.setVerboseMode(true);
    
    // Start scanning
    stateManager.setState(STATE_SCANNING);
    
    Serial.println("System initialized successfully!");
    displayManager.printStartupInfo();
}

void loop() {
    // Update state machine
    stateManager.updateState();
    
    // Handle different states
    switch (stateManager.getCurrentState()) {
        case STATE_SCANNING:
            if (rfidManager.getConnected()) {
                scanMatrix.update();
            } else {
                stateManager.setState(STATE_ERROR);
            }
            break;
            
        case STATE_ERROR:
            // Attempt to reconnect
            if (rfidManager.reconnect()) {
                stateManager.setState(STATE_SCANNING);
            }
            break;
            
        default:
            delay(100);
            break;
    }
    
    // Update display periodically
    if (displayManager.isTimeForUpdate()) {
        displayManager.update();
    }
    
    delay(10); // Small delay for stability
}
```

### Event-Driven Card Detection
```cpp
void handleCardEvents() {
    // Scan current cell
    ScanResult result = scanMatrix.scanCurrentCell();
    
    switch (result) {
        case SCAN_CARD_FOUND:
            {
                int cellIndex = scanMatrix.getCurrentCellIndex();
                const CardInfo& cardInfo = scanMatrix.getCardInfo(cellIndex);
                
                Serial.printf(">>> CARD DETECTED in cell [%d] <<<\n", cellIndex);
                Serial.print("UID: ");
                for (int i = 0; i < cardInfo.uidLength; i++) {
                    Serial.printf("%02X ", cardInfo.uid[i]);
                }
                Serial.println();
                
                // Log event
                displayManager.printCardEvents();
            }
            break;
            
        case SCAN_CARD_CHANGED:
            {
                int cellIndex = scanMatrix.getCurrentCellIndex();
                Serial.printf(">>> CARD CHANGED in cell [%d] <<<\n", cellIndex);
            }
            break;
            
        case SCAN_NO_CARD:
            // No card present, continue scanning
            break;
            
        case SCAN_ERROR:
            Serial.println(">>> SCAN ERROR <<<");
            rfidManager.incrementError();
            break;
    }
}
```

### Performance Monitoring
```cpp
void monitorPerformance() {
    static unsigned long lastReport = 0;
    const unsigned long REPORT_INTERVAL = 10000; // 10 seconds
    
    if (millis() - lastReport >= REPORT_INTERVAL) {
        // Print performance metrics
        displayManager.printPerformanceReport();
        
        // Get RFID statistics
        uint32_t totalReads = rfidManager.getTotalReads();
        uint32_t successfulReads = rfidManager.getSuccessfulReads();
        float successRate = rfidManager.getSuccessRate();
        
        Serial.printf("RFID Stats - Total: %u, Success: %u, Rate: %.2f%%\n",
            totalReads, successfulReads, successRate * 100);
        
        // Get matrix statistics
        int cardCount = scanMatrix.findCardsInMatrix();
        uint32_t detected = scanMatrix.getCardsDetected();
        uint32_t removed = scanMatrix.getCardsRemoved();
        
        Serial.printf("Matrix Stats - Cards: %d, Detected: %u, Removed: %u\n",
            cardCount, detected, removed);
        
        lastReport = millis();
    }
}
```

---

## Error Handling

### Common Error Scenarios

#### PN532 Connection Issues
```cpp
void handlePN532Errors() {
    if (!rfidManager.getConnected()) {
        Serial.println("PN532 connection lost, attempting recovery...");
        
        // Try to reconnect
        if (rfidManager.reconnect()) {
            Serial.println("PN532 reconnection successful");
            stateManager.setState(STATE_SCANNING);
        } else {
            Serial.println("PN532 reconnection failed");
            stateManager.setState(STATE_ERROR);
            stateManager.incrementErrorCount();
        }
    }
}
```

#### Multiplexer Issues
```cpp
void handleMultiplexerErrors() {
    // Check if multiplexers are enabled
    if (!muxManager.getEnabled()) {
        Serial.println("Multiplexers disabled, re-enabling...");
        muxManager.enableAll();
    }
    
    // Validate cell selection
    int currentCell = muxManager.getCurrentCellIndex();
    if (!muxManager.isValidCellIndex(currentCell)) {
        Serial.printf("Invalid cell index: %d, resetting to 0\n", currentCell);
        muxManager.selectCellByIndex(0);
    }
}
```

#### Scan Matrix Errors
```cpp
void handleScanErrors() {
    // Check for scan errors
    uint32_t errors = rfidManager.getErrors();
    uint32_t timeouts = rfidManager.getTimeouts();
    
    if (errors > 10 || timeouts > 5) {
        Serial.println("High error rate detected, resetting RFID manager...");
        rfidManager.resetStatistics();
        
        // Attempt reconnection
        if (!rfidManager.reconnect()) {
            stateManager.setState(STATE_ERROR);
        }
    }
}
```

### Error Recovery Strategies

#### Automatic Recovery
```cpp
void automaticErrorRecovery() {
    if (stateManager.isInErrorState()) {
        Serial.println("Attempting automatic error recovery...");
        
        // Step 1: Try RFID reconnection
        if (rfidManager.reconnect()) {
            Serial.println("RFID reconnection successful");
            stateManager.setState(STATE_SCANNING);
            return;
        }
        
        // Step 2: Reset multiplexers
        muxManager.disableAll();
        delay(100);
        muxManager.enableAll();
        
        // Step 3: Reset scan matrix
        scanMatrix.clearCardCache();
        scanMatrix.resetStatistics();
        
        // Step 4: Try RFID reconnection again
        if (rfidManager.reconnect()) {
            Serial.println("Recovery successful after reset");
            stateManager.setState(STATE_SCANNING);
        } else {
            Serial.println("Recovery failed, staying in error state");
        }
    }
}
```

---

## Performance Optimization

### Timing Optimization
```cpp
// Optimize scan timing
#define OPTIMAL_SCAN_DELAY      20      // 20ms between cells
#define OPTIMAL_PN532_TIMEOUT   35      // 35ms PN532 timeout
#define OPTIMAL_MUX_SETTLE      50      // 50μs multiplexer settle

// In your code:
void optimizeTiming() {
    // Set optimal timing values
    // These are already configured in config.h for production use
}
```

### Memory Optimization
```cpp
// Monitor memory usage
void checkMemoryUsage() {
    size_t freeHeap = ESP.getFreeHeap();
    size_t minFreeHeap = ESP.getMinFreeHeap();
    
    Serial.printf("Free heap: %u bytes\n", freeHeap);
    Serial.printf("Min free heap: %u bytes\n", minFreeHeap);
    
    if (freeHeap < 10000) {  // Less than 10KB free
        Serial.println("Warning: Low memory!");
    }
}
```

### Scan Cycle Optimization
```cpp
// Optimize scan cycle
void optimizeScanCycle() {
    // Start new cycle when complete
    if (scanMatrix.isCycleComplete()) {
        scanMatrix.startNewCycle();
        
        // Print performance metrics
        displayManager.printPerformanceReport();
    }
    
    // Move to next cell efficiently
    scanMatrix.moveToNextCell();
}
```

### Display Optimization
```cpp
// Optimize display updates
void optimizeDisplay() {
    // Set appropriate update intervals
    displayManager.setUpdateInterval(2000);  // 2 seconds for normal operation
    displayManager.setVerboseMode(false);    // Disable verbose mode for performance
    
    // Only update when necessary
    if (displayManager.isTimeForUpdate()) {
        displayManager.update();
    }
}
```

---

## Conclusion

This comprehensive API documentation covers all public interfaces, functions, and components of the RFID Matrix 8×12 Scanner system. The system provides a robust, event-driven architecture for managing a 96-position RFID antenna matrix with real-time card detection capabilities.

### Key Features:
- **Event-driven scanning** - Real-time card detection
- **Robust error handling** - Automatic recovery mechanisms
- **Comprehensive monitoring** - Performance metrics and diagnostics
- **Modular architecture** - Clean separation of concerns
- **Production-ready** - Optimized for stability and performance

### Best Practices:
1. Always check return values from initialization functions
2. Implement proper error handling and recovery
3. Monitor system performance regularly
4. Use appropriate timing configurations for your hardware
5. Implement proper state management
6. Regular memory and performance monitoring

For additional support or questions, refer to the main README.md file or create an issue in the project repository.