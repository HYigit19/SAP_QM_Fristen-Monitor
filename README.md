# SAP QM Fristen-Monitor

Webanwendung für SAP QM: ablaufende Termine: Haltbarkeit, Nachprüfung, Freigaben, Prüfende, Maßnahmen und Kalibrierung. Sie läuft direkt in SAP, liest live aus den Tabellen und ändert nichts.

## Stand

- Weboberfläche und ABAP-Objekte sind fertig und gegen Beispieldaten geprüft (Demo-Server, siehe unten).
- **In SAP noch nicht installiert und nicht getestet.** Feldnamen und Auswertungen müssen am echten System bestätigt werden.

## Ansichten

- **Fristen:** sechs Arten von Terminen mit Zahl der überfälligen und der bald fälligen Einträge, darunter je Art die Liste.
- Haltbarkeit und wiederkehrende Prüfung von Chargen mit Bestand, Freigaben in Qualitätsinfosätzen, Prüflose mit erreichtem Prüfende, Maßnahmen aus Qualitätsmeldungen, Kalibrierung von Prüfmitteln.
- Vorschau wählbar von 14 bis 180 Tagen, Filter nach Werk.

## Aufbau

| Ordner | Inhalt |
|---|---|
| `abap/src/` | ABAP-Objekte im abapGit-Format: Dienstklasse `ZCL_QM_FRIST_API`, Seitenklasse `ZCL_QM_FRIST_UI` (erzeugt), Programm und Transaktion `ZQM_FRIST` |
| `web/index.html` | Die Weboberfläche in einer Datei |
| `web/werkzeuge/` | Demo-Server mit Beispieldaten und der Erzeuger der Seitenklasse |

Gelesen werden nur diese Tabellen: `MCH1`, `MCHB`, `QINF`, `QALS`, `QMSM`, `QMEL`, `TQ80`, `MPOS`, `MHIS`, `EQUI`, `EQKT`, `MAKT`, `LFA1`. Je Tabelle prüft der Dienst die Anzeigeberechtigung wie SE16.

## Installieren in SAP

1. Klassen `ZCL_QM_FRIST_UI` und `ZCL_QM_FRIST_API` sowie Programm `ZQM_FRIST` anlegen (abapGit oder von Hand aus `abap/src/`) und aktivieren.
2. In SICF unter `/default_host/sap/bc/` den Dienst `zqm_frist` anlegen, als Handler `ZCL_QM_FRIST_API` eintragen und den Dienst aktivieren.
3. In SE93 die Transaktion `ZQM_FRIST` zum Programm `ZQM_FRIST` anlegen.
4. Transaktion `ZQM_FRIST` starten.

## Ohne SAP ausprobieren

```
cd web
node werkzeuge/demo-server.mjs
```

Danach http://localhost:8090/ öffnen. Der Demo-Server liefert dieselbe Seite mit erfundenen Beispieldaten.

Nach jeder Änderung an `web/index.html`: `node werkzeuge/abap-seite-erzeugen.mjs` ausführen und die Klasse `ZCL_QM_FRIST_UI` in SAP neu aktivieren.

## Wie gerechnet wird

- Chargen zählen nur mit Bestand (MCHB: frei, in Qualitätsprüfung oder gesperrt). Lässt sich der Bestand nicht lesen, zeigt die Seite alle Chargen.
- Chargendaten kommen aus MCH1. Bei Chargenebene „Werk“ stehen sie in MCHA; dann muss die Abfrage umgestellt werden.
- Kalibrierung: offene Plantermine (MHIS-NPLDA ohne Erledigungsdatum) zu Wartungspositionen mit Equipment vom Typ Q. Ob das zur eigenen Wartungsplanung passt, muss am System geprüft werden.
