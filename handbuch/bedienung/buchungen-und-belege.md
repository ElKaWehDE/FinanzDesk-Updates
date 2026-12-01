# Bedienung · Buchungen und Belege

Beginne mit der Zahlung oder dem Originalbeleg. Prüfe zuerst, ob der Vorgang bereits im Journal steht. Eine weitere Datei zur selben Zahlung braucht meist eine Verknüpfung, keine zweite Buchung.

<a id="buchungen-einordnen"></a>

## Eine Zahlung einmal erfassen

**Neue Buchung** und **Buchung bearbeiten** verwenden dieselbe Eingabemaske.
Unter **Zuordnung und Aufteilung** wählst du einen Buchhaltungsbereich und,
falls erforderlich, den betrieblichen Anteil. FinanzDesk leitet daraus die
Verwendung und den privaten Rest ab. Sobald du mehrere Bereiche aufteilst,
gelten die Anteile aus dieser Aufteilung. Unter **Personenrollen** kannst du
im selben Schritt Rechnungsempfänger, zahlende oder empfangende Person und
betroffene Person angeben. Diese Rollen ändern keine Quoten.

<a id="offene-felder-in-der-buchungsmaske"></a>

### Offene Felder prüfen

Gelbe Felder weisen auf fehlende, widersprüchliche oder automatisch
übernommene Daten hin. Über dem Feld zeigt der Mauszeiger den Grund.
Mit dem Statusknopf neben der Abschnittsüberschrift öffnest du die Liste
aller Gründe, auch wenn der Abschnitt eingeklappt ist. Dort kannst du zu
einem Feld springen oder einen automatisch übernommenen Wert bestätigen.
Unbestätigte Vorschläge bleiben beim Speichern zur Prüfung offen.

**Zur Prüfung vormerken** ist für einen zusätzlichen manuellen Grund.
Diese Vormerkung ist unabhängig von offenen Feldern und von der Buchungsnotiz.
Bei einem festen USt-Typ folgt der Satz dem gewählten Typ. Ein abweichender
Altwert bleibt sichtbar, bis du die Korrektur ausdrücklich übernimmst.

Das **Buchungsjournal** zeigt die erfassten Vorgänge, nicht jeden Kontoauszug
und nicht jeden Rechnungsentwurf. Suche zuerst nach Datum, Name oder
Belegnummer. Existiert die Buchung bereits, ergänze dort den Nachweis oder
ordne den Bankumsatz zu. Lege keine zweite Buchung nur für die Datei oder
dieselbe Kartenzahlung an. Unter **Originalbuchungen** steht auch eine
aufgeteilte Zahlung einmal in derselben Tabelle. Die Zeile trägt den Hinweis
**Geteilt**; direkt darunter stehen die beteiligten Bereiche jeweils in
einer eigenen Zeile, jeweils mit ihrem Prozentsatz am Gesamtvorgang. Zur
Bearbeitung klickst du mit der rechten Maustaste in diese Zelle und wählst
**Aufteilung bearbeiten …**. Denselben Block findest du beim Öffnen der
Buchung. Der Reiter **Interne Verteilung** zeigt die Auswertungszeilen,
nicht zusätzliche Originalbuchungen.

Wähle im **Buchungsjournal** Einnahme oder Ausgabe, den Bereich und die private, betriebliche oder gemischte Nutzung. Ergänze Beschreibung und Kategorie so, dass du den Vorgang wiederfindest. Jahr-, Bereichs- und Statusfilter ändern nur die Ansicht.

Bei einer gemischten Telefonrechnung über 40 € bleibt die Zahlung 40 €. Dokumentiere etwa einen belegten betrieblichen Anteil von 50 %; erst die Auswertung trennt die Anteile. Bei der Aufteilung eines gemeinsamen Belegs müssen Bereichsanteile zusammen den Originalbeleg ergeben; Personenanteile innerhalb eines Bereichs ergeben zusammen 100 %. Der Vorsteuerabzug wird separat geprüft.

