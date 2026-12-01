# Steuerliche Einordnung · Umsatzsteuer

Diese Seite behandelt typische Fälle in Deutschland. Beginne mit Leistung, Vertragspartner und Zeitraum; der Geldfluss allein bestimmt den Steuerfall nicht. [Zur Bedienung: Umsatzsteuer in FinanzDesk](../bedienung/umsatzsteuer.md).

<a id="ust-faelle"></a>

## Steuerpflichtig, steuerfrei oder nicht in Deutschland steuerbar?

Bei einer gewöhnlichen Inlandslieferung oder -leistung wird der zutreffende
Steuersatz auf das Entgelt angewendet. Die Regel- und ermäßigten Sätze stehen
in [§ 12 UStG](https://www.gesetze-im-internet.de/ustg_1980/__12.html).
**Steuerfrei** bedeutet, dass ein gesetzlicher Befreiungstatbestand gilt;
**nicht im Inland steuerbar** kann etwa bei einem Leistungsort im Ausland
vorliegen. Beides ist etwas anderes als ein gesetzlicher Steuersatz von
null Prozent. Eine Buchung ohne ausgewiesene Steuer lässt sich deshalb
nicht allein anhand der Zahl null zuordnen.

Kontrolliere zuerst, was geliefert oder geleistet wurde, wer Vertragspartner
ist, wo die Leistung steuerlich ausgeführt wird und wer die Steuer schuldet.
Wähle erst dann USt-Typ und Zeitraum. Im Zweifel den Steuerfall offenlassen,
statt den Vorschlag in eine Voranmeldung zu kopieren. Ob ein Befreiungstatbestand greift, prüfst du etwa anhand von [§ 4 UStG](https://www.gesetze-im-internet.de/ustg_1980/__4.html).

**Bedienung in FinanzDesk:** [USt-Typ und Steuerperiode auswählen](../bedienung/umsatzsteuer.md#ust-faelle).

<a id="rechnungsbetraege"></a>

### Steuerbeträge in einer Ausgangsrechnung

Ausgangsrechnungen müssen Entgelt und Steuer nachvollziehbar darstellen.
Der passende Satz richtet sich nach der Leistung und ihrem Zeitpunkt,
nicht nach einem Wunschbetrag. Für strukturierte Rechnungen müssen
Positionssumme, Steuerbeträge je Steuerkategorie und Gesamtbetrag rechnerisch
zueinander passen. Die Rechenprüfung ersetzt nicht die Prüfung, ob der
ausgewählte Steuersatz der Leistung entspricht. [§ 12 UStG](https://www.gesetze-im-internet.de/ustg_1980/__12.html) ·
[§ 14 Abs. 4 UStG](https://www.gesetze-im-internet.de/ustg_1980/__14.html) ·
[Rechenregeln EN 16931 in Peppol BIS Billing](https://docs.peppol.eu/poacc/billing/3.0/bis/).

**Bedienung in FinanzDesk:** [Positionsbeträge und Umsatzsteuer kontrollieren](../bedienung/rechnungen.md#rechnungsbetraege).

<a id="beleg-ust-und-vorsteuer"></a>

## Beleg-USt und geprüfte Vorsteuer

**Belegsteuer** ist der ausgewiesene Betrag; **abziehbare Vorsteuer** ist der Betrag, den du nach eigener Prüfung tatsächlich geltend machen kannst. Ändere nicht den ursprünglichen Steuerbetrag, um den Abzug zu begrenzen. Bei einer Rechnung über 119 € brutto bleiben 19 € ausgewiesene USt und 19 % auf dem Beleg erhalten. Ist der Abzug nach Prüfung ausgeschlossen, ist der geprüfte Abzug 0 €. Ist er in voller Höhe zulässig, sind es 19 €. Ist nur ein Teil abziehbar, dokumentiere den Maßstab.

Ein Hinweis auf eine OSS-Endkundenabrechnung oder ein sichtbarer Satz von 19 % allein rechtfertigt weder den Abzug noch seine endgültige Versagung. Kläre, wer die Leistung in welcher Eigenschaft bezogen hat und ob die Steuer in Deutschland gesetzlich geschuldet wird. Fehlt eine notwendige Rechnungskorrektur oder ist der Leistungsempfänger unklar, dokumentiere den offenen Grund. Eine bestätigte Null darf nicht bloß „noch unbekannt“ heißen. [Voraussetzungen nach § 15 UStG](https://www.gesetze-im-internet.de/ustg_1980/__15.html).

**Bedienung in FinanzDesk:** [Beleg-USt behalten und den Abzugsbetrag eintragen](../bedienung/umsatzsteuer.md#beleg-ust-und-vorsteuer).

<a id="kleinunternehmer"></a>

## Kleinunternehmerregelung

Für inländische Unternehmer gilt seit 2025 grundsätzlich: Der maßgebliche
Vorjahresumsatz darf 25.000 € nicht übersteigen und der Umsatz im laufenden
Jahr 100.000 € nicht überschreiten. Im Jahr der Aufnahme der unternehmerischen Tätigkeit gilt die Grenze von 25.000 €. Bereits der Umsatz, mit dem die maßgebliche Grenze im laufenden Jahr überschritten wird, fällt nicht mehr unter diese Befreiung. Prüfe außerdem, ob ein wirksamer Verzicht vorliegt. Die Grenzen beziehen sich
auf den gesetzlich bestimmten Gesamtumsatz je Unternehmer, nicht auf den
Gewinn oder alle Gutschriften eines Kontos. Mehrere Tätigkeiten desselben
Unternehmers sind zusammen zu betrachten, auch wenn sie in FinanzDesk in
getrennten Buchhaltungsbereichen stehen.

Eine unter § 19 fallende Ausgangsrechnung weist keine Umsatzsteuer gesondert aus und benötigt den Hinweis auf die Kleinunternehmerbefreiung. [§ 34a UStDV](https://www.gesetze-im-internet.de/ustdv_1980/__34a.html) · [Finanzverwaltung: Umsatzgrenzen und Unternehmensgründung](https://finanzamt.hessen.de/steuern/umsatzsteuer-kleinunternehmer).
Einkäufe, die diesen steuerfreien Umsätzen zuzurechnen sind, berechtigen
grundsätzlich nicht zum Vorsteuerabzug. Prüfe dennoch besondere Pflichten,
zum Beispiel [Reverse Charge bei bezogenen Leistungen](#reverse-charge).
Pflege den für das jeweilige Jahr bestätigten Status des Betriebs; eine
fehlende USt-IdNr. sagt über diesen Status nichts aus.

Grundlagen: [§ 2 UStG](https://www.gesetze-im-internet.de/ustg_1980/__2.html),
[§ 19 UStG](https://www.gesetze-im-internet.de/ustg_1980/__19.html),
[§ 15 UStG](https://www.gesetze-im-internet.de/ustg_1980/__15.html).

**Bedienung in FinanzDesk:** [Jahresstatus prüfen](../bedienung/umsatzsteuer.md#kleinunternehmer).

<a id="leistungsort"></a>

## Leistungen über Ländergrenzen hinweg

Bei gewöhnlichen Dienstleistungen an ein Unternehmen liegt der Leistungsort
grundsätzlich dort, wo der Empfänger sein Unternehmen betreibt bzw. bei der
empfangenden Betriebsstätte. Für Privatkunden, Grundstücksleistungen,
Veranstaltungen, elektronische Leistungen und andere Fälle gelten zum Teil
andere Regeln. Warenlieferungen sind gesondert zu prüfen.

Beispiel: Bei einer gewöhnlichen Designleistung an ein US-Unternehmen ist
dessen Sitz für den Leistungsort grundsätzlich relevanter als das Land der
auszahlenden Bank oder die Währung. Bei einem EU-Geschäftskunden prüfe
Unternehmereigenschaft, USt-IdNr., Rechnungshinweise und gegebenenfalls eine
Zusammenfassende Meldung. Ein Marktplatz kann nur vermitteln oder selbst
Vertragspartner sein. Dokumentiere, was aus Rechnung und Vertrag hervorgeht,
statt die Plattform pauschal mit dem Leistungsempfänger gleichzusetzen.

Grundlagen: [§ 3a UStG](https://www.gesetze-im-internet.de/ustg_1980/__3a.html),
[§ 14a UStG](https://www.gesetze-im-internet.de/ustg_1980/__14a.html),
[§ 18a UStG](https://www.gesetze-im-internet.de/ustg_1980/__18a.html).

**Bedienung in FinanzDesk:** [Eine Auslandsleistung dokumentieren](../bedienung/umsatzsteuer.md#leistungsort).

<a id="reverse-charge"></a>

## Reverse Charge: wenn der Empfänger die Steuer schuldet

Bei bestimmten Leistungen schuldet nicht der Anbieter, sondern sein Kunde
die deutsche Umsatzsteuer. Das betrifft zum Beispiel viele gewöhnliche
Dienstleistungen eines im Ausland ansässigen Unternehmens, wenn dieses
sie an einen inländischen Unternehmer erbringt. Auch Kleinunternehmer
können betroffen sein. Prüfe § 13b und nicht nur, ob der Anbieter einen
Steuerbetrag gedruckt hat.

Erfasse die geschuldete Umsatzsteuer und die gegebenenfalls abziehbare
Vorsteuer getrennt. Beispiel: Aus einem netto berechneten ausländischen
Software-Abo über 100 € können bei Anwendung des Regelsatzes 19 €
geschuldete deutsche Steuer entstehen. Der Vorsteuerabzug kann 19 €, einen
geringeren Betrag oder gar nichts betragen. Ein Ergebnis von null bei
vollem Abzug macht die beiden Angaben nicht entbehrlich.

Grundlagen: [§ 13b UStG](https://www.gesetze-im-internet.de/ustg_1980/__13b.html),
[§ 15 Abs. 1 Nr. 4 UStG](https://www.gesetze-im-internet.de/ustg_1980/__15.html).

**Bedienung in FinanzDesk:** [Geschuldete Steuer und Vorsteuer getrennt erfassen](../bedienung/umsatzsteuer.md#reverse-charge).

<a id="vorsteuer"></a>

## Vorsteuerabzug: was du prüfen musst

Vorsteuer ist nicht einfach jede auf einer Rechnung angegebene Mehrwertsteuer.
Beim gewöhnlichen inländischen Einkauf prüfe, ob die Leistung für das
Unternehmen erbracht wurde, die Steuer gesetzlich geschuldet und der Abzug
nicht ausgeschlossen ist und ob du eine geeignete Rechnung hast.
Die betriebliche Nutzungsquote für die EÜR genügt nicht zum Nachweis des
Vorsteuerabzugs; bei gemischter Nutzung und steuerfreien Umsätzen
können andere Grenzen oder Aufteilungen gelten.

Eine Zahlung vom Geschäftskonto beweist die Voraussetzungen nicht. Umgekehrt
schließt ein Kauf über ein Privatkonto oder ohne hinterlegte USt-IdNr.
den Abzug nicht automatisch aus. Prüfe den tatsächlichen Leistungsempfänger,
die Rechnung und den zutreffenden Steuerfall. Bei ausländischer Steuer,
einem OSS-Hinweis oder einer Rechnung an eine andere Person setze deutsche
Vorsteuer nicht allein wegen des angezeigten Steuersatzes an. Bleibt die
Rechnungslage unklar, halte die Vorsteuerprüfung offen und fordere bei
Bedarf eine berichtigte Rechnung an.

Grundlage: [§ 15 UStG](https://www.gesetze-im-internet.de/ustg_1980/__15.html).

**Bedienung in FinanzDesk:** [Vorsteuer für einen Einkauf prüfen](../bedienung/umsatzsteuer.md#vorsteuer).

<a id="rechnungsanforderungen"></a>

## Rechnungsanforderungen und fehlende Angaben

Eine reguläre Rechnung braucht im Grundfall unter anderem den leistenden
Unternehmer und den Empfänger mit vollständiger Anschrift, die Steuernummer
oder USt-IdNr. des Ausstellers, Ausstellungsdatum, eindeutige Rechnungsnummer,
Beschreibung und Zeitpunkt der Leistung sowie Entgelt und zutreffende
Steuerangaben bzw. den Befreiungshinweis. Sonderfälle können zusätzliche
Angaben erfordern. Kontoauszug, Bestellbestätigung und Zahlungsdienstbeleg
sind nicht automatisch eine Rechnung. Bitte bei einem Fehler den Aussteller
um Berichtigung und bewahre Original und Korrektur gemeinsam auf.

Grundlagen: [§ 14 UStG](https://www.gesetze-im-internet.de/ustg_1980/__14.html)
und [§ 14a UStG](https://www.gesetze-im-internet.de/ustg_1980/__14a.html).

**Bedienung in FinanzDesk:** [Angaben am Original kontrollieren](../bedienung/umsatzsteuer.md#rechnungsanforderungen).

<a id="kleinbetragsrechnung"></a>

## Kleinbetragsrechnung bis 250 € brutto

Im Regelfall genügen vollständiger Name und Anschrift des Ausstellers,
Ausstellungsdatum, Beschreibung und Menge bzw. Umfang der Leistung sowie der
Bruttobetrag mit Steuersatz oder dem Hinweis auf die Befreiung. Name und
Anschrift des Empfängers und eine Rechnungsnummer sind dafür nicht
erforderlich. Bei einem betrieblichen Inlandseinkauf über 119 € brutto und
ausgewiesenen 19 % im vereinfachten Beleg ergeben sich rechnerisch 100 €
Entgelt und 19 € Steuer; der Abzug setzt trotzdem die übrigen Voraussetzungen
voraus. Die Vereinfachung gilt insbesondere nicht für Fälle nach §§ 3c, 6a
oder 13b UStG und sollte nicht aus Preis oder Steuersatz allein abgeleitet werden.

Grundlagen: [§ 33 UStDV](https://www.gesetze-im-internet.de/ustdv_1980/__33.html),
[§ 35 UStDV](https://www.gesetze-im-internet.de/ustdv_1980/__35.html).

**Bedienung in FinanzDesk:** [Einen Kleinbeleg erfassen](../bedienung/umsatzsteuer.md#kleinbetragsrechnung).

<a id="steuerzeitpunkt"></a>

## Sollversteuerung, Istversteuerung und Voranmeldung

Bei Sollversteuerung entsteht die Steuer bei gewöhnlichen Ausgangsleistungen
grundsätzlich mit Ablauf des Voranmeldungszeitraums der Leistung, bei
genehmigter Istversteuerung grundsätzlich mit Ablauf des Zeitraums der
Vereinnahmung. Vorauszahlungen vor Leistung und besondere Steuerfälle
haben eigene Regeln. Vorsteuer aus Eingangsrechnungen folgt nicht einfach
dem Soll-/Ist-Schalter des eigenen Betriebs. Beleg, Leistung, Fälligkeit
und Zahlung getrennt erfassen.

Beispiel: Die Leistung wird im Dezember erbracht und im Februar bezahlt.
Bei Sollversteuerung kann der Dezember-Zeitraum maßgeblich sein, bei
Istversteuerung der Zahlungszeitraum; bei EÜR folgt die ertragsteuerliche
Einordnung eigenen Regeln. Prüfe vor der Jahreserklärung bereits abgegebene
Voranmeldungen und das Vorauszahlungssoll. Dafür ist nicht automatisch die
Summe der Bankabbuchungen maßgeblich.

Grundlagen: [§ 13 UStG](https://www.gesetze-im-internet.de/ustg_1980/__13.html),
[§ 18 UStG](https://www.gesetze-im-internet.de/ustg_1980/__18.html),
[§ 20 UStG](https://www.gesetze-im-internet.de/ustg_1980/__20.html).

**Bedienung in FinanzDesk:** [Monatsposition bestätigen](../bedienung/umsatzsteuer.md#steuerzeitpunkt).

<a id="ausgangsumsatz-jahreswechsel"></a>

### Ausgangsumsatz, Anzahlung und Methodenwechsel

Bei einer gewöhnlichen steuerpflichtigen Inlandsleistung zählt bei **Soll** grundsätzlich die ausgeführte Leistung, auch wenn sie erst später abgerechnet oder noch nicht bezahlt wird. Bei genehmigter **Ist**-Versteuerung zählt jeder vereinnahmte Teilbetrag. Bei einer Überweisung ist die tatsächliche Gutschrift maßgeblich; eine rückdatierte Wertstellung allein verlegt den Eingang nicht zurück. Der belegte Leistungsmonat genügt als Rechnungsangabe; eine Rechnung im Januar beweist aber keine Leistung im Januar. Bei Quartalsmeldung wird ein Dezemberereignis dem vierten Quartal zugeordnet. [§ 13 Abs. 1 Nr. 1 UStG](https://www.gesetze-im-internet.de/ustg_1980/__13.html) · [§ 18 UStG](https://www.gesetze-im-internet.de/ustg_1980/__18.html) · [§ 31 Abs. 4 UStDV](https://www.gesetze-im-internet.de/ustdv_1980/__31.html) · [BFH zum Gutschriftszeitpunkt](https://www.bundesfinanzhof.de/de/entscheidung/entscheidungen-online/detail/STRE202310207/).

Eine **vereinnahmte Anzahlung** für eine hinreichend bestimmte Leistung löst auch bei Sollversteuerung schon bei Eingang Umsatzsteuer aus. Bei der späteren Leistung zählt nur der noch nicht berücksichtigte Rest. Beispiel bei 19 %: Von 119,00 € brutto gehen 35,70 € im Dezember ein, die Leistung wird im Februar erbracht und der Rest fließt im April. Zur Umsatzsteuer gehören 30,00 € netto und 5,70 € USt in den Dezember, 70,00 € netto und 13,30 € USt in den Februar; die [EÜR folgt grundsätzlich den Zahlungen](buchungen-und-steuererklaerung.md#jahreswechsel-zufluss). Ist der Abschlag in einer Endrechnung bereits abgezogen, ziehe ihn in der Prüfung nicht erneut vom ausgewiesenen Rest ab. Eine erwartete Anzahlung oder ein unzugeordneter Betrag reicht nicht aus. [§ 14 Abs. 5 UStG](https://www.gesetze-im-internet.de/ustg_1980/__14.html) · [UStAE 13.5 zur Anzahlung](https://ao.bundesfinanzministerium.de/usth/2024/A-Umsatzsteuergesetz/IV-Steuer-und-Vorsteuer/Paragraf-13/inhalt.html) · [BFH zur Bestimmtheit](https://www.bundesfinanzhof.de/de/entscheidung/entscheidungen-online/detail/STRE202520081/).

**Raten und Teilleistungen sind verschieden.** Mehrere Zahlungen oder Rechnungspositionen machen aus einer einmaligen Leistung keine Teilleistungen. Bei echten Teilleistungen müssen wirtschaftlich teilbare, gesondert vergütete Leistungen vorliegen; die Leistungsausführung bzw. ein zugehöriger Abschlag ist je Teil zu prüfen. Sind tatsächlich mehrere eigenständige Leistungen abgerechnet, prüfe ebenfalls die jeweiligen Leistungszeitpunkte. Für Entgeltänderungen, Stornos, Fremdwährungen, [Vorsteuer](#vorsteuer) und [Reverse Charge](#reverse-charge) gelten eigene Regeln. [BFH zu Raten und Teilleistungen](https://www.bundesfinanzhof.de/de/entscheidung/entscheidungen-online/detail/STRE202210089/) · [§ 17 UStG zu Entgeltänderungen](https://www.gesetze-im-internet.de/ustg_1980/__17.html).

**Ein Methodenwechsel ändert nicht rückwirkend die bereits ausgeführte Leistung:** Eine noch offene Leistung aus einem Ist-Jahr bleibt bei späterer Vereinnahmung Ist; eine im Soll-Jahr ausgeführte Leistung wird beim späteren Geldzufluss nicht ein zweites Mal besteuert. Eine damals eventuell unterbliebene Erklärung ist separat zu klären. Maßgeblich ist die für den USt-Unternehmer bzw. den von der Gestattung betroffenen Betrieb geltende Methode, nicht automatisch die aktuelle Programmeinstellung. [§ 2 UStG](https://www.gesetze-im-internet.de/ustg_1980/__2.html) · [§ 20 UStG](https://www.gesetze-im-internet.de/ustg_1980/__20.html) · [UStAE 13.6 Abs. 3 zum Wechsel](https://ao.bundesfinanzministerium.de/usth/2024/A-Umsatzsteuergesetz/IV-Steuer-und-Vorsteuer/Paragraf-13/inhalt.html).

**Bedienung in FinanzDesk:** [Ausgangsrechnungen über den Jahreswechsel prüfen](../bedienung/steueruebertragung.md#jahreswechsel-ausgangsrechnungen).

<a id="berichtigung"></a>

## Berichtigung einer Rechnung oder ihres Entgelts

Unterscheide einen Formfehler vom tatsächlich geänderten Entgelt.
Ein falscher Rechnungstext ändert für sich genommen keine Zahlung.
Bei einer Änderung der umsatzsteuerlichen Bemessungsgrundlage prüfst
du die Berichtigung auf beiden betroffenen Seiten und in der
maßgeblichen Periode. Maßgeblich ist grundsätzlich die Periode, in der
die Änderung eingetreten ist, nicht pauschal der Monat der
ursprünglichen Rechnung. Bei unzutreffendem Steuerausweis oder
Rückabwicklung gelten die jeweiligen Sonderregeln.

[§ 17 UStG: Änderung der Bemessungsgrundlage](https://www.gesetze-im-internet.de/ustg_1980/__17.html) · [§ 14c UStG: unrichtiger oder unberechtigter Steuerausweis](https://www.gesetze-im-internet.de/ustg_1980/__14c.html) · [Bedienung: Korrektur und Storno](../bedienung/rechnungen.md#rechnung-nach-ausgabe).

<a id="vorauszahlungssoll"></a>

## Vorauszahlungssoll ist nicht die Summe der Abbuchungen

Für den USt-Jahresabgleich zählt der Betrag aus den Voranmeldungen
oder Festsetzungen. Ob er an das Finanzamt bezahlt, erstattet oder
verrechnet wurde, ist eine zweite Frage. Beispiel: 1.200 € Jahressteuer
und 1.000 € Vorauszahlungssoll ergeben 200 € verbleibende Jahressteuer
im Abgleich. Wenn erst 800 € der Vorauszahlungen bezahlt wurden, darfst
du deshalb nicht 800 € als Vorauszahlungssoll eintragen; offene
Vorauszahlungen sind getrennt nachzuhalten.

[§ 18 Abs. 3 und 4 UStG: Jahreserklärung und Unterschiedsbetrag](https://www.gesetze-im-internet.de/ustg_1980/__18.html) · [Bedienung: Jahresabgleich](../bedienung/umsatzsteuer.md#jahresabgleich).

<a id="fremdwaehrung"></a>

## Fremdwährung für die Umsatzsteuer umrechnen

Für die Umsatzsteuer sieht § 16 Abs. 6 UStG grundsätzlich die vom
Bundesfinanzministerium veröffentlichten Monatsdurchschnittskurse vor,
je nach Entstehungstatbestand für Leistungs- oder Zahlungsmonat. Eine
abweichende Umrechnung nach Tageskurs ist unter Voraussetzungen mit
Gestattung des Finanzamts möglich. Der EZB-Tageskurs im Buchungsjournal und
der tatsächlich gezahlte Eurobetrag können gut für den Abgleich sein, sind
aber kein automatischer Ersatz für den umsatzsteuerlich benötigten Wert.

Grundlage: [§ 16 Abs. 6 UStG](https://www.gesetze-im-internet.de/ustg_1980/__16.html).

Für Sonderverfahren wie OSS enthält § 16 Abs. 6 eigene Kursregeln. Prüfe deshalb zuerst, ob überhaupt die gewöhnliche Monatskursregel anwendbar ist.

**Bedienung in FinanzDesk:** [Den steuerlichen Wechselkurs belegen](../bedienung/umsatzsteuer.md#fremdwaehrung).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
