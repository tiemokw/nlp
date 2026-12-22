# Präsentationsplan zur Seminararbeit

## Rahmen und roter Faden

**Thema:** End-of-Turn Detection in deutschsprachigen Voicebots: ein empirischer Vergleich semantischer und pausenbasierter Verfahren.

**Grundlage:** [Seminararbeit, Version 2](./NLP_EOT_Tiemo_Kwiaton_V2.docx).

**Umfang:** fünf Inhaltsfolien plus Titelfolie und Agenda, insgesamt sieben Folien. Die Live-Demo folgt auf die Methodik und kommt vor den Gesamtergebnissen. Sie benötigt keine zusätzliche Folie.

**Dauer:** maximal zehn Minuten. Geplant sind 8:45 Minuten einschließlich 2:30 Minuten Demo. Die verbleibenden 1:15 Minuten dienen als Puffer für Übergänge und technische Verzögerungen.

**Roter Faden:** Wann ist ein Nutzer wirklich fertig mit Sprechen? Wie unterscheiden sich die Verfahren? Wie wurde der Vergleich durchgeführt? Was zeigen die Beispiele und Gesamtergebnisse, und welche Grenzen bleiben?

## Gestaltungsprinzipien für die spätere PowerPoint

- Weißer Hintergrund, dunkle Schrift und eine dezente blaue Akzentfarbe. Grau für nachrangige Angaben.
- Eine Schriftfamilie, beispielsweise Arial. Drei feste Schriftgrößen als Ausgangspunkt: 30 pt für Titel, 20 pt für Inhalte und 11 pt für Navigation und Quellen. Bei Platzproblemen zuerst Text kürzen.
- Gleiche Titelposition, Seitenränder und Ausrichtungen auf allen Inhaltsfolien.
- Keine dekorativen Kästen oder Kartenraster. Inhalte überwiegend durch Weißraum, bei Bedarf durch dünne Linien gliedern.
- Wenige kurze Aussagen je Folie. Erläuterungen und Einschränkungen in den Sprechernotizen festhalten.
- Diagramme, Beschriftungen und einfache Zeitachsen in PowerPoint bearbeitbar anlegen.
- Unten auf Agenda und Inhaltsfolien eine mitlaufende Navigation: **Problem – Verfahren – Methodik und Demo – Ergebnisse – Fazit**. Aktuellen Abschnitt blau und fett, die übrigen Abschnitte grau darstellen. Auf der Agenda keinen Abschnitt hervorheben.
- Rechts unten die tatsächliche Foliennummer anzeigen. Die Titelfolie bleibt ohne Navigation und Seitenzahl.
- Quellen knapp auf der jeweiligen Inhaltsfolie nennen. Genauere Fundstellen in die Sprechernotizen aufnehmen.

## Ablauf und Zeitplanung

| Reihenfolge | Folie bzw. Abschnitt | Dauer |
| --- | --- | ---: |
| 1 | Titelfolie | 0:15 |
| 2 | Agenda | 0:15 |
| 3 | Problemstellung und Forschungsfrage | 1:00 |
| 4 | Pausenbasierte und semantisch unterstützte EOT-Erkennung | 1:00 |
| 5 | Methodik und Evaluationsprototyp | 1:15 |
| Demo | Zwei vorbereitete Einzelfälle im Prototyp | 2:30 |
| 6 | Ergebnisse und Einordnung | 1:30 |
| 7 | Fazit und Grenzen | 1:00 |
| **Gesamt** | **Vortrag einschließlich Demo** | **8:45** |

## Folie 1: Titelfolie

**Titel:** End-of-Turn Detection in deutschsprachigen Voicebots

**Untertitel:** Vergleich pausenbasierter und semantischer Verfahren

Weitere Angaben: Tiemo Kwiaton, KI & Business Analytics, FOM Hochschule, Studienfach „NLP, Textalgorithmen und Sprachmodelle“.

**Darstellung:** Schlichte Textfolie ohne zusätzliche Illustration.

**Sprechhinweis:** Kurz das Thema ankündigen: Untersucht wird, wann ein Voicebot einen Nutzerbeitrag als abgeschlossen behandeln kann.

## Folie 2: Agenda

1. Problem und Forschungsfrage
2. Vergleich der Verfahren
3. Methodik und Live-Demo
4. Ergebnisse
5. Fazit

**Darstellung:** Fünf kurze, einheitlich ausgerichtete Einträge. Keine ausführliche Erläuterung der Gliederung.

**Sprechhinweis:** Ankündigen, dass zwei konkrete Beispiele im Prototyp die anschließenden Gesamtergebnisse verständlicher machen.

