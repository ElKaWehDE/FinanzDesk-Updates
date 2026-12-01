# Bedienung · Assistenz, Datenschutz und Darstellung

<a id="assistenz"></a>

## Assistenz-Schnittstelle

Unter **Einstellungen → Assistenz-Schnittstelle** wählst du eine Freigabe
direkt neben ihrer Beschreibung aus. Mit **Freigabe speichern** legst du
fest, was andere Programme unter demselben Windows-Konto lesen oder
bearbeiten dürfen.
Standardmäßig ist der Zugriff aus. In der öffentlichen Version sind
ausgewählte Felder des Einrichtungsentwurfs bearbeitbar; das Projekt legst
du weiterhin selbst an. Du kannst zusätzlich die Buchungsansichten
ausdrücklich freigeben. Dazu gehören sichtbare Werte im Journal, in der
geöffneten Buchung und in der Prüfliste. Die Bearbeitungsfreigabe erlaubt
das Vorausfüllen von Kategorie, Unterkategorie und Beschreibung. In diesem
Modus speicherst du selbst. Steuer-IDs, Geburtsdaten, vorhandene persönliche
Notizen und Belegdateien werden nicht ausgegeben.

Mit **Buchungsänderungen nach Bestätigung speichern** (ab 0.56.0)
kann die Assistenz für bestehende Buchungen außerdem USt-Typ und
Prüfstatus vorschlagen, die Buchungsnotiz ergänzen oder einen Nachweis speichern und
verknüpfen. Unterstützt werden PDF und ab 0.57.0 auch JPEG. Prüfe die
konkreten Änderungen im FinanzDesk-Dialog. Ohne
deine Bestätigung bleibt das Projekt unverändert. Dieselbe Datei wird
nicht mehrfach angelegt, wenn sie zu mehreren Buchungen gehört. Beleg- und
Zahlbeträge sowie Bankzuordnungen kann die Assistenz nicht ändern. Alte Freigaben werden
nicht automatisch erweitert.

