# Changelog

Hier stehen die veröffentlichten Änderungen und Funktionsstände von FinanzDesk.
Lokale Testversionen und Änderungen an der Dokumentation verändern den
signierten Updatekanal nicht.

## 0.68.1

- Die Kontexthilfe deckt zusätzliche Ansichten und steuerlich relevante
  Felder ab. Bedienung und steuerliche Einordnung sind getrennt verlinkt.
- Das Handbuch erläutert unter anderem Wiederherstellung, Dokumentenerkennung,
  Bankimport, Fremdwährungsabgleich, Rechnungskorrekturen und USt-Jahresabgleich.
- Ältere Handbuchlinks bleiben erhalten. Die folgende Übersicht dokumentiert
  die in diesem Update enthaltenen Entwicklungsstände seit 0.65.1.

## 0.68.0 (Entwicklungsstand)

- Neue und bestehende Buchungen teilen dieselbe Maske für Bereich, Nutzung,
  Aufteilung und Personenrollen. Der private Anteil wird abgeleitet.
- Fehlende, widersprüchliche und vorgeschlagene Angaben erscheinen direkt
  am Feld. Abschnittsstatus öffnen eine Liste der Gründe; eine manuelle
  Vormerkung bleibt davon getrennt.
- Der EZB-Vergleich verwendet das Zahlungsdatum, ohne den Buchungsbetrag zu
  ändern. Ein fester USt-Typ gibt seinen Satz vor.
- Der Dialog für ungespeicherte Änderungen bleibt auch bei schmalen Fenstern lesbar.
- Schema 29 ergänzt Prüfhinweise und manuelle Vormerkungen, ohne bestehende
  Buchungen umzuschreiben.

## 0.67.0 (Entwicklungsstand)

- Bankabweichungen liefern bei gemeinsamen Vorauszahlungen, Erstattungen und
  der Buchungsaufteilung Hinweise; sie ändern keine gespeicherte Zahlung.
- Erstattungen können ohne Bankimport mit ursprünglichen Ausgaben verbunden
  werden. Der Geldfluss zählt die Zahlung einmal.
- Mögliche Behörden- und Versicherungsfälle sowie Anlagegüter werden zur
  Prüfung vorgeschlagen, nicht automatisch fachlich zugeordnet.
- Die Rechnungsvorschau ist freiwillig; Pflichtangaben und E-Rechnungen
  werden weiterhin vor dem Versand geprüft. Excel wird im Hintergrund aktualisiert.
- Schema 28 ergänzt Erstattungszuordnungen. Alle Rechner mit gemeinsam
  bearbeiteten Projekten müssen für die weitere Bearbeitung aktualisiert sein.

## 0.66.0 (Entwicklungsstand)

- Einzeln erfasste Zahlungen bleiben mit ihren tatsächlichen Daten und Beträgen
  an der Buchung. EÜR, Steuerübertragung und Geldfluss brauchen keinen
  Bankimport; der Bankabgleich bleibt eine optionale Erfassungs- und Prüfhilfe.
- Bezahlte oder teilbezahlte betriebliche und steuerlich relevante Buchungen
  brauchen ein Zahlungsdatum. Unbezahlte Belege bekommen kein Ersatzdatum.
- Das additive Schema 27 übernimmt bisherige Zahlungsdetails in die Buchung,
  ohne Originalbeträge oder Bestätigungen neu zu schreiben.

## 0.65.2 (Entwicklungsstand)

- Ein gemeinsamer Ladebalken zeigt Wartezeiten bei Navigation, Formularen
  und Serveraktionen an. Projektöffnung, Rechnungsspeicherung und
  Rechnungsvorschau benennen den laufenden Vorgang. Kurze lokale Aktionen
  blitzen nicht auf; die Vorschau meldet sich erst nach Laden des PDFs fertig.

## 0.65.1

