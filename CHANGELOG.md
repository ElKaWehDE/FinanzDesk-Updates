# Changelog

Hier stehen die Änderungen der öffentlich verfügbaren FinanzDesk-Versionen.
Lokale Testversionen und Änderungen an der Dokumentation verändern den
signierten Updatekanal nicht.

## 0.54.2

- Tooltips bleiben beim Wechsel mit der Maus zur Erklärung geöffnet.
  Links sind anklickbar und mit Tab erreichbar; sie können direkt im
  Text zu unterschiedlichen Handbuchabschnitten führen.
- Das Handbuch erklärt typische Buchungs- und Steuerfälle mit Beispielen,
  Nachweisen und amtlichen Quellen. Eigene Kapitel behandeln Umsatzsteuer
  und steuerlich relevante private Zahlungen.
- Kein neues Datenbankschema. Die Steuerübertragung bleibt manuell.

## [0.54.1] — 29.11.2026

- Die Prüfliste vergleicht gespeicherte Buchungsdaten mit verknüpften
  Belegen und bestätigten Bankzahlungen. Sie überschreibt keine Werte.
- Die Assistenz-Schnittstelle kann nach neuer ausdrücklicher Freigabe
  Buchungsansichten lesen und ausgewählte Entwurfsfelder ausfüllen.
  Speichern bleibt manuell; bisherige Freigaben werden nicht erweitert.
- Für die Steuerübertragung 2026 gibt es zusätzliche Hinweise zu
  freiberuflichem Gewinn, besonderen Umsatzsteuerfällen und zum Abgleich
  dokumentierter Einbehalte bei Kapitalanlagen.
- Kein neues Datenbankschema.

## 0.53.0 — 29.11.2026

- Die Prüfliste zeigt offene Jahresnachweise und Plattformabrechnungen an.
  Beim Zurückkehren bleiben Jahr, Suche und Filter erhalten.
- Die Steuerübertragung für 2026 trennt übernahmebereite Beträge,
  Vergleichswerte, offene Prüfungen und Angaben ohne bestätigtes Zielfeld.
  Für ausgewählte Einkommensteuerfelder sind amtliche Fundstellen hinterlegt.
- Die Assistenz-Schnittstelle erklärt genauer, für welches Windows-Konto
  die Freigabe gilt und wie ein verbundener Cloud-Dienst Daten verarbeiten kann.
- Kein neues Datenbankschema. Die Steuerübertragung bleibt manuell.

## 0.52.2

- Offene Prüfungen sind durchsuchbar. Nicht erreichbare Belegdateien erscheinen
  in der Prüfliste. Die Sammelprüfung überspringt zurückgestellte Fälle und
  Buchungen mit nicht erreichbaren verknüpften Dateien.
- Das Buchlogo wurde für Hell- und Dunkelmodus neu als Vektorgrafik gezeichnet.
- Kein neues Datenbankschema.

## 0.52.1

- FinanzDesk sucht beim Start standardmäßig im Hintergrund nach Updates.
  Download und Installation müssen bestätigt werden.
- Der Updatehinweis aktualisiert sich, ohne offene Eingaben neu zu laden.
  Ein geprüftes, unverändertes Updatepaket bleibt nach einem Neustart verfügbar.
- Projektdateien, Datenbankschema und lokale KI-Modelle bleiben unverändert.

[0.54.1]: https://github.com/ElKaWehDE/FinanzDesk-Updates/releases/tag/v0.54.1
