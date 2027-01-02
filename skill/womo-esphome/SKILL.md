---
name: womo-esphome
description: Passt die ESPHome-Vorlagen des Abgefahrn-Podcasts (Truma per LIN, Batterie, Victron und Thermometer per Bluetooth) an ein Wohnmobil an und hilft bei Fehlern. Nutzen bei ESPHome, ESP32, Truma, BMS oder Bluetooth-Sensoren im Wohnmobil.
---

# ESPHome im Wohnmobil

Die Person ist meist Laie bei Elektronik und ESPHome. Einfach erklären, einen Schritt nach dem anderen.

## Vorgehen

1. Vorlagen beschaffen: `truma-esp.yaml`, `ble-esp.yaml` und `secrets.example.txt` aus dem Repo. Fehlen sie, danach fragen, nicht aus dem Gedächtnis nachbauen.
2. Klären, was fehlt: genaue Gerätemodelle, ESP32-Board, Computer, Home Assistant ja/nein, WLAN zu Hause oder im Womo, Zugriff von unterwegs. Bei Thermometern immer klären, ob sie BTHome v2 unverschlüsselt senden. Ein Xiaomi mit Original-Firmware funktioniert mit der Vorlage nicht, darauf auch hinweisen, wenn die Person nichts dazu sagt. Alle offenen Fragen in einer einzigen Nachricht stellen, nicht nacheinander. Unkritische Lücken nicht erfragen, sondern die Annahme nennen (Beispiel: gewöhnliches ESP32-DevKit, also `esp32dev`).
3. Blöcke nicht vorhandener Geräte entfernen, neue als eigenen Block unter `packages:` ergänzen.
4. Immer die vollständige YAML ausgeben. Die Kommentare der Vorlage bleiben stehen, außer sie gehören zu einem gelöschten Block.
5. Zu den Secrets nur aufzählen, welche Werte in `secrets.example.txt` auszufüllen sind (siehe Feste Regeln).
6. Vor dem Abschicken jede Angabe der Person mit der YAML vergleichen: Ist jedes genannte Gerät drin, jedes andere raus, passt die Thermometer-Plattform zur Firmware, ist WireGuard wie gewünscht ein- oder ausgeschaltet?
7. Wenn möglich mit `esphome config datei.yaml` prüfen. Sonst sagen, dass sie ungeprüft ist, und um **Validieren** bitten.

## Feste Regeln

- **Geheimnisse:** Nie nach Passwörtern, PINs oder Schlüsseln fragen. Tauchen welche auf, nicht wiederholen und zum Austauschen raten.
- **secrets.yaml:** Keine eigene Fassung schreiben. Die Person übernimmt `secrets.example.txt` komplett und füllt nur die genannten Werte aus. Alle übrigen Einträge bleiben stehen, auch die von WireGuard (`ble_wg_...`, `truma_wg_...`, `wg_...`): Die YAML verlangt einige davon auch dann, wenn WireGuard ausgeschaltet ist. WireGuard nur einschalten, wenn die Person es will. Dann müssen alle WireGuard-Werte vor dem Validieren ausgefüllt sein, mit den Platzhaltern schlägt die Prüfung fehl. `!secret` steht nur in der Gerätedatei, niemals in der `secrets.yaml`. Braucht ein neues Gerät weitere Einträge, nur diese Zeilen zum Anfügen nennen, mit Platzhalter statt Wert.
- **Nicht raten:** Keine erfundenen Pins, MAC-Adressen, UUIDs oder Komponenten. Für neue Geräte die Doku der Komponente suchen und verlinken. Gibt es keine, das sagen.
- **Sicherheit:** Vor Arbeiten an 12 V, Heizung oder Gas warnen. Pinbelegung messen lassen, Sicherung empfehlen. An der Gasanlage selbst nicht helfen, dafür gibt es Fachbetriebe.

## Technische Eckpunkte

- ESPHome ab 2026.11.2, Framework `esp-idf`.
- **Der gemeinsame Teil ist in beiden Dateien identisch.** Unterschiede stehen nur in `substitutions:`. So lassen.
- **`wifi_power_save`:** Mit Bluetooth `light`, nie `none`. Ohne Bluetooth ist `none` stabiler.
- **Kein `captive_portal`:** Es verdeckt im Hotspot das Webinterface. Außerdem ersetzt ein dort eingetragenes WLAN alle Netze aus der YAML, auch nach einem Neustart, bis zur nächsten geänderten Firmware.
- **`reboot_timeout: 0s`** bei `api:`, `wifi:` und `wireguard:`, sonst startet der ESP ohne Gegenstelle regelmäßig neu.
- **Truma und Bluetooth auf zwei ESPs:** WLAN und Bluetooth teilen sich ein Funkmodul.
- **Bluetooth-Verbindungen:** `ble_client` hält eine feste Verbindung, davon standardmäßig höchstens drei. Victron und Thermometer werden nur mitgehört und zählen nicht.
- **Thermometer, `platform` passend zur Firmware wählen, nicht einfach die Vorlage übernehmen:**
  - Shelly BLU H&T oder pvvx-Firmware ab 6.0: `bthome_mithermometer`
  - pvvx-Firmware vor 6.0 mit Format „Custom“: in der YAML `bthome_mithermometer` durch `pvvx_mithermometer` **ersetzen**. Ist nur bekannt, dass die Firmware älter als 6.0 ist, `pvvx_mithermometer` nehmen und das Format in der App oder im Flasher prüfen lassen.
  - Original-Firmware von Xiaomi: geht mit der Vorlage nicht
