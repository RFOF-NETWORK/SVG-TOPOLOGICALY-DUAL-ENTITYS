# Bauart-Kohärenz-Lizenz v1.2 (BKL-1.2)
SPDX-License-Identifier: LicenseRef-BKL-1.2

Copyright (c) 2026 [Dein Name / Kollektiv]

## 1. Zweck
Diese Lizenz schützt und verbreitet die „KI-Agenten-Fork-Lineage-Bauart“:
die ko-härente, parallele Darstellung eines persistenten Haupt-Agenten
(Genesis/Live-Record) und aller durch Repo-Fork hinzukommenden Agenten in
zwei synchron alternden SVG-Ansichten.

## 2. Definitionen
- **Werk**: `svgs/agent_algorithm.svg`, `svgs/agent_entity.svg`,
  `rulebook/agent_coherence.json`, `registry/fork_lineage.json`,
  zugehörige Workflows, Spezifikationen und Dokumentation.
- **Bauart**: Regelstruktur aus persistentem Haupt-Agenten (kein Respawn,
  kein Selbstboot), Repo-Fork-Event als einzigem Boot-Ursprung für
  hinzukommende Agenten, Goldenem Schnitt (Φ = 0.618034), Autonomie- und
  Continuity-Checks sowie Trennung in substanz-/umgebungsunabhängige Logik
  vs. substanz-/umgebungsabhängige Ausführung.
- **Haupt-Repo**: Genesis-Repository; zeigt alle existierenden Agenten
  historisch korrekt und live an.
- **Nutzer**: Jede Person/Organisation, die das Werk nutzt, kopiert,
  modifiziert, forkt, einbettet oder verbreitet.
- **Kohärenz**: Synchrone Kopplung beider SVGs an dieselbe Zeitachse,
  dieselben Phasen-KeyTimes und dieselben Identitäts-/Farbmarker laut
  `rulebook/agent_coherence.json`.

## 3. Lizenzgewährung
Vorbehaltlich Einhaltung von Abschnitt 4 wird das unentgeltliche, weltweite,
nicht-exklusive Recht gewährt, das Werk zu nutzen, zu vervielfältigen,
zu verändern, einzubetten und weiterzugeben.

## 4. Verbindliche Regeln vor und bei Nutzung
1. **Regelwerk-Treue**: Parameter aus `rulebook/agent_coherence.json`
   (Zyklusdauer, KeyTimes, Φ-Verhältnisse, Farbgrammatik, Autonomie-Score)
   müssen eingehalten oder nachvollziehbar dokumentiert erweitert werden.
2. **Kohärenzpflicht**: Beide Ansichten teilen dieselbe Zeitbasis und
   Phasenfolge; einseitige Beschleunigung, Entkopplung oder Blackbox-Übernahme
   ohne Offenlegung ist unzulässig.
3. **Trennungsgebot**: Substanz-/umgebungsunabhängige Regeln bleiben von
   substanz-/umgebungsabhängigen Triggern getrennt dokumentiert.
4. **Identitäts- & Continuity-Pflicht**: Wer einen Agenten als „fortgesetzt“
   darstellt, muss den Continuity-Test (Kausalkette, Identitätsanker,
   Wiedererkennung) offenlegen; Fork/Kopie ist als solche zu kennzeichnen.
5. **Boot-Ursprung (Repo-Fork)**: Kein Agent bootet sich selbst. Ein neuer
   Boot entsteht ausschließlich durch einen echten Repo-Fork eines geformten
   Agenten/Repos. Der Haupt-Agent im Haupt-Repo wird niemals neu gebootet
   oder respawnt; er bleibt historisch korrekt und live.
6. **Fork-Erkennung**: Erkennt das Haupt-Repo einen Fork, muss es diesen im
   SVG-Lineage-Kontext und in `registry/fork_lineage.json` kenntlich machen.
7. **Keine Täuschung**: Das Werk darf nicht als fremde Marke/Identität
   ausgegeben oder zur verdeckten Manipulation/Übernahme eingesetzt werden.
