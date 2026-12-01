# Bedienung · Bankabgleich

<a id="kontoauszug"></a>

## Einen Kontoauszug einlesen

Importiere die Datei beim richtigen Konto und prüfe Vorschau, Zeitraum und
Summen. Ein eingelesener Kontoauszug ist noch keine Buchung. Ein gekürzter
Export zeigt einzelne Umsätze, belegt aber nicht zwingend einen lückenlosen
Zeitraum. Bei überlappenden Exporten prüfst du die Hinweise zu Dubletten;
zwei tatsächlich getrennte, gleich hohe Abbuchungen sind nicht automatisch
dieselbe Zahlung.

Ist eine Vorschau abgelaufen oder wechselst du das Konto, wähle die
CSV-Datei erneut. Bei einer Datei über 16 MiB exportierst du in der Bank
einen kürzeren Zeitraum.

Beim Comdirect-Import ersetzt eine gebuchte Bewegung eine frühere Vormerkung
nur bei eindeutiger Übereinstimmung von Betrag, Vorgangsart und Banktext.
Andere Beleg- oder Zahlungsreferenzen bleiben getrennt. Melden sich bei
einem Export doppelte Spalten, Daten ohne Spaltenüberschrift oder eine
ungültige Wertstellung, exportiere den Auszug möglichst erneut direkt bei
der Bank. FinanzDesk übernimmt den fehlerhaften Auszug nicht teilweise.

Vergleiche bei einem vollständigen Export Anfangs- und Endsaldo sowie die
Summe der Bewegungen. Verwende Bankreferenzen, Betrag, Datum und Text
zusammen; identische Beträge am gleichen Tag können echte Einzelzahlungen
sein. Hebe den Originalexport getrennt vom Journal auf, wenn er als
Zahlungsnachweis dient.

<a id="zuordnen"></a>

## Eine oder mehrere Zahlungen zuordnen

