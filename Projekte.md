# Projekte bearbeiten

## Projekt anlegen

Ein Projekt wird einem Kunden zugeordnet und erhält einen Namen, eine
Beschreibung sowie optional einen Projektrabatt und eine
Kundenvorgangsnummer. Die Nummer wird in der Projektübersicht und in den
Projektdetails angezeigt; bestehende Projekte können dupliziert werden.

## Salesforce-Kundenvorgang im Projekt

Über **Kundenvorgang aus Salesforce wählen** kann ein Kundenvorgang bereits
vor dem Erzeugen einer Opportunity mit dem Projekt verknüpft werden. Die Suche
verwendet den Salesforce-Case und kann nach Kundenvorgangsnummer, Kunde, PLZ
oder Ort filtern. Der verknüpfte Account wird bei Bedarf automatisch als
lokaler Kunde importiert.

Die Kundenvorgangsnummer kann auch direkt im Projekt geändert werden. Beim
Verlassen des Feldes wird die Nummer exakt in Salesforce geprüft. Ist noch kein
Kunde gesetzt, wird der Case-Account übernommen. Gehört der Case zu einem
anderen als dem aktuell ausgewählten Kunden, fragt ProjectBuilder vor der
Änderung nach. Wird der Kunde manuell gewechselt, werden die bisherige
Kundenvorgangsnummer und die Case-Verknüpfung entfernt.

Beim späteren Opportunity-Sync wird die Case-Verknüpfung automatisch in
`Opportunity.Case__c` gespeichert.

## Projektstruktur

Der Artikelbereich im rechten Bereich wird seitenweise geladen, damit große
Projektansichten schneller öffnen. Die Suche arbeitet trotzdem im vollständigen
Artikelbestand. Projektpositionen und Favoriten werden unabhängig von der
aktuellen Katalogseite geladen und bleiben deshalb sichtbar. Das runde blaue
Info-Symbol öffnet per Klick die Artikeldetails. Das Detailfenster wird passend
rechts oder links neben dem Symbol platziert, damit es auch an kleinen
Bildschirmen nicht dauerhaft Inhalte überdeckt.

Die Projektansicht ist als Arbeitsfläche aufgebaut:

- links die hierarchische Projektstruktur,
- im mittleren Bereich Favoriten und häufig verwendete Positionen,
- rechts die Artikelsuche und Artikeldetails.

Gebäude, allgemeine Positionen, Verteilungen, Felder und Messstellen können angelegt, verschoben und über die Struktur bearbeitet werden. Artikelpositionen lassen sich per Drag & Drop sortieren. Positionsebenen, Artikel und Messstellen können direkt auf zulässigen Ebenen liegen; beim Ablegen entscheidet der Bereich einer Zeile zwischen Kind-Einfügen und Sortierung auf derselben Ebene.

Beim Ziehen eines Strukturknotens zeigt die Oberfläche die geplante Aktion
direkt an: Eine grüne Umrandung bedeutet, dass der Knoten als Unterebene in
die markierte Ebene eingefügt wird. Ein blauer Strich vor oder nach einer Zeile
markiert die Position, an der der Knoten auf derselben Ebene einsortiert wird.

## Daten und Bilder

Im Tab **Daten / Bilder** können projektbezogene Dateien bis 100 MB pro Datei
hochgeladen, per Vorschau geöffnet, heruntergeladen, umbenannt und gelöscht
werden. Die Vorschau von Bildern, PDFs und weiteren unterstützten Dateitypen
wird über **Öffnen** ausschließlich in einem neuen Browser-Tab geöffnet; der
aktuelle ProjectBuilder-Tab bleibt dabei unverändert.

## Artikelbilder

Projektpositionen verwenden, sofern vorhanden, das dem Artikel zugeordnete
Produktbild. Die Bilder stammen aus dem Preislistenfeld
`MIME_Produktbild WEB_Dateiname` und werden zusammen mit der Anwendung
aktualisiert. Gleiche Bildinhalte werden nur einmal gespeichert und von allen
betroffenen Artikeln gemeinsam verwendet.

## Preise und Positionen

Für Positionen stehen unter anderem zur Verfügung:

- Menge und Positionsname,
- Optional- und Alternativkennzeichen,
- Artikelnummer tauschen,
- Sonderrabatt pro Position,
- Festpreis pro Stück,
- automatische GridVis-Item-Anzahl,
- zugeordneter Inbetriebnahmetyp 1 bis 5 direkt am Artikel,
- Übersicht der benötigten Inbetriebnahmen getrennt nach Typ 1 bis 5 in der
  Projektkopfzeile,
- EMD-Zähler als Typ 5,
- CON- und Kommunikationsmodule benötigen keine Inbetriebnahme und werden aus
  der Typ-2-Zählung ausgeschlossen,