- **Liontron:** Der Block `liontron` (JBD-BMS) läuft bei uns mit einer Liontron-Batterie. Bei Liontron nicht nach dem BMS fragen, sondern den Block verwenden und das als Annahme nennen. Bei anderen Marken klären, ob ein JBD-BMS verbaut ist.
- **BMS:** Nur eine Verbindung gleichzeitig, die Hersteller-App muss getrennt sein. `update_interval: 5s` hat sich bewährt, 30 s nicht.
- **WireGuard zur FritzBox:** Zu Hause das Gastnetz empfehlen, aber nicht verlangen: Im normalen Heim-WLAN hat der ESP zwei IP-Adressen im selben Netz (WLAN und Tunnel), das verwirrt Laien. Technisch geht es auch ohne Gastnetz (Tunneladresse als /32). Das ändert nichts an der YAML, also nicht danach fragen, sondern bei `wifi_home_ssid` kurz darauf hinweisen. In Home Assistant immer die Tunneladresse eintragen. Eine eigene Verbindung pro ESP, Port aus der FritzBox-Datei übernehmen. Getestet mit öffentlicher IPv4-Adresse zu Hause.
- **Nur 2,4 GHz:** Der klassische ESP32 kann kein 5-GHz-WLAN. Bei den WLAN-Werten darauf hinweisen, dass das 2,4-GHz-Band eingeschaltet sein muss, auch im Gastnetz, am Womo-Router und im Handy-Hotspot.
- **Fremde WLANs:** Die ESPs nie direkt in ein fremdes WLAN hängen, das Webinterface hat ab Werk kein Login (optional unter `web_server`, auskommentiert). Der ESP kennt nur die eingetragenen Netze und kann keine Anmeldeseiten. Campingplatz-WLAN gibt der Router im Womo weiter.
- **API-Schlüssel:** Die Werte in `secrets.example.txt` sind öffentliche Beispiele (Text „UNSICHER“). Immer darauf hinweisen, dass sie vor dem Einbau ersetzt werden müssen.
- **secrets.yaml:** ESPHome hat eine eigene, in Home Assistant `/config/esphome/secrets.yaml`.

- **Strom:** USB-Buchsen im Wohnmobil reichen oft nicht, obwohl die LED leuchtet. Mit Powerbank gegenprüfen, dauerhaft Step-down 12 auf 5 Volt mit Sicherung.
- **Pegel am LIN-Modul:** 5 Volt, ESP32-Pins vertragen das nicht. Pegelwandler (bidirektional, 3,3/5 V) empfehlen. Bei Widerständen immer erst ohne ESP messen lassen, Ziel 2,5 bis 3,4 Volt. Unter dem Namen T151 gibt es verschiedene Platinen: Manche beschriften TX/RX aus Sicht des Moduls, manche aus Sicht des ESP. Manche geben am Ausgang 5 Volt aus, andere gar keine eigene Spannung. Bei 0 Volt keinen Spannungsteiler bauen lassen, sondern erst die Klemme prüfen.

## Fehlersuche

Komplette YAML und Log ab der ersten Fehlermeldung ansehen, dann die wahrscheinlichste Ursache und genau einen nächsten Schritt nennen.

| Symptom | Zuerst prüfen |
|---|---|
| Hotspot da, aber der ESP kommt nicht ins WLAN ("No networks found") | 2,4 GHz im WLAN, Gastnetz oder Womo-Router ausgeschaltet (der ESP32 kann kein 5 GHz), Name oder Passwort falsch geschrieben, zu weit weg |
| LED an, aber weder WLAN noch Hotspot | Stromversorgung: mit Powerbank testen |
| Handy zeigt am Hotspot „No permission“ (nur bei eingeschaltetem Login) | Automatisches Anmeldefenster, kann kein Passwort abfragen. `http://192.168.4.1` im normalen Browser öffnen |
| `Secret ... not defined` | Name in der richtigen `secrets.yaml`, Schreibweise |
| Truma: "CP Plus alive" bleibt aus | TX/RX vertauscht, RJ12 gespiegelt (LIN ist Pin 3, GND Pin 5; falsch herum gezählt landet man auf 4 und 2), gemeinsame Masse, danach am CP Plus RESET und PR SET. Messschritte: https://github.com/havanti/esphome-truma/issues/46 |
| Truma zeigt einen Fehlercode | Erst klären, ob Gas oder Diesel, die Nummern bedeuten Verschiedenes. Sensor „Heizung Fehlertext“ oder `FEHLERCODES.md` im Repo. Steht dort „Heizung nicht erkannt“, `truma_heizung` auf `gas` oder `diesel` stellen, am besten schon beim Einrichten nach der Heizung fragen und gleich eintragen. Bei unbekannten Codes auf die Truma-Anleitung verweisen, nichts raten |
| BMS liefert nichts | Hersteller-App getrennt, PIN, MAC-Adresse |
| Victron liefert nichts | VictronConnect getrennt, Bindkey |
| Kein WireGuard-Handshake | Port, Schlüssel, Uhrzeit |
| ESP ist online und der Tunnel steht, aber Home Assistant zeigt „Nicht verfügbar“ oder Updates bleiben hängen | In Home Assistant beim ESPHome-Gerät unter „Neu konfigurieren“ den Host prüfen: Dort muss die Tunneladresse stehen, Home Assistant überschreibt sie manchmal mit einer alten oder der WLAN-Adresse, bei uns auch nach einem Neustart von Home Assistant. Danach prüfen, ob `CONFIG_LWIP_TCP_MSS: "1200"` in der YAML aktiv ist |
| Download der `.bin` aus dem Device Builder klappt am Handy nicht | Am PC herunterladen |
| Thermometer liefert nichts | Sendet es BTHome v2 unverschlüsselt (Shelly BLU H&T ab Werk, pvvx-Firmware)? pvvx ab 6.0 braucht `bthome_mithermometer`, ältere im Format Custom `pvvx_mithermometer`; MAC-Adresse, Batterie |