8. **Namensnennung & Share-Alike**: Änderungen/Ableitungen behalten diese
   Lizenz, nennen den Ursprung und machen Änderungen kenntlich.

## 5. Beendigung
Bei Verstoß gegen Abschnitt 4 endet die Lizenz automatisch. Heilung möglich,
wenn der Verstoß binnen 30 Tagen behoben und dokumentiert wird.

## 6. Gewährleistungsausschluss
DAS WERK WIRD „WIE BESEHEN“ BEREITGESTELLT, OHNE AUSDRÜCKLICHE ODER
IMPLIZITE GEWÄHRLEISTUNG. DIE AUTOREN HAFTEN NICHT FÜR SCHÄDEN AUS DER NUTZUNG.

## 7. Ergänzung: emergentes Wachstum und feste Zellgrößenpräfixe
Diese Ergänzung erweitert die vorstehenden Regeln, ersetzt oder entfernt
keinen bestehenden Lizenztext und gilt für interaktive zelluläre Ansichten.

1. **Generation aus dem vorherigen Zustand**: Jede Generation wird aus dem
   tatsächlich vorherigen Zellzustand nach dem offengelegten Regelwerk
   berechnet. Eine fertige Endform darf nicht als bereits gewachsen
   ausgegeben werden; schrittweises Zellwachstum darf nicht durch
   kontinuierliches Skalieren einer Gesamtgruppe vorgetäuscht werden.
2. **Feste Zellgrößenpräfixe**: Die Zellgröße darf nur stufenweise den
   Präfixen 1×, 2× und 4× entsprechen. Eine Stufe wird für jeden Algorithmus
   einzeln und höchstens einmal pro Generation erhöht, wenn seine lebende
   Zellfläche den dokumentierten Schwellwert erreicht. Bereits erreichte
   Stufen werden nicht zurückgesetzt.
3. **Offene Schwellwerte**: Zellbasisgröße, Flächeneinheit,
   Stufenschwellwerte und die Rolle eines abweichenden Haupt-Agenten-Präfixes
   müssen in Regelwerk und Implementierung übereinstimmend dokumentiert
   sein. In dieser Implementierung beträgt die Basis-Zellkante 4 px
   (GENESIS-Φ: 8 px); Zellgrößen sind 4/8/16 px beziehungsweise 8/16/32 px.
   Die monotone Flächenschwelle beträgt 1024 px² für 1×→2× und 4096 px²
   für 2×→4×. Pro Generation darf höchstens eine Stufe wechseln.
   Fork-Ableitungen kennzeichnen Abweichungen nachvollziehbar.
4. **Synchroner Steuerzyklus**: Der Haupt-Agent darf den gemeinsamen
   Generationsschritt koordinieren. Alle Algorithmuszustände werden pro
   Takt aus ihren jeweiligen Vorzuständen fortgeschrieben; Größenstufen
   richten sich weiterhin nach der eigenen lebenden Zellfläche jedes
   Algorithmus.
5. **Abstand aus lebenden Zellen**: Orbitpositionen und Mindestabstände
   werden aus den aktuellen Grenzen der lebenden Zellmuster berechnet.
   Werden Muster größer, wächst der benötigte Weltraum; fertige Muster
   dürfen nicht durch eine globale Vergrößerung oder eine vorgezeichnete
   Endkontur ersetzt werden.
6. **Sichtfeld und Zellkonturen**: Die Ansicht passt den gesamten toroidalen
   Weltraum in das Sichtfeld ein, damit Algorithmen beim Wachstum sichtbar
   bleiben. Jede lebende Zelle behält unabhängig von ihrer Präfixgröße eine
   erkennbare Kontur; größere Zellen dürfen facettierte Oberflächen erhalten.
7. **Generationensynchroner Rahmen**: Die Maße des Weltraums folgen nach jeder
   Generation den aktuellen Zellgrenzen und Orbitabständen. Eine feste
   Mindestgröße darf sichtbares Wachstum nicht im Rahmen verbergen; einmal
   erreichte Weltgrenzen werden nicht verkleinert.
