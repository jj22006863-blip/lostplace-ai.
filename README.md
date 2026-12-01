# LostPlace AI – iPhone/iPad Edition (v0.2)

## Was ist enthalten?
- `index.html`: mobile Web-App mit Leaflet-Karte und Python-Auswertung via Pyodide
- `manifest.json`: PWA-Metadaten
- `sw.js`: einfacher Cache für die App-Oberfläche

## Wichtiger iOS-Hinweis
Eine PWA kann auf iPhone/iPad nicht einfach durch Doppelklick auf eine lokale HTML-Datei als vollwertige installierbare App betrieben werden. Für Service Worker und "Zum Home-Bildschirm" muss die Seite über HTTPS bereitgestellt werden. Das kann z.B. über einen statischen Hostingdienst erfolgen. Die Fundstellen selbst werden in `localStorage` im Browser auf dem Gerät gespeichert; sie werden nicht an diesen Hostingdienst übertragen.

## Start / Verwendung
1. Lege die Dateien auf einen statischen HTTPS-Webhost deiner Wahl.
2. Öffne die HTTPS-Adresse in Safari auf dem iPhone/iPad.
3. Tippe auf Teilen -> Zum Home-Bildschirm.
4. Erlaube das Laden externer Bibliotheken und Kartendaten.
5. Suche nach dokumentierten historischen Orten und speichere interessante Einträge lokal.

## Datenschutz und Grenzen
- Suchanfragen gehen an öffentliche Overpass-Server; die angefragten Koordinaten und Suchparameter sind für diesen Dienst sichtbar.
- Gespeicherte Fundstellen bleiben in Browser-Speicher auf dem Gerät, sofern du Browserdaten nicht löschst.
- Export erstellt eine lokale JSON-Datei.
- Der Cache speichert die App-Hülle, aber keine vollständigen Kartendaten oder Overpass-Suchergebnisse.
- Zugangstags aus OpenStreetMap sind keine rechtliche Zutrittsfreigabe. Vor jedem Besuch Betreiber-/Kommunalinfos, Beschilderung und Öffnungszeiten prüfen.
- Es werden nur Orte angezeigt, die in OpenStreetMap ausdrücklich als öffentlich markiert oder als Besucherattraktion/Museum eingetragen sind. Das kann echte öffentliche Orte übersehen und ist keine Zugangsprüfung.
- Die App ist für historische Recherche und öffentlich zugängliche Kulturstätten gedacht, nicht zum Auffinden versteckter Einstiege oder zum Umgehen von Absperrungen.