Der Bankabgleich ist freiwillig: Er hilft, fehlende oder doppelte Buchungen
zu erkennen und Zahlungsdaten zu übernehmen. Berichte und Steuerübergabe
verwenden die erfassten Zahlungsdaten der Buchung; dafür ist kein
Kontoauszug-Import erforderlich. Zahlungen kannst du auch [direkt an der
Buchung erfassen](buchungen-und-belege.md#datum-und-waehrung).

Wenn ein Bankumsatz mehrere Rechnungen bezahlt, öffne **Sammelzahlung
zuordnen**. Suche die vorhandenen Rechnungen oder Buchungen, wähle sie aus
und verteile den EUR-Zahlbetrag. Beispiel: Eine Gutschrift über 350 € deckt
eine Rechnung über 200 € und eine über 150 €. Ordne einmal 200 € und einmal
150 € zu; der Kontoauszug enthält weiterhin genau eine Gutschrift. Wird
eine der Rechnungen nur teilweise bezahlt, lass den Rest in der Rechnung
offen. Vergleiche bei Fremdwährung den belegten EUR-Eingang mit der
Abrechnung und dokumentiere den Grund der Aufteilung.

Eine **Sammelzahlung** verteilt die Kontobewegung auf vorhandene Vorgänge.
Bei **geteilten Kosten** verteilst du dagegen einen gemeinsamen
Originalvorgang auf Bereiche oder Personen. Öffne am noch unzugeordneten
Umsatz **Weitere Aktionen (⋯) → Auf Bereiche und Personen verteilen …**.
Der Umsatz wird in die neue Buchung übernommen und der Aufteilungsblock ist
bereits geöffnet. Siehe [Buchungsaufteilung und Kostenzurechnung](buchungen-und-belege.md#schnellaufteilung).

**Buchung vorhanden:** Verknüpfe den Umsatz mit ihr. **Buchung fehlt:** Lege aus dem Umsatz einen Entwurf an und prüfe ihn vor dem Speichern. **Mehrere Rechnungen:** Verteile die Zahlung auf die vorhandenen Buchungen. Bei einer Überweisung von 150 € für zwei Rechnungen über 100 € und 50 € muss danach kein Rest bleiben. Der Bankumsatz bleibt einmal erhalten.

Bei Teilzahlungen verknüpfst du die tatsächlichen Eingänge nacheinander; bis zur vollständigen Zahlung bleibt ein Rest. Bei einer Erstattung suchst du die Ausgangsbuchung anhand von Beleg, Händler und Betrag. Ein fehlender Beleg ist kein Grund, eine sichere Zahlung noch einmal zu erfassen.

**Steuerliche Einordnung:** [Zahlung, Rechnung und Erstattung auseinanderhalten](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#zuordnen).

<a id="umbuchungen"></a>

### Wenn der Auszug von der Buchung abweicht

Der Bankabgleich ist freiwillig. Ein abweichender Kontoumsatz kann einen
Prüfhinweis auslösen. Er ersetzt weder die erfasste Zahlung einer
Vorauszahlung noch Datum oder Betrag bei der Änderung einer Aufteilung.
Eine bereits bestätigte Erstattung bleibt mit dem gespeicherten Datum und
Betrag sichtbar. Du kannst einen sicher belegten Geldeingang auch
[direkt mit seinen Ausgaben verknüpfen](buchungen-und-belege.md#erstattung-einer-ausgabe-zuordnen).

<a id="geldbewegungen"></a>

## Eigenüberträge, Bargeld und Gutschriften prüfen

Unter **Geldbewegungen und Erstattungen prüfen** wählst du die Art des
Vorgangs und, wenn vorhanden, die beteiligten Kontoumsätze. Für eine
unbare Gutschrift gibst du Datum und Betrag laut Nachweis an, nicht das
Datum oder den Betrag eines ähnlichen Umsatzes. Verteile nur den
nachvollziehbar erstatteten Teil auf die zugehörigen Kosten. Trage eine
Gebühr nur ein, wenn sie separat belegt ist. Vor der Bestätigung zeigt
die Vorschau, was zugeordnet wird. Im Verlauf kann eine zu prüfende
Zuordnung begründet wieder geöffnet werden; der Auszug bleibt erhalten.

Verfolge die Bewegung zwischen den eigenen Konten, etwa vom Bankkonto auf ein eigenes Zahlungsdienstkonto. Eine Abhebung und ein späterer Barkauf sind ebenfalls verschiedene Vorgänge. Verknüpfe für den Kauf den Kassenbeleg; leite aus der Abhebung keine einzelnen Kosten ab.

**Steuerliche Einordnung:** [Eigenüberträge und Plattformabrechnungen einordnen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#umbuchungen).

<a id="sammelerfassung"></a>

## Sichere Bankumsätze gesammelt erfassen

In der **Geprüften Sammelerfassung** bearbeitest du belegte neue
EUR-Vorgänge aus dem Auszug. Sieh dir Zuordnung, Richtung und Betrag
je Zeile an und wähle nur die sicheren Fälle. Prüfe insbesondere, ob
bereits eine Buchung existiert. Mit **Beleg fehlt** merkst du den
Klärungsbedarf vor, ohne dafür eine neue Buchung anzulegen. Wiederkehrende
Beträge, Zahlungspartner oder ein privates Konto reichen allein nicht
für die Einordnung.

[Steuerliche Einordnung einer Buchung](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#buchungen-einordnen).

<a id="plattformauszahlungen"></a>

## Plattformauszahlung mit der Abrechnung abgleichen

Bei einer detaillierten Plattformabrechnung erfasse nachweisbare
Einzelpositionen getrennt von der Auszahlung. Gibt es nur einen
Auszahlungsbeleg, verwende diesen Modus und dokumentiere die belegte
Auszahlung. Ergänze keine geschätzten Gebühren nur, um einen Unterschied
zum erwarteten Umrechnungskurs zu erklären. Sobald eine bessere Abrechnung
vorliegt, prüfe denselben Vorgang erneut statt eine zweite Einnahme
anzulegen.

Beispiel: Die Abrechnung zeigt Honorar 500 €, Gebühr 40 €, Auszahlung 460 €. Gleiche die 460 € mit dem Bankumsatz ab; buche sie nicht zusätzlich zum Honorar als weiteren Erlös. Prüfe Originalwährung und Verfügbarkeit des Guthabens. Fehlt die Abrechnung, dokumentiere die belegte Auszahlung und lass die unbekannte Aufteilung offen. Eine Differenz zum Referenzkurs ist kein Gebührennachweis.

**Steuerliche Einordnung:** [Eigenüberträge und Plattformabrechnungen einordnen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#umbuchungen).

<a id="serien-und-regeln"></a>

## Serienzahlungen kontrollieren

Regeln für bekannte Partner schlagen eine Einordnung vor. Prüfe bei jedem tatsächlichen Umsatz Betrag, Verwendungszweck, Jahr und gegebenenfalls Erstattungen. Eine erwartete Zahlung ist noch kein Geldfluss. Wiederverwendbare Nachweise lassen sich über die [Assistenz](assistenz-und-darstellung.md#assistenz) mit mehreren bestehenden Buchungen verbinden.

**Steuerliche Einordnung:** [Zahlung, Rechnung und Erstattung auseinanderhalten](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#zuordnen).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
