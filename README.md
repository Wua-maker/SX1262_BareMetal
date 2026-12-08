# SX1262_BareMetal
適用於AMB82MINI的LORA腳位定義
# SX1262_BareMetal

A lightweight, zero-dependency bare-metal SPI driver for **Semtech SX1262** LoRa modules (such as **Heltec HT-RA62**). 

Built directly on Semtech SX1262 register opcodes and Bit-Bang SPI, this library eliminates complex Hardware Abstraction Layer (HAL) conflicts, making it ideal for platforms where standard LoRa libraries struggle to initialize—such as **Realtek AMB82-MINI (RTL8735B)**—while remaining 100% compatible with **ESP32**, **STM32**, and **nRF52**.

---

## Features
* **Zero External Dependencies**: Uses standard Arduino `digitalWrite` / `digitalRead` with deterministic timing.
* **Direct Register Verification**: Built-in `readSyncWord()` check (`0x0740` == `0x1424`) to instantly diagnose SPI wiring issues.
* **Full TX & RX Support**: Supports continuous reception, RSSI/SNR readout, CRC validation, and automatic DIO2 RF switch control.
* **AS923 / Taiwan 923.2 MHz Ready**: Pre-configured defaults tailored for Taiwan NCC low-power ISM band (`920–925 MHz`), easily adjustable for `868 MHz` or `915 MHz`.

---

## Recommended Wiring for Realtek AMB82-MINI

When connecting an **HT-RA62 (SX1262)** module to an **AMB82-MINI**, avoid Boot Strapping pins (such as `GPIO 14`) and default system UART pins (`GPIO 0`, `GPIO 1`). The following pinout has been hardware-verified for stable boot and SPI communication:

| HT-RA62 Pin | AMB82-MINI Pin | Function | Notes |
| :--- | :--- | :--- | :--- |
| **VDD** | **3.3V** | Power Supply | Requires stable 3.3V (do not connect to 5V) |
| **GND** | **GND** | Common Ground | |
| **MOSI** | **GPIO 2** | SPI Data In | |
| **MISO** | **GPIO 3** | SPI Data Out | |
| **SCK** | **GPIO 4** | SPI Clock | |
| **NSS** | **GPIO 5** | Chip Select | Active LOW |
| **RST** | **GPIO 10** | Hardware Reset | Active LOW |
| **BUSY** | **GPIO 11** | Busy Indicator | Active HIGH |
| *DIO1 / DIO2 / DIO3* | *Unconnected* | *Optional* | *DIO2 is internally configured as RF switch* |
| *TXEN / RXEN* | *Unconnected* | *Optional* | *Handled automatically by module* |

> **Hardware Tip for AMB82-MINI Users:** Always disconnect external SPI/GPIO jumper wires from the board before uploading new firmware via UART, and power on external 3.3V rails cleanly to prevent Boot ROM stalls at `Load PARTBL` or `Load ISP_IQ`.

---

## Installation

1. Download this repository as a `.ZIP` file (**Code** -> **Download ZIP**).
2. Open **Arduino IDE** -> **Sketch** -> **Include Library** -> **Add .ZIP Library...**
3. Select the downloaded `.ZIP` file.
4. Open **File** -> **Examples** -> **SX1262_BareMetal** -> **BasicReceiver** to start testing.

---

## Quick Start

```cpp
#include <SX1262_BareMetal.h>

// Pins: MOSI, MISO, SCK, NSS, RST, BUSY
SX1262_BareMetal lora(2, 3, 4, 5, 10, 11);

void setup() {
  Serial.begin(115200);
  
  // Freq: 923.2 MHz, SF: 9, BW: 125kHz (0x04), CR: 4/7 (0x03), TX Power: 22 dBm
  if (lora.begin(923.2, 9, 0x04, 0x03, 22)) {
    Serial.println("SX1262 Ready!");
  } else {
    Serial.println("Init failed! Check SPI wiring.");
  }
}

void loop() {
  String msg;
  float rssi, snr;
  int len = lora.receiveString(msg, &rssi, &snr);
  
  if (len > 0) {
    Serial.printf("RX: %s | RSSI: %.1f dBm | SNR: %.1f dB\n", msg.c_str(), rssi, snr);
  }
}
```

---

## Parameter Reference

* **Bandwidth (`bw`)**: `0x04` = 125 kHz, `0x05` = 250 kHz, `0x06` = 500 kHz
* **Spreading Factor (`sf`)**: `7` to `12`
* **Coding Rate (`cr`)**: `0x01` = 4/5, `0x02` = 4/6, `0x03` = 4/7, `0x04` = 4/8

---

## License
Released under the [MIT License](LICENSE) by **Wua-maker**.