## Folie 3: Problemstellung und Forschungsfrage

**Titel:** Wann ist der Kunde wirklich fertig?

### Sichtbarer Inhalt

- Voicebots müssen Sprechpausen vom tatsächlichen Beitragsende unterscheiden.
- Beim Ablesen von IBANs oder Kundennummern können längere Pausen entstehen.
- Ein vorzeitiger Abschluss kann dazu führen, dass nachfolgende Informationen fehlen.

**Beispiel:** „Meine Kundennummer lautet … [Sprechpause] … sieben drei neun eins.“

**Forschungsfrage, wörtlich aus der Arbeit:**

> Erkennen semantische EOT-Verfahren den Abschluss deutschsprachiger Nutzereingaben zuverlässiger als pausenbasierte Verfahren?

### Darstellung und Sprechhinweise

Eine einfache Zeitachse mit Sprache, Pause und Fortsetzung zeigen. Eine Markierung in der Pause verdeutlicht den vorzeitigen Abschluss. Die Zeitachse als schematisches Beispiel kennzeichnen, nicht als gemessenen Einzelfall.

Mündlich den Zielkonflikt erklären: Ein kurzer Timeout kann den Nutzer unterbrechen. Ein langer Timeout lässt den Bot bei bereits abgeschlossenen Beiträgen unnötig warten.

**Quelle:** Seminararbeit, Kapitel 1.1–1.2.

## Folie 4: Vergleich der Verfahren

**Titel:** Wie erkennen die Verfahren das Beitragsende?

### Sichtbarer Inhalt

Zwei Spalten gegenüberstellen:

| Pausenbasiert | Semantisch unterstützt |
| --- | --- |
| VAD erkennt Sprachaktivität und Stille. | Zusätzliche Hinweise auf die Vollständigkeit einer Äußerung. |
| Ein Timer schließt nach einer festgelegten Stillezeit ab. | Je nach Modell spielen sprachlicher Inhalt und akustische Merkmale eine Rolle. |
| Lange Denkpausen können einen Abschluss auslösen. | Das Verfahren kann eine noch unvollständige Eingabe trotz Pause abwarten. |

Darunter die untersuchten Systeme nennen:

- **Pausenbasierte Baseline:** Silero VAD mit 1.500 ms Stille-Timeout.
- **Semantisch unterstützt:** LiveKit Turn Detector v1 Cloud und ElevenLabs Scribe v3 Live.

### Sprechhinweise

VAD allein ist noch kein semantischer Turn Detector. Erst die zusätzliche Timer-Regel bildet hier die pausenbasierte Baseline.

Die semantisch unterstützten Bedingungen nutzen ebenfalls zeitliche Entscheidungsregeln: Modellseitige Endsignale können frühestens nach 300 ms Stille wirksam werden. Nach 5.000 ms Stille greift ein Timer-Fallback. Diese Details mündlich knapp einordnen, nicht alle Parameter auf die Folie schreiben.

Die Untersuchung vergleicht somit integrierte Systeme. Sie isoliert nicht den alleinigen Einfluss von Semantik.

**Quelle:** Seminararbeit, Kapitel 2 und 3.1–3.3.

## Folie 5: Methodik und Evaluationsprototyp

**Titel:** Wie wurde der Vergleich durchgeführt?

**Untertitel:** Eigene Webanwendung für Aufnahme, Referenzmarkierung und Auswertung

### Sichtbarer Inhalt

Den Ablauf in vier Schritten darstellen:

1. **Aufnahmen erstellen:** Nutzereingaben selbst einsprechen und dieselben Szenarien mit einer synthetischen ElevenLabs-Stimme erzeugen.
2. **Referenzende markieren:** Die vollständige Aufnahme anhören und das tatsächliche Beitragsende in der Wellenform festlegen.
3. **Verfahren auswerten:** Dieselben Audiodateien im Echtzeit-Replay mit allen drei Verfahren verarbeiten.
4. **Entscheidungen vergleichen:** Vorzeitige Abschlüsse und Wartezeiten relativ zum Referenzende bestimmen.

Kompakte Angabe zum Datensatz: **25 Szenarien × 2 Stimmquellen = 50 Audiodateien.**

### Sprechhinweise