Dieses Update enthält auch die zuvor nur lokal geprüften Änderungen aus
0.64.0 und 0.65.0. Projekte werden vor dem Wechsel auf Schema 26 geprüft und
gesichert. Aktualisiere alle Rechner, die dasselbe Projekt bearbeiten.

- **Rechnungen:** Eingabemaske, PDF und E-Rechnung berechnen Positions- und
  Gesamtbeträge einheitlich. Stornos berücksichtigen auch Nachlässe korrekt;
  ausgestellte Rechnungen behalten ihre Beträge. Die Vorschau zeigt das
  tatsächliche Fälligkeitsdatum. Unstimmige Leistungszeiträume werden gemeldet.
  Eine belegte vollständige EUR-Rückzahlung kann einem Storno zugeordnet
  werden; ursprünglicher Zahlungseingang und geprüfte Vorjahresperiode bleiben erhalten.
- **E-Rechnungen:** Neues KoSIT-Regelpaket und sichere erneute Validierung.
  ZUGFeRD enthält eingebettete Schriften und das RGB-Farbprofil; beigefügte
  PDFs bleiben als Originaldateien im Anhang. Bei schon eingerichteter
  E-Rechnungsprüfung das Regelpaket in den Einstellungen aktualisieren.
- **Steuerblick und Steuerübertragung:** Bestätigte Plattformerlöse und
  -gebühren werden zum maßgeblichen Datum berücksichtigt, ohne die Bankauszahlung
  ein zweites Mal anzusetzen. Gutschrift, Valuta und gesetzlich abweichende
  Steuerperiode bleiben getrennt. Geänderte Anlagenpositionen verlieren weder
  ihre ursprüngliche Übertragungsreferenz noch die gewählte Behandlung.
- **Bankabgleich:** Gleich hohe Kartenumsätze mit unterschiedlichen Referenzen
  bleiben getrennt. Ungültige Wertstellungen und mehrdeutige Spalten werden
  erkannt; Importmeldungen sind auf Deutsch. Eine während der lokalen
  Beleganalyse ausgetauschte Datei wird nicht mit den alten Vorschlägen versehen.
- **Sicherung und Synchronisation:** Unvollständige Backups werden erkannt.
  Verknüpfungen zu bestehenden Datensätzen bleiben nach einer Wiederherstellung
  erhalten. Alte Assistenzfreigaben gelten danach nicht mehr. Die
  Deinstallation schützt lokale Projektkopien und Konfliktsicherungen.
- **Oberfläche:** Aufteilung und Filter passen sich schmalen Fenstern besser an.
  Das Journal verbessert die Bedienung mit Tastatur und Screenreader.
  Tooltips und Handbuch erklären die geänderten Abläufe.

## 0.65.0 (erstmals im Update 0.65.1 enthalten)

- **Ausgangsrechnungen über den Jahreswechsel:** Die USt-Periode für reguläre
  inländische EUR-Umsätze und das EÜR-Jahr werden getrennt angezeigt. Bei Soll
  zählt die ausgeführte Leistung, bei bestätigter Istversteuerung der Zufluss.
  Anzahlungen werden vom späteren USt-Restbetrag abgegrenzt.
- Leistungsangaben, die Besteuerungsart nach Kalenderjahr sowie bereits extern
  erklärte Positionen können mit Nachweis geprüft werden. Abweichungen werden
  vor der Übernahme sichtbar; die Originalbuchungen bleiben unverändert.
- Bei Überweisungen gilt für die steuerliche Einnahmenzuordnung die tatsächliche
  Gutschrift statt einer abweichenden Valuta. Die Zehntagesregel bleibt ein
  ausdrücklich belegter Sonderfall.
- **Rechnungen:** Die PDF-Vorschau enthält die benötigten Schriftdateien auch
  in der Windows-Installation. Leistungsdatum oder -zeitraum stehen direkt
  vor den zusätzlichen Details in „Art der Leistung“.
