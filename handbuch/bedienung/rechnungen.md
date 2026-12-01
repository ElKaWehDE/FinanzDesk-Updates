# Bedienung · Ausgangsrechnungen

Ein Entwurf, eine ausgestellte Rechnung und ein Zahlungseingang sind in FinanzDesk drei verschiedene Schritte.

<a id="entwurf"></a>

## Eine Rechnung vorbereiten

1. Öffne **Rechnungen → Neue Rechnung erstellen** und wähle den ausstellenden Bereich. Übernimm Empfänger, Anschrift und vereinbarte Leistung aus dem Auftrag.
2. Ergänze Positionen, Währung, Rechnungsdatum, Leistungszeitpunkt und Zahlungsziel. Setze den USt-Fall erst fest, wenn er geklärt ist.
3. Kontrolliere Rechnungsnummer, Anschriften, Summen und Hinweise. Du kannst dazu die Vorschau öffnen; sie ist freiwillig und versendet nichts. FinanzDesk prüft die Pflichtangaben und bei einer E-Rechnung auch die strukturierte Versanddatei, selbst wenn du die Vorschau nicht öffnest. Die Zahlung erfasst du erst beim tatsächlichen Eingang, mit oder ohne Bankabgleich.

<a id="vorschau"></a>

### Vorschau und Versanddatei unterscheiden

Öffne die Vorschau aus dem Entwurf oder der Rechnungsansicht. Sie ist
freiwillig. Platzhalter in der Vorschau sind keine versandfähigen
Rechnungsangaben. Vergleiche Leistungsangaben, alle Seiten und Anlagen.
**Weiter bearbeiten** führt zurück in den Entwurf; eine Ausgabe erfolgt
erst über den entsprechenden Versand- oder Bereitstellungsschritt.

Wenn das Speichern oder die Vorschau länger dauert, benennt FinanzDesk den
laufenden Vorgang. Der grüne Ladebalken für die Vorschau bleibt über den
Seitenwechsel hinaus sichtbar, bis der eingebettete PDF-Bereich geladen ist.
Wurde ein Speichervorgang unterbrochen, prüfe zuerst, ob der Entwurf bereits
gespeichert wurde, statt ihn sofort erneut anzulegen.

Das Feld **Fällig am** enthält das konkrete Zahlungsziel. Beim Anlegen
schlägt FinanzDesk ein Datum anhand des Rechnungsdatums und des
Zahlungsziels der Vorlage vor. Legst du selbst ein Datum fest, bleibt es
beim Ändern des Rechnungsdatums erhalten. Der Standard-Zahlungshinweis
nennt keine feste Frist. Eigene Zahlungstexte bleiben erhalten; bei
übernommenen oder selbst formulierten Fristen prüfst du, ob Text und
Fälligkeitsdatum übereinstimmen.

Ab Version 0.61.1 kannst du einen reinen Entwurf in der Detailansicht oder beim Bearbeiten über **Entwurf löschen …** entfernen. FinanzDesk fragt vorher nach. Positionen und Anlagenverknüpfungen gehören zum Entwurf; die Quelldateien der Anlagen bleiben erhalten. Sobald eine Versanddatei vorbereitet oder eine Buchung verknüpft wurde, steht das Löschen nicht zur Verfügung.

Eine **Rechnungsvorlage** ist ein Ausgangspunkt für den aktuellen Entwurf,
keine weitere Rechnung. Überprüfe nach dem Laden besonders Empfänger,
Datum, Leistungszeitraum und Beträge. Wenn du eine bestehende Vorlage
überschreibst, gilt die Änderung für die künftige Verwendung der Vorlage,
nicht für zuvor ausgestellte Rechnungen.

<a id="rechnungsbetraege"></a>

### Positionsbeträge und Umsatzsteuer kontrollieren

FinanzDesk rundet bei neuen oder erneut gespeicherten Entwürfen erst den
Nettobetrag jeder Position auf zwei Nachkommastellen. Die Summe dieser
angezeigten Positionen ist das Rechnungsnetto. Darauf berechnet FinanzDesk
die Umsatzsteuer mit dem gewählten Satz. Netto und gerundete Umsatzsteuer
ergeben den Gesamtbetrag. Beispiel: Zwei Positionen zu je 0,50 Einheiten
à 0,05 € ergeben je 0,03 €, zusammen 0,06 € netto und bei 19 % insgesamt
0,07 €. Eingabemaske, PDF und strukturierte Rechnung verwenden dieselben
Beträge. Alte ausgestellte Rechnungen behalten ihre Originalbeträge.

Wähle den zur Leistung passenden USt-Fall. Bei „Deutschland 19 %“ und
„Deutschland 7 %“ muss der Satz zur Auswahl passen. Unterschiedliche
Steuersätze innerhalb einer Rechnung sind in dieser Maske nicht vorgesehen.
Bei einer Stornorechnung kehrt FinanzDesk die Beträge der Originalrechnung
einschließlich etwaiger Nachlässe um. Bei Leistungszeiträumen darf das
Enddatum nicht vor dem Beginn liegen. Ein einzelnes Datum genügt für eine
einmalige Leistung.

<a id="e-rechnungspruefung"></a>

### Strukturierte Rechnungen lokal prüfen

