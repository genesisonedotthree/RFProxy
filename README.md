# RFProxy

# 433 MHz RF Proxy for Home Assistant (ESP32-C6 + CC1101)

A guide for wiring an **ESP32-C6** microcontroller to a **CC1101** sub-1 GHz RF transceiver and configuring it as a native **433.92 MHz IR/RF Proxy** in **ESPHome** for **Home Assistant**.

---

## Hardware Requirements

- **Microcontroller:** ESP32-C6 development board (e.g., ESP32-C6-DevKitC-1)
- **RF Transceiver:** 8-pin CC1101 433 MHz module (with SMA antenna or helical coil antenna)
- **Cables:** 8x female-to-female Dupont jumper wires
- **Power Supply:** USB cable (5 V) to power the ESP32-C6 (the ESP32 regulates this down to 3.3 V for the CC1101)

---

## CC1101 8-Pin Header Layout

Most 8-pin CC1101 modules use a standard 2x4 pin header with zigzag numbering (only pins `1`, `2`, `7`, and `8` are typically silk-screened on the PCB):

```text
      +-------------------+
VCC --| 2   4   6   8     |-- GDO2 (RX)
GND --| 1   3   5   7     |-- MISO (SO)
      +-------------------+

        |   |   |   |
        |   |   |   +-- Pin 7: MISO / Pin 8: GDO2
        |   |   +------ Pin 5: SCK  / Pin 6: MOSI
        |   +---------- Pin 3: GDO0 / Pin 4: CSN
        +-------------- Pin 1: GND  / Pin 2: VCC (3.3 V)
```

---

## Wiring Diagram (Dual-Pin Mode)

This setup uses the recommended **Dual-Pin** configuration (`GDO0` dedicated to transmitting, `GDO2` dedicated to receiving).

> **Warning:** Connect the CC1101 `VCC` pin strictly to **3V3** on the ESP32-C6. Connecting it to 5 V will permanently damage the CC1101 transceiver.

| CC1101 Pin | Signal Name | ESP32-C6 Pin | Description |
| :--- | :--- | :--- | :--- |
| **Pin 1** | `GND` | **GND** | Common Ground |
| **Pin 2** | `VCC` | **3V3** | 3.3 V Power Supply |
| **Pin 3** | `GDO0` | **GPIO3** *(or GPIO4)* | Transmit Data (TX) |
| **Pin 4** | `CSN` | **GPIO10** | SPI Chip Select |
| **Pin 5** | `SCK` | **GPIO6** | SPI Clock |
| **Pin 6** | `MOSI` (SI) | **GPIO7** | SPI Master Out Slave In |
| **Pin 7** | `MISO` (SO) | **GPIO2** | SPI Master In Slave Out |
| **Pin 8** | `GDO2` | **GPIO5** | Receive Data (RX) |

*Note: Avoid strapping pins (`GPIO8`, `GPIO9`, `GPIO15`) on the ESP32-C6 to prevent boot issues. `GPIO3` is recommended over `GPIO4` (JTAG MTMS) to avoid compiler warnings.*

---

## ESPHome Device Configuration

### Prerequisites

- **ESPHome:** Version `2026.5.0` or newer
- **Home Assistant:** Version `2026.5` or newer (`2026.12+` required for full RX sniffing support in tools like HAIR)

### Step 1: Create the Device in ESPHome

1. Open the **ESPHome Device Builder** in Home Assistant.
2. Click **+ New Device** and give it a name (e.g., `rf-proxy-433`).
3. Select **ESP32-C6** as the target device.
4. Click **Edit** on the newly created device and replace the contents with the configuration below.

### Step 2: `rf-proxy-433.yaml`

```yaml
esphome:
  name: rf-proxy-433
  friendly_name: 433MHz RF Proxy
  on_boot:
    then:
      # Put CC1101 into receive mode immediately after boot
      - cc1101.begin_rx: cc1101_radio

esp32:
  board: esp32-c6-devkitc-1
  variant: esp32c6
  framework:
    type: esp-idf # Required for ESP32-C6

logger:

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# 1. SPI Bus for CC1101 communication
spi:
  clk_pin: GPIO6
  mosi_pin: GPIO7
  miso_pin: GPIO2

# 2. CC1101 Transceiver Configuration
cc1101:
  id: cc1101_radio
  cs_pin: GPIO10
  frequency: 433.92MHz
  modulation_type: ASK/OOK # Standard OOK modulation for 433 MHz remotes/lamps
  output_power: 10         # TX power in dBm (maximum: 11)
  # Do NOT define gdo0_pin here when using Dual-Pin wiring

# 3. Remote Transmitter (wired to CC1101 GDO0)
remote_transmitter:
  id: rf_tx
  pin: GPIO3
  carrier_duty_percent: 100% # Must be 100% for RF transmissions
  on_transmit:
    then:
      - cc1101.begin_tx: cc1101_radio
  on_complete:
    then:
      - cc1101.begin_rx: cc1101_radio

# 4. Remote Receiver (wired to CC1101 GDO2)
remote_receiver:
  id: rf_rx
  pin: GPIO5
  tolerance: 50%
  filter: 250us      # Filters out short ambient RF noise spikes
  idle: 4ms
  buffer_size: 4kb

# 5. Native Home Assistant RF Proxy Entities
radio_frequency:
  - platform: ir_rf_proxy
    name: "433MHz RF Transmitter"
    frequency: 433.92MHz
    remote_transmitter_id: rf_tx
    on_control:
      then:
        - if:
            condition:
              lambda: "return x.get_frequency().has_value() && *x.get_frequency() > 0;"
            then:
              - cc1101.set_frequency:
                  id: cc1101_radio
                  value: !lambda "return *x.get_frequency();"

  - platform: ir_rf_proxy
    name: "433MHz RF Receiver"
    frequency: 433.92MHz
    remote_receiver_id: rf_rx
```

### Step 3: Flash & Adopt in Home Assistant

1. Connect the ESP32-C6 to your computer via USB and click **Install** in ESPHome (subsequent updates can be installed wirelessly via OTA).
2. Verify in the ESPHome logs that `CC1101: Chip ID: 0x0004` appears without SPI errors.
3. Open **Settings -> Devices & Services** in Home Assistant and adopt the newly discovered **433MHz RF Proxy** device.
4. Both `radio_frequency` entities (`433MHz RF Transmitter` and `433MHz RF Receiver`) will now appear in Home Assistant (showing `Unknown` state by default, which is normal for stateless proxy entities).
