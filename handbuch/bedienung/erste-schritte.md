# Bedienung · Erste Schritte

Für die laufende Arbeit ist es sinnvoll, die Programmdateien und den
Projektordner auseinanderzuhalten. Die reguläre Installation kümmert sich
um die Programmdateien. Belege, Buchungen und Projektbackups bleiben
eigenständige Daten.

<a id="updates"></a>

## Installieren und aktuell halten

1. Lade aus der [aktuellen Veröffentlichung](https://github.com/ElKaWehDE/FinanzDesk-Updates/releases/latest)
   die Datei `FinanzDesk-Setup-<Version>.exe` herunter. Die JSON- und Signaturdateien
   benötigt nur die Updatefunktion im Programm.
2. Starte das Setup und wähle einen lokalen Programmordner. Der Vorschlag im
   eigenen Windows-Benutzerkonto benötigt normalerweise keine Administratorrechte.
3. Öffne FinanzDesk über die installierte Anwendung. Unter **Einstellungen →
   Updates** siehst du die installierte und ggf. die angebotene Version.

Standardmäßig sucht FinanzDesk beim Start nach Updates. Download und Installation
bestätigst du selbst. Bei einer normalen Installation soll die erweiterte lokale
Updatequelle leer bleiben. Ein alter lokaler Ordner kann sonst den offiziellen
Kanal übersteuern. Wenn eine Aktualisierung fehlschlägt, schließe alle
FinanzDesk-Fenster und starte das aktuelle offizielle Setup im ursprünglichen
Installationsordner. Lösche weder das Projekt noch seinen Sicherungsordner.

Die Startprüfung ist nur eine Suche. Du kannst sie unter **Einstellungen →
Updates → Signierte Updatequelle und erweiterte Einstellungen** abschalten;
**Jetzt nach Updates suchen** bleibt verfügbar. Falls die eingebaute Suche
unerwartet eine ältere Version meldet, prüfe zuerst, ob ein lokaler Pfad
oder eine alternative Adresse als Updatequelle eingetragen ist. Entferne
eine absichtliche administrierte Vorgabe nur in Absprache mit der zuständigen
Person.

<a id="projektstruktur"></a>

## Projekt, Personen und Buchhaltungsbereiche

Unter **Projekte** legst du ein Projekt im gewünschten Projektordner an oder
öffnest einen bestehenden Ordner. Projektordner und Installationsordner
sind unabhängig voneinander. Der Einrichtungsassistent führt durch drei Schritte:

1. **Personen:** Erfasse, wer zum Projekt gehört. Optionale sensible Stammdaten
   kannst du ergänzen, wenn du sie wirklich benötigst.
2. **Bereiche:** Lege je unabhängiger Tätigkeit einen eigenen Buchhaltungsbereich
   an. Für gemeinsame private Ausgaben kann es einen Haushaltsbereich geben.
3. **Prüfen:** Kontrolliere die Struktur und lege sie bewusst an. Ein gespeicherter
   Entwurf ist noch keine angelegte Projektstruktur.

Nach **Öffnen** erscheint bei einer längeren Wartezeit oben ein grüner
Ladebalken mit dem Text **Projekt wird geöffnet …**. Er bleibt sichtbar,
solange FinanzDesk auf die Ansicht wartet. Er zeigt keinen Prozentwert für
das Öffnen oder die Synchronisation an. Wenn die Aktion noch läuft, brauchst
du **Öffnen** nicht erneut zu drücken. Sehr kurze Aktionen lassen den Balken
nicht aufblitzen. Die gleiche Rückmeldung gibt es bei anderen Aktionen mit
Wartezeit, etwa beim Erstellen einer Rechnungsvorschau.

Beispiel: Zwei Personen mit getrennten freiberuflichen Tätigkeiten können beide
Tätigkeiten und den Privathaushalt in einem Projekt führen. Ein gemeinsames
Zahlungskonto macht daraus nicht automatisch einen gemeinsamen Betrieb.

Die Person, für die ein Beleg ausgestellt ist, und der Bereich, dem die
Buchung zugeordnet wird, sind zwei unterschiedliche Angaben. Mehr dazu in
[Buchungen und Belege](buchungen-und-belege.md#partner-und-rollen).

<a id="geldfluss-in-der-uebersicht"></a>

## Geldfluss in der Übersicht

Jahr und Buchhaltungsbereich begrenzen die Geldfluss-Kacheln und die
Zahlungsdiagramme. Der **Geldfluss** zeigt erfasste Zu- und Abflüsse in EUR
nach Zahlungsdatum. Offene Rechnungen, bloße Erwartungen und der tatsächliche
Kontostand sind etwas anderes. In eigenen Diagrammen kannst du stattdessen
alle Buchungen nach **Belegdatum** auswählen.

**Erstattungen** stehen getrennt von übrigen Eingängen. Beispiel: Ein Einkauf
kostet 100 €, der Händler zahlt 20 € zurück. Nach bestätigter Zuordnung zur
ursprünglichen Ausgabe zeigt die Übersicht 100 € Ausgaben, 20 € Erstattung
und 80 € Ausgaben nach zugeordneten Erstattungen. Ohne diese Verbindung
erscheint die erkannte Erstattung separat; die Ausgaben werden nicht auf
Verdacht gekürzt. In einem späteren Jahr zählt die Gutschrift im Jahr des
Zuflusses und berechnet das frühere Jahr nicht rückwirkend neu. Eine **unbare
Gutschrift** ist kein Zahlungseingang.

Das **vorläufige Betriebsergebnis** ist vom Geldfluss getrennt und enthält
keinen Privathaushalt. Es ersetzt weder die EÜR-Prüfung noch den Steuerblick.
Der Steuerblick, der Bankstatus und einige Aufgaben gelten ausdrücklich
projektweit. Buchungen und Steuerwerte werden durch die Übersicht nicht
geändert.

**Weiterlesen:** [Erstattung im Bankabgleich zuordnen](bankabgleich.md#zuordnen) ·
[Steuerliche Einordnung von Erstattungen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#zuordnen).

### Speicherort und Excel-Ausgabe

Unter **Einstellungen → Projektordner** siehst du den tatsächlich geöffneten
Ordner, unter **Projekte** änderst du die Struktur. Ein freigegebener
Projektordner kann Finanz-, Adress- und Steuerdaten enthalten. Verwende
keinen öffentlichen Freigabelink und gib nur den benötigten Personen Zugriff.

**Einstellungen → Excel-Datei** zeigt die verknüpfte Datei. Die automatische
Aktualisierung schreibt aus dem Projekt nach Excel. Eine Änderung in Excel
ändert weder Buchungen noch Prüfstatus in FinanzDesk. Wenn du eigene
Berechnungen außerhalb von FinanzDesk behalten willst, arbeite mit einer
separaten Kopie der Excel-Datei.

<a id="einstellungen"></a>

## Welche Einstellungen gelten wo?

| Bereich | Was hier gespeichert wird |
| --- | --- |
| Darstellung, Assistenz, Updates, E-Mail und Dokumentenerkennung | Einstellungen dieses Windows-Kontos. Auf einem zweiten PC separat prüfen. |
| Offizielle E-Rechnungsprüfung | Status der auf diesem Rechner installierten Prüfwerkzeuge und Regelpakete. |
| Projektstruktur und Arbeitsverzeichnis | Personen, Bereiche und Speicherort des geöffneten Projekts. Das Verschieben oder Löschen eines Ordners ist keine bloße Änderung der Ansicht. |
| Dieses Gerät, Lokale Arbeitsdatenbank, Integrität und Migrationen | Stand dieses Geräts, Synchronisation und technische Prüfungen. Die Prüfung kontrolliert keine Steuerwerte. |
| Excel-Datei und Sicherungen | Excel ist eine Ausgabe. Eine echte Wiederherstellung benötigt eine geeignete Sicherung; die unabhängige Sicherung muss auf dem jeweiligen PC eingerichtet sein. |

[Darstellung und Assistenz](assistenz-und-darstellung.md#darstellung) · [Lokale Dokumentenerkennung](assistenz-und-darstellung.md#dokumentenerkennung) · [E-Mail](rechnungen.md#versand-und-archiv) · [E-Rechnungsprüfung](rechnungen.md#e-rechnungspruefung) · [Datenbank und Geräte](sicherung-und-synchronisation.md#geraete) · [Backups](sicherung-und-synchronisation.md#komplettbackup)

<a id="steuerkennzeichen"></a>

## Steuerkennzeichen in den Stammdaten eintragen

Übernimm die persönliche IdNr. bei der jeweiligen Person. Prüfe für Steuernummer und USt-IdNr. die Angaben des zuständigen Betriebs bzw. Steuerfalls. Kopiere keine Nummer in ein anderes Feld, um eine Lücke zu schließen. Optionale Angaben können bis zur Klärung leer bleiben; verwende keine Steuerkennzeichen in Dateinamen.

**Steuerliche Einordnung:** [Welche Nummer bezeichnet wen?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#steuerkennzeichen).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
