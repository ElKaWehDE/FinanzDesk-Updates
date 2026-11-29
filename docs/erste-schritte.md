# Erste Schritte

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

Beispiel: Zwei Personen mit getrennten freiberuflichen Tätigkeiten können beide
Tätigkeiten und den Privathaushalt in einem Projekt führen. Ein gemeinsames
Zahlungskonto macht daraus nicht automatisch einen gemeinsamen Betrieb.

Die Person, für die ein Beleg ausgestellt ist, und der Bereich, dem die
Buchung zugeordnet wird, sind zwei unterschiedliche Angaben. Mehr dazu in
[Buchungen und Belege](buchungen-und-belege.md#partner-und-rollen).

<a id="steuerkennzeichen"></a>

## Persönliche IdNr., Steuernummer und USt-IdNr.

- Die **persönliche IdNr.** hat elf Ziffern, bleibt dauerhaft gültig und
  gehört zur jeweiligen Person; gegebenenfalls auch zur zugeordneten
  Person eines Kindes.
- Die **Steuernummer** kommt vom zuständigen Finanzamt. Verwende den
  zutreffenden Bescheid bzw. den zuständigen Steuerfall. Sie ist nicht
  mit der IdNr. gleichzusetzen.
- Die **USt-IdNr.** dient insbesondere zur Identifizierung von Unternehmen
  bei EU-Umsätzen. Sie ist weder ein Beleg für den Kleinunternehmerstatus
  noch allein eine Aussage zum Leistungsort.

Trage nur belegte Nummern in die dafür vorgesehenen Felder ein. Verwende
keine Steuerkennzeichen in Projekt- oder Dateinamen. Eine fehlende Nummer
kann man für die Vorbereitung offenlassen; vor Rechnung oder Abgabe die
jeweils benötigten Angaben prüfen.

Grundlagen: [BZSt zur IdNr.](https://bzst.de/DE/Privatpersonen/SteuerlicheIdentifikationsnummer/steuerlicheidentifikationsnummer.html),
[§ 27a UStG](https://www.gesetze-im-internet.de/ustg_1980/__27a.html).

[Zum Handbuch](user-guide.md) · [Zum Changelog](../CHANGELOG.md)
