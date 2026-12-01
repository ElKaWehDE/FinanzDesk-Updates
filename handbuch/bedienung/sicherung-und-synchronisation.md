# Bedienung · Sicherung und Synchronisation

<a id="komplettbackup"></a>

## Das ganze Projekt sichern

Eine Datenbank-Schnellsicherung ist nicht dasselbe wie ein Projekt-Komplettbackup.
Verwende unter **Einstellungen** die vollständige Projektsicherung, wenn
auch die innerhalb des Projekts verwalteten Belege, Rechnungen sowie Import-
und Exportdateien wiederherstellbar sein sollen. Bewahre mindestens eine
Kopie auf einem unabhängigen Laufwerk oder an einem getrennten Sicherungsort
auf. Ein synchronisierter Ordner schützt nicht allein vor einem Fehler, der
auf alle Geräte synchronisiert wird.

| Option unter Einstellungen → Sicherungen | Was sie sichert | Wann und wohin |
| --- | --- | --- |
| Datenbank jetzt sichern | Die Datenbank, keine Beleg- und Rechnungsdateien | Sofort, am eingerichteten Sicherungsort |
| Fällige Datenbank-Sicherung beim App-Start | Die Datenbank | Beim Start, abhängig vom Datenbank-Sicherungsintervall |
| Komplettbackup erstellen | Das Projekt mit Datenbank und Projektdateien | Sofort im Projektordner und zusätzlich im eingerichteten Zweitordner |
| Komplettbackups automatisch im Zweitordner erstellen und prüfen | Das Projekt mit Datenbank und Projektdateien | Nur im Zweitordner dieses PCs, nach dem eigenen Komplettbackup-Intervall |
| Lokale Wiederherstellungskopie erstellen | Nur den verfügbaren Stand dieses Geräts | Sofort im Zweitordner, ohne auf die Synchronisation zu warten |

Richte den Zweitordner auf einem unabhängigen Laufwerk oder in einem
getrennten Cloud-Speicher ein. Er wird pro Windows-Gerät eingestellt, nicht
über das Projekt verteilt. Erst danach kannst du die Automatik aktivieren.
Sie läuft nur, wenn FinanzDesk mit dem geöffneten Projekt läuft; es ist
kein Windows-Hintergrunddienst. Die beiden Intervalle lassen sich
unabhängig einstellen. So kannst du beispielsweise täglich die Datenbank
sichern und ein Komplettbackup alle sieben Tage prüfen lassen. Sieh
nach dem ersten Lauf unter **Letztes geprüftes automatisches Backup** nach,
ob das aktuelle Ziel einen geprüften Stand enthält.

Bei nicht abgeschlossener Synchronisation kann eine lokale
Wiederherstellungskopie den erreichbaren Stand schützen. Es können
Änderungen anderer Geräte fehlen. Sie zählt deshalb weder als vollständige
Sicherung noch als erfolgreicher automatischer Lauf. Mehr aufbewahrte
Komplettbackup-Stände helfen, wenn ein Fehler erst später auffällt.
Das Aufbewahrungslimit betrifft Wiederherstellungspunkte. Identische
Dateien werden über mehrere Stände hinweg nicht mehrfach gespeichert.

Prüfe auch, ob Belege auf externe Ordner verweisen. Eine außerhalb des
Projekts liegende Originaldatei oder Rechnungskopie ist nicht automatisch
Teil des Komplettbackups und muss gegebenenfalls getrennt gesichert werden.
Ein Projektbackup ist zudem kein Ersatz für das Aufbewahren der
Originalbelege im jeweils erforderlichen Format.

<a id="wiederherstellung"></a>

## Wiederherstellung testen

Über **Projekte → Projekt aus Komplettbackup rekonstruieren** wählst du
zuerst das Sicherungsverzeichnis und den Stand. Die Prüfung zeigt an, ob
das Backup vollständig ist. Erst das anschließende Wiederherstellen
schreibt ein neues Projekt. Die separate Rücksicherung eines
Datenbankstands rekonstruiert dagegen keine fehlenden Belegdateien.

1. Wähle einen vorhandenen Stand aus und lass ihn vor der Wiederherstellung prüfen.
2. Stelle in einen separaten Ordner wieder her. Öffne dabei nicht versehentlich
   den ursprünglichen Projektordner.
3. Vergleiche einige Buchungen, Auswertungen und Belege mit dem gesicherten Stand.
   Prüfe, ob die Dateien wirklich geöffnet werden können.

Ein Komplettbackup muss sowohl die Projektdatenbank als auch die
Projektkennung aus demselben Stand enthalten. Beschädigte Stände werden
nicht zur Wiederherstellung angeboten. Nach einer Wiederherstellung öffnest
du ausstehende Assistenzvorschläge neu: Eine Freigabe aus der vorherigen
Datenbank gilt nicht für den wiederhergestellten Stand.