Ab 0.60.0 kann die Assistenz nach Freigabe die [geprüfte abziehbare
Vorsteuer](umsatzsteuer.md#beleg-ust-und-vorsteuer) speichern und
Buchungsnotizen ergänzen. Die Vorschau zeigt nur den neuen Notiztext (bis zu
4.000 Zeichen), nicht die bisherige Notiz. Beide bleiben in der Buchung
erhalten. [Wann ist Vorsteuer abziehbar?](../steuerliche-einordnung/umsatzsteuer.md#vorsteuer)

Ab 0.58.0 kannst du bis zu 25 Buchungen in einer Sammelfreigabe prüfen.
Die scrollbare Vorschau zeigt den Nachweis einmal und gliedert die
Änderungen nach Buchung. Ab 0.58.1 stehen pro geändertem Feld „Bisher“
und „Neu“ in getrennten Zeilen. Dadurch lassen sich auch längere Texte
vergleichen.
Ändert sich eine der Buchungen vor dem Speichern, wird die gesamte
Freigabe abgebrochen und muss neu vorbereitet werden.

Ab 0.57.0 kann die Assistenz auch eine bestehende gemeinsame
Einkommensteuer-Vorauszahlung unter **Behördenzahlungen und Vorsorge**
zuordnen. Prüfe die beiden Personen, das Bezugsjahr und die getrennten
Beträge für Einkommensteuer und Solidaritätszuschlag. Beide Beträge müssen
den bestätigten Zahlbetrag ergeben. Der Steuerblick übernimmt die fachliche
Zuordnung einmalig; bestehende Schätzungen werden nicht addiert. [Welche Bestandteile einer Vorauszahlung zählen?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#vorauszahlungen)

Die Verbindung zu FinanzDesk läuft auf dem Rechner. Das bedeutet nicht,
dass ein angeschlossenes Programm ebenfalls rein lokal arbeitet. Ein
Cloud-Dienst kann über seinen Client die dort gelesenen Daten verarbeiten.
Prüfe deshalb Anbieter und Freigabe. Schalte den Zugriff anschließend
wieder aus; damit werden bereits gelesene Daten nicht zurückgeholt.

**Lesen oder bearbeiten?** Eine Lesefreigabe genügt, um sichtbare Inhalte
gemeinsam zu besprechen. Verwende Bearbeiten nur, wenn der Client
tatsächlich unterstützte Felder vorbereiten soll. Prüfe vorgeschlagene
Änderungen vor dem Speichern. Eine Kategorie oder ein Textvorschlag
ist keine eigenständige steuerliche Prüfung. Schließe die Freigabe
nach Gebrauch, insbesondere auf einem gemeinsam genutzten Rechner.

<a id="dokumentenerkennung"></a>

### Lokale Dokumentenerkennung

Die optionale KI für Belege ist unabhängig von der Assistenz-Schnittstelle.
Derartige Erkennungsvorschläge werden im Programm angezeigt und sollten
mit Dokument und Zahlung abgeglichen werden. Ein automatisch ausgewählter
Wert ersetzt keine manuelle Kontrolle.

Öffne **Einstellungen → Dokumentenerkennung** und richte auf diesem Gerät
ein Modell ein. Der Download lädt Modell und Laufzeit, keine Beleginhalte.
Die **Modellgröße** bestimmt Speicherbedarf und die für diesen Rechner
nutzbare Modellstufe. Beginne mit **Automatisch**. Ist für das bevorzugte
Modell nicht genug freier Arbeitsspeicher verfügbar, kann FinanzDesk auf
ein installiertes kleineres Modell ausweichen.

Mit **Rechenleistung während der Analyse** wählst du, wie viel Rechenzeit
die Erkennung beanspruchen darf. Wenn du währenddessen weiterbuchst und
der Rechner schlecht reagiert, reduziere den Wert; das ist auch während
einer Analyse möglich. Wenn du neue Belege vor der Analyse erst sichten
willst, schalte **Neue Dokumente nach dem Import automatisch lokal
analysieren** aus und starte die Erkennung bei Bedarf manuell.

Vergleiche auch bei guter Erkennung Rechnungsempfänger, Währung und
Steuerart. Das Ergebnis einer Texterkennung ist keine Kopie des Originals.
Bewahre das ursprüngliche Dokument auf, auch wenn die Erkennung alle
Felder plausibel ausgefüllt hat.

<a id="darstellung"></a>

## Hell-, Dunkelmodus und Designprofile

Unter **Einstellungen → Darstellung** wählst du Hell, Dunkel oder die
Windows-Vorgabe. In den Designprofilen kannst du die Farben live
ausprobieren und ein Profil unter einem eigenen Namen speichern.
Darstellungsoptionen gelten auf diesem Windows-Konto. Sie verändern keine
Buchungswerte, Projektdaten oder Rechnungs-PDFs.

Speichere erst, wenn Text, Hinweise und Bedienelemente in der Live-Vorschau
gut zu erkennen sind. Ein anderes Windows-Konto benötigt sein eigenes
Profil. Die Darstellung ändert keine fachliche Bedeutung: Ein farblich
hervorgehobener Prüfhinweis bleibt offen, bis du ihn tatsächlich bearbeitest.

1. Wähle unter **Designprofile** ein bestehendes Profil zum Bearbeiten
   oder **Neues Profil**.
2. Gib ihm einen eindeutigen Namen. Jede Palette hat eigene Farben;
   **Hell ansehen** und **Dunkel ansehen** wechseln nur die Vorschau.
3. Wähle **Speichern und verwenden**, wenn beide Paletten gut lesbar sind.
   Unter **Gespeicherte Designs** aktiviert **Verwenden** ein anderes Profil,
   ohne seine Farben zu bearbeiten. **FinanzDesk-Standard** stellt die
   normalen Farben wieder her.

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
