# Fahrerliste

Eine kleine mobile Webapp fuer eine Tagesroute im Getraenkelieferdienst.

## Online stellen mit GitHub Pages

1. Auf GitHub ein neues Repository anlegen, zum Beispiel `test123`.
2. Die Datei `index.html` in dieses Repository hochladen.
3. Im Repository auf `Settings` -> `Pages` gehen.
4. Bei `Build and deployment` die Quelle `Deploy from a branch` waehlen.
5. Branch `main` und Ordner `/root` auswaehlen, dann speichern.
6. Nach kurzer Zeit ist die Seite unter `https://niktest6767.github.io/test123/` erreichbar.

## Wichtig

Keine echten Kundendaten in die `index.html` schreiben, weil GitHub Pages oeffentlich ist.
Die App speichert eingetragene Kunden nur lokal im Browser des Geraets.

## Importformat

Eine Zeile pro Kunde:

```text
Name | Adresse | Lieferung | Kisten | Notiz
```

Beispiel:

```text
Kiosk Mueller | Hauptstrasse 12, Berlin | 4x Wasser, 2x Cola | 6 | Pfand mitnehmen
```
