---
tagline: Macht aus deinem aktuellen Standort im Spiel ein 360°-Panorama, das du dir im Browser ansehen kannst.
summary: Echorama ist ein kostenloses, inoffizielles Dalamud-Plugin für Final Fantasy XIV. Es fotografiert deine Umgebung rundum und setzt die Bilder automatisch zu einem 360°-Panorama zusammen.
---

## features

- **Panorama per Knopfdruck:** Echorama dreht die Kamera Reihe für Reihe einmal rundum und macht dabei automatisch die nötigen Screenshots.
- **Ohne Benutzeroberfläche:** Während der Aufnahme blendet Echorama die Spieloberfläche aus und stellt sie danach wieder her.
- **Automatisches Zusammensetzen:** Die Screenshots werden zu einem 360°-Panorama im Seitenverhältnis 2:1 zusammengesetzt und als WebP gespeichert.
- **Sprechende Dateinamen:** Jedes Panorama trägt Gebiet, Wetter, Position und Eorzea-Zeit im Namen.
- **Warteschlange:** Mehrere Panoramen werden parallel im Hintergrund verarbeitet, während du schon das nächste aufnimmst.
- **Einstellbar:** Größe des Panoramas, Arbeitsordner und das Aufbewahren der Zwischenbilder sind einstellbar, auf Wunsch ist auch dein Charakter im Bild.

## details

Echorama ist ein kostenloses, inoffizielles Drittanbieter-Plugin für das Plugin-Framework Dalamud und steht in keiner Verbindung zu Square Enix. Es nimmt dir das mühsame Fotografieren aus vielen Winkeln und das Zusammensetzen von Hand ab.

Zum Zusammensetzen nutzt Echorama die freien Panorama-Werkzeuge von Hugin. Standardmäßig entsteht ein Panorama mit 16380 x 8190 Pixeln; kleinere Größen sind einstellbar.

Die fertigen Panoramen landen im Ordner `finished_panorama` deines Arbeitsordners und lassen sich in jedem 360°-Betrachter ansehen, auch im Panorama-Viewer dieser Seite.

## install

1. Füge diese eigene Quelle zu den experimentellen Plugin-Quellen von Dalamud hinzu:

```
https://raw.githubusercontent.com/RenNagasaki/MyDalamudPlugins/master/pluginmaster.json
```

2. Suche im Dalamud-Plugin-Installer nach Echorama und installiere es.
3. Öffne das Fenster mit `/er` und wähle einen Arbeitsordner für die Panoramen.
4. Stell dich an den gewünschten Ort und klicke auf Create Panorama.

## requirements

- Final Fantasy XIV mit XIVLauncher und Dalamud
- Unter Linux: eine Installation von Hugin
- Freier Speicherplatz für die Screenshots und Zwischenbilder