Unter **Einstellungen → Offizielle E-Rechnungsprüfung** installierst du
die Prüfprogramme und Regelpakete. FinanzDesk nutzt den KoSIT-Validator
für XRechnung und das Factur-X-Schematron für ZUGFeRD. Die Installation
lädt Werkzeuge; deine Rechnung bleibt für die Prüfung auf dem Rechner.
Wenn nach einem Programmupdate **Regelpakete aktualisieren** angezeigt
wird, installiere dort das aktualisierte Regelpaket. Alte Rechnungen und
ihre archivierten Dateien werden dadurch nicht neu ausgestellt.
Ohne bestandene Vollprüfung wird eine strukturierte Rechnung nicht zum
Versand freigegeben. Prüfe bei einem Fehler zuerst, ob das benötigte Paket
einsatzbereit ist, und dann die Meldungen zu den betroffenen Feldern.
Ein positives Prüfergebnis bestätigt das Format, nicht die Richtigkeit
der Leistung, der Anschrift oder des USt-Falls. Siehe auch die
[steuerlichen Rechnungsanforderungen](../steuerliche-einordnung/umsatzsteuer.md#rechnungsanforderungen).

**Steuerliche Einordnung:** [Rechnungsaussteller und Steuerangaben bestimmen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#entwurf).

<a id="versand-und-archiv"></a>

## Dateiformat, Kopie und Korrektur

Unter **Rechnungsanlagen** kannst du PDFs oder Bilder hinzufügen. Im
gewöhnlichen Rechnungs-PDF folgen sie als zusätzliche Seiten. In der
ZUGFeRD-Datei bleiben beigefügte PDFs als Originaldateien im Anhang
statt als kopierte Seiten; im PDF-Programm findest du sie im Anhangsbereich.
Bildanlagen werden weiterhin als Folgeseiten dargestellt. Kontrolliere
vor dem Versand, ob alle sichtbaren Seiten und beigefügten Dateien wirklich
mitgeschickt werden sollen. Eine entfernte Anlagenverknüpfung löscht
die Quelldatei nicht.

Wähle das vereinbarte und zulässige Format: gewöhnliche PDF, ZUGFeRD (PDF mit eingebetteten strukturierten Daten) oder XRechnung (strukturierte Rechnung). Nutze die Validierung für strukturierte Rechnungen und kontrolliere den Inhalt vor dem Versand. Eine separate Rechnungskopie ersetzt weder das Projektoriginal noch das [Projektbackup](sicherung-und-synchronisation.md#komplettbackup).

Unter **Einstellungen → Lokale E-Mail-Einstellung** kannst du für
Rechnungsentwürfe eine Absenderadresse auswählen. Das Konto muss im
E-Mail-Programm bereits eingerichtet sein. Bei einem leeren Feld
verwendet das Mailprogramm sein Standardkonto. Kontrolliere Absender,
Empfänger und Anhang im Entwurf. Allein das Speichern der Einstellung
versendet keine Nachricht, und das Absenderkonto ändert nicht die
Ausstellerangaben auf der Rechnung.

<a id="rechnung-nach-ausgabe"></a>

### Ausgestellte Rechnung korrigieren oder stornieren

Ist eine ausgestellte Rechnung zu korrigieren, verwende den Korrektur- oder Stornoablauf mit Bezug zum Original. Beispiel: Zu ursprünglich 300 € kommen 50 € hinzu. Bewahre die zusammengehörigen Dokumente auf und ordne die weitere Zahlung über 50 € zu, sobald sie belegt ist. Erfasse nicht zusätzlich einen zweiten vollständigen Erlös über 350 €. Eine Dokumentkorrektur ist noch keine Rückzahlung. Prüfe die tatsächliche Bewegung, die Gewinnermittlung und die [gegebenenfalls erforderliche USt-Berichtigung](../steuerliche-einordnung/umsatzsteuer.md#berichtigung) getrennt.

<a id="bankrueckzahlung"></a>

### Eine vollständig bezahlte EUR-Rechnung stornieren

Für eine reguläre inländische EUR-Rechnung, deren ursprünglicher Zahlungseingang
als einzelner voller Bankumsatz belegt ist, kannst du eine Stornorechnung
erstellen. Die ursprüngliche Buchung und ihr Bankeingang bleiben erhalten.
Das Stornodokument allein ist kein Geldabfluss.

Sobald das Geld vollständig über dasselbe Bankkonto zurückgezahlt wurde,
öffne die Stornobuchung im Journal und wähle **Bankrückzahlung zum Storno
zuordnen**. Wähle die tatsächlich abgeflossene Zahlung, nicht einen anderen
gleich hohen Umsatz. FinanzDesk übernimmt den negativen Belegbetrag
einmal in der EÜR zur Prüfung. Erstelle dafür keine zweite Ausgabebuchung.
Teilrückzahlungen, Sonderfälle und Verrechnungen mit einer Ersatzrechnung
sind nicht Teil dieses Zuordnungswegs. Die USt-Berichtigung bleibt separat
zu prüfen.

**Steuerliche Einordnung:** [Bezahlte Rechnung: Rückzahlung und Steuerkorrektur](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#bankrueckzahlung).

**Steuerliche Einordnung:** [E-Rechnung, Original und Berichtigung unterscheiden](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#versand-und-archiv).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