- DL510-Inbetriebnahme-Dienstleistungsartikel erhalten kein eigenes Badge und
  werden nicht zusätzlich gezählt,
- Preisansicht als Listenpreis oder rabattierter Preis.

Ein Festpreis hat Vorrang vor Kunden- und Sonderrabatt. Die Eigenschaften-Modal zeigt den resultierenden Preis direkt als Vorschau.

## Labels und Vererbung

Eine kompakte Anleitung steht auf der Seite [Labels und Vererbung](Labels-und-Vererbung).

Strukturknoten und einzelne Artikelpositionen koennen mehrere farbige Labels
mit linker oder rechter Ausrichtung erhalten. Wiederkehrende Kombinationen
lassen sich als Labelvorlagen speichern, ersetzen oder loeschen und direkt aus
dem Drei-Punkt-Menue anwenden.

Bei Strukturknoten steuert **An untergeordnete Ebenen vererben**, ob die
Labels an untergeordnete Knoten und direkt darunterliegende Artikel
weitergegeben werden. Ein untergeordneter Knoten kann **Labels der
uebergeordneten Ebene erben** deaktivieren. Einzelne geerbte Labels koennen
zusaetzlich ueber **Fuer diese Ebene ausblenden** ausgeblendet werden.

Artikel koennen Labels von ihrer uebergeordneten Struktur erben und einzelne
geerbte Labels ausblenden. Als Endknoten vererben Artikel Labels nicht weiter.
Eigene Labels bleiben unabhaengig von geerbten Labels erhalten. Geerbte Labels
werden im Projektbaum optisch abgeschwaecht dargestellt.

Labels und Vererbungsregeln werden mit dem Projekt gespeichert und bei
Projektduplikaten sowie Projektdatei-Export und -Import uebernommen. Der
Uebersichtsplan und serverseitig erzeugte Salesforce-Dokumente verwenden
dieselben Regeln.

## Uebersichtsplan und Ebenenfarben

Der Uebersichtsplan zeigt die Projektstruktur als verbundenen Plan. Neben der
Gesamtuebersicht koennen Detailseiten fuer Verteilungen, Felder und
Messstellen erzeugt werden. Preise koennen ein- oder ausgeblendet und als
Listenpreise oder rabattierte Preise angezeigt werden.

Im Dialog **Ebenenfarben** werden die Ebenen in Top-down-Reihenfolge angezeigt:
**Gesamt**, **Gebaeude**, **Verteilung**, **Feld**, **Messstelle**, **Artikel**.
Fuer jede Ebene koennen Kopf- und Flaechenfarbe getrennt festgelegt werden.
**Standardfarben** stellt die ruhige, aber unterscheidbare Akzentpalette wieder
her; **Farben speichern** uebernimmt die Auswahl fuer das Projekt.

Die Standardpalette wird vom dunklen Blau der Gesamtuebersicht ueber Blau,
Petrol, Salbei und Sand bis zu einem hellen Violett fuer Artikel abgestuft.
Die Farbwerte bleiben bewusst gedaempft, damit der Plan lebendig wirkt, ohne
grell oder unruhig zu werden. Labels in Artikelzeilen werden links oder rechts
in adaptiven Spalten angezeigt; bei mehreren Labels waechst die Zeile nach
unten, ohne Menge und Artikelnummer zu verschieben. Artikelzeilen sind
standardmaessig transparent und uebernehmen dadurch die Flaechenfarbe der
uebergeordneten Feld- oder Messstellenkarte. Eigene Artikelfarben koennen bei
Bedarf weiterhin gesetzt werden.

## Export

Der GAEB-Export ist aktuell noch nicht verifiziert. Die Exportansicht weist
deshalb ausdrücklich darauf hin, dass die erzeugte Datei vor der Verwendung
auf Korrektheit geprüft werden muss.

Aus dem Projekt können unter anderem Projektdatei, Übersicht, Excel, Word, PDF und GAEB erzeugt werden. Die Übersicht stellt die Messstellen und Feldverbindungen als lesbaren Plan dar und kann vor Feld-Detailseiten zusätzliche Verteilungsübersichten zeigen.

Der Excel-Export erzeugt zusätzlich das Blatt [Inbetriebnahme und Excel-Export](Inbetriebnahme-und-Excel-Export).
Es verwendet das ProjectBuilder-Design mit Janitza-Kopf und übernimmt nur
vorhandene Projektinformationen. UMG 800 erhält keine Wandlerschlüsse;
`x/333mV` wird als **Low Power** erkannt. Fehlende Dokumentationswerte bleiben
leer.

Das Blatt **Druck effektive Preise** enthält die rabattierten effektiven Preise.
Die frühere Bezeichnung **Druck ohne Rabatte** wird nicht mehr verwendet, da
sie fälschlich Listenpreise vermuten ließ.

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

