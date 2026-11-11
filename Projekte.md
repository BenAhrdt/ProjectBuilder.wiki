# Projekte bearbeiten

## Projekt anlegen

Ein Projekt wird einem Kunden zugeordnet und erhält einen Namen, eine Beschreibung sowie optional einen Projektrabatt. Bestehende Projekte können dupliziert werden.

## Projektstruktur

Die Projektansicht ist als Arbeitsfläche aufgebaut:

- links die hierarchische Projektstruktur,
- im mittleren Bereich Favoriten und häufig verwendete Positionen,
- rechts die Artikelsuche und Artikeldetails.

Gebäude, allgemeine Positionen, Verteilungen, Felder und Messstellen können angelegt, verschoben und über die Struktur bearbeitet werden. Artikelpositionen lassen sich per Drag & Drop sortieren. Positionsebenen, Artikel und Messstellen können direkt auf zulässigen Ebenen liegen; beim Ablegen entscheidet der Bereich einer Zeile zwischen Kind-Einfügen und Sortierung auf derselben Ebene.

## Preise und Positionen

Für Positionen stehen unter anderem zur Verfügung:

- Menge und Positionsname,
- Optional- und Alternativkennzeichen,
- Artikelnummer tauschen,
- Sonderrabatt pro Position,
- Festpreis pro Stück,
- automatische GridVis-Item-Anzahl,
- Preisansicht als Listenpreis oder rabattierter Preis.

Ein Festpreis hat Vorrang vor Kunden- und Sonderrabatt. Die Eigenschaften-Modal zeigt den resultierenden Preis direkt als Vorschau.

## Export

Aus dem Projekt können unter anderem Projektdatei, Übersicht, Excel, Word, PDF und GAEB erzeugt werden. Die Übersicht stellt die Messstellen und Feldverbindungen als lesbaren Plan dar und kann vor Feld-Detailseiten zusätzliche Verteilungsübersichten zeigen.

### Projektdatei importieren

Eine Projektdatei enthält die Projektstruktur sowie Artikelnummern, Mengen und
Positionsdaten. Die vollständigen Artikelstammdaten werden bewusst nicht in
die Projektdatei geschrieben, damit Preise und Beschreibungen aus dem jeweils
aktuellen Artikelbestand kommen. Beim Import müssen die Artikel deshalb im
aktiven Datenbankprofil vorhanden sein. Fehlende Artikelnummern werden vor dem
Import angezeigt und blockieren die Übernahme.

<!-- SCREENSHOT-PLATZ 09: Projektarbeitsfläche mit Strukturbaum, Favoriten und Artikelsuche. -->
<!-- SCREENSHOT-PLATZ 10: Eigenschaften-Modal mit Sonderrabatt, Festpreis und Preisvorschau. -->
<!-- SCREENSHOT-PLATZ 11: Übersichtsplan oder Exportbereich mit anonymisiertem Demo-Projekt. -->

