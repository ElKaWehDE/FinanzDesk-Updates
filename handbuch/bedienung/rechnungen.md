# Bedienung · Ausgangsrechnungen

Ein Entwurf, eine ausgestellte Rechnung und ein Zahlungseingang sind in FinanzDesk drei verschiedene Schritte.

<a id="entwurf"></a>

## Eine Rechnung vorbereiten

1. Öffne **Rechnungen → Neue Rechnung erstellen** und wähle den ausstellenden Bereich. Übernimm Empfänger, Anschrift und vereinbarte Leistung aus dem Auftrag.
2. Ergänze Positionen, Währung, Rechnungsdatum, Leistungszeitpunkt und Zahlungsziel. Setze den USt-Fall erst fest, wenn er geklärt ist.
3. Kontrolliere Rechnungsnummer, Anschriften, Summen und Hinweise in der Vorschau. Die Vorschau versendet nichts. Ordne den Bankumsatz erst zu, wenn die Zahlung tatsächlich eingeht.

Ab Version 0.61.1 kannst du einen reinen Entwurf in der Detailansicht oder beim Bearbeiten über **Entwurf löschen …** entfernen. FinanzDesk fragt vorher nach. Positionen und Anlagenverknüpfungen gehören zum Entwurf; die Quelldateien der Anlagen bleiben erhalten. Sobald eine Versanddatei vorbereitet oder eine Buchung verknüpft wurde, steht das Löschen nicht zur Verfügung.

**Steuerliche Einordnung:** [Rechnungsaussteller und Steuerangaben bestimmen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#entwurf).

<a id="versand-und-archiv"></a>

## Dateiformat, Kopie und Korrektur

Wähle das vereinbarte und zulässige Format: gewöhnliche PDF, ZUGFeRD (PDF mit eingebetteten strukturierten Daten) oder XRechnung (strukturierte Rechnung). Nutze die Validierung für strukturierte Rechnungen und kontrolliere den Inhalt vor dem Versand. Eine separate Rechnungskopie ersetzt weder das Projektoriginal noch das [Projektbackup](sicherung-und-synchronisation.md#komplettbackup).

Ist eine ausgestellte Rechnung zu korrigieren, verwende den Korrektur- oder Stornoablauf mit Bezug zum Original. Beispiel: Zu ursprünglich 300 € kommen 50 € hinzu. Bewahre die zusammengehörigen Dokumente auf und ordne die weitere Zahlung über 50 € zu, sobald sie belegt ist. Erfasse nicht zusätzlich einen zweiten vollständigen Erlös über 350 €.

**Steuerliche Einordnung:** [E-Rechnung, Original und Berichtigung unterscheiden](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#versand-und-archiv).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
