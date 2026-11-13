# FAQ und technische Daten

## Bereich öffnen

Der Bereich **FAQ & Technik** ist über die Kopfzeile und das Seitenmenü
erreichbar. Die Daten liegen lokal im aktiven Datenbankprofil und können daher
auch ohne Salesforce- oder Internetverbindung durchsucht werden.

Die Registerkarten **FAQ** und **Technische Daten** besitzen jeweils eine
Volltextsuche und passende Filter. FAQ-Einträge lassen sich zum Lesen öffnen;
technische Daten werden als übersichtliche Merkmal-/Wert-Tabelle angezeigt.

## Excel-Datei importieren

Über **Excel importieren** wird eine gemeinsame Arbeitsmappe eingelesen. Die
Arbeitsmappe darf folgende Blätter enthalten:

| Blatt | Zweck |
| --- | --- |
| `FAQ` | Fragen, Antworten, Kategorie, Artikel-/Gerätebezug, Suchbegriffe und Quelle |
| `Technische Daten` | Artikelnummer, Gerätetyp, Merkmal, Wert, Einheit, Quelle und Notizen |
| `Hinweise` | Optionales Hinweisblatt; wird nicht als Datensatz importiert |

Ein vorhandenes Blatt wird bei einem erneuten Import vollständig durch die
Inhalte dieses Blatts ersetzt. Wird nur eines der beiden Datenblätter geliefert,
bleibt der andere Datenbereich unverändert.

Die Datei wird dabei über den normalen lokalen Dateiauswahldialog ausgewählt.
FAQ & Technik verwendet keinen SharePoint-/OneDrive-Dateipfad und lädt beim
Öffnen des Bereichs keine externe Datei automatisch nach. Änderungen an der
Arbeitsmappe werden nach dem Speichern über **Excel importieren** eingelesen.

## FAQ-Spalten

Die Vorlage verwendet unter anderem diese Spalten:

`FAQ-ID`, `Kategorie`, `Frage`, `Antwort`, `Artikelnummern`, `Gerätetyp`,
`Schlagwörter`, `Quelle / Link`, `Aktiv`, `Zuletzt geändert`

Frage und Antwort sind Pflichtfelder. `FAQ-ID` kann für eine stabile externe
Kennung verwendet werden. Artikelnummern und Schlagwörter können zur Suche
und Filterung genutzt werden.

## Technische Daten-Spalten

Die Standardstruktur lautet:

`Artikelnummer`, `Gerätetyp`, `Merkmal`, `Wert`, `Einheit`, `Quelle / Link`,
`Aktiv`, `Zuletzt geändert`

Jede Merkmal-/Wert-Zeile wird als einzelne technische Angabe gespeichert. Die
Importlogik unterstützt außerdem breite Tabellen mit einem Gerät je Zeile und
mehreren technischen Spalten. Verwaltungsfelder wie `Aktiv` und
`Zuletzt geändert` werden dabei nicht als technische Merkmale übernommen.

## Leere vorbereitete Zeilen

Die Vorlage kann bereits viele leere Tabellenzeilen mit `Aktiv = Ja` enthalten.
Solche Zeilen werden ignoriert. Es entstehen keine Fehlermeldungen, solange in
den eigentlichen Inhaltsfeldern keine Frage, Antwort oder technische Angabe
steht.

## Backup

FAQ-Einträge und technische Daten werden zusammen mit dem aktiven
Datenbankprofil in ProjectBuilder-Backups eingeschlossen. Dadurch können die
Inhalte auf einem anderen lokalen Profil wiederhergestellt werden.

<!-- SCREENSHOT-PLATZ 16: FAQ & Technik mit Suche, Filter und geöffnetem FAQ-Eintrag. -->
