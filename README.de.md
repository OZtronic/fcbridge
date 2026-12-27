**Sprache / Language / Język:** [Polski](README.md) · [English](README.en.md) · **Deutsch**

# FCbridge

**Volle Betaflight-Konfiguration über WiFi — ohne USB-Kabel, direkt auf dem Flugfeld.**
FCbridge ist ein kleines ESP32-Modul, das fest in deiner Drohne an einem
freien UART des Flugcontrollers sitzt. Wenn du eine Einstellung ändern
willst, weckt es für ein kurzes Fenster sein eigenes WiFi und reicht den
seriellen Port des Controllers ins Netzwerk durch, sodass sich die
Betaflight-App mit deiner Drohne genau wie über ein Kabel verbindet:
alle Konfigurator-Tabs und die Kommandozeile (CLI).

Ein Produkt von **OZtronic**. Aktuelle Firmware-Version: **1.0.0** — die
erste offizielle Version des Produkts.

📄 **Ausführliche Schritt-für-Schritt-Anleitung (auf Polnisch):** [instrukcja-fcbridge.pdf](docs/instrukcja-fcbridge.pdf) — Verkabelung, erster Start, Panel, App-Verbindung und Fehlersuche.

🌐 **Firmware aus dem Browser flashen:** [oztronic.github.io/fcbridge/webflasher](https://oztronic.github.io/fcbridge/webflasher/) — ohne Downloads und ohne Installationen.

![FCbridge in Aktion: das Modul-Panel und die Betaflight-App, verbunden mit einem echten Flugcontroller](docs/demo.gif)

## Was FCbridge auszeichnet

- **Fest an einem freien UART des Flugcontrollers montiert** — das Modul
  ist immer in der Drohne, bereit, sobald auf dem Feld etwas geändert
  werden muss.
- **Arbeitet mit der offiziellen Betaflight-App** auf dem Desktop, auf
  dem Telefon und im Browser; es wird im Netzwerk automatisch gefunden,
  wie die Bridges, die die App bereits kennt.
- **Volle Konfiguration wie über ein USB-Kabel:** alle
  Konfigurator-Tabs und die Kommandozeile (CLI).
- **Ein Funkmodul, das schläft:** Es schaltet sich auf Wunsch per
  Tastendruck ein, schaltet sich bei Leerlauf selbst ab und sofort beim
  Scharfmachen der Drohne — im Flug bleibt das Modul stumm.
- **Kein Kabel auf dem Feld:** Konfiguration über das eigene WiFi des
  Moduls oder über dein Heimnetzwerk auf dem Tisch.
- **Kostenlose Firmware**, Updates aus dem Panel des Moduls und Flashen
  aus dem Browser (Web Flasher) — ohne zu installierende Programme.
- **Günstige, verbreitete ESP32-C3- und ESP32-WROOM-Boards** — eine
  DIY-Version zum Selberflashen.

## Unterstützte Boards

Dieselbe Firmware läuft auf zwei Boards — das Panel zeigt das Board
neben der Version (z. B. `FW 1.0.0-C3`), und die Update-Datei ist
board-spezifisch: Ein Modul nimmt nur die Datei für **sein eigenes**
Board an.

| Board | Status | Update-Datei (Panel / OTA) | Erstes Flashen (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | Hauptboard, vollständig getestet | `fcbridge-ota-<Version>.bin` | Web Flasher oder `firmware/esptool/fcbridge-full-0x0-<Version>.bin` |
| **ESP32-WROOM DevKit** (klassischer ESP32) | Port, live getestet | `fcbridge-wroom-ota-<Version>.bin` | Web Flasher (Board-Auswahl) oder `firmware/esptool/fcbridge-wroom-full-0x0-<Version>.bin` |

| | ESP32-C3 Super Mini | ESP32-WROOM DevKit |
|---|---|---|
| Anschluss an den FC | TX = GPIO4, RX = GPIO5 | TX = GPIO16, RX = GPIO17 |
| BOOT-Taster (Funk wecken) | GPIO9 | GPIO0 |
| Status-LED | eingebaute RGB-LED | eingebaute einfarbige LED |
| USB | natives USB | eingebaute USB-UART-Bridge |

⚠️ **Lade immer die Datei für DEIN Board herunter.** Ein Build für das
andere Board startet auf deinem nicht. Eine falsch geflashte Datei
bedeutet erneutes Flashen über USB.

## Verkabelung

Vier Drähte an einen **freien UART** des Flugcontrollers: 5 V, GND und
die beiden Signalleitungen, TX und RX gekreuzt (TX des Moduls an das
RX-Pad des Controllers, RX des Moduls an das TX-Pad). Auf der
Betaflight-Seite ist nur **MSP an diesem UART** einzustellen (Tab
„Ports“) — sonst nichts.

![Anschlussschema](screenshots/schemat-podlaczenia.png)

Die Bridge ist transparent: Sie versteht und verändert keine
MSP-Frames, sie bewegt nur Bytes zwischen UART und Netzwerk. Das USB
des Flugcontrollers funktioniert parallel weiter — du kannst das Kabel
jederzeit stecken und ziehen, ohne die Bridge zu stören. Das Flashen
der Controller-Firmware selbst bleibt USB-Sache; die Bridge tut das
nicht.

## Der Funk: ein kurzes Fenster, nur auf Wunsch

- Im Alltag ist das WiFi des Moduls **komplett aus** — es sendet nichts
  und belegt nichts im 2,4-GHz-Band.
- Nach dem Einschalten wacht der Funk **von selbst für die eingestellte
  Zeit** auf (Standard 40 Sekunden; im Panel 20–300 Sekunden) — das ist
  dein Verbindungsfenster. Eine offene App-Sitzung hält den Funk
  eingeschaltet, auch im Hintergrund; eine Sitzung ganz ohne Verkehr
  gilt nach 5 Minuten als verlassen, und der Countdown des Fensters
  läuft weiter.
- Nach dem Trennen und der eingestellten Leerlaufzeit schaltet der
  Funk komplett ab. Der BOOT-Taster am Modul weckt ihn jederzeit wieder (zweiter
  Druck: aus).
- **Scharfmachen tötet den Funk sofort:** Das Modul sieht den
  MSP-Verkehr, und in dem Moment, in dem der Controller scharf macht,
  ist das WiFi aus — unabhängig von Sitzung und Timer.
- Die WiFi-Sendeleistung ist im Panel einstellbar — auf dem Feld reicht
  das Minimum, die Drohne steht direkt neben dir.

## Das Panel

Das Web-Panel des Moduls ist nur bei eingeschaltetem Funk erreichbar.
Auf dem Telefon öffnet es sich von selbst, sobald du dem Netzwerk des
Moduls beitrittst (Captive Portal), und in einem normalen Browser unter
**fcbridge.local** (eigenes Netzwerk des Moduls) oder
**fcbridge-xxxx.local** (dein Heimnetzwerk) — die Karte
*Zugriffsadressen* im Status-Tab zeigt immer beide Adressen mit den
echten Werten des Moduls, du musst dir keine IP merken.

![Panel — Zugriffsadressen](screenshots/panel-adresy.png)

- **Status** — ob der Flugcontroller auf MSP antwortet, wer verbunden
  ist, übertragene Daten, Scharf-Status, der mDNS-Name und der
  Modus-Schalter der Bridge (unten).
- **Radio** — WiFi-Leistung, das Passwort für das eigene Netzwerk des
  Moduls — das Feld zeigt das aktuelle Passwort (Standard `most1234` —
  stelle dein eigenes ein), der Schalter
  „Funk beim Scharfmachen töten“ und das Heimnetzwerk: SSID, Passwort
  und die Adresse des Moduls darin (feste IP mit Gateway/Maske/DNS auf
  Auto oder manuell).
- **Aktualisierung** — Firmware-Update aus einer Datei, mit
  Fortschrittsbalken. Einstellungen speichern sich im ganzen Panel von
  selbst, sobald du sie änderst (Autosave).
- **Info** — Version, Board, Anschlussbeschreibung und Support-Links.

### Zwei Modi: echter Controller und Testmodus

Im Status-Tab (und auf der Verbindungskarte) wählst du, womit die App
sprechen soll:

- **Echter Controller (transparent)** — der Normalmodus: Die App spricht
  mit deinem Flugcontroller.
- **Testmodus (Responder)** — ein Tischmodus ohne angeschlossenen
  Controller: Das Modul antwortet selbst mit Testdaten, damit du den
  ganzen Verbindungsweg prüfen kannst. Das Panel sagt es in klaren
  Worten — im Testmodus zeigt die App die Testdaten des Moduls, nicht
  deine Drohne.

## Die Betaflight-App verbinden

Im Panel, im Status-Tab, führt die Verbindungskarte in **zwei
Schritten**: **„Schritt 1: Zertifikat akzeptieren“** und dann
**„Schritt 2: Betaflight öffnen“** — der Button von Schritt 2 öffnet
die App mit der fertigen Adresse dieses Moduls; der QR-Code daneben
trägt dieselbe Adresse für ein zweites Gerät. Das Modul meldet sich außerdem
per mDNS, sodass die App es im Netzwerk von selbst finden kann.

- **Desktop-App** — verbindet sich über TCP
  (`tcp://<Moduladresse>:5761`) oder WebSocket
  (`ws://<Moduladresse>/serial`).
- **Web-App** (app.betaflight.com, HTTPS) — verbindet sich nur über den
  verschlüsselten WebSocket, **WSS** (`wss://<Moduladresse>:5762/serial`).
  Mache vor der ersten Verbindung **Schritt 1** auf der
  Verbindungskarte: Akzeptiere das Zertifikat des Moduls in diesem
  Browser (einmalig) — das Zertifikat ist selbstsigniert, das Modul
  stellt es nur für sich selbst aus; ohne diesen Schritt zeigt die
  App nur „Connection failed“.

![Panel — Karte „Betaflight öffnen“](screenshots/panel-polaczenie.png)

## Updates

Weitere Updates laufen **über das Panel des Moduls**: Panel öffnen,
Tab „Aktualisierung“ wählen und die eine Datei für dein Board aus dem
Ordner `firmware/` dieses Repositorys (oder aus den Assets des Release)
hochladen: `fcbridge-ota-1.0.0.bin` für den ESP32-C3 oder
`fcbridge-wroom-ota-1.0.0.bin` für den ESP32-WROOM. Das Panel zeigt den
Fortschritt, das Modul startet neu, und deine Einstellungen bleiben
erhalten.

**Erste Installation (empfohlen):** Flashe die Firmware direkt aus dem
Browser mit dem [FCbridge Web Flasher](https://oztronic.github.io/fcbridge/webflasher/) —
Modul per USB anschließen, Seite in Chrome, Edge oder Opera auf dem
Computer öffnen, dein Board aus der Liste wählen und „Installieren“
klicken. Nichts herunterzuladen, nichts zu installieren.

Nur für Fortgeschrittene: erste Installation auf ein leeres Modul oder
ein Modul, das nicht reagiert. Das volle esptool-Image liegt separat im
Ordner `firmware/esptool/` (`fcbridge-full-0x0-1.0.0.bin` für den C3,
`fcbridge-wroom-full-0x0-1.0.0.bin` für den WROOM, Adresse 0x0).
Hinweis: Ein volles Image löscht den Speicher des Moduls, inklusive
aller Einstellungen. Im Alltag brauchst du diese Datei nicht.

## Kompatibilität

- Jeder Flugcontroller mit einem **freien UART** und dort aktiviertem
  **MSP** — das ist die ganze Anforderung. Der Bridge sind Modell des
  Controllers und dessen Firmware-Version gleich; sie bewegt nur
  MSP-Bytes.
- **Live bestätigt:** volle Konfiguration (Tabs und CLI) eines
  Betaflight-2025.12-Flugcontrollers (F405) über das in der Drohne
  eingebaute C3-Modul.
- Modul-Hardware: ESP32-C3 Super Mini oder ESP32-WROOM DevKit
  (siehe Unterstützte Boards).

## Firmware-Modell und Lizenz

Du kannst die FCbridge-Firmware **kostenlos** herunterladen und auf dein eigenes ESP32-Board flashen — die Anleitungen stehen in diesem Repository. Wenn du eine fertige Lösung bevorzugst, kannst du ein **OZtronic-Kit** kaufen: ein aufgebautes Board, ein Gehäuse, ein Kabel und Support. Beide Wege sind hier willkommen — wir bekämpfen keine Bastler, wir kommen selbst von dort.

Das Projekt ist ein Hobby-Bau; die Firmware ist und bleibt kostenlos. Wenn du dich an den nächsten Prototypen beteiligen möchtest: Ko-fi (Karte/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK): buycoffee.to/fpv-taxi

Nutzungsbedingungen der Firmware (vollständiger Text: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- der Quellcode **wird nicht veröffentlicht** und bleibt Eigentum von OZtronic;
- die Firmware darf heruntergeladen und **für den persönlichen Gebrauch** verwendet werden;
- du darfst die Firmware **nicht** verkaufen (allein oder als Teil von Produkten Dritter, einschließlich Boards mit geflashter Firmware) oder verändern.

## Weitere Produkte von OZtronic

- **[CamTrigger](https://github.com/OZtronic/camtrigger)** — ein ESP32-Modul, das eine GoPro-Kamera über Bluetooth steuert: Aufnahme startet beim Armen der Drohne, Kamerastatus im Betaflight-OSD und Steuerung über den Sender.

## Rechtliches

FCbridge ist ein unabhängiges Produkt von OZtronic. Betaflight und die
übrigen in diesem Dokument genannten Namen sind Marken ihrer jeweiligen
Inhaber. Dieses Produkt ist mit ihnen weder verbunden noch von ihnen
unterstützt; die Namen dienen nur der Beschreibung der Kompatibilität.

Die Modul-Software ist proprietär (© OZtronic) und nutzt
Open-Source-Komponenten unter den Lizenzen Apache-2.0, LGPL-2.1 und MIT
(u. a. ESP-IDF/Arduino-ESP32 und mbedTLS) — ihre Quellen und
Lizenztexte liegen im Ordner `third-party/` dieses Repositorys.