- Die Anwendung wurde für die Untersuchung entwickelt und KI-unterstützt umgesetzt. Die wissenschaftlich relevanten Funktionen erläutern, keine Codeführung.
- Sechs Inhaltsarten mal vier Sprechverläufe ergeben 24 Szenarien. Ein zusätzlicher IBAN-Fall mit 3,5 Sekunden Suchpause ergänzt auf 25.
- Inhaltsarten: Kundennummer, IBAN, E-Mail, Adresse/Termin, technisches Anliegen und Vertrag/Rechnung.
- Sprechverläufe: flüssig, Denkpause, Selbstkorrektur und vollständiger Satz mit anschließendem Nachtrag.
- Zwei Stimmquellen: Eigenaufnahmen des Autors und eine synthetische weibliche ElevenLabs-Stimme. Daraus lassen sich keine isolierten Aussagen über Geschlechtereffekte ableiten.
- Das Referenzende umfasst auch einen nachfolgenden Zusatz. Bewertet wird die erste wirksame Endentscheidung.
- Die Verfahren erhalten nur bereits verfügbare Audiodaten, keine Referenzmarkierungen oder zukünftigen Samples.

**Überleitung:** „Wie Aufnahme, Referenzende und Modellentscheidung zusammenhängen, zeige ich jetzt an zwei Beispielen.“

**Quelle:** Seminararbeit, Kapitel 3 und Anhang B–C.

## Live-Demo nach Folie 5

**Dauer:** höchstens 2:30 Minuten. Keine zusätzliche Präsentationsfolie und keinen neuen Evaluationslauf starten.

### Vorbereitung

- Prototyp vor Beginn des Vortrags öffnen und Ton prüfen.
- Den gespeicherten Vergleich der ausgewählten Konfigurationen vorbereiten: Silero mit 1.500 ms, LiveKit mit Schwelle 0,85 und Scribe mit Schwelle 0,95.
- Die beiden dokumentierten Einzelfälle vorab auswählen. Je Szenario existieren zwei Stimmvarianten; die zu den Anhangabbildungen passende Aufnahme verwenden.
- Die Screenshots als Ersatz bereithalten, falls die Live-Darstellung nicht funktioniert.

### Ablauf

| Schritt | Inhalt | Dauer |
| --- | --- | ---: |
| Überblick | Szenarienübersicht, zwei Stimmquellen und ein manuell markiertes Referenzende kurz zeigen. | 0:30 |
| S04 | Kundennummer mit Nachtrag abspielen und die Entscheidungen in der Wellenform erklären. | 1:00 |
| S25 | Den Ausschnitt um die lange IBAN-Suchpause abspielen und die gemeinsame Fehlergrenze zeigen. | 0:45 |
| Rückkehr | Zur Präsentation wechseln und die Gesamtauswertung ankündigen. | 0:15 |

### Beispiel 1: Semantische Unterstützung hilft

**S04, Kundennummer mit Nachtrag:** Im dokumentierten Einzelfall schließt Silero während der Pause ab. LiveKit und Scribe warten den Nachtrag ab.

[Screenshot und Demo-Ersatz: S04](./anhang/abbildungen/D1_kundennummer_nachtrag_S04.png)

### Beispiel 2: Die Grenze bleibt sichtbar

**S25, IBAN mit 3,5 Sekunden geplanter Suchpause:** Alle drei Verfahren schließen vorzeitig ab. Das Beispiel zeigt, dass semantische Unterstützung nicht jede Unterbrechung verhindert.

[Screenshot und Demo-Ersatz: S25](./anhang/abbildungen/D3_iban_suchpause_S25.png)

**Überleitung zu Folie 6:** „Die Beispiele zeigen unterschiedliche Entscheidungen. Wie häufig treten diese Ergebnisse über alle 50 Dateien auf?“

**Quelle:** Seminararbeit, Kapitel 4.3 und Anhang D.

## Folie 6: Ergebnisse und Einordnung

**Titel:** Weniger vorzeitige Abschlüsse im Testdatensatz

**Untertitel:** Ausgewählte Konfigurationen auf jeweils 50 Eingabebeispielen

### Sichtbarer Inhalt

Ein horizontales 100-%-Balkendiagramm mit drei Balken und den Kategorien „zu früh“, „rechtzeitig“ und „verzögert“ verwenden. Die Anteile direkt in Prozent beschriften.

[Vorhandene Ergebnisgrafik als inhaltliche Vorlage](../output/abbildungen/kapitel4/abschluesse.png)

Die folgende Tabelle liefert die Daten für das Diagramm und muss nicht zusätzlich auf die Folie:

| Verfahren und Konfiguration | Zu früh | Rechtzeitig | Verzögert | Ausfälle |
| --- | ---: | ---: | ---: | ---: |
| Silero VAD, 1.500 ms | 29 / 58 % | 16 / 32 % | 5 / 10 % | 0 |
| LiveKit v1 Cloud, Schwelle 0,85 | 19 / 38 % | 27 / 54 % | 4 / 8 % | 0 |
| Scribe v3 Live, Schwelle 0,95 | 10 / 20 % | 30 / 60 % | 10 / 20 % | 0 |

