**Język / Language / Sprache:** **Polski** · [English](README.en.md) · [Deutsch](README.de.md)

# FCbridge

**Pełna konfiguracja Betaflight przez WiFi — bez kabla USB, prosto w terenie.**
FCbridge to mały moduł ESP32, który mieszka na stałe w dronie, na wolnym
UART-cie kontrolera lotu. Gdy chcesz coś zmienić w ustawieniach, budzi na
krótko własne WiFi i przepuszcza port szeregowy kontrolera do sieci, więc
aplikacja Betaflight łączy się z dronem dokładnie tak, jak po kablu:
wszystkie zakładki konfiguratora i wiersz poleceń CLI.

Produkt **OZtronic**. Bieżąca wersja firmware: **1.0.0** — pierwsza
oficjalna wersja produktu.

📄 **Pełna instrukcja krok po kroku:** [instrukcja-fcbridge.pdf](docs/instrukcja-fcbridge.pdf) — podłączenie, pierwsze uruchomienie, panel, łączenie aplikacji i rozwiązywanie problemów.

🌐 **Wgranie firmware z przeglądarki:** [oztronic.github.io/fcbridge/webflasher](https://oztronic.github.io/fcbridge/webflasher/) — bez pobierania i instalowania czegokolwiek.

![FCbridge w akcji: panel modułu i aplikacja Betaflight połączona z prawdziwym kontrolerem](docs/demo.gif)

## Czym wyróżnia się FCbridge

- **Montowany na stałe na wolnym UART kontrolera** — zawsze jest w dronie,
  gotowy, gdy trzeba coś zmienić w terenie.
- **Współpracuje z oficjalną aplikacją Betaflight** na komputer, telefon
  i w przeglądarce; wykrywany w sieci automatycznie, jak mosty znane
  aplikacji.
- **Pełna konfiguracja jak po kablu USB:** wszystkie zakładki
  konfiguratora i wiersz poleceń CLI.
- **Radio, które śpi:** włącza się na żądanie przyciskiem, gaśnie samo po
  bezczynności i natychmiast po uzbrojeniu drona — w locie moduł milczy.
- **Bez kabla w terenie:** konfiguracja przez WiFi modułu albo przez sieć
  domową na stole.
- **Darmowy firmware**, aktualizacje z panelu i wgrywanie z przeglądarki
  (web flasher), bez instalacji programów.
- **Tanie, popularne płytki ESP32-C3 i ESP32-WROOM**; wersja DIY do
  samodzielnego wgrania.

## Obsługiwane płytki

Ten sam firmware działa na dwóch płytkach — panel pokazuje płytkę obok
wersji (np. `FW 1.0.0-C3`), a plik aktualizacji jest przypisany do
płytki: moduł przyjmie tylko plik dla **własnej** płytki.

| Płytka | Status | Plik aktualizacji (panel / OTA) | Pierwsze wgranie (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | płytka główna, w pełni przetestowana | `fcbridge-ota-<wersja>.bin` | web flasher albo `firmware/esptool/fcbridge-full-0x0-<wersja>.bin` |
| **ESP32-WROOM DevKit** (klasyczne ESP32) | port, przetestowany na żywo | `fcbridge-wroom-ota-<wersja>.bin` | web flasher (wybór płytki) albo `firmware/esptool/fcbridge-wroom-full-0x0-<wersja>.bin` |

| | ESP32-C3 Super Mini | ESP32-WROOM DevKit |
|---|---|---|
| Podłączenie do FC | TX = GPIO4, RX = GPIO5 | TX = GPIO16, RX = GPIO17 |
| Przycisk BOOT (budzenie radia) | GPIO9 | GPIO0 |
| Dioda statusu | wbudowana dioda RGB | wbudowana dioda jednokolorowa |
| USB | natywne USB | wbudowany mostek USB-UART |

⚠️ **Zawsze pobieraj plik dla SWOJEJ płytki.** Build dla drugiej płytki
na Twojej nie wstanie. Wgranie złego pliku ręcznie oznacza ponowne
wgrywanie przez USB.

## Podłączenie

Cztery przewody na **wolny UART** kontrolera lotu: 5 V, GND i dwie linie
sygnałowe, TX i RX na krzyż (TX modułu do pada RX kontrolera, RX modułu
do pada TX kontrolera). Po stronie Betaflight ustawiasz tylko **MSP na
tym UART-cie** (zakładka Porty) — nic więcej.

![Schemat podłączenia](screenshots/schemat-podlaczenia.png)

Most jest przezroczysty: nie rozumie i nie zmienia ramek MSP, tylko
przenosi bajty między UART-em a siecią. USB kontrolera działa równolegle
dalej — kabel możesz podłączać i odłączać bez wpływu na most. Wgrywanie
firmware samego kontrolera zostaje na USB; most tego nie robi.

## Radio: krótkie okno, tylko na żądanie

- Na co dzień WiFi modułu jest **całkowicie wyłączone** — nic nie
  rozgłasza i nie zajmuje pasma 2,4 GHz.
- Po podaniu zasilania radio wstaje **samo na ustawiony czas** (domyślnie 40 sekund;
  w panelu ustawisz od 20 do 300 sekund) — to Twoje okno na połączenie.
  Otwarta sesja aplikacji trzyma radio włączone, także w tle; sesja bez
  żadnego ruchu przez 5 minut jest uznawana za porzuconą i wtedy wraca
  licznik czasu okna.
- Po rozłączeniu i ustawionym czasie bezczynności radio gaśnie całkowicie.
  Przycisk BOOT na module budzi je ponownie w każdej chwili (drugie
  naciśnięcie — wyłącza).
- **Uzbrojenie gasi radio natychmiast:** moduł widzi ruch MSP i w chwili,
  gdy kontroler się uzbraja, WiFi znika — niezależnie od sesji i licznika.
- Moc nadawania WiFi ustawisz w panelu — w terenie wystarczy minimum,
  dron stoi obok Ciebie.

## Panel

Panel web modułu jest dostępny tylko przy włączonym radiu. Na telefonie
otwiera się sam po wejściu w sieć modułu (captive portal), a w zwykłej
przeglądarce pod adresem **fcbridge.local** (własna sieć modułu) albo
**fcbridge-xxxx.local** (sieć domowa) — karta *Adresy dostępu* w zakładce
Status zawsze pokazuje oba adresy z prawdziwymi wartościami modułu, więc
nie musisz pamiętać żadnego IP.

![Panel — adresy dostępu](screenshots/panel-adresy.png)

- **Status** — czy kontroler odpowiada na MSP, kto jest połączony, ile
  danych przeszło, stan uzbrojenia, nazwa mDNS i przełącznik trybu mostu
  (niżej).
- **Radio** — moc WiFi, hasło własnej sieci modułu — pole pokazuje
  aktualne hasło (domyślnie `most1234` — ustaw własne), przełącznik „zabij radio przy uzbrojeniu” oraz sieć
  domowa: SSID, hasło i adres modułu w niej (IP stałe z bramą/maską/DNS
  na Auto albo ręcznie).
- **Aktualizacja** — wgranie firmware z pliku, z paskiem postępu.
  Ustawienia w całym panelu zapisują się same przy zmianie (autosave).
- **Info** — wersja, płytka, opis podłączenia i linki wsparcia.

### Dwa tryby: prawdziwy kontroler i tryb testowy

W zakładce Status (i na karcie połączenia) wybierasz, z czym połączy
się aplikacja:

- **Prawdziwy kontroler (transparentny)** — tryb normalny: aplikacja
  gada z Twoim kontrolerem lotu.
- **Tryb testowy (responder)** — tryb stołowy bez podłączonego
  kontrolera: moduł sam odpowiada danymi testowymi, żebyś mógł sprawdzić
  całą drogę połączenia. Panel mówi to wprost — w trybie testowym
  aplikacja pokazuje dane testowe modułu, a nie Twojego drona.

## Łączenie z aplikacją Betaflight

W panelu, w zakładce Status, karta połączenia prowadzi przez **dwa
kroki**: **„Krok 1: Przyjmij certyfikat”** i dopiero **„Krok 2: Otwórz
Betaflight”** — przycisk kroku 2 otwiera aplikację z gotowym adresem
tego modułu; kod QR obok niesie ten sam adres dla drugiego urządzenia. Moduł zgłasza się też przez mDNS, więc aplikacja
potrafi znaleźć go w sieci sama.

- **Aplikacja desktopowa** — łączy się przez TCP
  (`tcp://<adres modułu>:5761`) albo WebSocket
  (`ws://<adres modułu>/serial`).
- **Aplikacja webowa** (app.betaflight.com, HTTPS) — łączy się tylko
  szyfrowanym WebSocketem, **WSS** (`wss://<adres modułu>:5762/serial`).
  Przed pierwszym połączeniem zrób **Krok 1** z karty połączenia:
  przyjmij certyfikat modułu w tej przeglądarce (jednorazowo) —
  certyfikat jest samopodpisany, moduł wystawia go tylko dla siebie;
  bez tego kroku aplikacja pokaże tylko „Connection failed”.

![Panel — karta Otwórz Betaflight](screenshots/panel-polaczenie.png)

## Aktualizacje

Kolejne aktualizacje robi się **z panelu modułu**: otwórz panel, wejdź
w zakładkę „Aktualizacja” i wgraj jeden plik dla swojej płytki z folderu
`firmware/` tego repozytorium (albo z sekcji Assets wydania):
`fcbridge-ota-1.0.0.bin` dla ESP32-C3 albo
`fcbridge-wroom-ota-1.0.0.bin` dla ESP32-WROOM. Panel pokazuje postęp
wgrywania, moduł restartuje się sam, a ustawienia zostają.

**Pierwsza instalacja (zalecana):** wgraj firmware prosto z przeglądarki
przez [FCbridge Web Flasher](https://oztronic.github.io/fcbridge/webflasher/) —
podłącz moduł przez USB, otwórz stronę w Chrome, Edge albo Operze na
komputerze, wybierz swoją płytkę z listy i kliknij „Zainstaluj”. Nic nie
trzeba pobierać ani instalować.

Tylko dla zaawansowanych: pierwsza instalacja na pusty moduł albo moduł,
który nie odpowiada. Pełny obraz esptool leży osobno, w folderze
`firmware/esptool/` (`fcbridge-full-0x0-1.0.0.bin` dla C3,
`fcbridge-wroom-full-0x0-1.0.0.bin` dla WROOM, adres 0x0).
Uwaga: pełny obraz kasuje pamięć modułu, w tym wszystkie ustawienia.
Na co dzień ten plik nie jest potrzebny.

## Zgodność

- Dowolny kontroler lotu z **wolnym UART-em** i włączonym na nim **MSP**
  — to cały wymóg. Mostowi jest obojętny model kontrolera i wersja jego
  firmware; on tylko przenosi bajty MSP.
- **Potwierdzone na żywo:** pełna konfiguracja (zakładki i CLI)
  kontrolera Betaflight 2025.12 (F405) przez moduł C3 zamontowany
  w dronie.
- Sprzęt modułu: ESP32-C3 Super Mini albo ESP32-WROOM DevKit
  (patrz Obsługiwane płytki).

## Model firmware i licencja

Firmware FCbridge możesz pobrać **za darmo** i wgrać na własną płytkę ESP32 — instrukcje są w tym repozytorium. Jeśli wolisz gotowe rozwiązanie, możesz kupić **zestaw OZtronic**: zmontowaną płytkę, obudowę, kabel i wsparcie. Obie drogi są tu mile widziane — nie walczymy z majsterkowiczami, sami z tego miejsca pochodzimy.

Projekt jest konstrukcją hobbystyczną; firmware jest i zostanie darmowe. Jeśli chcesz dorzucić się do kolejnych prototypów: Ko-fi (karta/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK): buycoffee.to/fpv-taxi

Warunki korzystania z firmware (pełny tekst: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- kod źródłowy **nie jest publikowany** i pozostaje własnością OZtronic;
- firmware wolno pobierać i używać **do użytku własnego**;
- **nie wolno** sprzedawać firmware (osobno ani jako części produktów osób trzecich, w tym płytek z wgranym firmware) ani go modyfikować.

## Pozostałe produkty OZtronic

- **[CamTrigger](https://github.com/OZtronic/camtrigger)** — moduł ESP32, który steruje kamerą GoPro przez Bluetooth: start/stop nagrywania po uzbrojeniu drona, status kamery w OSD Betaflight i sterowanie z aparatury.

## Informacje prawne

FCbridge jest niezależnym produktem OZtronic. Betaflight i pozostałe
nazwy wymienione w tym dokumencie są znakami towarowymi ich właścicieli.
Produkt nie jest z nimi powiązany ani przez nich wspierany; nazwy służą
wyłącznie opisowi zgodności.

Oprogramowanie modułu jest własnościowe (© OZtronic) i korzysta
z komponentów open source na licencjach Apache-2.0, LGPL-2.1 i MIT
(m.in. ESP-IDF/Arduino-ESP32 i mbedTLS) — ich źródła i teksty licencji
są dostępne w folderze `third-party/` tego repozytorium.
