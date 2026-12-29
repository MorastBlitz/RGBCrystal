# Dokumentation

[English](documentation.md) · Deutsch · [Zurück zur README](../README.de.md)

## So funktioniert es

Der gesamte Code steht in `code.py`:

1. Die 12 LEDs leuchten bernsteinfarben mit 40 % Helligkeit.
2. Das Board verbindet sich mit dem WLAN aus `settings.toml`.
3. Ein Webserver startet auf Port 5000.
4. Die Hauptschleife beantwortet Anfragen und führt den laufenden Effekt weiter.

Jeder Knopf ruft eine Adresse der Lampe auf. Die zuletzt aufgerufene Adresse steht in `request_path`, und die Hauptschleife wählt
danach den Effekt. Gespeichert wird nichts: Nach einem Neustart leuchtet die Lampe wieder bernsteinfarben mit 40 %.

## Adressen

Alle Adressen sind einfache GET-Anfragen. Du kannst sie also auch aus Skripten oder einer Hausautomation aufrufen:

| Adresse | Wirkung |
| --- | --- |
| `/` | LEDs aus |
| `/change_bright` | Nächste Helligkeitsstufe |
| `/change_color` | Nächste feste Farbe |
| `/pulse_amber`, `/pulse_aqua` | Pulsieren |
| `/rainbow` | Regenbogen |
| `/sparkle_amber`, `/sparkle_aqua` | Funkeln |

```sh
curl http://192.168.1.42:5000/rainbow
```

Die Antwort ist immer die HTML-Seite mit dem aktuellen Status.

## Anpassen

| Was | Wo in `code.py` |
| --- | --- |
| Anzahl der LEDs | `num_pixels` |
| Datenpin | `pixel_pin` |
| Farbreihenfolge | `ORDER`, zum Beispiel `neopixel.RGB`, wenn Rot und Grün vertauscht sind |
| Helligkeit beim Start | `brightness=0.4`; nur 0.2, 0.4, 0.6, 0.8 oder 1, sonst bleibt der Knopf wirkungslos |
| Feste Farben | `colors`; ändert sich die Anzahl der Farben, auch `if i == 6` anpassen |
| Tempo der Effekte | `speed` (Sekunden zwischen zwei Schritten) und `period` (Sekunden pro Durchlauf) |

### Einen Effekt hinzufügen

Die [LED-Animation-Bibliothek](https://docs.circuitpython.org/projects/led-animation/en/latest/) enthält weitere Effekte. Als Beispiel ein Komet:

1. Oben in der Datei importieren und anlegen:

   ```python
   from adafruit_led_animation.animation.comet import Comet

   comet = Comet(pixels, speed=0.1, color=PURPLE, tail_length=6)
   ```

2. Eine Route neben den anderen ergänzen:

   ```python
   @server.route("/comet", GET)
   def client(request: Request):

       global request_path
       request_path = request.path

       return Response(request, HTML_TEMPLATE.format(insert=("Comet")), content_type="text/html")
   ```

3. In der Hauptschleife ergänzen:

   ```python
   if request_path == '/comet':
       comet.animate()
   ```

4. In `HTML_TEMPLATE` einen Knopf ergänzen:

   ```html
   <a href="/comet">
       <button>Comet</button>
   </a><br /><br />
   ```

### Feste IP-Adresse

Am einfachsten lässt du den Router der Lampe immer dieselbe Adresse zuweisen. Ihre MAC-Adresse steht beim Start in der seriellen
Konsole. Alternativ enthält `code.py` vier auskommentierte Zeilen für eine feste Adresse. Sie brauchen zusätzlich `import ipaddress`
am Anfang der Datei und müssen zu deinem Netz passen.

## Strom

Eine WS2812-LED braucht bei vollem Weiß bis zu etwa 60 mA, 12 LEDs also bis zu etwa 0,7 A, dazu kommt das Board. Viele USB-Anschlüsse
am Computer liefern nur 0,5 A. Nimm für hohe Helligkeit ein Netzteil mit mindestens 1 A.

## Bekannte Einschränkungen

- Das Verstellen der Helligkeit hält einen laufenden Effekt an. Die neue Stufe wird mit der nächsten Farbe oder dem nächsten Effekt sichtbar.
- Nach „Change Color“ zeigt der Status die RGB-Werte der Farbe, die als Nächstes kommt, nicht die der aktuellen.
- Das Öffnen oder Neuladen der Startseite schaltet die Lampe aus. Neuladen nach einem Knopfdruck löst diesen Knopf noch einmal aus.
- Ist das WLAN beim Start nicht erreichbar, hält das Programm an und versucht es nicht erneut. Drück RESET, sobald das WLAN wieder da ist.
- Es gibt weder Anmeldung noch Verschlüsselung. Betreib die Lampe nur in einem Netz, dem du vertraust.

## Hilfe bei Problemen

| Problem | Lösung |
| --- | --- |
| Kein Strom über die USB-C-Buchse | Manche einfachen Buchsen funktionieren nicht mit einem Kabel von USB-C auf USB-C. Probier ein Kabel von USB-A auf USB-C. |
| LEDs bleiben dunkel | 5V, GND und Datenleitung prüfen. Die Datenleitung gehört an den Eingang (DIN), nicht an den Ausgang (DOUT). |
| Lampe bleibt bernsteinfarben, Seite lädt nicht | Serielle Konsole lesen. Meist stimmen WLAN-Name oder Passwort nicht, oder das Netz läuft nur mit 5 GHz. |
| Browser findet nichts | Den Port mit angeben: `http://<Adresse>:5000`, mit `http`, nicht `https`. Handy und Lampe müssen im selben Netz sein; Gastnetze sperren den Zugriff oft. |
| `ImportError: no module named ...` | Die Bibliotheken mit `circup install adafruit_httpserver adafruit_led_animation` neu installieren. |
| `ValueError: Incompatible .mpy file` | Die Bibliotheken passen nicht zur CircuitPython-Version. Aus `lib/` löschen und mit circup neu installieren. |
| Rot und Grün sind vertauscht | `ORDER` auf `neopixel.RGB` ändern. |
| LEDs flackern oder zeigen falsche Farben | Datenleitung kurz halten und GND prüfen. Das Board sendet mit 3,3 V, die LEDs laufen mit 5 V; bei empfindlichen LEDs hilft ein Pegelwandler. |
