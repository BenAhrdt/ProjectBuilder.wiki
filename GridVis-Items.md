# GridVis-Items

## Zweck

Unter **GridVis-Items** stehen drei Rechner für die im Projekt verwendete
AZR-/Item-Berechnung zur Verfügung. Die Eingaben werden lokal verarbeitet und
die Ergebnisse können in die Zwischenablage kopiert werden.

Über die Projektauswahl können die bekannten GridVis-Items eines Projekts
automatisch übernommen werden. Optionale und alternative Positionen werden
nicht berücksichtigt. Für Artikel ohne bekannten Item-Wert zeigt ProjectBuilder
eine separate Prüfwarnung an.

## Bestehende Lizenz erweitern

Der Rechner bildet den gewichteten neuen Aktualisierungszeitraum und die neue
Itemzahl:

```text
[(Items Bestand × Rest-AZR Bestand)
 + (Items Erweiterung × AZR Erweiterung in Jahren × 365)]
 / Items NEU
```

Die AZR-Erweiterung ist mit **1** oder **3 Jahren** auswählbar. Intern werden
Jahre mit 365 Tagen gerechnet. Die Felder akzeptieren ganze Schritte von 1.

## Verlängerung mit abweichender Item-Anzahl

Dieser Rechner wird verwendet, wenn die Verlängerung mehr oder weniger Items
als der bisherige Bestand umfasst:

```text
[(Items Bestand × Rest-AZR)
 + (Items Verlängerung × Jahre × 365)]
 / Items Bestand
```

Auch hier kann die Verlängerung mit **1** oder **3 Jahren** angesetzt werden.
Zusätzlich werden die Verlängerungstage und die resultierende AZR angezeigt.

## Reaktivierung geparkter Items

Aktive Items und bis zu zwei geparkte Item-Gruppen können mit ihrem jeweiligen
Rest-AZR erfasst werden. Das Ergebnis ist der gewichtete Aktualisierungszeitraum
für die Summe der aktiven und reaktivierten Items:

```text
Σ(Items der aktiven/geparkten Gruppen × jeweilige Rest-AZR)
 / Items gesamt
```

Leere Felder der geparkten Gruppen werden als 0 behandelt. Die aktiven Items
und deren Rest-AZR müssen ausgefüllt werden.

## Artikelwerte

Die automatische Projektübernahme nutzt den am Artikel gepflegten
GridVis-Item-Wert. Ist der Wert nicht bekannt, wird die Position nicht geraten,
sondern als zu prüfen gemeldet. Optionale und alternative Positionen fließen
nicht in die automatische Summe ein.

<!-- SCREENSHOT-PLATZ 15: GridVis-Items mit Projektauswahl und den drei Rechnern. -->