**Steuerliche Einordnung:** [Betrieblichen Anteil begründen](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#buchungen-einordnen).

<a id="schnellaufteilung"></a>

## Eine gemischte Ausgabe schnell aufteilen

Nutze **Aufteilung** in einer neuen oder geöffneten Buchung oder den
Rechtsklick auf **Buchhaltungsbereich** im Journal. Beim Rechtsklick werden
Belegdatum, Nummer und Betrag nur angezeigt. Für einen noch offenen
Kontoumsatz führt **Auf Bereiche und Personen verteilen …** aus dem
Bankabgleich zur neuen Buchung. Wähle unter **Aufteilen nach** die
**Schnellaufteilung**. Zwei Angaben genügen für die Verteilung:

1. **Beteiligte Betriebe:** Wähle alle Buchhaltungsbereiche, denen die
   betrieblichen Kosten tatsächlich zuzurechnen sind.
2. **Betrieblicher Anteil der gesamten Ausgabe:** Gib die Quote für den
   ganzen Beleg ein, nicht eine Quote pro Betrieb.

Bei 80 % und den Betrieben A und B zeigt die Vorschau **40 % A · 40 % B ·
20 % privat**. Bei einer Rechnung über 119,00 € sind das 47,60 €, 47,60 €
und 23,80 €. Die Aufteilung erhält Netto, Beleg-USt und Brutto bis auf
den Cent; ein unteilbarer Restcent wird einem Anteil zugerechnet. Für
einen privaten Rest muss genau ein aktiver privater Bereich eingerichtet
sein. Bei mehreren oder keinem privaten Bereich nutze die Detailaufteilung.
Eine rein private oder rein betriebliche Ausgabe für nur einen Bereich
erfasst du wie gewohnt direkt in diesem Bereich.

**Individuelle Prozentanteile** und **Feste Beträge je Bereich** bleiben
für ungleiche Anteile, getrennt ausgewiesene Belegpositionen und
Einnahmen verfügbar. Bestehende Detailaufteilungen werden beim Öffnen
nicht umgestellt. Bei 80 % insgesamt und einer betrieblichen Verteilung von
60/40 gibst du in der Detailaufteilung **48 % A, 32 % B und 20 % privat** ein:
Die Eingabe bezieht sich auf den ganzen Vorgang. Beleg und Kontoumsatz
werden nicht vervielfacht. Eine Abweichung im Bankabgleich ist ein
Prüfhinweis und überschreibt die Buchungszahlung nicht. Eine bestätigte
Steuerzuordnung, die durch die neue Aufteilung fachlich nicht mehr
unverändert gelten kann, muss dagegen separat geprüft werden.

Bei einer älteren Buchung kann **Historische Aufteilung als Nachweis
übernehmen** erscheinen. Vergleiche die damaligen Anteile mit Originalbeleg
und gezahltem Gesamtbetrag. Der alte Stand dient als Nachweis, nicht als
weitere Buchung oder als neue Steuerfreigabe.

**Steuerliche Einordnung:** [Betriebliche Quote, Kostenzurechnung und Vorsteuer unterscheiden](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#gemischte-geteilte-ausgaben).

<a id="journal-bedienen"></a>

## Das Buchungsjournal bedienen

Über das Öffnen-Symbol ganz links gelangst du zur vollständigen Buchung. Die
Kontrollkästchen wählen dagegen Zeilen für gemeinsame Aktionen aus.
Aufgeteilte Buchungen bearbeitest du über das Öffnen-Symbol im eigenen
Formular. Gemeinsame Belege erscheinen dort und in der Journalzeile jeweils
nur einmal. **Spalten auswählen** steht direkt neben der Seitenangabe. Standardmäßig erscheinen ID,
Buchhaltungsbereich, Belegdatum, Typ, Kunde/Partner, Kategorie, Prüfstatus, Beleg
und Brutto EUR. Wenn du eigene Spalten gewählt hast, kannst du dort den
Standard wiederherstellen.

Das Kontextmenü einer Zeile öffnest du per Rechtsklick oder, wenn der
Fokus in der Zeile ist, mit **Umschalt + F10**. In der Spalte
**Buchhaltungsbereich** kannst du darüber die Aufteilung bearbeiten.
Mit **Esc** kehrst du zur vorherigen Stelle zurück.

Über die obere oder untere Scrollleiste gelangst du zu weiteren Spalten.
Mit **Umschalt + Mausrad** kannst du ebenfalls seitlich scrollen. Das
Öffnen-Symbol bleibt dabei sichtbar. Veränderungen am Filter werden sofort
angewandt; aktive Felder sind akzentuiert. Neben dem Trefferbereich unten
kannst du die Zahl der **Buchungen je Seite** ändern (1 bis 500). Der
Trefferbereich bleibt davon unterscheidbar: „51–100“ beschreibt die Position,
„50 je Seite“ die Einstellung. Die Änderung beginnt auf der ersten Seite
und behält Filter und Sortierung bei.

Mit **Buchhaltungsbereich → Geteilt – alle** siehst du alle
Originalbuchungen mit interner Verteilung. Eine **geteilte Kombination**
zeigt nur Buchungen mit genau diesen Bereichen. „Betrieb A + Betrieb B“
enthält also keine Buchung, an der zusätzlich der Privathaushalt beteiligt
ist. Wählst du stattdessen einen einzelnen Bereich, erscheinen auch alle
geteilten Originalbuchungen, an denen er beteiligt ist.
FinanzDesk bietet nur benutzte Kombinationen aus aktiven Bereichen an.
Bei mehr als zwölf stehen die häufigsten direkt in der Liste; über
**Weitere geteilte Kombinationen** kannst du nach den restlichen suchen.
Im Reiter **Interne Verteilung** filterst du nach dem Bereich des jeweiligen
Anteils; dort gibt es keine Kombinationsfilter.

<a id="pruefhinweise-im-journal"></a>

### Gelbe Hinweise verstehen und filtern

Gelb markiert das konkrete Feld, zum Beispiel den Status einer unbezahlten
Rechnung oder einen fehlenden Bruttobetrag. Auch Zeile und Spalte erhalten
eine schwächere Hintergrundfarbe. Kräftigeres Spaltengelb weist auf einen
Hinweis auf der aktuellen Seite hin. Eine noch blassere Spalte zeigt, dass
Hinweise nur auf anderen Seiten der gefilterten Treffer stehen. Solche
Spalten blendet FinanzDesk auch dann ein, wenn sie sonst ausgeblendet sind.
Schwebst du mit der Maus über einem markierten Spaltenkopf, erscheinen
die konkreten Seitenzahlen der Hinweise in der gefilterten und sortierten Liste.
Mit **Offene Hinweise → Nur gelbe Buchungen** filterst du die gesamte Treffermenge
vor der Seiteneinteilung. Bei aufgeteilten Buchungen zeigt dieselbe
Journalzeile auch offene Hinweise aus den internen Anteilen an.

Prüfe die tatsächliche Nutzung selbst. FinanzDesk schlägt keine
Geschäftsanteile vor. Den betrieblichen oder privaten Prozentsatz kannst du im
Journal ändern; der jeweils andere Anteil wird auf die Ergänzung zu 100 %
gesetzt. Im privaten Buchhaltungsbereich bleibt der betriebliche Anteil 0 %.

**Steuerliche Einordnung:** [Welche Auswirkung hat ein gelber Hinweis?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#pruefhinweise-im-journal)

<a id="sammelbearbeitung"></a>

### Mehrere Buchungen gemeinsam ändern

Markiere Buchungen derselben Seite und wähle **Auswahl bearbeiten**. Wähle
ein Feld und den neuen Wert. Unterschiedliche Ausgangswerte werden nicht
automatisch durch einen der Werte ersetzt. Bei optionalen Angaben musst du
das Leeren ausdrücklich auswählen. Bestätigte Bankdaten, Belegdaten
ausgestellter Rechnungen und Verteilungszeilen sind geschützt. Personenrollen,
Nachweise, Vorsteuerentscheidungen und Buchungsnotizen werden einzeln gepflegt.
Schlägt eine Änderung bei einer Buchung fehl, werden keine Änderungen aus dem
Vorgang übernommen.

<a id="buchungsnotiz"></a>

## Eine Buchungsnotiz ergänzen

Die optionale Notiz steht unter der Beschreibung. Notiere etwa „Telefon: berufliche Gespräche für März anhand Einzelaufstellung geprüft“. Die Journalsuche findet auch den Notiztext. Der Prüfstatus ändert sich durch die Notiz nicht. Eine frühere Prüfnotiz bleibt als Buchungsnotiz erhalten. Keine Zugangsdaten eintragen.

**Steuerliche Einordnung:** [Was kann eine Notiz belegen?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#belege).

<a id="partner-und-rollen"></a>

## Partner und Personen zuordnen

Übernimm den Vertragspartner aus dem Beleg und den tatsächlichen Zahlungsweg aus dem Kontoauszug. Prüfe getrennt den Rechnungsempfänger und den Buchhaltungsbereich. Beispiel: Eine Rechnung lautet auf Person A, die Zahlung läuft über das Gemeinschaftskonto von A und B. Das Konto bleibt als Zahlungsweg bestehen; es ist kein Grund, die Buchung zu kopieren oder den Beleg auf B umzuschreiben.

**Steuerliche Einordnung:** [Wer ist Leistungsempfänger und wer zahlt?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#partner-und-rollen).

<a id="datum-und-waehrung"></a>

## Dokument, Leistung und Zahlung unterscheiden

Übernimm Belegdatum und ursprüngliche Währung aus dem Dokument. Erfasse das Zahlungsdatum anhand des Zahlungsnachweises. Das Leistungsdatum oder den Leistungszeitraum prüfst du auf dem Beleg: Bei eigenen Rechnungen gibst du ihn im [Rechnungsentwurf](rechnungen.md#entwurf) an; bei bestehenden Buchungen kannst du ihn in der [USt-Periodenprüfung](umsatzsteuer.md#steuerzeitpunkt) als Teil des Nachweises festhalten. Bei einer Rechnung über 400 USD und einem Bankeingang von 362 € bewahrst du beide Beträge in ihrer jeweiligen Währung. Ein angezeigter Referenzkurs ist eine Vergleichsgröße; ändere den belegten Bankbetrag nicht. Bei mehreren Rechnungen hinter einer Auszahlung zuerst die Anteile abgleichen.

Bei einer bezahlten oder teilbezahlten betrieblichen oder steuerlich
relevanten Buchung brauchst du das tatsächliche Zahlungsdatum. Eine noch
unbezahlte Rechnung bekommt kein fiktives Datum. Rein private, steuerlich
irrelevante Buchungen dürfen auch nach der Zahlung undatiert bleiben.
Bei Raten öffnest du die Buchung und wählst **Zahlungen einzeln erfassen
oder korrigieren**. Erfasse jede Zahlung in einer eigenen Zeile und gib
den Zahlungsnachweis an. Der [Bankabgleich](bankabgleich.md#zuordnen) kann
Angaben übernehmen, ist aber keine Voraussetzung für diese Auswertungen.

**Steuerliche Einordnung:** [Welches Datum und welcher Betrag zählen?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#datum-und-waehrung).

<a id="fremdwaehrungsabgleich"></a>

### EUR-Zahlbetrag und EZB-Vergleich

Übernimm den tatsächlich gezahlten oder erhaltenen Bruttobetrag aus dem
Zahlungsnachweis. FinanzDesk vergleicht bei bezahlten Fremdwährungsbuchungen
diesen EUR-Wert mit dem aus der Belegwährung umgerechneten Referenzwert.
Es gilt der EZB-Kurs zum Zahlungsdatum oder, wenn an diesem Tag
kein Kurs veröffentlicht wurde, der letzte zuvor verfügbare. Gibt es
kein Zahlungsdatum, verwendet FinanzDesk nicht ersatzweise das Belegdatum.
Bei mehr als 4 % Abweichung erscheint ein Hinweis am EUR-Bruttobetrag.
Die Abweichung kann man nach Vergleich mit Zahlung und Beleg bestätigen;
der Buchungsbetrag bleibt unverändert. Eine Differenz allein belegt
keine Gebühr und kein Programmfehler. Der Vergleich ist nicht das Verfahren
zur [steuerlichen Umrechnung](../steuerliche-einordnung/umsatzsteuer.md#fremdwaehrung).

<a id="erstattung-einer-ausgabe-zuordnen"></a>

## Erstattung einer Ausgabe zuordnen

Öffne den bereits als Buchung erfassten EUR-Geldeingang. Wähle **Erstattung
einer Ausgabe zuordnen …**, suche die ursprüngliche Ausgabenbuchung und gib
den erstatteten Teilbetrag ein. Bei mehreren Ausgaben kannst du weitere
Zuordnungen ergänzen. Das Dashboard zählt die Zahlung einmal und mindert
die zugeordneten Kosten. Ein nicht zugeordneter Rest bleibt als Erstattung
sichtbar, senkt aber keine bestimmten Ausgaben.

Ein Bankimport ist nicht erforderlich. Wenn sich der gespeicherte
Zahlungsbetrag, das Datum oder der Belegbetrag einer zugeordneten Ausgabe
nachträglich ändert, zeigt FinanzDesk einen Hinweis. Die Buchungen bleiben
erhalten. Steuerbeträge und Steuerperioden ändern sich durch die Zuordnung
nicht automatisch. [Steuerliche Einordnung](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#zuordnen).

<a id="belege"></a>

## Dateien verknüpfen und Original prüfen

### Dateieingang, Nachweise und Buchung unterscheiden

| Situation | Nächster Schritt | Wirkung |
| --- | --- | --- |
| Die Datei ist neu, die Buchung existiert schon | Im Dateieingang die vorhandene Buchung suchen und den Beleg verknüpfen | Keine weitere Zahlung entsteht |
| Für den Vorgang gibt es noch keine Buchung | Datei prüfen, Buchungsentwurf ergänzen und erst nach Kontrolle speichern | Die Buchung wird einmal erfasst |
| Ein Bescheid oder eine Rechnung deckt mehrere Vorgänge ab | Als Nachweis verwalten und mit den passenden Vorgängen verknüpfen | Ein Nachweis, mehrere nachvollziehbare Bezüge |

Prüfe bei automatischer Dokumentenerkennung insbesondere Empfänger,
Zahlungsdatum, Betrag und USt-Behandlung im Original. Ein fehlender Wert
darf offenbleiben, wenn er sich noch nicht belegen lässt. Bei einem rein
privaten, steuerlich nicht relevanten Vorgang musst du keine Steuerbeträge
aus einem fehlenden Beleg ableiten.

Öffne den **Dateieingang**. Ordne das Dokument einem vorhandenen Vorgang zu oder erstelle bei tatsächlich fehlender Buchung einen Entwurf. Vergleiche erkannte Belegnummer, Datum, Währung und Betrag mit dem Original. Ein passender Betrag allein schließt eine Verwechslung nicht aus.

Im **Buchungsjournal** stehen in der Belegspalte alle direkt verknüpften
Dateien. Klicke den Dateinamen zum Öffnen oder nutze dessen Rechtsklick-Menü.
Die Journalsuche findet die Buchung auch über den Namen einer direkt
verknüpften Datei. Bei geteilten Originalen erscheint jede gemeinsame
Datei nur einmal.
Mit **+** fügst du eine weitere Datei hinzu. Einen bereits im Projekt
vorhandenen Nachweis kannst du über das Rechtsklick-Menü der Belegspalte
oder im Buchungsformular verknüpfen.

Gehört ein Nachweis zu mehreren Zahlungen, verwende die vorhandene Datei; ein Beispiel sind elf Abschläge zu demselben Vertrag. Die [bestätigte Sammelbearbeitung](assistenz-und-darstellung.md#assistenz) zeigt die betroffenen Buchungen vor dem Speichern.

**Steuerliche Einordnung:** [Welcher Nachweis beantwortet welche Frage?](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#belege).

<a id="pruefliste"></a>

## Fehlende Angaben nachhalten

**Offene Prüfungen** bündelt unterschiedliche Aufgaben. Eine ungeklärte
Bankzuordnung, eine fehlende Rechnung und ein offener Steuerfall brauchen
unterschiedliche Korrekturen. Öffne den Fall über seinen Link, ändere die
betroffene Zuordnung und kehre zur Arbeitsliste zurück. **Vormerken**
verschiebt die Aufgabe lediglich in **Später prüfen**. Es setzt die
Buchung weder auf „geprüft“ noch gibt es sie für die Steuerübertragung frei.

Suche unter **Offene Prüfungen** nach Partner, Belegnummer oder Prüfgrund und grenze die Treffer nach Jahr oder Fallart ein. Fehlt beispielsweise die Abrechnung zu einer Plattformauszahlung, notiere genau diese Rückfrage unter **Später prüfen**. Kontrolliere vor dem Abschluss Originalbetrag, Zahlung, Verwendung, Person und Nachweise. Ein abgeschlossener Journalfall ist keine Markierung für die Übernahme nach ELSTER oder WISO.

**Steuerliche Einordnung:** [Eine offene Frage von einer geprüften Null unterscheiden](../steuerliche-einordnung/buchungen-und-steuererklaerung.md#pruefliste).

[Zum Handbuch](../README.md) · [Zum Changelog](../../CHANGELOG.md)
