# Documentation

English · [Deutsch](documentation.de.md) · [Back to the README](../README.md)

## How it works

All of the code is in `code.py`:

1. The 12 LEDs light up amber at 40 % brightness.
2. The board connects to the Wi-Fi given in `settings.toml`.
3. A web server starts on port 5000.
4. The main loop answers requests and advances the running effect.

Each button calls an address on the lamp. The last address called is stored in `request_path`, and the main loop uses it to decide
which effect to run. Nothing is saved: after a restart the lamp is amber at 40 % again.

## Addresses

All addresses are plain GET requests, so you can also call them from scripts or a home automation system:

| Address | Effect |
| --- | --- |
| `/` | LEDs off |
| `/change_bright` | Next brightness level |
| `/change_color` | Next solid color |
| `/pulse_amber`, `/pulse_aqua` | Pulse |
| `/rainbow` | Rainbow |
| `/sparkle_amber`, `/sparkle_aqua` | Sparkle |

```sh
curl http://192.168.1.42:5000/rainbow
```

The answer is always the HTML page with the current status.

## Customizing

| What | Where in `code.py` |
| --- | --- |
| Number of LEDs | `num_pixels` |
| Data pin | `pixel_pin` |
| Color order | `ORDER`, for example `neopixel.RGB` if red and green are swapped |
| Brightness at startup | `brightness=0.4`; use 0.2, 0.4, 0.6, 0.8 or 1, otherwise the button has no effect |
| Solid colors | `colors`; if the number of colors changes, also adapt `if i == 6` |
| Speed of the effects | `speed` (seconds between two steps) and `period` (seconds per cycle) |

### Adding an effect

The [LED Animation library](https://docs.circuitpython.org/projects/led-animation/en/latest/) contains more effects. A comet as an example:

1. Import and create it at the top of the file:

   ```python
   from adafruit_led_animation.animation.comet import Comet

   comet = Comet(pixels, speed=0.1, color=PURPLE, tail_length=6)
   ```

2. Add a route next to the others:

   ```python
   @server.route("/comet", GET)
   def client(request: Request):

       global request_path
       request_path = request.path

       return Response(request, HTML_TEMPLATE.format(insert=("Comet")), content_type="text/html")
   ```

3. Add this to the main loop:

   ```python
   if request_path == '/comet':
       comet.animate()
   ```

4. Add a button to `HTML_TEMPLATE`:

   ```html
   <a href="/comet">
       <button>Comet</button>
   </a><br /><br />
   ```

### Fixed IP address

The easiest way is to have your router always assign the same address to the lamp. Its MAC address is shown in the serial console at
startup. Alternatively, `code.py` contains four commented-out lines for a fixed address. They also need `import ipaddress` at the top
of the file and must match your network.

## Power

A WS2812 LED draws up to about 60 mA in full white, so 12 LEDs draw up to about 0.7 A, plus the board. Many USB ports on computers
deliver only 0.5 A. For high brightness, use a power supply with at least 1 A.

## Known limitations

- Changing the brightness stops a running effect. The new level becomes visible with the next color or effect.
- After "Change Color" the status shows the RGB values of the color that comes next, not of the current one.
- Opening or reloading the start page turns the lamp off. Reloading after a button press triggers that button again.
- If the Wi-Fi is unavailable at startup, the program stops and does not try again. Press RESET once the Wi-Fi is back.
- There is no login and no encryption. Use the lamp only in a network you trust.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| No power through the USB-C socket | Some simple sockets do not work with a USB-C to USB-C cable. Try a USB-A to USB-C cable. |
| LEDs stay dark | Check 5V, GND and the data line. The data line must go to the input (DIN), not the output (DOUT). |
| Lamp stays amber, page does not load | Read the serial console. Usually the Wi-Fi name or password is wrong, or the network is 5 GHz only. |
| Browser finds nothing | Include the port: `http://<address>:5000`, with `http`, not `https`. Phone and lamp must be in the same network; guest networks often block access. |
| `ImportError: no module named ...` | Install the libraries again with `circup install adafruit_httpserver adafruit_led_animation`. |
| `ValueError: Incompatible .mpy file` | The libraries do not match the CircuitPython version. Delete them from `lib/` and install them again with circup. |
| Red and green are swapped | Change `ORDER` to `neopixel.RGB`. |
| LEDs flicker or show wrong colors | Keep the data line short and check GND. The board sends 3.3 V while the LEDs run on 5 V; a level shifter helps with sensitive LEDs. |
