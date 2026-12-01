# Bedienung · Umsatzsteuer in FinanzDesk

Die Buchung hält die Originalbelege fest. Die Periodenprüfung dokumentiert den steuerlich geprüften Monatswert. Eine Übertragungsmarkierung hält fest, dass du den Wert in deiner Steuersoftware übernommen hast. Keiner dieser Schritte reicht eine Voranmeldung ein.

<a id="ust-faelle"></a>

## USt-Typ und Steuerperiode auswählen

Öffne die betreffende Buchung und kontrolliere Buchhaltungsbereich, Belegwerte und USt-Typ. Ist die Einordnung ungeklärt, lass sie offen. Wähle in **Umsatzsteuer-Perioden prüfen** Monat und passende Position erst nach der Prüfung. Übernimm nicht jeden Beleg ohne Steuerausweis als steuerfreien Umsatz.

**Steuerliche Einordnung:** [Steuerfrei, nicht steuerbar oder Nullsteuersatz?](../steuerliche-einordnung/umsatzsteuer.md#ust-faelle).

<a id="beleg-ust-und-vorsteuer"></a>

## Beleg-USt behalten und den Abzugsbetrag eintragen

Bei einer nicht aufgeteilten betrieblichen EUR-Ausgabe steht im Buchungsformular **Geprüfte abziehbare Vorsteuer in EUR**. Lasse das Feld leer, wenn du bei der bisherigen Ableitung bleiben willst. Trage 0,00 € ein, wenn ausdrücklich keine Vorsteuer abgezogen werden soll. Ein geprüfter Teilbetrag ist eine eigene Entscheidung. Bei geteilten Belegen und Reverse Charge nutze die Periodenprüfung.

**Beispiel:** Die Rechnung zeigt 119 € brutto, 19 % und 19 € USt. Ist kein Abzug zulässig, trage 0,00 € als geprüften Abzug ein. Ändere nicht den Belegsatz auf 0 %. Bei voll betrieblicher Nutzung schlägt FinanzDesk hier 119 € Aufwand und keine separate Vorsteuer vor. Zahlung, Originalbetrag und Bankzuordnung bleiben erhalten.

Im Journal bedeutet **Vorsteuer 0,00 € · USt-Periode offen**, dass eine Nullentscheidung in der Buchung steht, die zugehörige Periodenprüfung aber nicht abschließend bestätigt ist. **Vorsteuer geprüft · nicht abziehbar** bezeichnet die gültige, bestätigte Periodenentscheidung zum Nichtabzug. Der Hinweis ersetzt nicht den zugrunde liegenden USt-Typ und legt ihn nicht auf „Inland“ fest. Nach Änderungen an der Prüfgrundlage kontrolliere die Bestätigung erneut.

**Steuerliche Einordnung:** [Wann ist 0,00 € eine geprüfte Entscheidung?](../steuerliche-einordnung/umsatzsteuer.md#beleg-ust-und-vorsteuer).

<a id="kleinunternehmer"></a>

## Jahresstatus prüfen

Prüfe die für das Jahr geltenden Angaben zum Betrieb, bevor du eine Ausgangsrechnung erstellst. Kontrolliere in der Vorschau, dass Steuerausweis und Befreiungshinweis zum geklärten Fall passen. Eine fehlende USt-IdNr. oder eine weitere Tätigkeit in einem anderen FinanzDesk-Bereich ändert den Status nicht von selbst.

Die aktuellen Stammdaten sind kein Nachweis für frühere Zeiträume. Ohne dokumentierte Abzugsentscheidung schlägt FinanzDesk für eine als Kleinunternehmer geführte Tätigkeit aus Beleg-USt keine abziehbare Vorsteuer vor. Prüfe den tatsächlich geltenden Status und den Abzug für den betreffenden Zeitraum. Erfasse einen historischen Sonderfall nur nach Prüfung des Nachweises. Bestätigte ältere Entscheidungen werden durch den geänderten Vorschlag nicht überschrieben; Originalbeleg und Zahlung bleiben erhalten.

**Steuerliche Einordnung:** [Welcher Umsatz ist für die Grenzen maßgeblich?](../steuerliche-einordnung/umsatzsteuer.md#kleinunternehmer).

<a id="leistungsort"></a>

## Eine Auslandsleistung dokumentieren

Vergleiche den Vertragspartner auf der Rechnung mit Auftrag und Leistungsbeschreibung. Halte Rolle des Empfängers, Land und gegebenenfalls empfangende Betriebsstätte fest. Unterscheide den Kunden vom Zahlungsdienstleister; den Kontoeingang in EUR trägst du unabhängig davon ein. Ist der Fall ungeklärt, halte die Rückfrage in der Buchungsnotiz fest.

**Steuerliche Einordnung:** [Wie wird der Leistungsort bestimmt?](../steuerliche-einordnung/umsatzsteuer.md#leistungsort).

<a id="reverse-charge"></a>

## Geschuldete Steuer und Vorsteuer getrennt erfassen

Wähle in der Periodenprüfung für die bezogene Auslandsdienstleistung die passende §-13b-Position. Erfasse Nettobetrag, geschuldete Steuer, Nachweis und **Abziehbare Vorsteuer zu § 13b, EUR**. Bei 100 € netto und 19 € geschuldeter Steuer steht in diesem letzten Feld je nach geprüftem Abzug z. B. 19 € oder 0 €. Kontrolliere beide Positionen nach der Bestätigung.

**Steuerliche Einordnung:** [Wann schuldet der Empfänger die Steuer?](../steuerliche-einordnung/umsatzsteuer.md#reverse-charge).

<a id="vorsteuer"></a>

## Vorsteuer für einen Einkauf prüfen

Vergleiche Empfänger, Steuerbetrag, Währung und Verwendung mit der Rechnung. Öffne bei geteilten Belegen die Periodenprüfung zur Buchung und dokumentiere dort die auf den geprüften Anteil entfallende Vorsteuer. Kostenaufteilung und Vorsteuerfreigabe sind getrennt. Fehlt der Nachweis, merke die Klärung vor; speichere keinen geratenen Betrag als bestätigt.

**Steuerliche Einordnung:** [Welche Voraussetzungen muss der Einkauf erfüllen?](../steuerliche-einordnung/umsatzsteuer.md#vorsteuer).

<a id="rechnungsanforderungen"></a>

## Angaben am Original kontrollieren

Öffne den Beleg aus der Ablage oder die Vorschau der Ausgangsrechnung. Vergleiche Aussteller, Empfänger, Nummer, Ausstellungs- und Leistungsdatum, Positionen, Entgelt, Steuerbetrag und Hinweise. Verknüpfe bei einer Berichtigung Original und Korrektur. Belasse Angaben, die aus dem Original nicht hervorgehen, bis zur Klärung offen.

**Steuerliche Einordnung:** [Welche Angaben braucht eine Rechnung?](../steuerliche-einordnung/umsatzsteuer.md#rechnungsanforderungen).

<a id="kleinbetragsrechnung"></a>

## Einen Kleinbeleg erfassen

Übernimm die auf dem Bon angegebenen Positionen, Gesamtbetrag und Steuersätze. Ein fehlender Empfängername oder eine fehlende Rechnungsnummer wird nicht erfunden. Bei mehreren Steuersätzen arbeite mit der Aufschlüsselung auf dem Beleg, nicht mit einem pauschalen Satz auf die gesamte Summe.

**Steuerliche Einordnung:** [Wann reichen vereinfachte Rechnungsangaben?](../steuerliche-einordnung/umsatzsteuer.md#kleinbetragsrechnung).

<a id="steuerzeitpunkt"></a>

## Monatsposition bestätigen

Öffne **Umsatzsteuer-Perioden**, wähle Jahr und Bereich und öffne die Buchung. Prüfe Monat, Position, Netto- und Steuerbetrag und den datierten Nachweis. Bei vorgeschlagenen Ist-Perioden bestätigst du die jeweiligen Zahlungseingänge je Monat. In **Bestätigungen** kannst du Monat und Stand wieder nachlesen. **Als übertragen markieren** erst verwenden, wenn der Wert tatsächlich übernommen wurde; bei **Erneut prüfen** die geänderte Grundlage kontrollieren.

Ein späterer Storno- oder Korrekturbeleg entfernt eine bereits bestätigte positive Originalposition nicht, solange sich ihre Grundlage nicht geändert hat. FinanzDesk leitet daraus weder eine Rückzahlung noch eine neue USt-Periode ab. Beleg, tatsächlichen Rückfluss und steuerliche Berichtigung im zutreffenden Zeitraum getrennt prüfen. [§ 17 UStG](https://www.gesetze-im-internet.de/ustg_1980/__17.html).

**Steuerliche Einordnung:** [Ist für die Umsatzsteuer Leistung oder Zahlung maßgeblich?](../steuerliche-einordnung/umsatzsteuer.md#steuerzeitpunkt).

<a id="jahresabgleich"></a>

## Jahressteuer, Vorauszahlungssoll und Ausgleich abgleichen

Öffne in der USt-Jahresansicht den **Jahresabgleich**. Wähle als
Grundlage entweder die Summe aus geprüften Positionen oder den belegten
Jahresbetrag aus der Erklärung beziehungsweise der Festsetzung. Erfasse
das Vorauszahlungssoll aus den Voranmeldungen oder als belegte Summe.
Bei einer geänderten Jahresfestsetzung dokumentiere den bisherigen
festgesetzten Betrag gesondert.

Ordne tatsächlich geleistete Zahlungen oder empfangene Erstattungen
erst im Bereich für den Ausgleich zu. Eine Verrechnung ohne Kontoumsatz
dokumentierst du als solche. Positive Beträge bedeuten in diesem
Abgleich eine Zahlung ans Finanzamt, negative eine Erstattung oder ein
Guthaben. Die Zuordnung ersetzt keine Zahlung und ändert nicht ihr EÜR-Jahr.

[Steuerliche Einordnung: Vorauszahlungssoll und Geldfluss](../steuerliche-einordnung/umsatzsteuer.md#vorauszahlungssoll).

<a id="fremdwaehrung"></a>

## Den steuerlichen Wechselkurs belegen

Lass Originalbetrag und tatsächlichen EUR-Kontobetrag unverändert. Bei einer Auslandsdienstleistung in Fremdwährung erfasst du in der Periodenprüfung Quelle, Kursmonat oder Kurstag und steuerlichen Wechselkurs. FinanzDesk fragt nach dem Betrag in Fremdwährung für **1 EUR**. Beispiel: Bei einem fiktiven Kurs von 1,25 USD je EUR entsprechen 125 USD genau 100 EUR. Trage nicht den Kehrwert 0,80 oder den EUR-Gesamtbetrag als Kurs ein.

Auch bei einer gewöhnlichen inländischen Rechnung in Fremdwährung kann der belegte EUR-Zahlungsbetrag vom USt-Wert abweichen. FinanzDesk schlägt den Kontobetrag in diesem Fall nicht als USt-Bemessungsgrundlage oder Vorsteuerbetrag vor. Erfasse den für die jeweilige Periode geprüften EUR-Wert unter **Umsatzsteuer-Perioden** und dokumentiere die Umrechnung im Nachweis. Das ändert Originallaut, EUR-Zahlungsbetrag oder EÜR-Zufluss nicht. Kein Eingang in der Rechnungswährung muss erfunden werden, wenn nur die EUR-Gutschrift belegt ist. Bei Raten bestätige den in Rechnungswährung getilgten Teil aus dem Zahlungsnachweis; dies ist keine zusätzliche Zahlung.

**Steuerliche Einordnung:** [Welcher Kurs gilt für die Umsatzsteuer?](../steuerliche-einordnung/umsatzsteuer.md#fremdwaehrung).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