- **Kompatibilität:** Erstmals gespeicherte Steuerzeitpunkt-Angaben brauchen
  Projektschema 25. Für dasselbe Projekt alle Bearbeitungsgeräte aktualisieren.

## 0.64.0 (erstmals im Update 0.65.1 enthalten)

- **Übersicht:** Geldfluss, Ausgaben nach verknüpften Erstattungen und
  vorläufiges Betriebsergebnis werden getrennt angezeigt. Der Privathaushalt
  zählt nicht zum Betriebsergebnis.
- Erstattungen erscheinen separat in Kacheln und Zahlungsdiagrammen. Die
  Zahlungsübersicht kennzeichnet widersprüchliche Zuordnungen oder Lücken
  bei den Zahlungsnachweisen. Die steuerliche Behandlung bleibt getrennt.
- Geteilte Originalvorgänge werden im Arbeitsvorrat und der Buchungsansicht
  der Übersicht nicht mehrfach gezählt. Kalenderwochen folgen der ISO-Woche;
  Diagramme unterscheiden Zahlungsdatum und Belegdatum.

## 0.63.0

- **Schnellaufteilung für Ausgaben:** Beteiligte Betriebe auswählen und den
  betrieblichen Anteil der gesamten Ausgabe eingeben. Die Vorschau zeigt
  die gleichen Betriebsanteile und den privaten Rest. Bestehende
  Detailaufteilungen und die einmalige Bankzuordnung bleiben erhalten.
- **Aufteilung im Buchungsjournal:** Die Bereichszelle zeigt die einzelnen
  Prozentsätze. Über ihr Kontextmenü kann man die Aufteilung ohne Bearbeitung
  der Originaldaten ändern. Derselbe Block ist Teil der Buchungsmaske.
- **Filter für geteilte Buchungen:** Zusätzlich zu „Geteilt – alle“ lassen
  sich genau die tatsächlich verwendeten Bereichskombinationen auswählen.
- Das Drei-Punkte-Menü im Bankabgleich bleibt auch am Tabellenende sichtbar.
- Aktuelle bestätigte Vorsteuerentscheidungen verbessern den EÜR-Vorschlag
  bei vollständig in einem Jahr bezahlten laufenden EUR-Ausgaben mit
  inländischer Beleg-USt. Bereits bestätigte EÜR-Werte bleiben unverändert.
- Handbuch und Tooltips erklären Eingabe, Kostenzurechnung und Vorsteuer.

## 0.62.1

- **Buchungsjournal:** Aufgeteilte Originalbuchungen stehen einmal in der
  normalen Tabelle. Sie werden bei Filtern, Sortierung, Seiten und offenen
  Hinweisen mitgezählt. Unter „Buchhaltungsbereich“ zeigt „Geteilt“ sie gezielt an.
  Die Einzelanteile bleiben im Reiter „Interne
  Verteilung“; Buchungsdaten und Bankzuordnungen ändern sich nicht.
- Der Filter „Prüfhinweise“ heißt jetzt „Offene Hinweise“. Der Prüfstatus
  bleibt ein eigener Filter.

## 0.62.0

Funktionsstand der Journal-Überarbeitung. Erstmals unter 0.61.4 ausgeliefert;
regulärer Updatekanal für 0.62 ist 0.62.1.

- **Buchungsjournal:** Neun Standardspalten, Öffnen-Symbol ganz links,
  synchronisierte horizontale Scrollleisten und sichtbare aktive Filter.
  Die Zeilenzahl je Seite lässt sich von 1 bis 500 einstellen.
- Prüfhinweise markieren Zelle, Zeile und Spalte. Eine hellere Spalte
  signalisiert Prüfhinweise nur auf anderen Seiten; die Seitenzahlen stehen
  im Tooltip des Spaltenkopfs. Betroffene Spalten
  werden eingeblendet. „Nur gelbe Buchungen“ filtert vor der Seiteneinteilung.
