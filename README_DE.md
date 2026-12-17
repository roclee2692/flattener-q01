# Q-01 Flattener

[简体中文](README.md) · [English](README_EN.md)

Q-01 Flattener ist der **Entwurf eines fiktiven Raumschiffs**, das sich im Browser erkunden lässt. Die Szene wird programmatisch erzeugt und bietet feste Kameraperspektiven, eine Explosionsansicht und Bauteilbeschriftungen. Liu Cixins Roman *Death’s End* und das Konzept eines Warpantriebs dienten als Inspiration. Die Antriebseffekte sind fiktiv und weder eine physikalische Simulation noch ein technischer Machbarkeitsnachweis.

[Eigenständige GLB-Datei herunterladen](models/Q01_Flattener.glb) · [Quelltext der Seite ansehen](index.html)

## Lokal starten

Im Stammverzeichnis des Repositorys mit Python 3 ausführen:

```bash
python3 -m http.server 5197 --bind 127.0.0.1
```

<http://127.0.0.1:5197> öffnen. Der Browser benötigt WebGL und Zugriff auf Three.js über jsDelivr. Für einen ersten Rundgang: **Seitenansicht (侧视) → Explosionsansicht (分层结构) → Antrieb aktivieren (曲率激活)**. Ein Perspektivwechsel schaltet Antriebseffekte und Bauteilbeschriftungen nicht automatisch aus. Dafür gibt es eigene Schalter.

## Export und Modell

- **Aktuelle Ansicht als PNG (当前画面 PNG)** speichert die 3D-Zeichenfläche, aber keine Bedienfelder oder HTML-Beschriftungen. Für ein Bild mit Beschriftungen einen Screenshot im Browser oder Betriebssystem erstellen.
- Der Modellexport der Webseite erstellt eine **ZIP-Datei** mit einem GLB und einem Bauteilführer. Zum Packen wird zusätzlich JSZip von cdnjs benötigt. Lädt der Viewer, aber der ZIP-Export schlägt fehl, lässt sich die GLB-Datei oben direkt herunterladen. Sie ist ein statisches Modell ohne Interaktionen und animierte Effekte der Webseite und kann in einem glTF-2.0-Viewer geöffnet werden.

## Lizenz

Das Projekt steht unter der [MIT-Lizenz](LICENSE).
