# Setup and configuration

## Hardware

- An ESP32 board supported by the Arduino ESP32 core.
- A 5 V APA102 LED strip (the sketches default to 150 LEDs).
- A suitable regulated 5 V supply for the strip.
- Connecting wires; a level shifter may be needed if the strip does not
  reliably recognize the ESP32's 3.3 V data and clock signals.

Connect the strip's **DI** and **CI** inputs to the selected sketch's data and
clock GPIOs. Connect strip ground and ESP32 ground together. Power the strip
from its external supply, not from the ESP32 board. Check the LED strip and
power-supply specifications when choosing a supply.

| Sketch | Data GPIO | Clock GPIO | UDP port |
| --- | ---: | ---: | ---: |
| `Wruth_ESP_Prismatik.ino` | 3 | 2 | 19446 |
| `Wruth_UDP_test.ino` | 23 | 18 | 7890 |

Use GPIOs supported by the particular ESP32 board and avoid pins reserved by
that board. If you change the wiring, update `DATA_PIN` and `CLOCK_PIN` in the
selected sketch.

## Arduino setup

1. Install the Arduino IDE and Espressif's ESP32 board support.
2. Install the **FastLED** library from Arduino IDE's Library Manager.
   `WiFi.h` and `WiFiUdp.h` are provided by the ESP32 board support package.
3. Open only the sketch you intend to upload:
   - `Wruth_ESP_Prismatik.ino`, or
   - `Wruth_UDP_test.ino`.
4. Enter your Wi-Fi credentials in that sketch:
   - `Wruth_ESP_Prismatik.ino`: `ssid` and `password`.
   - `Wruth_UDP_test.ino`: `WIFI_SSID` and `WIFI_PASSWORD`.
5. Select the board matching your ESP32 module and its serial port, then
   compile and upload.
6. Open Serial Monitor at **115200 baud**. On successful connection, the
   firmware prints the board's IP address and the UDP port it listens on.

Replace the example credential values on your local copy only. Do not commit
real Wi-Fi credentials.

## Sender configuration

The receiving board and the sender must be on networks that can exchange UDP
traffic. Configure the sender to target the receiver's printed IP address and
to use the protocol and port for the firmware you uploaded:

- **`Wruth_ESP_Prismatik.ino`** listens on UDP **19446**. It expects packets
  beginning with the three-byte `Ada` header, followed by the Adalight count
  and checksum fields, then RGB pixel data. The count is decoded as
  `((hi << 8) + lo) + 1`; the receiver displays at most 150 pixels.
- **`Wruth_UDP_test.ino`** listens on UDP **7890**. It scans for 7-byte
  records beginning with `0x04`; each record contains a brightness byte, a
  two-byte big-endian LED index, and red, green, and blue bytes. Indices
  outside the configured 150 LEDs are ignored.

These are different packet formats. A sender configured for one receiver will
not necessarily work with the other, even if it can send UDP. Configure the
sender to emit the matching format and send packets directly to the receiver
IP and UDP port.

## Firmware settings

Both sketches define `NUM_LEDS` as `150`, `BRIGHTNESS` as `200`, and use
`APA102` LEDs with `BGR` color order. Adjust these values to match the strip.
The `Wruth_UDP_test.ino` sketch also limits updates to the configured LED
count, shows changes at a 10 ms interval (or immediately for a sufficiently
large color change), and fades LEDs that have not been updated recently.

## Troubleshooting

- **No Wi-Fi connection:** Confirm the SSID/password, Wi-Fi coverage, and
  that the board and network support the configured Wi-Fi band.
- **No packets received:** Check the IP address printed by the board, the UDP
  destination port, sender protocol, and any firewall or network isolation
  blocking UDP between devices.
- **Strip stays dark or colors are wrong:** Verify external 5 V power, common
  ground, DI/CI connections, GPIO numbers, strip direction, LED count, and
  color order.
- **Only part of the strip updates:** Confirm the sender's pixel count and
  ensure it is not sending indices beyond the configured 150 LEDs.