- Belegspalten zeigen alle verknüpften Dateien einschließlich einer
  Möglichkeit, weitere Dateien hinzuzufügen.
- Die Sammelbearbeitung bietet mehr Felder, schützt bestehende Bankdaten
  und ausgestellte Rechnungen und übernimmt Änderungen nur gemeinsam.
  Betriebliche und private Anteile werden ohne Vorschläge selbst festgelegt.
- Ergänzte Tooltips und Handbuchabschnitte. Das Logo bleibt auch im
  Hellmodus in der dunklen Seitenleiste gut erkennbar. Kein neues Datenbankschema.

## 0.61.4

- Die Journal-Überarbeitung wurde zuerst unter dieser Nummer ausgeliefert.
  Das alte Installationspaket wurde entfernt; seine Änderungen sind unter
  0.62.0 dokumentiert und in 0.62.1 enthalten.

## 0.61.3

- Buchungsjournal, Dateieingang, Bankabgleich, Rechnungen, offene Prüfungen,
  Steuerübertragung und weitere Bereiche haben zusätzliche Kontexthilfen
  und konkrete Handbuchbeispiele. Bedienung und steuerliche Einordnung
  sind dort, wo beides relevant ist, getrennt verlinkt.
- Überschriften, Formularfelder und Aktionsleisten bleiben auch bei
  schmalen Fenstern oder langen Texten lesbar. Das Rechnungsblatt kann
  separat horizontal gescrollt werden; Speichern und Vorschau bleiben
  erreichbar.
- Die Jahrespakete in der Steueraufbereitung zeigen Status, Erläuterung
  und Quelle übersichtlicher. Kein neues Datenbankschema.

## 0.61.2

- **Sicherungen:** Datenbank-Schnellsicherung und automatische Komplettbackups
  haben getrennte Intervalle. Bei bestehenden Projekten bleibt der bisherige
  Abstand zunächst für beide erhalten.
- Die deutschsprachige Anzeige unterscheidet die Speicherorte: Manuelle
  Komplettbackups landen im Projekt und zusätzlich im eingerichteten
  Zweitordner, automatische ausschließlich im Zweitordner.
- Mehr Kontexthilfe und ausführlichere Handbuchkapitel zu den Einstellungen,
  unter anderem zu Sicherungen, Updates, Dokumentenerkennung,
  E-Rechnungsprüfung und Synchronisation.
- Kein neues Datenbankschema.

## 0.61.1

- Reine Rechnungsentwürfe lassen sich aus der Detailansicht oder beim
  Bearbeiten löschen. FinanzDesk fragt vorher nach. Quelldateien und
  bereits für den Versand vorbereitete oder gebuchte Rechnungen bleiben
  unverändert.
- Tooltips verlinken direkt in die Handbuchordner **Bedienung** und
  **Steuerliche Einordnung**. Die bisherigen Links bleiben erreichbar.
- Kein neues Datenbankschema.

## 0.61.0

- Das Handbuch hat zwei miteinander verlinkte Teile: **FinanzDesk
  bedienen** und **Steuerliche Einordnung**. Die Hilfe am Feld bietet
  getrennte Links zur Anleitung und zur fachlichen Entscheidung.
- Steuerübertragung 2026: Offene Punkte führen direkt zur Korrekturstelle;
  weitere Zielfelder haben amtliche Fundstellen. Die Eingabe in ELSTER
  oder WISO bleibt manuell. Die Regeln für 2025 bleiben unverändert.
- Geprüfte gemeinsame Einkommensteuer-Vorauszahlungen fließen einmalig
  in den Steuerblick ein. Der Solidaritätszuschlag bleibt getrennt.
- Beleg-USt und geprüfte abziehbare Vorsteuer sind getrennt. Das Journal
  zeigt auch eine bestätigte Entscheidung von 0,00 € nachvollziehbar an.
  Vorhandene Prüfnotizen stehen als allgemeine Buchungsnotizen bereit.
