# Mit einer KI die eigene Konfiguration bauen

Eine KI kann unsere Dateien an die eigenen Geräte anpassen und Fehlermeldungen erklären. So haben wir es auch gemacht. Sie macht dabei Fehler und klingt trotzdem überzeugt, deshalb gelten ein paar Regeln.

## Drei Regeln

1. **Keine Geheimnisse in den Chat.** Passwörter, PINs und Schlüssel durch `XXX` ersetzen, auch in Logs und auf Screenshots. Die KI braucht nur die Namen, nicht die Werte.
2. **Nicht raten lassen.** Genaue Bezeichnungen nennen, am besten vom Typenschild. Bei Aussagen zu Hardware nach der Quelle fragen.
3. **Strom selbst prüfen.** Eine KI sieht die Verkabelung nicht. Pinbelegung nachmessen, Sicherung einbauen, im Zweifel eine Fachkraft fragen.

## Prompt zum Kopieren

Die eckigen Klammern ausfüllen und Unpassendes löschen. Dazu **drei Dateien** aus diesem Repo anhängen:

1. `skill/womo-esphome/SKILL.md`: die Regeln, an die sich die KI halten soll
2. `ble-esp.yaml` oder `truma-esp.yaml`: die Vorlage
3. `secrets.example.txt`: die leere Vorlage, **nicht** die eigene ausgefüllte Datei

```text
Hilf mir, eine ESPHome-Konfiguration für mein Wohnmobil anzupassen.
Ich hänge drei Dateien an:
- SKILL.md: deine Arbeitsregeln. Lies sie zuerst und halte dich daran.
- [ble-esp.yaml / truma-esp.yaml]: die Vorlage
- secrets.example.txt: die leere Vorlage für Passwörter und Schlüssel

ESP32-Board: [z. B. ESP32 DevKit, WROOM-32]
Meine Geräte:
- Batterie: [Hersteller, Modell, Name der App, PIN ja/nein]
- Ladebooster oder Solarregler: [genaues Modell]
- Thermometer: [Anzahl, Modell, Firmware, Einbauort]
- Heizung und Bedienteil: [Modell / nicht anbinden]
Mein Computer: [Windows 11 / Mac], Home Assistant: [ja / nein]
WLAN: [zu Hause / Router im Womo / beides / keins]
Zugriff von unterwegs mit WireGuard und FritzBox: [ja / nein]

Rate nicht. Fehlt dir etwas, stell mir alle Fragen auf einmal.
Gib mir die vollständige YAML.
Schreib keine eigene secrets.yaml, sag mir nur, welche Werte ich ausfüllen muss.
Erkläre einfach und einen Schritt nach dem anderen.
```

Die Antwort danach in ESPHome einfügen und auf **Validieren** klicken. Stimmt etwas nicht, zeigt ESPHome es dort.

## Wenn etwas nicht klappt

```text
Beim [Validieren / Installieren / Betrieb] passiert Folgendes: [kurz beschreiben].
Das habe ich zuletzt geändert: [...]
Hier die komplette YAML (Geheimnisse durch XXX ersetzt): [...]
Hier das Log ab der ersten Fehlermeldung: [...]
Nenne die wahrscheinlichste Ursache und genau einen nächsten Schritt.
```

Ein Schritt pro Antwort hilft: Sonst ändert man fünf Dinge und weiß nicht, welches es war.

## Als Skill installieren

Manche KIs können sogenannte Skills fest laden. Dann den Ordner `skill/womo-esphome/` als ZIP hochladen oder in das Skill-Verzeichnis legen, und das Anhängen der `SKILL.md` entfällt. Nötig ist das nicht.