„Rechtzeitig“ bedeutet hier **0 bis einschließlich 1.600 ms nach dem Referenzende**. Diese Definition kurz unter dem Diagramm nennen. Sie ist kein universeller Qualitätsstandard.

### Kernaussagen für den Vortrag

- Die ausgewählten semantischen Konfigurationen unterbrechen seltener als die Baseline.
- Scribe wartet am häufigsten das vollständige Beitragsende ab, beendet aber mehr Beiträge verzögert.
- LiveKit zeigt bei seinen vollständig abgewarteten Beiträgen die kürzeste mediane Wartezeit.

### Vertiefung für die Sprechernotizen

| Verfahren | Mediane Wartezeit bei nicht vorzeitig beendeten Beiträgen | Fallzahl |
| --- | ---: | ---: |
| Silero VAD | 1.557 ms | 21 |
| LiveKit | 597 ms | 31 |
| Scribe | 911 ms | 40 |

Die Mediane beruhen auf unterschiedlichen Teilmengen. Sie bilden keinen gepaarten Vergleich derselben korrekt abgeschlossenen Dateien. Die Zeitstatistiken deshalb immer zusammen mit den vorzeitigen Abschlüssen einordnen.

Die semantischen Konfigurationen wurden je Modell nach der größten Zahl rechtzeitiger Abschlüsse ausgewählt. Der abschließende Vergleich umfasst 50 Dateien mal drei Verfahren, also 150 Einzelbewertungen.

**Quelle:** Seminararbeit, Kapitel 3.3 und 4.1–4.2. Die [Laufzuordnung](../output/abbildungen/kapitel4/vergleich.json) dokumentiert die ausgewählten Betriebspunkte.

## Folie 7: Fazit und Grenzen

**Titel:** Weniger Unterbrechungen, aber weiterhin ein Zielkonflikt

### Sichtbarer Inhalt

- Die ausgewählten semantischen Konfigurationen reduzieren vorzeitige Abschlüsse im untersuchten Datensatz.
- Lange Suchpausen bleiben problematisch.
- Eine höhere Abschlussschwelle kann Unterbrechungen reduzieren, zugleich aber zusätzliche Wartezeit verursachen.

Den Zielkonflikt ausdrücklich als **„vorzeitige Abschlüsse versus zusätzliche Wartezeit“** benennen.

Als kurze Einschränkung: **Kleiner Datensatz; Auswahl und Bewertung der Einstellungen auf denselben Daten.**

### Sprechhinweise

Die Forschungsfrage bezogen auf diese Untersuchung beantworten. Keine allgemeine Überlegenheit aller semantischen Verfahren behaupten.

Ein konkretes Beispiel für den Schwellenwert-Effekt liefert Scribe: Bei Schwelle 0,80 gibt es 28 vorzeitige und einen verzögerten Abschluss. Bei Schwelle 0,95 sind es zehn vorzeitige und zehn verzögerte Abschlüsse. Die höhere Schwelle verbessert damit nicht jede Qualitätsdimension gleichzeitig. Ein Score-Schwellenwert von 0,95 bedeutet außerdem nicht automatisch eine empirische Trefferquote von 95 %.

Die Übertragbarkeit begrenzen 50 Dateien aus zwei Stimmquellen, die gekoppelte natürliche bzw. synthetische Entstehung, die Auswahl auf denselben Daten und die unterschiedlichen Entscheidungsregeln. Die Baseline blieb unverändert. Die beobachteten Unterschiede lassen sich deshalb nicht allein der semantischen Verarbeitung zuschreiben.

**Schlusssatz:** „Für den Einsatz sollten EOT-Verfahren anhand der erwarteten Eingaben und akzeptablen Wartezeiten ausgewählt und auf unabhängigen Daten überprüft werden.“

Als Ausblick zusätzliche Stimmen und realistischere Gesprächssituationen nennen. Die Fazitfolie für Fragen stehen lassen; eine zusätzliche Dankesfolie ist nicht nötig.

**Quelle:** Seminararbeit, Kapitel 4.1, 4.3 und 5.

## Bewusst nicht im Hauptvortrag

- Vollständige Tabellen aller getesteten Modellschwellen.
- Ausführliche Voicebot-Architektur oder technische Installationsdetails.
- Quellcodeführung und vollständiger Rundgang durch alle Oberflächenfunktionen.
- Neue Audioerzeugung, Aufnahme oder Modellmessung während der Demo.
- Gruppen- oder Signifikanzbehauptungen, die der kleine Versuchsaufbau nicht trägt.
