# Bedienung · Ausgangsrechnungen

Ein Entwurf, eine ausgestellte Rechnung und ein Zahlungseingang sind in FinanzDesk drei verschiedene Schritte.

<a id="entwurf"></a>

## Eine Rechnung vorbereiten

1. Öffne **Rechnungen → Neue Rechnung erstellen** und wähle den ausstellenden Bereich. Übernimm Empfänger, Anschrift und vereinbarte Leistung aus dem Auftrag.
2. Ergänze Positionen, Währung, Rechnungsdatum, Leistungszeitpunkt und Zahlungsziel. Setze den USt-Fall erst fest, wenn er geklärt ist.
3. Kontrolliere Rechnungsnummer, Anschriften, Summen und Hinweise in der Vorschau. Die Vorschau versendet nichts. Ordne den Bankumsatz erst zu, wenn die Zahlung tatsächlich eingeht.

Ab Version 0.61.1 kannst du einen reinen Entwurf in der Detailansicht oder beim Bearbeiten über **Entwurf löschen …** entfernen. FinanzDesk fragt vorher nach. Positionen und Anlagenverknüpfungen gehören zum Entwurf; die Quelldateien der Anlagen bleiben erhalten. Sobald eine Versanddatei vorbereitet oder eine Buchung verknüpft wurde, steht das Löschen nicht zur Verfügung.

Eine **Rechnungsvorlage** ist ein Ausgangspunkt für den aktuellen Entwurf,
keine weitere Rechnung. Überprüfe nach dem Laden besonders Empfänger,
Datum, Leistungszeitraum und Beträge. Wenn du eine bestehende Vorlage
überschreibst, gilt die Änderung für die künftige Verwendung der Vorlage,
nicht für zuvor ausgestellte Rechnungen.

### Strukturierte Rechnungen lokal prüfen

Unter **Einstellungen → Offizielle E-Rechnungsprüfung** installierst du
die Prüfprogramme und Regelpakete. FinanzDesk nutzt den KoSIT-Validator
für XRechnung und das Factur-X-Schematron für ZUGFeRD. Die Installation
lädt Werkzeuge; deine Rechnung bleibt für die Prüfung auf dem Rechner.
Ohne bestandene Vollprüfung wird eine strukturierte Rechnung nicht zum
Versand freigegeben. Prüfe bei einem Fehler zuerst, ob das benötigte Paket
einsatzbereit ist, und dann die Meldungen zu den betroffenen Feldern.
Ein positives Prüfergebnis bestätigt das Format, nicht die Richtigkeit
der Leistung, der Anschrift oder des USt-Falls. Siehe auch die
[steuerlichen Rechnungsanforderungen](../steuerliche-einordnung/umsatzsteuer.md#rechnungsanforderungen).

**Steuerliche Einordnung:** [Rechnungsaussteller und Steuerangaben bestimmen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#entwurf).

<a id="versand-und-archiv"></a>

## Dateiformat, Kopie und Korrektur

Unter **Rechnungsanlagen** kannst du PDFs oder Bilder hinzufügen. Sie
erscheinen als Folgeseiten und können für den Empfänger sichtbar sein.
Kontrolliere in der Vorschau die Reihenfolge und ob wirklich alle
Unterlagen mitgeschickt werden sollen. Eine entfernte Anlagenverknüpfung
löscht die Quelldatei nicht.

Wähle das vereinbarte und zulässige Format: gewöhnliche PDF, ZUGFeRD (PDF mit eingebetteten strukturierten Daten) oder XRechnung (strukturierte Rechnung). Nutze die Validierung für strukturierte Rechnungen und kontrolliere den Inhalt vor dem Versand. Eine separate Rechnungskopie ersetzt weder das Projektoriginal noch das [Projektbackup](sicherung-und-synchronisation.md#komplettbackup).

Unter **Einstellungen → Lokale E-Mail-Einstellung** kannst du für
Rechnungsentwürfe eine Absenderadresse auswählen. Das Konto muss im
E-Mail-Programm bereits eingerichtet sein. Bei einem leeren Feld
verwendet das Mailprogramm sein Standardkonto. Kontrolliere Absender,
Empfänger und Anhang im Entwurf. Allein das Speichern der Einstellung
versendet keine Nachricht, und das Absenderkonto ändert nicht die
Ausstellerangaben auf der Rechnung.

Ist eine ausgestellte Rechnung zu korrigieren, verwende den Korrektur- oder Stornoablauf mit Bezug zum Original. Beispiel: Zu ursprünglich 300 € kommen 50 € hinzu. Bewahre die zusammengehörigen Dokumente auf und ordne die weitere Zahlung über 50 € zu, sobald sie belegt ist. Erfasse nicht zusätzlich einen zweiten vollständigen Erlös über 350 €.

**Steuerliche Einordnung:** [E-Rechnung, Original und Berichtigung unterscheiden](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#versand-und-archiv).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
