# Bankabgleich

## Einen Kontoauszug einlesen

Importiere die Datei beim richtigen Konto und prüfe Vorschau, Zeitraum und
Summen. Ein eingelesener Kontoauszug ist noch keine Buchung. Ein gekürzter
Export zeigt einzelne Umsätze, belegt aber nicht zwingend einen lückenlosen
Zeitraum. Bei überlappenden Exporten prüfst du die Hinweise zu Dubletten;
zwei tatsächlich getrennte, gleich hohe Abbuchungen sind nicht automatisch
dieselbe Zahlung.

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

<a id="serien-und-regeln"></a>

## Wiederkehrende Zahlungen und Vorschläge

Eine erwartete Serienzahlung ist ein Planwert. Erst ein tatsächlicher Umsatz
oder ein belegter Zahlungsvorgang gehört ins Journal. Regeln für bekannte
Partner können beim Zuordnen helfen; der Partnername allein macht einen
Vorgang nicht betrieblich. Prüfe vor allem bei Zahlungsdienstleistern den
Verwendungszweck und nach Möglichkeit den Beleg.

[Zum Handbuch](user-guide.md) · [Zum Änderungsprotokoll](../CHANGELOG.md)