- Mit ausdrücklicher Freigabe kann die Assistenz Änderungen und einen
  PDF- oder JPEG-Nachweis für bis zu 25 bestehende Buchungen gleichzeitig
  vorschlagen. Vor dem Speichern zeigt FinanzDesk alle Änderungen.
- Das Schließen des Fensters warnt bei ungespeicherten Eingaben.
- Seit 0.54.2 neu: Datenbankschema 24. Beim Öffnen eines älteren
  Projekts wird es nach einer Sicherung aktualisiert. Vor der weiteren
  gemeinsamen Nutzung die anderen Rechner ebenfalls aktualisieren.

## 0.54.2

- Tooltips bleiben beim Wechsel mit der Maus zur Erklärung geöffnet.
  Links sind anklickbar und mit Tab erreichbar; sie können direkt im
  Text zu unterschiedlichen Handbuchabschnitten führen.
- Das Handbuch erklärt typische Buchungs- und Steuerfälle mit Beispielen,
  Nachweisen und amtlichen Quellen. Eigene Kapitel behandeln Umsatzsteuer
  und steuerlich relevante private Zahlungen.
- Kein neues Datenbankschema. Die Steuerübertragung bleibt manuell.

## [0.54.1] — 29.11.2026

- Die Prüfliste vergleicht gespeicherte Buchungsdaten mit verknüpften
  Belegen und bestätigten Bankzahlungen. Sie überschreibt keine Werte.
- Die Assistenz-Schnittstelle kann nach neuer ausdrücklicher Freigabe
  Buchungsansichten lesen und ausgewählte Entwurfsfelder ausfüllen.
  Speichern bleibt manuell; bisherige Freigaben werden nicht erweitert.
- Für die Steuerübertragung 2026 gibt es zusätzliche Hinweise zu
  freiberuflichem Gewinn, besonderen Umsatzsteuerfällen und zum Abgleich
  dokumentierter Einbehalte bei Kapitalanlagen.
- Kein neues Datenbankschema.

## 0.53.0 — 29.11.2026

- Die Prüfliste zeigt offene Jahresnachweise und Plattformabrechnungen an.
  Beim Zurückkehren bleiben Jahr, Suche und Filter erhalten.
- Die Steuerübertragung für 2026 trennt übernahmebereite Beträge,
  Vergleichswerte, offene Prüfungen und Angaben ohne bestätigtes Zielfeld.
  Für ausgewählte Einkommensteuerfelder sind amtliche Fundstellen hinterlegt.
- Die Assistenz-Schnittstelle erklärt genauer, für welches Windows-Konto
  die Freigabe gilt und wie ein verbundener Cloud-Dienst Daten verarbeiten kann.
- Kein neues Datenbankschema. Die Steuerübertragung bleibt manuell.

## 0.52.2

- Offene Prüfungen sind durchsuchbar. Nicht erreichbare Belegdateien erscheinen
  in der Prüfliste. Die Sammelprüfung überspringt zurückgestellte Fälle und
  Buchungen mit nicht erreichbaren verknüpften Dateien.
- Das Buchlogo wurde für Hell- und Dunkelmodus neu als Vektorgrafik gezeichnet.
- Kein neues Datenbankschema.

## 0.52.1

- FinanzDesk sucht beim Start standardmäßig im Hintergrund nach Updates.
  Download und Installation müssen bestätigt werden.
- Der Updatehinweis aktualisiert sich, ohne offene Eingaben neu zu laden.
  Ein geprüftes, unverändertes Updatepaket bleibt nach einem Neustart verfügbar.
- Projektdateien, Datenbankschema und lokale KI-Modelle bleiben unverändert.

[0.54.1]: https://github.com/ElKaWehDE/FinanzDesk-Updates/releases/tag/v0.54.1
