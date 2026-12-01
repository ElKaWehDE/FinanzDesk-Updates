# Bedienung · Steuervorschau und Steuerübertragung

FinanzDesk bereitet Daten vor. Es reicht keine Erklärung ein. Vergewissere dich vor jeder Übernahme, dass Person, Betrieb, Erklärung und Steuerjahr stimmen.

<a id="steuerblick"></a>

## Aktuellen Stand und Hochrechnung vergleichen

Öffne den **Steuerblick** und prüfe Jahr, Veranlagungsart und erfasste Vorauszahlungen. **Aktueller Stand** rechnet mit den vorhandenen Daten. Die **Hochrechnung** schätzt das Jahresergebnis aus dem bisherigen Verlauf; bereits gezahlte Vorauszahlungen werden nicht hochgerechnet.

Für die ESt-Schätzung zählen die an der Buchung erfassten Zahlungen. Eine
aus einem Auszug übernommene Gutschrift kann den Buchungstag statt einer
abweichenden Wertstellung belegen. Ein laufender Bankabgleich ist dafür
nicht erforderlich. Eine geprüfte Zuordnung nach der **Zehntagesregel**
kann den Eingang dem anderen Steuerjahr zuordnen, sobald er tatsächlich
eingegangen ist. Bei Plattformabrechnungen zählen die geprüften Einnahmen
und Gebühren zu ihren jeweiligen Erfassungsdaten, nicht zusätzlich die
Auszahlung auf das Bankkonto. Ungeprüfte Plattformabrechnungen werden
nicht als Gewinn geschätzt. Das ändert die Geldflussanzeige nicht.

In der **USt-Schätzung** werden taggenau bekannte Leistungen und Zahlungseingänge erst ab dem betreffenden Tag berücksichtigt, auch wenn ihre Monatsposition bereits bestätigt wurde. Ist nur der Leistungsmonat bekannt, bleibt die Anzeige monatlich geschätzt. Das ändert keine bestätigte Steuerperiode und ist keine Aussage darüber, wann die Umsatzsteuer rechtlich entsteht oder zu zahlen ist.

Beispiel: Bei 3.100 € geschätzter Einkommensteuer und 1.800 € zugeordneten ESt-Vorauszahlungen zeigt FinanzDesk einen geschätzten Rest von 1.300 €. Soli und Umsatzsteuer bleiben separat. Kontrolliere bei überraschenden Ergebnissen zuerst fehlende Buchungen, einmalige Einnahmen und die Zuordnung gemeinsamer Zahlungen.

