# RGB Crystal

[![GPL-3.0 license](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

English · [Deutsch](README.de.md)

CircuitPython code for a 3D-printed crystal lamp with 12 RGB LEDs. An ESP32-S3-Zero serves a small web page on your Wi-Fi, and you
control color, brightness and effects from any browser. No app, no cloud and no account.

| The lamp | Inside | Web page |
| --- | --- | --- |
| <img src="docs/images/lamp.jpg" width="270" alt="The lamp on a wooden table: a cluster of translucent printed crystals glowing amber from below"> | <img src="docs/images/inside.jpg" width="270" alt="The open lamp: the white bottom part holds the ESP32-S3-Zero above the LED ring, with red, black and blue wires; the crystal body lies behind it"> | <img src="docs/images/web-interface.png" width="270" alt="The lamp's web page, titled Crystal Control Center, with the status Rainbow and eight buttons, from Crystal OFF to Sparkle Aqua"> |

The printed parts are on MakerWorld: [RGB Crystal Lamp – Web Controlled](https://makerworld.com/de/models/633452-rgb-crystal-lamp-web-controlled).

## What you need

| | |
| --- | --- |
| **Board** | Waveshare ESP32-S3-Zero |
| **LEDs** | LED ring with 12 WS2812B LEDs (NeoPixel), 5 V, 37 mm |
| **Power** | USB-C socket for the crystal body, and a 5 V power supply with at least 1 A |
| **Printed parts** | Crystal body and bottom part from the MakerWorld page. The crystal in the photos is translucent PETG, printed at only 240 °C so that it does not become completely clear. |
| **Wi-Fi** | 2.4 GHz; the board does not support 5 GHz |
| **Software** | [CircuitPython](https://circuitpython.org/board/waveshare_esp32_s3_zero/) and two Adafruit libraries, all free |

## Wiring

The USB-C socket powers the board and the LED ring:

| From | To |
| --- | --- |
| USB-C socket 5V | 5V of the board and 5V of the LED ring |
| USB-C socket GND | GND of the board and GND of the LED ring |
| Board pin 1 (`board.D1`) | Data input of the LED ring (DI or DIN) |

The bottom part with the board and the ring snaps into the crystal body. A small hole lets you take it out again.

The socket only supplies power. To copy files, use the USB-C port on the board, and do not connect both at the same time.

## Setup

1. Install CircuitPython on the board, following the [board page](https://circuitpython.org/board/waveshare_esp32_s3_zero/).
   Afterwards a drive named `CIRCUITPY` appears.

2. Install the libraries with [circup](https://github.com/adafruit/circup):

   ```sh
   pip install circup
   circup install adafruit_httpserver adafruit_led_animation
   ```

3. Copy `settings.toml.example` to the drive as `settings.toml` and enter your Wi-Fi name and password.

4. Copy `code.py` to the drive. The lamp lights up amber and connects to your Wi-Fi.

5. Read the address from the [serial console](https://learn.adafruit.com/welcome-to-circuitpython/kattni-connecting-to-the-serial-console)
   and open it in a browser, including the port `:5000`:

   ```text
   Started development server on http://192.168.1.42:5000
   ```

`settings.toml` contains your Wi-Fi password in plain text. It is listed in `.gitignore`; do not publish it.

## Controls

| Button | Effect |
| --- | --- |
| Crystal OFF | Turns all LEDs off. Opening the start page does the same. |
| Change Brightness | Next level: 20, 40, 60, 80, 100 %. The lamp starts at 40 %. |
| Change Color | Next solid color: amber, aqua, gold, old lace (warm white), purple, jade |
| Pulse Amber, Pulse Aqua | Slow breathing in one color |
| Rainbow | Moving rainbow |
| Sparkle Amber, Sparkle Aqua | Sparkling in one color |

A new brightness only becomes visible with the next color or effect, and changing it stops a running effect. So set the brightness
first, then choose the effect.

The page has no password: anyone on your Wi-Fi can control the lamp. Do not make it reachable from the internet.

## Documentation

The [documentation](docs/documentation.md) covers how the code works, how to change LEDs, colors and effects, known limitations and troubleshooting.

## Status

The lamp was built with CircuitPython 9.2.0-alpha.2351 and `adafruit_httpserver` 4.5.8. Newer versions have not been tested. Please
report problems as an [issue](../../issues), with your CircuitPython version and the output of the serial console.

## Credits

- The 3D model is a remix of "Crystal Light Diffuser" by digitallyforgeddesigns, "WaveShare-ESP32-S3-Zero Case" and a model on Printables,
  all linked on the [MakerWorld page](https://makerworld.com/de/models/633452-rgb-crystal-lamp-web-controlled).
- [CircuitPython](https://github.com/adafruit/circuitpython) and the libraries
  [HTTPServer](https://github.com/adafruit/Adafruit_CircuitPython_HTTPServer),
  [LED Animation](https://github.com/adafruit/Adafruit_CircuitPython_LED_Animation) and
  [NeoPixel](https://github.com/adafruit/Adafruit_CircuitPython_NeoPixel) by Adafruit and contributors (MIT)

## License

The code and documentation are under the [GNU General Public License v3.0](LICENSE). The 3D model is not part of this repository. It is
published on MakerWorld under Creative Commons Attribution-NonCommercial-ShareAlike (CC BY-NC-SA).
