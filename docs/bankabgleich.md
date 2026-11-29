# Bankabgleich

## Einen Kontoauszug einlesen

Importiere die Datei beim richtigen Konto und prüfe Vorschau, Zeitraum und
Summen. Ein eingelesener Kontoauszug ist noch keine Buchung. Ein gekürzter
Export zeigt einzelne Umsätze, belegt aber nicht zwingend einen lückenlosen
Zeitraum. Bei überlappenden Exporten prüfst du die Hinweise zu Dubletten;
zwei tatsächlich getrennte, gleich hohe Abbuchungen sind nicht automatisch
dieselbe Zahlung.

Vergleiche bei einem vollständigen Export Anfangs- und Endsaldo sowie die
Summe der Bewegungen. Verwende Bankreferenzen, Betrag, Datum und Text
zusammen; identische Beträge am gleichen Tag können echte Einzelzahlungen
sein. Hebe den Originalexport getrennt vom Journal auf, wenn er als
Zahlungsnachweis dient.

<a id="zuordnen"></a>

## Einen Umsatz richtig zuordnen

- **Buchung existiert:** Verknüpfe den Umsatz mit dem bestehenden Eintrag.
- **Buchung fehlt:** Erstelle aus dem Umsatz einen Entwurf und prüfe die Angaben
  vor dem Speichern.
- **Eine Überweisung für mehrere Rechnungen:** Ordne den Zahlungsbetrag den
  betroffenen Buchungen in Teilbeträgen zu. Der ursprüngliche Bankumsatz
  bleibt einmal bestehen.
- **Mehrere Zahlungen für eine Rechnung:** Verknüpfe die tatsächlichen Zahlungen
  nach und nach. Lass die Rechnung offen oder teilbezahlt, solange noch ein
  Betrag fehlt.
- **Erstattung:** Prüfe die Verbindung zum ursprünglichen Kauf, statt die
  Gutschrift automatisch als neue betriebliche Einnahme zu behandeln.
- **Eigenes Konto oder Bargeld:** Eine Bewegung zwischen eigenen Konten
  oder eine Abhebung zeigt zunächst einen Geldfluss, nicht automatisch
  eine zusätzliche Ausgabe.

Beispiel: Eine Überweisung über 150 EUR bezahlt zwei Rechnungen über
100 und 50 EUR. Verteile den einen Kontoumsatz auf die beiden Rechnungen.
Erfasse keine zusätzliche Einnahme über 150 EUR.

Bei Rückzahlungen zuerst die Ausgangszahlung nach Betrag, Händler und
Belegbezug suchen. Eine Teilrückzahlung verändert die tatsächlich
verbliebene Belastung. Ob dabei auch ein bisheriger Vorsteuerabzug zu
korrigieren ist, prüfst du separat nach [§ 17 UStG](https://www.gesetze-im-internet.de/ustg_1980/__17.html).
Wenn ein Beleg fehlt, aber eine Zahlung sicher ist, ist das kein Grund,
ein zweites Mal zu buchen.

<a id="umbuchungen"></a>

## Umbuchungen, Zahlungsdienste und Bargeld

Eine Aufladung des eigenen PayPal-Guthabens und der spätere Einkauf sind
verschiedene Geldbewegungen, aber nicht zwei Ausgaben. Verfolge den Weg
vom finanzierenden Konto über den Zahlungsdienst zur tatsächlichen Zahlung.
Behandle Kontotransfers weder als Betriebseinnahme noch als Betriebsausgabe.
Eine Bargeldabhebung ist zunächst ebenfalls nur ein Wechsel des Zahlungswegs.
Erfasse einen späteren belegten Bargeldkauf nicht zusätzlich als Ausgabe,
wenn du ihn bereits in einer sachlich dokumentierten Sammelposition erfasst
hast. Ohne Aufschlüsselung leite aus einer Abhebung keine betrieblichen
Einzelkosten oder Vorsteuer ab.

<a id="plattformauszahlungen"></a>

## Plattformauszahlungen und Gebühren

Halte Plattformabrechnung, Originalwährung, Verfügbarkeit des Guthabens und
Auszahlungsweg getrennt fest. Ein Auszahlungsbeleg kann der geeignete Nachweis
für einen eindeutig belegten Auszahlungsbetrag sein. Wenn eine Abrechnung
die Aufschlüsselung liefert, lässt sich zum Beispiel ein Honorar von
500 € abzüglich 40 € Plattformgebühr mit der Auszahlung von 460 € abgleichen.
Die 460 € dürfen nicht noch einmal als zusätzlicher Erlös neben dem
Honorar auftauchen. Fehlt die Aufschlüsselung, ergänze keine Gebühren auf
Verdacht; kläre mit Vertrag und verfügbarer Abrechnung, welches Leistungs-
und Zahlungsmodell vorliegt. Je nach Verfügungsmöglichkeit kann ein
Plattformguthaben steuerlich schon vor dem Banktransfer zugeflossen sein.

Die Plattform kann Vertragspartner oder nur Vermittler sein. Der Name im
Kontoauszug allein entscheidet das nicht. Prüfe den Beleg bzw. Vertrag und
bei Auslandsgebühren den [Leistungsort und Reverse Charge](umsatzsteuer.md#reverse-charge).
Grundlagen: [§ 4 EStG](https://www.gesetze-im-internet.de/estg/__4.html),
[§ 11 EStG](https://www.gesetze-im-internet.de/estg/__11.html).

<a id="serien-und-regeln"></a>

## Wiederkehrende Zahlungen und Vorschläge

Eine erwartete Serienzahlung ist ein Planwert. Erst ein tatsächlicher Umsatz
oder ein belegter Zahlungsvorgang gehört ins Journal. Regeln für bekannte
Partner können beim Zuordnen helfen; der Partnername allein macht einen
Vorgang nicht betrieblich. Prüfe vor allem bei Zahlungsdienstleistern den
Verwendungszweck und nach Möglichkeit den Beleg.

Wiederkehrende Beträge können sich ändern, erstattet werden oder in ein
anderes Steuerjahr fallen. Eine Regel darf Kategorien vorschlagen, zieht
aber keine steuerliche Folgerung aus einem wiederkehrenden Namen allein.

[Zum Handbuch](user-guide.md) · [Zum Changelog](../CHANGELOG.md)