Nutze den Testordner nicht gleichzeitig als weiteres produktives Projekt.
Bei einem echten Ausfall vergleiche die letzte intakte Sicherung mit dem
verbliebenen Stand, bevor du einen produktiven Ordner ersetzt.

<a id="geraete"></a>

## Mit mehreren Rechnern arbeiten

Auf jedem Rechner wird FinanzDesk separat installiert. Programmupdates
und Projektsynchronisation sind unabhängige Vorgänge. Öffne auf einem
weiteren PC das vorgesehene gemeinsame Projekt und kontrolliere unter
**Synchronisation**, ob das richtige Gerät angezeigt wird und Konflikte
vorliegen. Halte die Programmstände der beteiligten Rechner kompatibel.
Teste die Wiederverbindung nach Änderungen ohne Internet zunächst mit
einem Wegwerfprojekt, bevor du dich im Alltag darauf verlässt.

Unter **Einstellungen → Dieses Gerät** zeigt FinanzDesk die eigene Version,
die für das Projekt erforderliche Mindestversion und den lokalen Zweitordner.
Die **Lokale Arbeitsdatenbank** zeigt den letzten Abgleich dieses Rechners
und offene Konflikte. Bei Konflikten zuerst **Synchronisation** öffnen und
prüfen, welcher Stand übernommen wurde. Ein neuerer Programmstand lässt sich
installieren, ohne den Projektordner zu ersetzen.

Unter **Widersprüchliche Änderungen** vergleichst du beide Fassungen
feldweise. Öffne bei Bedarf die zugehörige Buchung oder den Beleg, bevor
du eine Fassung auswählst. Die Konfliktlösung entscheidet darüber,
welcher Datenstand weiterverwendet wird. Sie ersetzt weder eine
Belegprüfung noch die Entscheidung über die steuerliche Zuordnung.

<a id="excel-ausgabe"></a>

## Excel-Ausgabe im Hintergrund

Die Arbeitsmappe ist eine Kopie zur Auswertung. FinanzDesk speichert in der
Projektdatenbank und aktualisiert Excel unabhängig davon im Hintergrund.
Der Status steht in den Projekteinstellungen unter **Excel-Datei**.
Änderungen in Excel fließen nicht zurück. Ist die Datei noch in Excel
geöffnet, bleibt der letzte Stand erhalten und FinanzDesk legt eine
`.pending.xlsx`-Datei an. Schließe Excel und wähle anschließend
**Excel jetzt aktualisieren**.

<a id="diagnose"></a>

## Technische Diagnose und Datenbankwechsel

**Integrität jetzt prüfen** kontrolliert die Datenbank, Verknüpfungen,
aufgeteilte Beträge und Belegpfade. Ein fehlender Belegpfad ist etwas
anderes als eine fehlerhafte Datenbank: Eine verschobene Datei lässt sich
gegebenenfalls neu zuordnen. **Zentrale Auswertungsschicht** vergleicht
abgeleitete Ansichten mit den Quelldaten. Beide Prüfungen bewerten nicht,
ob der Inhalt eines Belegs steuerlich richtig eingeordnet wurde.

Der **Migrationsverlauf** zeigt Änderungen an der Datenbankstruktur,
zeitlich getrennt von Änderungen an Buchungen. Wenn eine andere
Installation das Projektschema nicht öffnen kann, aktualisiere das
Programm auf diesem Rechner. Bei einem Fehler die vorhandenen Daten
und Sicherungen unangetastet lassen und den Prüfbericht prüfen.

<a id="projekt-loeschen"></a>

## Ein Projekt endgültig löschen

**Projekt endgültig löschen** entfernt den gewählten Projektordner und
seine Inhalte. Prüfe den Zielpfad und teste vor diesem Schritt eine
[unabhängige Komplettsicherung](#wiederherstellung). Ist der Ordner mit
anderen Geräten synchronisiert, kann die Löschung auch dort ankommen.
Möchtest du nur ein anderes Projekt verwenden, kehre zur Projektliste
zurück und öffne das andere Projekt.

## FinanzDesk deinstallieren

Deinstalliere die reguläre Installation über **Windows → Einstellungen →
Apps → Installierte Apps**. Die Programmdateien und ihre Windows-Einträge
werden entfernt. Wenn du zusätzlich die lokalen Einstellungen und Modelle
entfernst, bleiben Projektordner, lokale Projektkopien und Konfliktsicherungen
erhalten. Sichere und synchronisiere ausstehende Änderungen vor der
Deinstallation. Eine Testkopie im separaten Ordner entfernt keine
Windows-Einträge oder lokalen Einstellungen der regulären Installation.

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
