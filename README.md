# ESPHome im Wohnmobil: Bluetooth und Truma

Heizung, Batterie, Ladebooster und Thermometer im Wohnmobil mit zwei kleinen ESP32 auslesen und steuern: im Browser oder in Home Assistant.

**Aus dem Abgefahrn-Podcast:** [Podcast](https://www.abgefahrn-podcast.de) | [Artikel mit Fotos und Hintergründen](https://www.abgefahrn-podcast.de/diy-smart-womo-ab-10-euro-batterie-und-truma-aufs-handy/) | Episode folgt

## Vorweg

Wir erzählen hier, was wir in unserem eigenen Wohnmobil gebastelt haben. Wir sind keine Elektrofachleute und verkaufen nichts. Wer etwas davon nachbaut, bastelt selbst und auf eigene Verantwortung: Dabei können Geräte kaputtgehen, Kurzschlüsse entstehen oder Garantieansprüche verloren gehen. Eine Haftung übernehmen wir nicht, soweit das gesetzlich zulässig ist. Wer unsicher ist, lässt eine Fachkraft ran.

Mit den Herstellern der genannten Geräte haben wir keine Geschäftsbeziehung.

## Was ist drin?

| Datei | Zweck |
|---|---|
| `ble-esp.yaml` | Bluetooth: Liontron/JBD-BMS, BlueBattery, Victron Orion, Thermometer |
| `truma-esp.yaml` | Truma Combi (Gas) mit CP Plus über den LIN-Bus |
| `secrets.example.txt` | Vorlage für alle Passwörter, Schlüssel und Adressen |
| `FEHLERCODES.md` | Truma-Fehlercodes in Klartext, Gas und Diesel |
| `CHANGELOG.md` | Was sich wann geändert hat |
| `KI.md` | So lässt man sich von einer KI helfen, mit fertigem Prompt |
| `skill/womo-esphome/SKILL.md` | Dasselbe Wissen als Skill für KIs, die Skills laden können |

Truma und Bluetooth laufen auf zwei getrennten ESP32. Man kann also auch nur einen davon bauen. Bluetooth ist der leichtere Einstieg.

## Zwei Stufen

1. **Webinterface:** Der ESP spannt einen eigenen Hotspot auf. Handy verbinden, `http://192.168.4.1` im normalen Browser öffnen, fertig. Ab Werk gibt es kein Login, es schützt das WLAN-Passwort: Wer im selben WLAN oder im Hotspot ist, sieht alles und kann schalten, beim Truma-ESP auch die Heizung. Also ein eigenes Hotspot-Passwort setzen und die ESPs nicht direkt in fremde WLANs hängen. Wer mehr Schutz möchte, schaltet in der YAML unter `web_server` das Login ein (vier Zeilen, Benutzer `admin`). Erscheint dann am Handy von selbst eine Seite mit „No permission“, ist das kein Fehler: Dieses Fenster kann nur kein Passwort abfragen. Das geht alles ohne Internet und ohne Home Assistant.
2. **Home Assistant:** Alle Werte landen in Home Assistant, Automationen sind möglich, aber kein Muss. Lohnt sich, wenn man es ohnehin nutzt.

Zugriff von unterwegs braucht einen Router im Wohnmobil **und** eine Verbindung nach Hause, zum Beispiel WireGuard. Steht das Wohnmobil im heimischen WLAN, ist kein eigener Router nötig.

**Nur 2,4 GHz:** Der ESP32 kennt kein 5-GHz-WLAN. Das 2,4-GHz-Band muss also eingeschaltet sein, im Heim-WLAN, im Gastnetz und am Router im Wohnmobil. Meist ist es das, bei uns war es an zwei Stellen aus.

## Kurz und knapp zum Laufen bringen

1. ESPHome Device Builder installieren: [esphome.io/install](https://esphome.io/install/) (Windows, Mac oder Home Assistant). Nötig ist ESPHome 2026.11.2 oder neuer.
2. Inhalt von `secrets.example.txt` in die `secrets.yaml` **von ESPHome** kopieren und ausfüllen. Die Passwörter (`abcd1234`, `passwort`) und die beiden API-Schlüssel darin sind öffentliche Beispiele zum Ausprobieren: **vor dem Einbau unbedingt durch eigene ersetzen**, die Anleitung steht in der Datei.
3. „Konfiguration erstellen“ öffnen und `ble-esp.yaml` oder `truma-esp.yaml` mit der Maus in das Fenster ziehen. Das ZIP vorher entpacken, direkt daraus klappt es nicht. Wer den Text lieber einfügt, muss das von ESPHome erzeugte Grundgerüst vorher **komplett löschen**, sonst erscheint zum Beispiel `Secret 'wifi_ssid' not defined`.
4. Blöcke für Geräte löschen, die man nicht hat (nächster Abschnitt).
5. **Validieren** klicken, dann **Installieren**. Beim ersten Mal per USB-Kabel mit Chrome oder Edge (Firefox geht dafür nicht), danach geht es per WLAN. Das erste Kompilieren kann bis zu 30 Minuten dauern. Das Fenster dabei sichtbar lassen.

Verdrahtung für Truma: [Hardware-Anleitung von Havanti](https://github.com/havanti/esphome-truma/blob/main/hardware/README.md). Achtung, bei unserem LIN-Modul (T151) sind TX und RX aus Sicht des Moduls beschriftet und mussten getauscht werden. Die Anleitung enthält dazu seit Dezember 2026 den Hinweis „Beschriftung prüfen“ samt Messanleitung, danke an Roland von Havanti ([Issue 46](https://github.com/havanti/esphome-truma/issues/46)).

## Fehlercodes der Truma

Neben der Zahl („Heizung Fehlercode“) gibt es den Sensor „Heizung Fehlertext“ in Klartext, im Webinterface und in Home Assistant. Gas und Diesel nutzen teils dieselben Nummern für verschiedene Fehler, der ESP versucht deshalb, die Heizung selbst zu erkennen. Das klappt nicht bei jeder, bei unserer Combi 4 zum Beispiel nicht auf Anhieb. Steht dort „Heizung nicht erkannt“, in der YAML bei `truma_heizung` `gas` oder `diesel` eintragen. Am einfachsten macht ihr das gleich beim Einrichten. Alle Codes für Gas, Diesel, VarioHeat und Klimaanlage: [FEHLERCODES.md](FEHLERCODES.md). Ohne Gewähr, maßgeblich ist die Anleitung eurer Heizung. Eine Dieselheizung haben wir selbst nicht getestet.

## Was ist getestet?

Stand 02.01.2027:

| Datei | ESPHome 2026.11.2 (Windows-App) | ESPHome 2026.12 (Home Assistant) |
|---|---|---|
| `ble-esp.yaml` | gebaut, startet auf einem ESP32, Webinterface erreichbar (mit den Beispielwerten, ohne Bluetooth-Geräte) | 2026.12.3: läuft in unserem Wohnmobil mit Liontron, BlueBattery, Orion und einem Thermometer, mit WireGuard |
| `truma-esp.yaml` | gebaut, startet auf einem ESP32 (ohne angeschlossene Heizung) | 2026.12.3: läuft in unserem Wohnmobil an einer Combi 4 (Gas), mit WireGuard |

Einen echten Fehlercode hatten wir am 02.01.2027: Bei zugedrehtem Gas meldete die Combi 4 den Code 517 („Gas kommt nicht an“), das passt zur Liste. Der Klartext fehlte dabei, weil der ESP die Heizung nicht erkannte. Das ist seitdem geändert, auf dem ESP aber noch nicht getestet. Unser Truma-ESP läuft seit dem 01.01.2027 mit dieser Vorlage, angepasst sind nur WLAN, WireGuard und ein paar Namen. Der Filter bei „Heizung Fehlertext“ kam erst danach dazu, er ist geprüft, aber noch nicht gebaut. Auch unser Bluetooth-ESP läuft seitdem mit der Vorlage, dort heißen zusätzlich die Messwerte anders, und das Thermometer nutzt `pvvx_mithermometer`.

## Strom und Spannung

- **Zum Testen eine Powerbank nehmen.** An manchen USB-Buchsen im Wohnmobil startet der ESP nicht richtig, obwohl seine Lampe leuchtet. So ging es uns.
- **Dauerhaft einen Spannungswandler** (Step-down, 12 auf 5 Volt) mit 1-Ampere-Sicherung verwenden, für beide ESPs. Vor dem Anschließen die 5 Volt nachmessen.
- **Nie gleichzeitig** per USB und über den Spannungswandler versorgen.
- **Nur Truma:** Das LIN-Modul arbeitet mit 5 Volt, der ESP32 mit 3,3 Volt. Dazwischen gehört ein Pegelwandler („Logic Level Converter 3,3 V / 5 V, bidirektional“) oder ein Spannungsteiler aus Widerständen. Wir nutzen Widerstände, den Pegelwandler haben wir noch nicht getestet. Beide Wege stehen im [Artikel](https://www.abgefahrn-podcast.de/diy-smart-womo-ab-10-euro-batterie-und-truma-aufs-handy/).

## Blöcke löschen, die man nicht braucht

Kaum jemand hat genau unsere Geräte. Deshalb steht jedes Gerät in einem eigenen Block unter `packages:`. In `ble-esp.yaml` sind das:

| Block | Gerät | Löschen? |
|---|---|---|
| `bluetooth` | Grundlage für alle anderen | nein |
| `liontron` | Batterie mit JBD-BMS | wenn nicht vorhanden |
| `bluebattery` | BlueBattery Batteriecomputer | wenn nicht vorhanden |
| `victron` | Victron Orion-TR Smart | wenn nicht vorhanden |
| `kuehlschrank` | Thermometer (BTHome) | wenn nicht vorhanden |
| `innenraum` | zweites Thermometer | wenn nicht vorhanden |
| `diagnose` | Zustand des ESP | nach Belieben |

So geht es:

1. Den Block suchen. Er beginnt mit einem Kommentar zwischen zwei Linien `# -----`.
2. Alles von dieser ersten Linie bis vor die erste Linie des nächsten Blocks löschen.
3. An den übrigen Zeilen nichts ändern, vor allem nicht an den Leerzeichen am Zeilenanfang. YAML erkennt daran, was zusammengehört.
4. **Validieren** klicken.

Wer unsicher ist, löscht nicht, sondern schreibt vor jede Zeile des Blocks ein `# `. Dann ignoriert ESPHome sie, und man kann sie später wieder einschalten. Nicht benutzte Einträge in der `secrets.yaml` dürfen stehen bleiben.

**WireGuard** ist aus demselben Grund auskommentiert. Zum Einschalten im Block `wireguard` ab der Zeile `# wireguard:` überall `# ` entfernen, also das Rautezeichen und genau ein Leerzeichen.

## Was ist geheim, was nicht?

| Angabe | Geheim? |
|---|---|
| Passwörter, PIN, API-Schlüssel, Bindkey, PrivateKey, PresharedKey | **ja**, nie veröffentlichen |
| WLAN-Name, MAC-Adresse, Endpoint | kein Passwort, aber persönlich, besser nicht veröffentlichen |
| UUIDs bei `service_uuid` und `characteristic_uuid` | nein, sie bezeichnen den Datendienst und bleiben unverändert |

## Danke

Ohne diese Projekte gäbe es das hier nicht:

- [havanti/esphome-truma](https://github.com/havanti/esphome-truma), GPL-3.0, auf Basis der Arbeit von Fabian Schmidt
- [havanti/esphome-victron](https://github.com/havanti/esphome-victron), GPL-3.0
- [syssi/esphome-jbd-bms](https://github.com/syssi/esphome-jbd-bms), Apache-2.0
- [danielfett/bluebattery.py](https://github.com/danielfett/bluebattery.py), Vorlage für die Bedeutung der BlueBattery-Daten
- [pvvx/ATC_MiThermometer](https://github.com/pvvx/ATC_MiThermometer), Firmware für viele günstige Thermometer
- [ESPHome](https://esphome.io)

Based on esphome-truma by Havanti - https://github.com/havanti/esphome-truma

## Lizenz

GPL-3.0, siehe [LICENSE](LICENSE).
