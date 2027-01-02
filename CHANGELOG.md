# Änderungen

Neueste zuerst. Nach einem Update die eigenen Anpassungen in die neue Datei übernehmen, dann validieren und installieren.

## 2027-01-02

### Geändert
- Truma: „Heizung Fehlertext“ blieb an unserer Combi 4 bei Code 517 ohne Klartext, weil der ESP die Heizung nicht erkannte. Die Kennung 5 gilt jetzt auch als Gasheizung. Wird eine Heizung nicht erkannt, steht ihre Kennung im Text. Noch nicht auf dem ESP getestet. Sicherer Weg: `truma_heizung` fest auf `gas` oder `diesel` stellen.

## 2027-01-01

### Neu
- Truma: Sensor „Heizung Fehlertext“ zeigt den Fehlercode in Klartext, für Combi Gas, Combi D (Diesel) und VarioHeat. Der ESP erkennt die Heizung selbst, notfalls `truma_heizung` auf `gas` oder `diesel` stellen. Läuft mit ESPHome 2026.12.3 an unserer Combi 4 (Gas) und zeigt dort „Kein Fehler“, eine echte Störung hatten wir noch nicht.
- `FEHLERCODES.md`: Truma-Fehlercodes zum Nachschlagen, mit ersten Schritten und Quelle. Enthält auch Codes, die in der Truma-Anleitung fehlen.
- Dieses Änderungsprotokoll.

### Geändert
- Webinterface beider ESPs: Login ist jetzt optional und ab Werk auskommentiert. Jeder entscheidet selbst, vier Zeilen unter `web_server`.
- Ohne Login schützt nur das WLAN-Passwort. Bitte ein eigenes Hotspot-Passwort setzen und die ESPs nicht direkt in fremde WLANs hängen.
- WireGuard: In beiden YAMLs steht jetzt, wofür `CONFIG_LWIP_TCP_MSS: "1200"` gut ist und woran man merkt, dass die Zeile fehlt. Der Skill kennt den Fehler „ESP online, in Home Assistant nicht verfügbar“.
- WireGuard: Das Gastnetz zu Hause ist nur noch eine Empfehlung, der ESP darf auch ins normale Heim-WLAN. `netmask` steht jetzt auf 255.255.255.255 (/32), so läuft es bei unserem Truma-ESP im Gastnetz.
- Truma: „Heizung Fehlertext“ meldet sich nur noch, wenn sich der Text ändert, vorher alle 10 Sekunden.
- Beide Vorlagen laufen jetzt in unserem Wohnmobil (ESPHome 2026.12.3), Teststand im README ergänzt.

## 2026-12-26

- Erste Veröffentlichung: Vorlagen für Bluetooth und Truma, Secrets-Vorlage, KI-Anleitung und Skill.
- Hinweise zu den T151-Varianten und zum gespiegelten RJ12-Stecker.
- Hinweis, dass der ESP32 nur 2,4-GHz-WLAN kann.
