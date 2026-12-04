# Artikel und Preise

## Artikelliste

Die Suche kann optional auf alle Artikeldaten erweitert werden. Die Einstellung
**Alle Artikeldaten durchsuchen** wird pro Projekt gespeichert und eine Änderung
aktualisiert die Treffer sofort. In der Artikelnummer-Spalte steht neben der
Aktion **Entfernen** ein rundes blaues Info-Symbol. Ein Klick öffnet die
Artikeldetails; dieselbe Funktion steht auch in der Projektstruktur und bei den
Favoriten zur Verfügung.

Die Artikelliste zeigt Artikelnummer, Beschreibung, Herstellerdaten, Preis und Rabattgruppe. Über die Suche lassen sich Artikel schnell finden. Auf breiten Ansichten wird eine Tabelle verwendet; auf kleineren Fenstern wechselt die Darstellung in lesbare Karten. Große Listen werden seitenweise geladen, damit Navigation und Bearbeitung flüssig bleiben.

## Preisliste importieren

Über **Preisliste importieren** wird eine Excel-Datei ausgewählt. Vor dem Start können Importoptionen geprüft werden. Der Importbericht zeigt neue, aktualisierte, gelöschte, übersprungene und unveränderte Datensätze.

## Salesforce-Preisbuch

Wenn Salesforce verbunden ist, kann das aktive Preisliste/Preisbuch eingelesen werden. Die Anwendung zeigt, ob ein Artikel im aktiven Salesforce-Preisbuch verfügbar ist.

## Produktbilder

Wenn die importierte Preisliste das Feld `MIME_Produktbild WEB_Dateiname`
enthaelt, wird das zugeordnete Produktbild in der Artikelliste und in den
Projektpositionen angezeigt. Fehlt die Bilddatei, bleibt das bisherige
Artikel-Icon erhalten.

Identische Bildinhalte werden im Release nur einmal ausgeliefert. Mehrere
Artikel koennen dadurch auf dieselbe Bilddatei zeigen, ohne dass sich die
Anzeige oder die Artikelzuordnung aendert. Broschueren, Prospekte und andere
Dokumentartikel verwenden ein neutrales Artikel-Icon statt eines automatisch
erkannten Geraetefamilienbilds.

## GridVis-Items und Vertriebskategorie

Für Projektpositionen werden GridVis-Items automatisch aus Artikelmerkmalen abgeleitet. Der Wert kann am Artikel manuell korrigiert werden. Zusätzlich kann die Vertriebskategorie eines Artikels gepflegt werden, zum Beispiel **Gerät**, **Stromwandler/Sensor**, **Zubehör/Komponente** oder **Sonstiges**.

Die aus den Artikeln ermittelte Itemzahl kann im Bereich [GridVis-Items](GridVis-Items)
als Ausgangswert für die AZR-Rechner eines ausgewählten Projekts übernommen
werden. Optionale und alternative Projektpositionen werden dabei nicht gezählt;
Artikel ohne bekannten Item-Wert werden zur Prüfung gemeldet.

<!-- SCREENSHOT-PLATZ 07: Artikelliste mit Suche, Preis, Rabattgruppe und Vertriebskategorie. -->
<!-- SCREENSHOT-PLATZ 08: Preislistenimport mit Datei, Optionen und Importstatus. -->

