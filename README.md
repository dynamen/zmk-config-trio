# Trio: dreiteilige Bluetooth-Tastatur mit ZMK

Zweck dieser Datei: Verdrahtung, Firmware bauen, flashen und Bedienung.

## Dateien

| Datei | Zweck |
|---|---|
| `build.yaml` | Welche Firmware-Dateien gebaut werden |
| `.github/workflows/build.yml` | Cloud-Build über GitHub Actions (versteckter Ordner) |
| `config/west.yml` | ZMK-Quelle und -Version |
| `config/trio.keymap` | Tastenbelegung |
| `config/trio.conf` | Einstellungen für alle Teile (Soft-Off, Sleep, Funk) |
| `config/trio_central.conf` | ZMK Studio und Akkustände |
| `zephyr/module.yml` | Macht den Shield für den Build sichtbar |
| `boards/shields/trio/Kconfig.shield` | Meldet die drei Shields an |
| `boards/shields/trio/Kconfig.defconfig` | Rollen: 1 Central, 2 Peripherals |
| `boards/shields/trio/trio.dtsi` | Gesamtmatrix und physisches Layout |
| `boards/shields/trio/trio_*.overlay` | Pinbelegung je Teil |
| `firmware/*.uf2` | Fertig gebaute Firmware zu genau diesem Stand |

## Verdrahtung

Angegeben ist der Platinen-Aufdruck (in Klammern die Pro-Micro-Nummer).

| Leitung | Central | Links und rechts |
|---|---|---|
| Zeile 1 | 022 (D4) | 022 (D4) |
| Zeile 2 | 024 (D5) | 024 (D5) |
| Zeile 3 | 100 (D6) | 100 (D6) |
| Zeile 4 | - | 011 (D7) |
| Zeile 5 | - | 104 (D8) |
| Spalte 1 | 031 (D21) | 031 (D21) |
| Spalte 2 | 029 (D20) | 029 (D20) |
| Spalte 3 | 002 (D19) | 002 (D19) |
| Spalte 4 | 115 (D18) | 115 (D18) |
| Spalte 5 | 113 (D15) | 113 (D15) |
| Spalte 6 | - | 111 (D14) |
| Spalte 7 | - | 106 (D9) |

- Pro Taste eine Diode (z. B. 1N4148): Spalte -> Taster -> Anode | Kathode (Ring) -> Zeile.
- Spalte 1 ist jeweils die linke Spalte, Zeile 1 die oberste.
- Je Controller einen **Reset-Taster zwischen RST und GND** vorsehen und von außen
  erreichbar machen. Er wird zum Flashen und zum Aufwecken aus Soft-Off gebraucht.
  Viele Clones haben keinen eigenen Taster.
- Akku an B+/B- (Polarität prüfen).

## Firmware erzeugen

### Variante A: GitHub Actions (empfohlen, keine Installation)

1. Auf github.com ein neues, leeres Repository anlegen (z. B. `zmk-config-trio`).
2. Den Inhalt dieses Ordners hochladen:

       cd zmk-config-trio
       git init -b main
       git add .
       git commit -m "Trio Tastatur"
       git remote add origin https://github.com/DEIN_NAME/zmk-config-trio.git
       git push -u origin main

   Beim Hochladen per Browser darauf achten, dass `.github` mitkommt.
3. Reiter **Actions** öffnen und den Lauf abwarten.
4. Unten unter **Artifacts** `firmware` herunterladen und entpacken. Inhalt:
   `trio_central.uf2`, `trio_left.uf2`, `trio_right.uf2`, `settings_reset.uf2`.

### Variante B: Lokal (Linux, macOS, WSL)

Voraussetzungen: git, Python 3.12, CMake, Ninja, dtc (siehe ZMK-Doku
"Local Toolchain"). Der Arbeitsordner muss **getrennt** von diesem Repository
liegen, weil west dort selbst einen Ordner `zephyr` anlegt.

    REPO=$HOME/zmk-config-trio          # entpackter Ordner
    mkdir -p $HOME/zmk-ws && cd $HOME/zmk-ws
    cp -r $REPO/config .
    python3 -m venv .venv && source .venv/bin/activate
    pip install west
    west init -l config
    west update
    west zephyr-export
    west packages pip --install
    west sdk install --version 0.17.0 --toolchains arm-zephyr-eabi

    COMMON="-DZMK_CONFIG=$PWD/config -DZMK_EXTRA_MODULES=$REPO"

    west build -p -s zmk/app -d build/central -b nice_nano//zmk \
        -S studio-rpc-usb-uart -- -DSHIELD=trio_central $COMMON
    west build -p -s zmk/app -d build/left  -b nice_nano//zmk -- -DSHIELD=trio_left  $COMMON
    west build -p -s zmk/app -d build/right -b nice_nano//zmk -- -DSHIELD=trio_right $COMMON
    west build -p -s zmk/app -d build/reset -b nice_nano//zmk -- -DSHIELD=settings_reset $COMMON

