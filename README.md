# ST7789 Display Testing - Wiring Guide

This project tests the **ST7789 1.3-inch 240x240 pixel TFT display** with two different ESP32 microcontroller boards.

## Display Module Specifications

- **Display Type:** ST7789 SPI TFT LCD Display
- **Resolution:** 240 × 240 pixels
- **Display Size:** 1.3 inches
- **Interface:** SPI (Serial Peripheral Interface)
- **Voltage:** 3.3V

## Display Pin Description

| Display Pin | Function | Description |
|---|---|---|
| **VCC** | Power Supply | 3.3V DC |
| **GND** | Ground | Ground connection |
| **SCL** | SPI Clock | Serial Clock (SCLK) |
| **SDA** | SPI MOSI | Master Output Slave Input (Data) |
| **DC** | Data/Command | Data/Command selection pin |
| **RST** | Reset | Hardware reset pin |
| **CS** | Chip Select | Chip Select (optional with ST7789) |
| **BLK** | Backlight | Backlight control (3.3V or GPIO controllable) |

---

## Wiring Configuration

### Option 1: ESP32 C3 SuperMini

The ESP32-C3 is a compact board with 22 GPIO pins. Use the following configuration:

#### Pin Connections

| Display Pin | ESP32 C3 Pin | GPIO Number | Notes |
|---|---|---|---|
| **VCC** | 3V3 | - | Power supply 3.3V |
| **GND** | GND | - | Ground |
| **SCL** | GPIO4 | 4 | SPI Clock (SCLK) |
| **SDA** | GPIO6 | 6 | SPI Data (MOSI) |
| **DC** | GPIO8 | 8 | Data/Command select |
| **RST** | GPIO9 | 9 | Reset pin |
| **CS** | GPIO7 | 7 | Chip Select (optional) |
| **BLK** | 3V3 | - | Backlight (can connect to 3.3V directly or GPIO3 for PWM control) |

#### Wiring Diagram (Text Format)

```
ESP32-C3 SuperMini               ST7789 Display
─────────────────               ──────────────

3V3 ───────────────────────────→ VCC (Power)
GND ───────────────────────────→ GND (Ground)

GPIO4 (SPI CLK) ───────────────→ SCL (Clock)
GPIO6 (SPI MOSI) ──────────────→ SDA (Data)
GPIO8 ────────────────────────→ DC (Data/Command)
GPIO9 ────────────────────────→ RST (Reset)
GPIO7 (Optional) ──────────────→ CS (Chip Select)
3V3 ───────────────────────────→ BLK (Backlight)
```

#### Arduino Code Configuration

```cpp
#define TFT_SCLK  4   // SPI Clock
#define TFT_MOSI  6   // SPI MOSI (Data)
#define TFT_DC    8   // Data/Command
#define TFT_RST   9   // Reset
#define TFT_CS    7   // Chip Select (optional)
```

---

### Option 2: ESP32 38-Pin Board

The standard ESP32 development board with 38 pins. This configuration uses hardware SPI pins (GPIO18 for CLK, GPIO23 for MOSI).

#### Pin Connections

| Display Pin | ESP32 Pin | GPIO Number | Notes |
|---|---|---|---|
| **VCC** | 3V3 | - | Power supply 3.3V |
| **GND** | GND | - | Ground |
| **SCL** | GPIO18 | 18 | SPI Clock (SCLK) - Hardware SPI |
| **SDA** | GPIO23 | 23 | SPI Data (MOSI) - Hardware SPI |
| **DC** | GPIO15 | 15 | Data/Command select |
| **RST** | GPIO17 | 17 | Reset pin |
| **CS** | GPIO14 | 14 | Chip Select |
| **BLK** | 3V3 | - | Backlight (can connect to 3.3V or GPIO2 for PWM) |

#### Wiring Diagram (Text Format)

```
ESP32 38-Pin Board               ST7789 Display
──────────────────               ──────────────

3V3 ───────────────────────────→ VCC (Power)
GND ───────────────────────────→ GND (Ground)

GPIO18 (SPI CLK) ──────────────→ SCL (Clock)
GPIO23 (SPI MOSI) ─────────────→ SDA (Data)
GPIO15 ────────────────────────→ DC (Data/Command)
GPIO17 ────────────────────────→ RST (Reset)
GPIO14 ────────────────────────→ CS (Chip Select)
3V3 ───────────────────────────→ BLK (Backlight)
```

