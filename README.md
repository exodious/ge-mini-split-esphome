# GE mini split over ESPHome

Local control of a GE ductless mini split from Home Assistant, without GE's app or cloud. A small ESP32 board takes the place of the split's Wi-Fi module and speaks GE's own GEA3 bus through [esphome-gea](https://github.com/mguaylam/esphome-gea).

Tested on a **GE ASYW24CRDDA1** wall-mounted indoor unit whose Wi-Fi module is a **GE WCATA008** (part 245D2232G003, FCC ID ZKJ-WCATA008). Other GE and Haier units with the same module should be close; the [SerialTap](https://github.com/tfindlay-au/SerialTap) project found the same bus on a Haier AS50QDFHRA.

- `esphome/ge-mini-split-qtpy.yaml`: the board's ESPHome firmware, for an Adafruit QT Py ESP32-S3 (TX GPIO37, RX GPIO35). Flash this one.
- `esphome/ge-mini-split.yaml`: the shared firmware this builds on; on its own it targets an Unexpected Maker FeatherS2 (TX GPIO43, RX GPIO44).
- `home-assistant/ge-mini-split-enforced.yaml`: an optional Home Assistant package that lets the remote make temporary changes (below).
- `docs/wiring.png` (source `docs/wiring.svg`): the wiring.

## Parts

| Part | Notes |
|---|---|
| Adafruit QT Py ESP32-S3, 8 MB flash, no PSRAM ([5426](https://www.adafruit.com/product/5426)) | ESPHome board `adafruit_qtpy_esp32s3_nopsram`. Uses the 5V, GND, 3V, MOSI (GPIO35) and MISO (GPIO37) pads. |
| SparkFun Logic Level Converter, Bi-Directional ([BOB-12009](https://www.sparkfun.com/products/12009)) | The split's data lines are 5 V; the board's are 3.3 V. Four BSS138 channels; two are used. |
| 1N5817 Schottky diode | One, in the 5 V line to the QT Py's 5V pad, so the split and USB can't feed each other. |
| A five-pin JST XA header (B05B-XASK-1) | The split's plug fits it, so the original module can go back in. |

## Wiring

Unplug the Wi-Fi module and use its five-wire plug. Go by wire color; these are the colors on the tested unit's harness. On the B05B-XASK-1 header the pins are 1 red, 2 orange, 3 yellow, 4 pink, 5 blue. Before powering, check that red lands on the 5 V pin.

The BOB-12009 has two rows of six pins ([schematic](http://cdn.sparkfun.com/datasheets/BreakoutBoards/Logic_Level_Bidirectional.pdf)): HV1, HV2, HV, GND, HV3, HV4 on the 5 V side and LV1, LV2, LV, GND, LV3, LV4 on the 3.3 V side. Use both GND pins.

| Wire | Split side | Connect to |
|---|---|---|
| Red | 5 V | Shifter HV, and the 1N5817's anode; the diode's banded end goes to the QT Py 5V pad |
| Orange | Data into the split | Shifter HV2; shifter LV2 to QT Py MISO pad (GPIO37, TX) |
| Yellow | Data out of the split | Shifter HV1; shifter LV1 to QT Py MOSI pad (GPIO35, RX) |
| Pink | Not used | Nothing |
| Blue | Ground | Shifter GND (5 V side); shifter GND (3.3 V side) to QT Py GND |

The shifter's LV goes to the QT Py's 3V pad.

![Wiring diagram](docs/wiring.png)

Flash the board over USB first, then unplug USB, and update it over Wi-Fi from then on. Never connect USB while the board is plugged into the split. Turn the split's breaker off while connecting anything.

## Setup

1. Add `wifi_ssid`, `wifi_password`, `mini_split_api_key` and `mini_split_ota_password` to your ESPHome `secrets.yaml`.
2. Flash `esphome/ge-mini-split-qtpy.yaml` over USB, for example `esphome run esphome/ge-mini-split-qtpy.yaml`, or install it from ESPHome Device Builder.
3. Wire it to the split as above. Home Assistant discovers it as "Mini Split".
4. Optional: copy `home-assistant/ge-mini-split-enforced.yaml` next to Home Assistant's `configuration.yaml`, load it as a package (the file's header shows the lines), and restart Home Assistant.

## What it does

From Home Assistant you can set:

- power,
- mode: Cool, Heat, Dry, Fan only,
- fan: Auto, Low, Medium, High,
- target temperature, 60 to 86 °F,
- vane swing.

It also reads:

- room temperature,
- coil temperature,
- blower speed,
- whether the outdoor compressor is running,
- the vane position the remote last set,
- link health: bytes received and checksum errors.

What it can't do, on the tested unit:

- **Aim the vane.** The split accepts a vane position over the bus and then ignores it, so only the remote can aim it. The position reading repeats the last position set, so it doesn't show where the vane is while it swings or after it stops. Turning swing off leaves the vane where it stopped.
- **Turn the display on or off.** The remote's Light button isn't on the bus.
- **Auto mode.** The remote has none, and the split doesn't report one.

The room temperature reads 0 °C (32 °F) from power-up until the unit first runs, and is jumpier than a room sensor, so it's better as a check than for control.

On a multi-zone system, the compressor reading follows the shared outdoor unit, so it can run while this indoor unit is off. If another indoor unit is in a conflicting mode (one heating, one cooling), the split beeps and its blower stops.

## The remote and enforced control

The remote is one-way infrared and sends all of its settings with every press. So any press puts back the remote's whole idea of the split, which can undo changes made from Home Assistant, including turning the unit back on.

The enforced-control package treats remote changes as temporary:

- A change that came from Home Assistant becomes Home Assistant's setting.
- A change from the remote starts an override. When the override length runs out, Home Assistant puts its settings back: power, mode, fan, target and swing.
- The board has two settings: **Enforced**, on by default, and **Remote override length**, 120 minutes by default, adjustable from 15 to 720. They live on the board so they survive restarts.
- With Enforced off, remote changes simply stand. Turning Enforced on adopts whatever the split is doing at that moment.
- `binary_sensor.mini_split_remote_override` is on during an override, so other automations, such as heating control, can leave the split alone while the remote is in charge.

It tells the two apart by Home Assistant's context: a change with no user and no automation behind it came from the split itself.

## Data map

Data IDs (ERDs) used, all confirmed on the tested unit against the remote:

| ERD | Meaning | Values |
|---|---|---|
| 0x7A0F | Power | bool |
| 0x7A01 | Mode | 0x00 Cool, 0x01 Fan only, 0x03 Heat, 0x04 Dry |
| 0x7A00 | Fan setting | 0x01 Auto, 0x02 Low, 0x04 Medium, 0x08 High |
| 0x7003 | Target temperature | °F, signed 16-bit |
| 0x7B06 | Target range | 60 to 86 °F on this unit |
| 0x7100 | Room temperature | tenths of °F |
| 0x7101 | Coil temperature | tenths of °F, in whole-°C steps |
| 0x7130 | Blower speed | rpm |
| 0x7132 | Blower target speed | rpm |
| 0x7261 | Outdoor compressor running | bool |
| 0x7A02 | Ambient temperature | whole °F |
| 0x7B07 | Vertical swing | bool, writable |
| 0x7962 | Vane position | 1 top to 4 bottom, 0 swinging; writes are acknowledged but ignored |

Bus settings: 230400 baud, GEA3, board address 0xBF, split address 0xC0.

## Related

- [ha-radiant-heating](https://github.com/exodious/ha-radiant-heating): heating control for Home Assistant for slow radiant floors. It doesn't drive a split yet; when it does, it should leave the split alone while the override sensor above is on.
- [airgradient-usb](https://github.com/exodious/airgradient-usb): an AirGradient air monitor read over USB instead of Wi-Fi.

## Credits

- [esphome-gea](https://github.com/mguaylam/esphome-gea) does the GEA3 work.
- [SerialTap](https://github.com/tfindlay-au/SerialTap) worked out the WCATA008's plug, the baud rate and the addresses.