Ergebnis jeweils: `build/<name>/zephyr/zmk.uf2`.
Nach Änderungen an `config/` die Kopie im Arbeitsordner aktualisieren.

## Flashen

Für jeden Controller einzeln:

1. Per USB-**Datenkabel** anschließen.
2. Reset-Taster **zweimal schnell** drücken (oder RST zweimal kurz mit GND verbinden).
3. Es erscheint ein Laufwerk (meist `NICENANO`).
4. Die `.uf2`-Datei darauf kopieren. Das Laufwerk verschwindet, der Controller
   startet neu. Eine Fehlermeldung des Betriebssystems dabei ist normal.

Reihenfolge beim ersten Mal:

1. `settings_reset.uf2` auf **alle drei** Controller.
2. Dann `trio_central.uf2` auf den Central, `trio_left.uf2` links,
   `trio_right.uf2` rechts.
3. Controller beschriften.

## Koppeln

1. Alle drei einschalten (am besten einmal gleichzeitig Reset drücken).
   Die Peripherals koppeln sich automatisch mit dem Central.
2. Am PC per Bluetooth nach **Trio** suchen und koppeln.
3. Tastaturlayout am PC auf **Deutsch** stellen.

Falls ein Teil nicht reagiert: `settings_reset.uf2` erneut auf alle drei,
danach die Firmware neu flashen, und am PC das alte Gerät "Trio" entfernen.

## ZMK Studio

1. Central per USB verbinden.
2. https://zmk.studio in Chrome oder Edge öffnen, oder die Desktop-App nutzen
   (die kann auch Bluetooth).
3. Zum Entsperren **Fn + Esc** drücken.

Änderungen aus Studio werden im Central gespeichert und haben Vorrang vor
`trio.keymap`. Nach Änderungen an der Datei in Studio
"Restore Stock Settings" ausführen.

## Soft-Off

- **Ausschalten:** Fn + PgDn drücken und loslassen. Alle drei Teile gehen aus.
  Die Peripherals müssen dabei eingeschaltet und verbunden sein.
- **Einschalten:** an **jedem** der drei Teile einmal den Reset-Taster drücken.
- Bewusst ohne Haltezeit: ZMK schaltet Peripherals schon beim Drücken aus,
  eine Haltezeit am Central würde deshalb nur den Central schützen.
- Davon unabhängig: Deep Sleep nach 30 Minuten, Aufwecken per Tastendruck.

## Fn-Belegung (Vorschlag)

| Kombination | Funktion |
|---|---|
| Fn + 1 ... 0, ß, + | F1 ... F12 |
| Fn + q w e r t | Bluetooth-Profil 1-5 |
| Fn + Ctrl links | Aktuelles Profil löschen |
| Fn + < | USB / Bluetooth umschalten |
| Fn + Ins / Del | Druck / Pause |
| Fn + Up / Down | Lauter / Leiser |
| Fn + Left / Right | Titel zurück / vor |
| Fn + Space rechts | Play / Pause |
| Fn + b / v | Bootloader / Reset links |
| Fn + Home / End | Bootloader / Reset Mitte |
| Fn + n / m | Bootloader / Reset rechts |
| Fn + Esc | Studio entsperren |
| Fn + PgDn | Soft-Off |

Das rechte Alt ist als **AltGr** belegt (für @ € { [ ] } \).

## Fehlersuche

- **Ganze Zeile/Spalte tot oder gar keine Taste:** Diodenrichtung und Pins prüfen.
- **Clone verbindet sich nicht per Bluetooth:** Manchen fehlt der 32-kHz-Quarz.
  Dann in `config/trio.conf` `CONFIG_CLOCK_CONTROL_NRF_K32SRC_RC=y` ergänzen.
- Die Warnung `Deprecated symbol KSCAN` beim Bauen ist unkritisch.
