# Kunden verwalten

## Kundenübersicht

Die Kundenübersicht bietet:

- globale Suche innerhalb der Kundenliste,
- Sortierung über die Spaltenüberschriften,
- Anzeige von Kundennummer, Name, Accountinhaber, Adresse, PLZ und Ort,
- Neuanlage und Bearbeitung von Kunden,
- Salesforce-Suche und Aktualisierung verknüpfter Kunden.

In der Salesforce-Suche kann zusätzlich nach der **Kundenvorgangsnummer**
gesucht werden. ProjectBuilder liest dafür den Salesforce-Kundenvorgang
(Case) und übernimmt den verknüpften Account als Kundenkandidaten. Das ist
besonders hilfreich, wenn für einen Interessenten noch keine Kundennummer
vorhanden ist.

Die rote Aktion **Kundenliste leeren** entfernt alle Kunden des aktiven
Datenbankprofils nach einer Sicherheitsabfrage. Bestehende Projekte bleiben
erhalten, werden aber ohne Kundenzuordnung gespeichert.

## Kundendetails

In den Kundendetails werden Stammdaten, Rabattgruppen und zusätzliche Informationen gepflegt. Änderungen werden automatisch gespeichert. Rabattänderungen bleiben nachvollziehbar und werden mit Quelle und Zeitpunkt protokolliert.

## Geschäftsentwicklung

Die Kundenseite kann – sofern Salesforce-Daten verfügbar sind – Kennzahlen, Umsatzverlauf und meistgekaufte Artikel anzeigen. Die Auswertung unterstützt einen laufenden Jahresvergleich sowie einen Zehnjahreszeitraum.

<!-- SCREENSHOT-PLATZ 04: Kundenübersicht mit anonymisierten Demo-Kunden und sichtbarer Suche. -->
<!-- SCREENSHOT-PLATZ 05: Kundendetail mit Stammdaten, Rabattgruppen und Registerkarten. -->
<!-- SCREENSHOT-PLATZ 06: Geschäftsentwicklung mit Kennzahlen, Diagramm und Artikeltabellen. -->

