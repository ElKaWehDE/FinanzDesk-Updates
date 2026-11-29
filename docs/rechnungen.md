# Ausgangsrechnungen

<a id="entwurf"></a>

## Rechnung schreiben und Vorschau prüfen

Öffne **Rechnungen → Neue Rechnung erstellen** und wähle den ausstellenden
Buchhaltungsbereich. Ergänze Rechnungsempfänger, Positionen, Währung und die
zutreffende steuerliche Behandlung. Prüfe vor der Freigabe insbesondere
Rechnungsnummer, Anschrift, Betrag und Leistungszeitraum. Rechnungsdatum,
Leistungsdatum und Fälligkeit haben unterschiedliche Funktionen; keines
davon belegt von sich aus einen Zahlungseingang.

Die Vorschau hilft, Anordnung und Inhalte zu kontrollieren. Ein Entwurf ist
noch keine versendete Rechnung. Eine ausgestellte Rechnung gilt im Journal
nicht allein deshalb als bezahlt, weil sie fertig erstellt wurde.

1. Prüfe, ob du für den richtigen Betrieb ausstellst und Kunde und
   Leistungszeitraum mit dem Auftrag übereinstimmen.
2. Prüfe, ob es eine reguläre Inlandsrechnung, eine steuerfreie Rechnung
   oder eine Rechnung mit besonderen Vorgaben ist. Bei Auslandskunden
   zählt nicht allein das Zahlungsland. Siehe
   [Leistungsort](umsatzsteuer.md#leistungsort) und
   [Rechnungsanforderungen](umsatzsteuer.md#rechnungsanforderungen).
3. Kontrolliere Nummer, Summen und Hinweise in der Vorschau. Aktualisiere
   erst nach Zahlung den Zahlungsstand oder verknüpfe den Bankumsatz.

<a id="versand-und-archiv"></a>

## Dateiformat, Kopie und Korrektur

Wähle das Format, das zum Empfänger passt. PDF ist die lesbare Rechnung.
ZUGFeRD kombiniert eine sichtbare PDF mit strukturierten Daten, XRechnung
ist ein strukturiertes Format. Prüfe strukturierte Rechnungen mit der dafür
vorgesehenen Validierung vor dem Versand.

Eine gewöhnliche PDF ist im umsatzsteuerlichen Sinn keine E-Rechnung.
Bei inländischen B2B-Umsätzen gelten seit 2025 neue Vorgaben. Empfangen
können müssen inländische Unternehmen E-Rechnungen seit 2025; für das
Ausstellen gibt es Übergangsregelungen und Ausnahmen. Für 2026 kann
statt einer E-Rechnung in den Übergangsfällen noch eine sonstige Rechnung
ausgestellt werden; eine einfache PDF erfordert dann die Zustimmung des
Empfängers. Für bestimmte kleinere Aussteller reicht der Übergang bis
Ende 2027. Prüfe Sonderfälle und abweichende Vorgaben des Empfängers,
insbesondere bei Aufträgen der öffentlichen Hand.

Grundlage: [BMF-FAQ zur E-Rechnung](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html).
Bei elektronischem Original reicht ein Ausdruck allein nicht als Ersatz
für aufzubewahrende strukturierte Daten.

Eine zusätzliche Kopie außerhalb des FinanzDesk-Projekts ersetzt weder
das Projektoriginal noch das Komplettbackup. Bei einer Änderung nach dem
Ausstellen nutze den Korrektur- oder Stornoablauf und verknüpfe ihn mit dem
Original. Eine Ersatzfassung oder Nachzahlung darf nicht dazu führen,
dass der ursprüngliche Umsatz doppelt im Journal steht.

Bei einer Nachforderung von 50 € zu ursprünglich 300 € verknüpfst du
Original und Korrektur und ordnest den tatsächlichen zusätzlichen
Zufluss zu. Bei einer echten Rückzahlung ordnest du auch deren Datum
und Betrag zu. Für die Umsatzsteuer kann außerdem eine Berichtigung
nach [§ 17 UStG](https://www.gesetze-im-internet.de/ustg_1980/__17.html)
erforderlich sein. Der gemeinsame Bezug der Unterlagen muss erhalten bleiben.

[Zum Handbuch](user-guide.md) · [Zum Changelog](../CHANGELOG.md)
