# Basic Usage

## Initialization

To use the MK_HC595 library, include the header file and create an instance of the `MK_HC595` class, specifying the number of shift registers in the chain.

```cpp
#include <MK_HC595.hpp>

// Define the pins connected to the shift register
const uint8_t dataPin = 2;
const uint8_t latchPin = 3;
const uint8_t clockPin = 4;

// Create an instance of MK_HC595 with one shift register
MK_HC595<1> hc595(dataPin, latchPin, clockPin);
```

## Setting and Toggling Pins

```cpp
void setup() {
  // Set pin state
  hc595.set(0, HIGH);  // Set pin 0 to high
}

void loop() {
  // Toggle all pins
  hc595.toggleAll();
  delay(1000);  // Delay for 1 second
}
```