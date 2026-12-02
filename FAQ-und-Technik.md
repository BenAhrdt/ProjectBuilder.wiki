# FAQ und technische Daten

## Bereich öffnen

Der Bereich **FAQ & Technik** ist über die Kopfzeile und das Seitenmenü
erreichbar. Die Daten liegen lokal im aktiven Datenbankprofil und können daher
auch ohne Salesforce- oder Internetverbindung durchsucht werden.

Die Registerkarten **FAQ** und **Technische Daten** besitzen jeweils eine
Volltextsuche und passende Filter. FAQ-Einträge lassen sich zum Lesen öffnen;
technische Daten werden als übersichtliche Merkmal-/Wert-Tabelle angezeigt.

Aktive Einträge können über **Bearbeiten** geändert und über **Neu** ergänzt
werden. Mehrfachwerte wie Artikelnummern, Geräte, Suchbegriffe und Quellen
werden im Bearbeitungsdialog als Chips verwaltet. Technische Daten werden
gruppenweise je Artikelnummer bearbeitet; die Artikelnummer ist bei einer
Änderung geschützt. Der Artikeltitel wird, sofern vorhanden, aus dem lokalen
Artikelstamm angezeigt, während der Gerätetyp aus der Excel-Datei erhalten
bleibt.

Über **Archiv anzeigen** werden archivierte Einträge getrennt angezeigt. Sie
können dort über **Wiederherstellen** wieder in den aktiven Bestand übernommen
werden. Archivieren entfernt einen Eintrag nicht endgültig: Er bleibt im Blatt
\`Archiv\` der gemeinsamen Arbeitsmappe erhalten.

## Spannungsqualität

Der Tab **Spannungsqualität** ergänzt FAQ & Technik um eine dreiphasige
Trafoberechnung. Aus Nennleistung \`S_N\`, Nennspannung \`U_N\` und
Kurzschlussspannung \`u_k\` werden Nennstrom, Kurzschlussstrom und
Trafoimpedanz berechnet:

- \`I_N = S_N / (sqrt(3) · U_N)\`
- \`I_k = I_N / (u_k / 100)\`
- \`Z_k = (u_k / 100) · U_N² / S_N\`

Die Berechnung ist ein vereinfachtes dreiphasiges Netzmodell für die
angeschlossene Spannung.

Unter **Oberschwingungsströme** können Harmonische ab Ordnung 2 angelegt
werden. Beim Hinzufügen wird automatisch die nächste freie ungerade Ordnung ab
3 vorgeschlagen. Bereits verwendete Ordnungen werden nicht doppelt angelegt;
gerade Ordnungen können über das editierbare Ordnungsfeld manuell eingegeben
werden. Der Strom ist als absoluter Wert in A oder relativ zum
Grundschwingungsstrom \`I_1\` in Prozent erfassbar.

Die resultierenden Spannungsharmonischen werden aus Oberschwingungsstrom und
Trafoimpedanz als vereinfachte Näherung bestimmt. Die Darstellung kann zwischen
**Balkendiagramm** für Grund- und Spannungsharmonische sowie **Wellenform** mit
idealer Sinuskurve zum Vergleich umgeschaltet werden. Die Diagramme behalten
auch bei breiten Fenstern ihr Seitenverhältnis.

Trafoberechnungen lassen sich über **Speichern unter ...** unter einem eigenen
Namen im aktiven lokalen Datenbankprofil speichern und später aus der Liste
laden. Änderungen an geladenen Berechnungen werden automatisch gespeichert.

## Excel-Datei importieren

Über **Excel importieren** wird eine gemeinsame Arbeitsmappe eingelesen. Die
Arbeitsmappe darf folgende Blätter enthalten:

| Blatt | Zweck |
| --- | --- |
| \`FAQ\` | Fragen, Antworten, Kategorie, Artikel-/Gerätebezug, Suchbegriffe und Quelle |
| \`Technische Daten\` | Artikelnummer, Gerätetyp, Merkmal, Wert, Einheit, Quelle und Notizen |
| \`Archiv\` | Archivierte FAQ- und Technik-Einträge mit Archivierungszeitpunkt |
| \`Hinweise\` | Optionales Hinweisblatt; wird nicht als Datensatz importiert |

Ein vorhandenes Blatt wird bei einem erneuten Import vollständig durch die
Inhalte dieses Blatts ersetzt. Wird nur eines der beiden Datenblätter geliefert,
bleibt der andere Datenbereich unverändert.

Die Datei kann über den normalen lokalen Dateiauswahldialog importiert werden.
FAQ & Technik verwendet keinen SharePoint-/OneDrive-Dateipfad. Beim Öffnen
wird die aktuelle Datei aus Salesforce geprüft und bei Bedarf automatisch
importiert. Jede Zeile erhält \`Erstellt am\` und \`Zuletzt geändert\`. Beim
Speichern wird die aktuelle Salesforce-Version erneut geladen und die Änderung
automatisch zurückgeschrieben.

Änderungen an unterschiedlichen Feldern oder Merkmalen werden automatisch
zusammengeführt. Wenn zwei Personen dasselbe Feld oder Merkmal unterschiedlich
ändern, erscheint ein Vergleich mit der lokalen und der Salesforce-Version.
Die gewünschte Version kann pro Feld beziehungsweise Merkmal ausgewählt
werden. Eine alte Datei ohne Zeitstempel bleibt importierbar; die Spalten
werden beim nächsten Speichern ergänzt.

## FAQ-Spalten

Die Vorlage verwendet unter anderem diese Spalten:

\`FAQ-ID\`, \`Kategorie\`, \`Frage\`, \`Antwort\`, \`Artikelnummern\`, \`Gerätetyp\`,
\`Schlagwörter\`, \`Quelle / Link\`, \`Aktiv\`, \`Erstellt am\`, \`Zuletzt geändert\`

Frage und Antwort sind Pflichtfelder. \`FAQ-ID\` kann für eine stabile externe
Kennung verwendet werden. Artikelnummern und Schlagwörter können zur Suche
und Filterung genutzt werden.

## Technische Daten-Spalten

Die Standardstruktur lautet:

\`Artikelnummer\`, \`Gerätetyp\`, \`Merkmal\`, \`Wert\`, \`Einheit\`, \`Quelle / Link\`,
\`Aktiv\`, \`Erstellt am\`, \`Zuletzt geändert\`

Jede Merkmal-/Wert-Zeile wird als einzelne technische Angabe gespeichert. Die
Importlogik unterstützt außerdem breite Tabellen mit einem Gerät je Zeile und
mehreren technischen Spalten. Verwaltungsfelder wie \`Aktiv\` und
\`Zuletzt geändert\` werden dabei nicht als technische Merkmale übernommen.

## Leere vorbereitete Zeilen

Die Vorlage kann bereits viele leere Tabellenzeilen mit \`Aktiv = Ja\` enthalten.
Solche Zeilen werden ignoriert. Es entstehen keine Fehlermeldungen, solange in
den eigentlichen Inhaltsfeldern keine Frage, Antwort oder technische Angabe
steht.

## Backup

FAQ-Einträge und technische Daten werden zusammen mit dem aktiven
Datenbankprofil in ProjectBuilder-Backups eingeschlossen. Dadurch können die
Inhalte auf einem anderen lokalen Profil wiederhergestellt werden.

<!-- SCREENSHOT-PLATZ 16: FAQ & Technik mit Suche, Filter und geöffnetem FAQ-Eintrag. -->