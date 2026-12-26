# LightUpLife-Element-14

Firmware for receiving LED color data over Wi-Fi and displaying it on an
APA102 LED strip. This project was created for the
[Light Up Your Life challenge on element14](https://community.element14.com/challenges-projects/design-challenges/light-up-your-life/dc/dc/79/light_up_your_life?ICID=light-up-your-life-challenge-topbanner).

## Choose a receiver

The repository contains two separate Arduino sketches. Upload one sketch at a
time; they use different pins, UDP ports, and packet formats.

| Sketch | Intended input | UDP port | APA102 data / clock pins |
| --- | --- | ---: | --- |
| `Wruth_ESP_Prismatik.ino` | Adalight-framed RGB data over UDP | 19446 | 3 / 2 |
| `Wruth_UDP_test.ino` | DNRGB-style 7-byte LED records over UDP | 7890 | 23 / 18 |

Both sketches are configured for 150 APA102 LEDs, use FastLED, and start a
Wi-Fi station that listens for UDP packets. Match the sender's output protocol
and destination port to the selected sketch.

## Quick start

1. Wire an APA102 strip to the ESP32 as described in
   [Setup and configuration](docs/SETUP.md).
2. Install the ESP32 Arduino board support and the FastLED library.
3. Open the sketch you want to use and replace its Wi-Fi SSID and password.
4. Select the matching ESP32 board and serial port in Arduino IDE, then upload.
5. Open Serial Monitor at 115200 baud and note the IP address printed after
   the board connects.
6. Configure the sender to send the matching packet format to that IP address
   and the port shown above.

See [Setup and configuration](docs/SETUP.md) for detailed instructions,
configuration details, and troubleshooting.

## Repository files

- `Wruth_ESP_Prismatik.ino` — receives `Ada`-header RGB packets on UDP port
  19446 and applies the received pixels to the strip.
- `Wruth_UDP_test.ino` — receives 7-byte DNRGB-style LED records on UDP port
  7890, buffers colors, and fades pixels that stop receiving updates.
- `docs/SETUP.md` — wiring, firmware setup, sender configuration, and
  troubleshooting.

## Safety and credentials

Power the LED strip from a suitable external supply; do not draw strip power
through the ESP32 board. Connect the supply ground to the ESP32 ground, and
check the strip's voltage and current requirements before use.

Wi-Fi credentials are stored in the sketch source. Keep real credentials
private and do not commit them to this repository.
