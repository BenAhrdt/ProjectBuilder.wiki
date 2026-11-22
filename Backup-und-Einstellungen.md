# Backup und Einstellungen

## Manuelles Backup

Über **Einstellungen → Backup & Wiederherstellung** kann eine Backupdatei mit den gewünschten Datenbereichen erstellt werden. Projekte enthalten automatisch die benötigten Kunden, Artikelpositionen und referenzierten Artikel.

## Automatische Backups

Automatische Backups können aktiviert, zeitlich geplant und mit einem Zielordner sowie einer Aufbewahrungsanzahl konfiguriert werden.

## Wiederherstellung

Eine ProjectBuilder-Backupdatei wird ausgewählt. Die enthaltenen Datenbereiche werden erkannt; vor der Wiederherstellung können die zu ersetzenden Bereiche geprüft werden.

Zu den auswählbaren Datenbereichen gehören auch **FAQ & Technik**. FAQ-Einträge
und technische Gerätedaten werden gemeinsam mit dem aktiven Datenbankprofil
gesichert und können daraus wiederhergestellt werden.

Der FAQ-/Technikbestand enthält zusätzlich archivierte Einträge. Diese werden
nicht gelöscht, sondern im Blatt **Archiv** der Arbeitsmappe mitgeführt. Auch
beim Backup und bei der Wiederherstellung bleibt dieser Archivbestand erhalten.

## Darstellung und Sprache

In den Einstellungen lassen sich der bevorzugte lokale Port, der Browsermodus und die Sprache konfigurieren. Änderungen am Startverhalten werden beim nächsten Start wirksam.

## Datenbankprofile

Unter **Einstellungen → Datenbankprofile** können getrennte Datenbestände
angelegt und gewechselt werden. Das aktive Profil kann als neue Datenbank
gespeichert werden; dabei werden Datenbank, Projektdateien und der
profilbezogene Datenbestand kopiert. Inaktive benutzerdefinierte Profile können
gelöscht werden. Das Standardprofil und das aktive Profil sind geschützt.

Die globalen Einstellungen sind in getrennte Bereiche gegliedert: **Backup &
Wiederherstellung**, **Datenbankprofile** und **Anwendungsstart**. Einen
separaten Bereich für Dateiorte gibt es nicht.

### Anwendungsstart

Unter **Einstellungen → Anwendungsstart** kann der bevorzugte lokale Port und
das Verhalten nach der Updateprüfung eingestellt werden. Der Schalter
**Salesforce beim Programmstart prüfen** ist standardmäßig aktiv. Die Prüfung
läuft im Hintergrund; ohne Internet oder Salesforce-Verbindung startet die
lokale Anwendung trotzdem. Eine Abmeldung entfernt die lokale ProjectBuilder-
Sitzung und erfordert beim nächsten Zugriff eine erneute Anmeldung.

## Datenlisten leeren

Die Kunden- und Projektlisten können über die jeweiligen roten Leeren-Aktionen
vollständig bereinigt werden. Beim Leeren der Kundenliste bleiben Projekte
erhalten, verlieren aber ihre Kundenzuordnung. Beim Leeren der Projektliste
werden auch Struktur, Salesforce-Verknüpfungen und Projektdateien entfernt.

<!-- SCREENSHOT-PLATZ 13: Backup-Seite mit manueller Sicherung und automatischen Backup-Einstellungen. -->
<!-- SCREENSHOT-PLATZ 14: Wiederherstellungsbereich mit ausgewählter, anonymisierter Demo-Backupdatei. -->

