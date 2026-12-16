# Inbetriebnahme und Excel-Export

## Inbetriebnahmetypen im Projekt

ProjectBuilder ordnet relevante Messgeräte und Module automatisch einem
Inbetriebnahmetyp 1 bis 5 zu. Der Typ wird als Badge an der Position angezeigt;
die Projektkopfzeile fasst die benötigten Mengen getrennt nach Typ zusammen.

Die Zuordnung erfolgt aus Artikelnummer, Hersteller-Typ und Beschreibung. Die
Zuordnung ist bewusst spezifisch, damit ein Gerät nur einmal und mit dem
richtigen Typ gezählt wird.

| Typ | Typische Gerätefamilien / Beispiele |
| ---: | --- |
| 1 | UMG 508/509/511/512/604/605/800/801/806, RCM 202AB, RCM 201-Rogo; UMG 800 bleibt Typ 1 |
| 2 | UMG 96-Familie, UMG 103/104 und Messmodule wie 800-CT8-A, 800-CT8-LP, MF8 oder 96-RCM-E |
| 3 | UMG20CM |
| 4 | ProData 2 |
| 5 | Energie-/Stromzähler, B21/B23/B24 und EMD-Zähler |

Kommunikations- und CON-Module, zum Beispiel `Modul 800-CON-RJ45`, erzeugen
keinen IBN-Bedarf. Auch die Dienstleistungsartikel für die Inbetriebnahme mit
dem Präfix `DL510` werden nicht selbst gezählt und erhalten kein eigenes
Typ-Badge.

## Zusätzlicher Excel-Export

Beim Excel-Export wird neben den vorhandenen Projektblättern das Blatt
**Inbetriebnahme** erzeugt. Es wird direkt mit ExcelJS aufgebaut; eine
Excel-Vorlage gehört nicht zum Projekt und muss nicht mit verteilt werden.

Das Blatt **Druck effektive Preise** enthält die rabattierten Preise. Der Name
ersetzt die frühere Bezeichnung **Druck ohne Rabatte**, die missverständlich
als Listenpreisliste verstanden werden konnte.

Der Kopf enthält Ersteller, Datum, Projekt-/Kundeninformationen und das
Janitza-Logo. Die Tabelle verwendet das vorhandene Design und diese Spalten:

`Einbauort`, `Feld`, `BMK Trenner`, `Name Ziel`, `Wandlerverhältnis`,
`Wandlertyp`, `BMK Messgerät und Vorsicherung`, `Messgruppe (b. Module)`,
`Messgerät Typ`, `Leistung Messger.`, `Messwert Messgerät in A`,
`Messwert Stromzange in A`, `Absicherung`, `Modbus ID`, `IP-Adresse`,
`Seriennummer`, `Mac`, `Bemerkung`

Die Kundenvorgangsnummer steht in den Export-Kopfzeilen direkt unter der
Kundennummer. Das gilt für die Projekt-, Inbetriebnahme-, Druck- und
kaufmännischen Übersichten sowie für den Übersichtsplan.

## Automatisch übernommene Werte

- **Einbauort**, **Feld** und **Name Ziel** werden aus der Projektstruktur
  beziehungsweise der Messstelle übernommen.
- **Messgerät Typ** wird aus dem Messgerät oder Modul der Messstelle befüllt.
- **Wandlerverhältnis** und **Wandlertyp** werden aus erkennbaren
  Wandlerartikeln derselben Messstelle abgeleitet.
- Ein Verhältnis mit `x/333mV` erhält den Wandlertyp **Low Power**.
- Für **UMG 800** werden keine Wandlerschlüsse eingetragen.
- Reine Wandler-Messstellen können trotzdem exportiert werden; nicht vorhandene
  Messgerätedaten bleiben dann leer.
- Nicht-optionale und nicht-alternative Positionen werden berücksichtigt.
  Mengen größer als 1 erzeugen entsprechend mehrere Zeilen.
- Werte wie Modbus-ID, IP-Adresse, Seriennummer, MAC-Adresse oder Bemerkung
  bleiben leer, wenn sie im Projekt nicht vorhanden sind.

<!-- SCREENSHOT-PLATZ 17: Excel-Blatt Inbetriebnahme mit Kopf, Janitza-Logo und leeren Dokumentationsfeldern. -->
