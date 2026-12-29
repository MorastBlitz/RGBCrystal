# RGB Crystal

[![GPL-3.0-Lizenz](https://img.shields.io/badge/Lizenz-GPL--3.0-blue)](LICENSE)

[English](README.md) · Deutsch

CircuitPython-Code für eine Kristalllampe aus dem 3D-Drucker mit 12 RGB-LEDs. Ein ESP32-S3-Zero stellt im WLAN eine kleine Webseite
bereit, über die du Farbe, Helligkeit und Effekte mit jedem Browser steuerst. Ohne App, ohne Cloud und ohne Konto.

| Die Lampe | Innenleben | Webseite (auf Englisch) |
| --- | --- | --- |
| <img src="docs/images/lamp.jpg" width="270" alt="Die Lampe auf einem Holztisch: eine Gruppe durchscheinender gedruckter Kristalle, von unten bernsteinfarben beleuchtet"> | <img src="docs/images/inside.jpg" width="270" alt="Die geöffnete Lampe: Das weiße Unterteil hält den ESP32-S3-Zero über dem LED-Ring, mit roten, schwarzen und blauen Kabeln; dahinter liegt der Kristallkörper"> | <img src="docs/images/web-interface.png" width="270" alt="Die Webseite der Lampe mit dem Titel Crystal Control Center, dem Status Rainbow und acht Knöpfen von Crystal OFF bis Sparkle Aqua"> |

Die Druckteile gibt es auf MakerWorld: [RGB Crystal Lamp – Web Controlled](https://makerworld.com/de/models/633452-rgb-crystal-lamp-web-controlled).

## Was du brauchst

| | |
| --- | --- |
| **Board** | Waveshare ESP32-S3-Zero |
| **LEDs** | LED-Ring mit 12 WS2812B-LEDs (NeoPixel), 5 V, 37 mm |
| **Strom** | USB-C-Buchse für den Kristallkörper und ein 5-V-Netzteil mit mindestens 1 A |
| **Druckteile** | Kristallkörper und Unterteil von der MakerWorld-Seite. Der Kristall auf den Fotos ist aus transluzentem PETG, mit nur 240 °C gedruckt, damit er nicht ganz klar wird. |
| **WLAN** | 2,4 GHz; 5 GHz unterstützt das Board nicht |
| **Software** | [CircuitPython](https://circuitpython.org/board/waveshare_esp32_s3_zero/) und zwei Bibliotheken von Adafruit, alles kostenlos |

## Verdrahtung

Die USB-C-Buchse versorgt das Board und den LED-Ring:

| Von | Nach |
| --- | --- |
| USB-C-Buchse 5V | 5V des Boards und 5V des LED-Rings |
| USB-C-Buchse GND | GND des Boards und GND des LED-Rings |
| Pin 1 des Boards (`board.D1`) | Dateneingang des LED-Rings (DI oder DIN) |

Das Unterteil mit Board und Ring rastet im Kristallkörper ein. Durch ein kleines Loch lässt es sich wieder lösen.

Die Buchse liefert nur Strom. Zum Kopieren von Dateien nimmst du den USB-C-Anschluss am Board; schließ nicht beide gleichzeitig an.

## Einrichten

1. CircuitPython nach der Anleitung auf der [Board-Seite](https://circuitpython.org/board/waveshare_esp32_s3_zero/) installieren.
   Danach erscheint ein Laufwerk namens `CIRCUITPY`.

2. Die Bibliotheken mit [circup](https://github.com/adafruit/circup) installieren:

   ```sh
   pip install circup
   circup install adafruit_httpserver adafruit_led_animation
   ```

3. `settings.toml.example` als `settings.toml` auf das Laufwerk kopieren und WLAN-Namen und Passwort eintragen.

4. `code.py` auf das Laufwerk kopieren. Die Lampe leuchtet bernsteinfarben und verbindet sich mit dem WLAN.

5. Die Adresse in der [seriellen Konsole](https://learn.adafruit.com/welcome-to-circuitpython/kattni-connecting-to-the-serial-console)
   ablesen und mit dem Port `:5000` im Browser öffnen:

   ```text
   Started development server on http://192.168.1.42:5000
   ```

In `settings.toml` steht dein WLAN-Passwort im Klartext. Die Datei ist in `.gitignore` eingetragen; veröffentliche sie nicht.

## Bedienung

| Knopf | Wirkung |
| --- | --- |
| Crystal OFF | Schaltet alle LEDs aus. Das Öffnen der Startseite bewirkt dasselbe. |
| Change Brightness | Nächste Stufe: 20, 40, 60, 80, 100 %. Die Lampe startet mit 40 %. |
| Change Color | Nächste feste Farbe: Bernstein, Aqua, Gold, Warmweiß, Violett, Jade |
| Pulse Amber, Pulse Aqua | Langsames Atmen in Bernstein oder Aqua |
| Rainbow | Wandernder Regenbogen |
| Sparkle Amber, Sparkle Aqua | Funkeln in Bernstein oder Aqua |

Eine neue Helligkeit wird erst mit der nächsten Farbe oder dem nächsten Effekt sichtbar, und das Verstellen hält einen laufenden
Effekt an. Stell deshalb zuerst die Helligkeit ein und wähle danach den Effekt.

Die Seite hat kein Passwort: Jeder in deinem WLAN kann die Lampe steuern. Mach sie nicht aus dem Internet erreichbar.

## Dokumentation

Die [Dokumentation](docs/documentation.de.md) beschreibt, wie der Code arbeitet, wie du LEDs, Farben und Effekte änderst, bekannte Einschränkungen und Hilfe bei Problemen.

## Stand

Die Lampe wurde mit CircuitPython 9.2.0-alpha.2351 und `adafruit_httpserver` 4.5.8 gebaut. Neuere Versionen sind nicht getestet. Melde
Probleme bitte als [Issue](../../issues), mit deiner CircuitPython-Version und der Ausgabe der seriellen Konsole.

## Dank

- Das 3D-Modell ist ein Remix von „Crystal Light Diffuser“ von digitallyforgeddesigns, „WaveShare-ESP32-S3-Zero Case“ und einem Modell auf
  Printables, alle verlinkt auf der [MakerWorld-Seite](https://makerworld.com/de/models/633452-rgb-crystal-lamp-web-controlled).
- [CircuitPython](https://github.com/adafruit/circuitpython) und die Bibliotheken
  [HTTPServer](https://github.com/adafruit/Adafruit_CircuitPython_HTTPServer),
  [LED Animation](https://github.com/adafruit/Adafruit_CircuitPython_LED_Animation) und
  [NeoPixel](https://github.com/adafruit/Adafruit_CircuitPython_NeoPixel) von Adafruit und Mitwirkenden (MIT)

## Lizenz

Code und Dokumentation stehen unter der [GNU General Public License v3.0](LICENSE). Das 3D-Modell ist nicht Teil dieses Repositorys. Es
ist auf MakerWorld unter Creative Commons Namensnennung – Nicht kommerziell – Weitergabe unter gleichen Bedingungen (CC BY-NC-SA) veröffentlicht.
