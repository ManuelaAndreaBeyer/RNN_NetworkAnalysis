# Caveats: Eigenwert-/Dynamikanalyse auf Ca-Traces

Sammlung methodischer Einschränkungen für lineare Dynamikmodelle (z.B. lineare
Systemidentifikation, DMD, LDS/State-Space) auf 1-Photon-Calcium-Imaging-Daten
mit Freezing-Paradigma. Gilt als Vorab-Check, bevor Eigenwerte interpretiert
werden — die Punkte betreffen die Interpretierbarkeit, nicht die Implementierung.

## 1. Eigenwerte messen zu großen Teilen die Indikator-Kinetik, nicht das Netzwerk

Die Eigenwerte eines linearen Modells auf Ca-Traces sind zu einem großen Teil
die Indikator-Kinetik und nicht die Netzwerkdynamik. Der GCaMP-Abfall liegt
grob bei ~0,5–1,5 s; ein lineares Modell auf `C_all` bildet primär genau diese
Zeitkonstante ab. Auf `C_all` misst man also erst mal GCaMP, nicht Neuronen.

Auf `S_all` (dekonvolviert) ist die Lage besser, weil die Indikator-Kinetik
zumindest nominell herausgerechnet ist — aber 1-Photon-Deconvolution ist
rauschig, und das Rauschen geht direkt in die geschätzten Eigenwerte.

**Konsequenz für die Analyse**
- Eigenwerte auf `C_all` nicht als Netzwerk-Zeitkonstanten interpretieren.
- `S_all` als primäre Grundlage verwenden, `C_all` allenfalls als Kontrolle.
- Als Referenz die erwartete Indikator-Zeitkonstante (Sampling-Rate × GCaMP-
  Abfall) gegen die dominanten Eigenwerte halten: liegen sie darauf, ist das
  das Ergebnis, nicht ein Befund.
- Robustheit gegen die Deconvolution-Parameter prüfen (mindestens zwei
  Parametrisierungen; ändern sich die Eigenwerte stark, trägt der Befund nicht).

## 2. Freezing ist ein langsamer Zustand mit wenigen Übergängen pro Session

Freezing läuft auf Sekunden bis Minuten und liefert entsprechend wenige
Übergänge pro Session. Dynamikmodelle brauchen aber viele Übergänge, um
Zustandswechsel zu schätzen. Mit 10 Sessions kann das reichen — oder auch
nicht; das ist vorab nicht entschieden.

**Konsequenz für die Analyse**
- Übergänge zählen, bevor gefittet wird — nicht Frames, sondern
  Freezing-Onsets/Offsets, und zwar pro Session und aggregiert.
- Die effektive Stichprobengröße ist die Zahl der Übergänge, nicht die Zahl
  der Zeitpunkte. Bei zu wenigen Übergängen ist ein zustandsabhängiges Modell
  nicht identifizierbar, egal wie lang die Aufnahme ist.
- Wenn die Zahl grenzwertig ist: erst eine Power-/Recovery-Analyse auf
  synthetischen Daten mit derselben Übergangsstatistik.

## 3. Subraum-Alignment über Sessions braucht genug getrackte Neuronen

Alignment von Unterräumen über Sessions funktioniert nur mit ausreichend
vielen über Sessions getrackten Neuronen — grob > 30–50. Darunter ist das
Ergebnis Rauschen, und zwar Rauschen, das wie ein Alignment-Wert aussieht.

**Konsequenz für die Analyse**
- Zahl der getrackten Neuronen pro Session-Paar dokumentieren und als
  Einschlusskriterium verwenden, nicht erst im Nachhinein berichten.
- Null-Verteilung über permutierte/zufällige Zell-Matchings mitschätzen; ohne
  die ist ein Alignment-Score nicht interpretierbar.
- Session-Paare unterhalb der Schwelle ausschließen statt hochzurechnen.

## 4. Schock-Trials enthalten Bewegungsartefakte, die lineare Dynamik dominieren

Schock-Trials gehen mit Bewegung einher, und die Bewegungsartefakte dominieren
jede lineare Dynamik, die man auf diesen Abschnitten schätzt. Ein Eigenwert-
Spektrum aus Schock-Phasen beschreibt mit hoher Wahrscheinlichkeit die
Bewegung des Tieres relativ zur Optik, nicht die neuronale Population.

**Konsequenz für die Analyse**
- Schock-Perioden (plus Nachlauf) vom Fit ausschließen, oder getrennt fitten
  und ausdrücklich als artefaktbehaftet kennzeichnen.
- Motion-Metriken aus der Registrierung mitführen und gegen die geschätzten
  Komponenten testen; korreliert eine dominante Komponente mit der
  Bewegungsspur, ist sie kein Netzwerkbefund.

## Kurzfassung

Vor jeder Interpretation von Eigenwerten:

1. Auf `S_all` gerechnet, nicht auf `C_all`? Eigenwerte gegen die GCaMP-
   Zeitkonstante gehalten?
2. Genug Freezing-Übergänge (gezählt, nicht geschätzt)?
3. Genug getrackte Neuronen (> 30–50) für jedes Session-Paar im Alignment?
4. Schock-Trials ausgeschlossen bzw. gegen Motion-Metriken kontrolliert?

Wird eine dieser Fragen mit "nein" oder "unklar" beantwortet, trägt das
Eigenwert-Ergebnis die beabsichtigte Aussage über Netzwerkdynamik nicht.
