# Home Assistant Blueprints für den IKEA BILRESA (2 Tasten, Matter)

Drei Blueprints, die zusammen alle Fälle abdecken. Alle nutzen den Auslöser `event.received`
(Ereignistypen `multi_press_1`, `multi_press_2`, `long_press`) und brauchen Home Assistant 2026.11 oder neuer.

| Datei | Wofür | Kurz | Doppelklick | Halten |
|---|---|---|---|---|
| `zwei_Geräte_schalten.yaml` | Nur an/aus (z. B. Küche) | Gruppe 1 an/aus | Gruppe 2 an/aus | oben alles an, unten alles aus |
| `dimmen_weich_WarmKalt.yaml` | Lampen mit Übergängen (IKEA/Matter) | alles an/aus | oben warm, unten kalt | weich heller/dunkler, Stecker an (oben) |
| `dimmen_stufen_FarbPreset.yaml` | Lampen ohne Übergänge (z. B. HomeKit/WLAN) | alles an/aus | Preset 1/2 (erste Lampe) | stufenweise heller/dunkler, Stecker an (oben) |

Bei mehreren Geräten gilt beim kurzen Drücken: Ist eins an, geht alles aus, sonst geht alles an.

## Importieren

In Home Assistant: **Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren**
und die GitHub-Adresse der Datei einfügen, z. B.

```
https://github.com/<DEIN-NAME>/<REPO>/blob/main/dimmen_weich_WarmKalt.yaml
```

## Aktualisieren

1. Geänderte Datei hier im Repo hochladen bzw. committen.
2. In Home Assistant beim Blueprint **⋮ → Blueprint erneut importieren**.

Die Automationen bleiben bestehen. Ändern sich Eingabefelder, die Automation einmal öffnen, Felder prüfen und speichern.