#### Arduino Code Configuration

```cpp
#define TFT_CS   14   // Chip Select
#define TFT_RST  17   // Reset
#define TFT_DC   15   // Data/Command
// MOSI (GPIO23) and SCLK (GPIO18) use hardware SPI automatically

// Using Adafruit library with hardware SPI
Adafruit_ST7789 tft = Adafruit_ST7789(TFT_CS, TFT_DC, TFT_RST);
```

---

## Hardware Requirements

- **1× ST7789 1.3" Display Module**
- **1× ESP32 C3 SuperMini** OR **1× ESP32 38-Pin Board**
- **Jumper Wires** (8-10 wires recommended)
- **USB Cable** for programming
- **Optional:** 10µF capacitor (for RST pin stability)

---

## Initialization Code

### ST7789 Display Initialization

```cpp
#include <Adafruit_GFX.h>
#include <Adafruit_ST7789.h>

// For ESP32 38-Pin Board
Adafruit_ST7789 tft = Adafruit_ST7789(TFT_CS, TFT_DC, TFT_RST);

void setup(void) {
  Serial.begin(9600);
  
  // Initialize display: 240x240 pixels, SPI_MODE3
  tft.init(240, 240, SPI_MODE3);
  
  // Set rotation (0-3)
  tft.setRotation(2);
  
  // Clear screen
  tft.fillScreen(ST77XX_BLACK);
  
  Serial.println("Display initialized!");
}
```

---

## Important Notes

### Power Supply
- **Always use 3.3V** - The ST7789 display operates at 3.3V only
- Do NOT connect to 5V pins (will damage the display)
- Ensure a stable power supply with adequate current capacity (at least 100mA)

### SPI Communication
- **Standard SPI protocol** - SCL is clock, SDA is data (MOSI)
- **Hardware SPI recommended** for better performance
- Data is shifted out on the rising edge of the clock
- SPI_MODE3 is recommended for ESP32 boards

### Reset Pin
- A brief low pulse (> 10µs) on RST resets the display
- Can be tied to ESP32 EN pin for automatic reset, or controlled via GPIO

### Chip Select
- CS must be low during SPI communication
- Can be tied to GND if only one SPI slave device is present

### Backlight Control
- Connect BLK to 3.3V for constant brightness
- Connect to a GPIO pin and use PWM for brightness control

---

## Troubleshooting

| Issue | Possible Cause | Solution |
|---|---|---|
| Display not turning on | Wrong power connection | Check VCC and GND connections are secure |
| Garbled display | Wrong pin configuration | Verify GPIO pin definitions match your board |
| No display response | Communication error | Check SPI CLK and MOSI connections |
| Dim display | Backlight issue | Ensure BLK pin is connected to 3.3V or check PWM |
| Device not detected | Wrong SPI mode | Try SPI_MODE3 or verify CS/DC pins |

---

## Software Libraries

- **Adafruit GFX Library** - Core graphics functions
- **Adafruit ST7789 Library** - Hardware-specific driver for ST7789

Install via Arduino IDE Library Manager or PlatformIO

---

## References

- [Adafruit ST7789 Library](https://github.com/adafruit/Adafruit-ST7789-Library)
- [ESP32 GPIO Pinout](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/)
- [ST7789 Datasheet](https://www.displayfuture.com/Display/Active%20Matrix%20TFT%20LCD%20Display%20Modules/ST7789)

---

## Quick Start Checklist

- [ ] Connect VCC to 3.3V
- [ ] Connect GND to GND
- [ ] Connect SCL to appropriate SPI clock pin
- [ ] Connect SDA to appropriate SPI MOSI pin
- [ ] Connect DC to data/command pin
- [ ] Connect RST to reset pin
- [ ] Connect CS to chip select pin
- [ ] Connect BLK to 3.3V
- [ ] Verify all connections with multimeter
- [ ] Upload code to ESP32
- [ ] Monitor Serial output for initialization confirmation