**Steuerliche Einordnung:** [Was sagt der geschätzte Rest aus?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#steuerblick).

<a id="moegliche-anlagegueter-pruefen"></a>

## Mögliche Anlagegüter prüfen

In der EÜR-Aufbereitung zeigt **Mögliche Anlagegüter** Hinweise, zum Beispiel
auf gekaufte Hardware oder Büromöbel. Ein Hinweis allein ändert keine
Steuerposition. Wähle **Als Anlagegut einordnen …** erst nach Prüfung des
Gegenstands. Die Anlagedaten und die gewählte Behandlung bleiben anschließend
zur Prüfung offen. Eine schon bestätigte oder übertragene Steuerposition
wird nicht durch den Hinweis ersetzt. [Steuerliche Einordnung](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#anlagegut).

<a id="vorauszahlungen"></a>

## Eine gebuchte Vorauszahlung fachlich zuordnen

1. Öffne **Steuerzahlungen fachlich prüfen → Behördenzahlungen und Vorsorge**. Wähle die bestehende Zahlung; erzeuge keine zweite Buchung.
   Die automatische Erkennung ist ein Hinweis. Maßgeblich sind Bescheid
   und gespeicherter Zahlungssachverhalt, nicht ein abweichender Kontoumsatz.
2. Vergleiche Zahlungsart, Bezugsjahr, Personen und Nachweis mit der betreffenden Festsetzung. Betrifft der Vorgang zwei Personen, wähle beide in derselben Prüfung.
3. Trage unter **Einkommensteuer-Vorauszahlung: Beträge für den Steuerblick** ESt und gegebenenfalls Soli getrennt ein. Zusammen müssen sie dem bestätigten Zahlbetrag entsprechen. Ohne Soli bleibt das zweite Feld leer. Bei einer Nachzahlung bleiben beide Felder leer.
4. Kontrolliere den Steuerblick. Eine bestätigte fachliche Aufteilung hat Vorrang vor **Zuordnung für die Schätzung** derselben Zahlung und wird nur einmal berücksichtigt. Der Soli steht getrennt unter der Tabelle. Eine gemeinsame Vorauszahlung wird nicht auf zwei Einzelveranlagungen verteilt.

Bei der Prüfung einer regelmäßig wiederkehrenden Behördenzahlung am Jahreswechsel kannst du im dafür vorgesehenen Abschnitt die **Belegte Fälligkeit** festhalten. Übernimm den tatsächlichen Fälligkeitstag aus dem Nachweis, gegebenenfalls mit Fristverlängerung. Gemeint ist weder das Datum der Bankbewegung noch das Zahlungsziel einer beliebigen Rechnung.

**Steuerliche Einordnung:** [Vorauszahlung, Nachzahlung und Steuerjahr unterscheiden](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#vorauszahlungen) · [Wann Zahlung und Fälligkeit in den Zehn-Tages-Zeitraum fallen müssen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#datum-und-waehrung).

<a id="schaetzung-vorauszahlungen"></a>

### Vorläufige Zuordnung nur für die Schätzung

Bei noch nicht abschließend zugeordneten Zahlungen kannst du im
Steuerblick den Hinweis der offenen Steuerzahlungen öffnen und eine
**Zuordnung für die Schätzung** speichern. Verwende sie nur, wenn der
Zahlungssachverhalt plausibel ist. Sie ändert weder die Buchung noch die
fachliche Zuordnung. Sobald du dieselbe Zahlung unter **Behördenzahlungen
und Vorsorge** bestätigt hast, setzt FinanzDesk dort die fachliche
Einordnung an, statt beide Angaben zu addieren. Siehe
[ESt und Soli fachlich zuordnen](#vorauszahlungen).

<a id="uebernahme"></a>

## Werte nach ELSTER oder WISO übertragen

Wähle zuerst **Steuerjahr** und **Zielprogramm**. Unter **Was möchtest du
vorbereiten?** wählst du aus, welche Erklärungen, Anlagen und
Gewinnermittlungen zur Projektstruktur passen. Die Auswahl erzeugt keine
zusätzlichen Buchungen und sendet nichts an das Finanzamt. Prüfe zuerst
die offenen Punkte und nutze deren Links, um die fehlende Angabe direkt
an der Quelle zu ergänzen. Ein leerer oder ungeklärter Betrag ist keine
Bestätigung von 0,00 €.

Öffne anschließend die Eingabevorlage und vergleiche Steuerjahr, Person
oder Bereich sowie das Zielfeld. Markiere eine Position erst dann als
übernommen, wenn du sie außerhalb von FinanzDesk tatsächlich eingetragen
und kontrolliert hast. Wenn sich die Grundlage danach ändert, vergleiche
den Wert erneut.

Öffne **Steuerübertragung**, wähle Jahr, Erklärung und passende Anlagen. Trenne **übernahmebereite Werte**, **Vergleichswerte** und **offene Prüfungen**. In der Vorbereitung für 2026 führen Prüfhinweise zur Buchung, USt-Periode oder zum Jahresnachweis. Über **Zurück zur Steuerübertragung 2026** kehrst du zur Auswahl zurück. Die Belegprüfung und die Abdeckung der Kontoauszüge haben eigene Zugänge.

Gleiche im Zielprogramm bereits übernommene oder vorausgefüllte Beträge ab. Übernimm geprüfte Werte von Hand und markiere nur tatsächlich übernommene Positionen. Fehlt ein bestätigtes Zielfeld für das gewählte Jahr, verwende nicht ersatzweise die Zeile des Vorjahres. Abgabe und Abschlussprüfung erfolgen im Zielprogramm.

**Steuerliche Einordnung:** [Welche Erklärung oder Anlage braucht welchen Wert?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#uebernahme).

<a id="abgabe-und-bescheid"></a>

### Eine externe Abgabe oder einen Bescheid dokumentieren

Für Einkommensteuer und EÜR kannst du bei der manuellen Übergabe die
tatsächliche Abgabe unter **Abgabe und Bescheid dokumentieren** festhalten.
Wähle Kanal, Vorgang und Datum laut Unterlage und notiere Protokoll oder
Fundstelle. Dokumentiere den Bescheid nach der Abgabe. FinanzDesk
hält einen Stand der Vorlage zum Vorgang fest, übermittelt aber nichts.
Abweichungen zwischen Vorlage, Protokoll und Bescheid sind gesondert
zu prüfen; ein gespeicherter Vermerk korrigiert die Abgabe nicht.

<a id="gewinnermittlung"></a>

## Betriebsauswertung und Anlage EÜR abgleichen

Wähle den betreffenden Buchhaltungsbereich und das Jahr. Prüfe private Anteile, offene Ausgaben und Abschreibungen, bevor du den Gewinn übernimmst. Bei einem länger genutzten Gerät erfasst du die Zahlung einmal und vergleichst den Ansatz für das jeweilige Jahr mit den Unterlagen zum Anlagegut. Ein nach Zahlungen gefiltertes Journal ist keine Bilanz.

**Steuerliche Einordnung:** [Gewinnermittlung, Sofortabzug und Abschreibung](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#gewinnermittlung).

<a id="anlagenabgang"></a>

### Verkauf, Entnahme oder anderen Anlagenabgang prüfen

Öffne in der EÜR-Vorbereitung den **Anlagenabgang** für das bestehende
Anlagegut. Halte Abgangsdatum, Grund, geprüfte AfA im Abgangsjahr und
Restbuchwert mit der Fundstelle fest. Verknüpfe beim Verkauf die
vorhandene EÜR-Erlösposition. Bei einer Entnahme legst du den belegten
Entnahmewert fest, statt eine nicht erfolgte Kontozahlung zu erfassen.
Ohne nachvollziehbare Wertermittlung lass die steuerliche Position offen.
[Anlagegut, Sofortabzug und Abgang steuerlich einordnen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#anlagegut).

<a id="veranlagung"></a>

## Die Jahresansicht für eine oder zwei Personen wählen

Wähle die Veranlagungsart der Einkommensteuer für das betreffende Jahr. Kontrolliere bei zwei Personen, welche Einkünfte und Vorauszahlungen zur Ansicht gehören. Die Auswahl ändert keine Belegempfänger oder Betriebsbuchungen und verteilt eine gemeinsame Zahlung nicht hälftig.

**Steuerliche Einordnung:** [Wann ist eine Zusammenveranlagung möglich?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#veranlagung).

<a id="umsatzsteuer"></a>

## Umsatzsteuer-Perioden aufrufen

Öffne die **Umsatzsteuer-Perioden** für Jahr und Bereich. Wähle eine Buchung, prüfe Monatspositionen und Nachweise und beachte **Erneut prüfen**. Eine bestätigte Position und die Markierung **Als übertragen** sind zwei verschiedene Schritte.

[Bedienung: zur USt-Periodenprüfung](umsatzsteuer.md#steuerzeitpunkt) · [Steuerliche Einordnung: welcher Zeitraum zählt?](../steuerliche-einordnung/umsatzsteuer.md#steuerzeitpunkt) · [Ausgangsrechnungen über den Jahreswechsel](#jahreswechsel-ausgangsrechnungen)

<a id="jahreswechsel-ausgangsrechnungen"></a>

## Ausgangsrechnungen über den Jahreswechsel prüfen

Die Datums- und Betragsvorschläge in diesem Ablauf betreffen gewöhnliche steuerpflichtige Inlandsumsätze in EUR. Sie entscheiden nicht über die Steuerpflicht einer Rechnung oder die Berechtigung zum Steuerausweis.

1. Öffne in der **Steuerübertragung** die **Umsatzsteuer-Perioden** für den zuständigen Betrieb und das betreffende Jahr. Wähle die Buchung unter **Steuerzeitpunkt prüfen**. Bei einer verknüpften Ausgangsrechnung steht der Leistungszeitpunkt getrennt vom Rechnungsdatum. Fehlt er, nutze **Belegte Leistungsangabe erfassen** und nenne den Nachweis. Das Rechnungsdatum allein ist nur ein Vorschlag. Prüfe unter **Berechnete USt-Perioden** Methode, Zeitraum und Betrag, bevor du **Periode bestätigen** wählst.
2. Vergleiche bei Teilzahlungen jede Zahlung mit ihrer Zuordnung. Bei einer Anzahlung prüfst du, welche Leistung bezahlt wurde und ob der Anzahlungsbetrag in der Endrechnung bereits abgezogen wurde. Bei mehreren Leistungen, einer Korrektur oder Fremdwährung prüfst du die USt-Position mit den Belegen, statt eine Einzelperiode aus dem Gesamtdatum zu übernehmen. Sind auf der Rechnung mehrere unterschiedliche Leistungsmonate belegt, ordnet FinanzDesk die Ausgangsrechnung nicht pauschal einem Monat zu. Ein Hinweis erscheint auch im Vorjahr, wenn dort ein Leistungsdatum liegt; er ändert keine bereits bestätigte Position.
3. Kontrolliere den ausgewiesenen **EÜR**-Zufluss unabhängig davon. Die Rechnung und die zugeordneten Zahlungen bleiben im Journal einmal erfasst. Zum Beispiel kann eine Dezemberleistung in die Umsatzsteuer des alten Jahres gehören, die Januarzahlung aber in die EÜR des neuen Jahres. Kontrolliere bei einer rückdatierten Valuta das Datum der tatsächlichen Gutschrift. Nutze **EÜR: Zehntagesregel prüfen** nur, wenn der regelmäßig wiederkehrende Einzelbetrag, die Fälligkeit und die wirtschaftliche Zugehörigkeit belegt sind.
4. Bei einem Wechsel von Ist- zu Sollversteuerung oder umgekehrt hinterlegst du die für die jeweiligen Jahre geltende Methode unter **Besteuerungsart nach Kalenderjahr** beim zuständigen USt-Unternehmer. Vergleiche noch offene Rechnungen über den Wechsel hinweg, bevor du Werte im Zielprogramm übernimmst. Eine Programmeinstellung ist keine Genehmigung des Finanzamts.

Unter **Bereits extern erklärte Beträge** hältst du bei der betroffenen Buchung fest, in welcher Erklärung und Periode welcher Teilbetrag tatsächlich erfasst war. Bei einer gewöhnlichen steuerpflichtigen Ausgangsrechnung steht für die EÜR hier die Summe der tatsächlich erklärten Erlös- und vereinnahmten USt-Beträge dieser Buchung; bei der USt gibst du Netto und Steuer getrennt an. Die USt-Voranmeldung und die USt-Jahreserklärung sind getrennte Nachweise: Eine korrekte Voranmeldung schließt den Umsatz nicht aus der Jahresrechnung aus. Bei einer Abweichung vergleiche die bisher gemeldete und die fachlich ermittelte Periode. Erzeuge keine zweite Buchung und markiere nichts als neu übernommen, nur um den Hinweis zu schließen. Eine Korrektur oder Abgabe erfolgt außerhalb von FinanzDesk.

**Steuerliche Einordnung:** [Ausgangsumsatz, Anzahlung und Methodenwechsel](../steuerliche-einordnung/umsatzsteuer.md#ausgangsumsatz-jahreswechsel) · [EÜR-Zufluss und bereits erklärte Beträge](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#jahreswechsel-zufluss).

<a id="geteilte-kosten-und-arbeitszimmer"></a>

## Wohnflächen und gemeinsame Kosten festhalten

Bei geteilten Kosten bleiben der Gesamtbetrag und der Zahlungsweg beim
einmal erfassten Original. Wähle unter **Bereichs- und Personenanteile**,
wie du den Betrag intern verteilst. Ein gespeicherter Schlüssel kann die
Eingabe erleichtern, belegt aber nicht den steuerlichen Abzug. Halte etwa
bei gemeinsam genutzter Ausstattung Zahlende, Nutzende und belegten
steuerlichen Anteil getrennt fest. Prüfe Arbeitszimmerangaben anschließend
im passenden Steuerjahr.

Hinterlege unter **Wohnen** Gesamtfläche und Raumfläche. Halte Nutzungszeiträume und die tatsächliche Kostentragung je Person getrennt fest. 15 m² von 100 m² ergeben einen Flächenanteil von 15 %; verteile diesen nicht ungeprüft auf zwei Personen. Gleiche am Ende Buchungen, Jahresnachweise und Pauschalen ab, damit derselbe Aufwand nicht doppelt auftaucht.

An die EÜR übergebene Arbeitszimmer-Ersatzpositionen werden je Person und Kalenderjahr geprüft: bei der Jahrespauschale höchstens 105 € je berücksichtigungsfähigem Monat, bei der Tagespauschale höchstens 6 € je dokumentiertem Tag und insgesamt höchstens 1.260 €. Das gilt auch, wenn der Betrag vorhandene Buchungszuordnungen ersetzt. Die Jahrespauschale darf für dieselbe Person im Jahr nicht mit tatsächlichen Raumkosten kombiniert werden. Für andere Zeiträume kann eine Tagespauschale infrage kommen; vergleiche auch Kosten, die nicht Teil einer Ersatzposition sind. Keine der Prüfungen ändert Buchung oder Zahlbetrag.

**Steuerliche Einordnung:** [Arbeitszimmer oder Tagespauschale?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#geteilte-kosten-und-arbeitszimmer) · [BMF: Arbeitszimmer, Pauschalen und ihre Abgrenzung](https://amtliche-handbuecher.bundesfinanzministerium.de/lsth/2026/B-Anhaenge/Anhang-19/I/inhalt.html).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
