# Salesforce-Anbindung

## Verbindung

Der Verbindungsstatus wird dauerhaft in der Kopfzeile angezeigt. Wenn keine Verbindung besteht, kann die Anmeldung direkt über den Statusbereich gestartet werden.

Die Salesforce-OAuth-Anmeldung erzeugt zusätzlich eine geschützte lokale
ProjectBuilder-Sitzung. Dadurch sind die lokalen API-Daten nicht einfach ohne
Anmeldung erreichbar. Die Sitzung wird lokal wiederverwendet, sodass die
Anwendung nach einer erfolgreichen Anmeldung auch offline genutzt werden kann.
Beim Abmelden werden Salesforce-Verbindung und lokale Sitzung entfernt.

Der optionale Startcheck unter **Einstellungen → Anwendungsstart** prüft die
Verbindung im Hintergrund. Er blockiert den lokalen/offlinefähigen Start nicht
und kann bei Bedarf deaktiviert werden. Ein erneuter Login ist nur erforderlich,
wenn keine lokale Sitzung mehr vorhanden ist, zum Beispiel nach dem Abmelden.

## Datenübernahme

Je nach Bereich können Kunden, verknüpfte Kundendaten und Artikel aus Salesforce übernommen oder aktualisiert werden. Die lokale Datenbank bleibt dabei die Arbeitsgrundlage der Anwendung.

In der Salesforce-Kundensuche kann nach der **Kundenvorgangs-Nr.** gesucht
werden. Die Suche verwendet das Standardobjekt Case und das Feld CaseNumber;
der passende Account wird als Kunde angezeigt. Dadurch lassen sich auch
Interessenten finden, bei denen noch keine Kundennummer gepflegt ist. Bei
Opportunities wird die vorhandene Case-Verknüpfung Case__c für die
Kundenvorgangsnummer des Projekts berücksichtigt.

Im Projekt kann ein Case über **Kundenvorgang aus Salesforce wählen** direkt
ausgewählt werden, auch wenn noch keine Opportunity existiert. Der zugehörige
Account wird lokal importiert und mit dem Projekt verknüpft. Wird eine
Kundenvorgangsnummer manuell geändert, prüft ProjectBuilder den exakten Case;
bei einem abweichenden bereits ausgewählten Kunden ist eine Bestätigung nötig.
Beim Opportunity-Sync wird die gespeicherte Case-ID in `Case__c` übernommen.

## Projekt-Synchronisation

Ein Projekt kann als Opportunity und Angebot synchronisiert werden. Vor dem Senden können die Synchronisationsoptionen geprüft werden, zum Beispiel Umfang, Dokumente, Rabattdarstellung und Upload der Projektdatei.

Während des Sendens und Ladens eines Projekts zeigt ProjectBuilder eine
blockierende Ladeanzeige mit Janitza-Logo, Fortschrittsbalken sowie den
Running-Gags „Coming soon“ und „We love UMG“. Die Anzeige bleibt während der
gesamten Anfrage sichtbar und zeigt 100 % erst nach erfolgreicher Antwort.

## Hinweise für Screenshots

Für öffentliche Screenshots bitte ausschließlich eine Demo-Organisation oder anonymisierte Daten verwenden. Salesforce-IDs, E-Mail-Adressen, Kundennummern und interne Opportunity-Namen gehören nicht ins Wiki.

Die lokale Sitzung ersetzt keine Windows- oder Benutzerkontensicherheit. Sie
schützt den lokalen ProjectBuilder-Zugriff; Schadsoftware mit weitreichenden
Rechten auf dem Rechner kann dadurch nicht grundsätzlich abgewehrt werden.

<!-- SCREENSHOT-PLATZ 12: Kopfzeile mit verbundenem Salesforce-Status und ein anonymisiertes Synchronisationsdialogfenster. -->

