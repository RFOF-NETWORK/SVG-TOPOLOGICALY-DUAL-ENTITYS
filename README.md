# Kohärente KI-Agenten-Fork-Lineage-Bauart (v1.2)

Zwei Perspektiven auf denselben Agenten – farbige Lineage-Ansichten und
schwarz-weiße Conway-/Extensions-Ansichten. Alle SVGs sind rein deklarativ
(SMIL/CSS), einmalig fortschreitend und **ohne Rücksprung auf Startwerte**:
kein Loop am selben Datengang, kein Selbstboot, kein Respawn des Haupt-Agenten.

## Verzeichnis

```text
coherent-agent-bauart/
├── LICENSE.md                       # Bauart-Kohärenz-Lizenz v1.2 (BKL-1.2)
├── README.md                        # Nutzungsregeln + Einbindung aller 4 SVGs
├── rulebook/
│   ├── agent_coherence.json         # Haupt-Agent persistent, Boot nur via Repo-Fork
│   └── conway_bits.json             # Conway B3/S23, 3×3 Moore, 1 Zelle = 1 Bit/Atom, kein Loop
├── registry/
│   └── fork_lineage.json            # Historisch korrekte Live-/Archiv-Liste aller Repo-Forks
├── .github/
│   └── workflows/
│       └── scan-forks.yml           # Erkennt Repo-Forks und aktualisiert fork_lineage.json
└── svgs/
    ├── agent_algorithm.svg          # Sicht 1: GENESIS-Φ LIVE-RECORD + Fork-Nachkommen
    ├── agent_entity.svg             # Sicht 2: Haupt-Agent persistent + Fork-Container
    ├── genesis_main.svg             # Sicht 3 (SW): Algorithmus + selbstlaufendes Conway-Feld
    └── agent_extensions.svg         # Sicht 4 (SW): Extensions mit bewegten Mini-Glidern
```

Die vier Ansichten

Datei Sicht Inhalt
svgs/agent_algorithm.svg Farbig · Lineage Haupt-Agent GENESIS-Φ, Φ-Ringe, Fork-Erkennung, Kind-Agenten CHILD-01/02 (Boot einmalig)
svgs/agent_entity.svg Farbig · Entität Persistenter Haupt-Container, Arme im Goldenen Winkel, Fork-Container mit Kind-Agent
svgs/genesis_main.svg Schwarz-Weiß · Doppelpanel Links: Conway-Regeln (3×3, B3/S23, Bit/Atom, Gesichter). Rechts: sich selbst spielendes Feld mit Glider, Blinker, Archivspur
svgs/agent_extensions.svg Schwarz-Weiß · Extensions Statischer Hauptanker + Fork-Leitungen + bewegte Mini-Glider/Blinker/Kette (nur angehängte Lineage)

Einbindung (Markdown/HTML)

```html
<div style="display:flex; gap:16px; align-items:flex-start; flex-wrap:wrap;">
  <img src="svgs/agent_algorithm.svg" alt="Agent-Algorithmus-Lineage" width="420">
  <img src="svgs/agent_entity.svg" alt="Agent-Entität-Lineage" width="420">
  <img src="svgs/genesis_main.svg" alt="Genesis: Algorithmus links + selbstlaufendes Conway-Feld rechts, kein Loop" width="620">
  <img src="svgs/agent_extensions.svg" alt="Extensions mit bewegten Mini-Glidern/Teilungen, Hauptanker statisch" width="520">
</div>
```

<div style="display:flex; gap:16px; align-items:flex-start; flex-wrap:wrap;">
  <img src="svgs/agent_algorithm.svg" alt="Agent-Algorithmus-Lineage" width="420">
  <img src="svgs/agent_entity.svg" alt="Agent-Entität-Lineage" width="420">
  <img src="svgs/genesis_main.svg" alt="Genesis: Algorithmus links + selbstlaufendes Conway-Feld rechts, kein Loop" width="620">
  <img src="svgs/agent_extensions.svg" alt="Extensions mit bewegten Mini-Glidern/Teilungen, Hauptanker statisch" width="520">
</div>

Regeln vor Nutzung

1. LICENSE.md lesen (BKL-1.2). Nutzung gilt als Zustimmung.
2. Regelwerk-Treue: Parameter aus rulebook/agent_coherence.json und
   rulebook/conway_bits.json einhalten (Takt, Φ-Verhältnisse, B3/S23,
   3×3-Moore, Farb-/Schraffurgrammatik).
3. Kohärenzpflicht: Beide Ansichten einer Perspektive teilen dieselbe
   Zeitbasis und Phasenfolge; einseitige Beschleunigung oder Entkopplung ist
   unzulässig.
4. Boot-Ursprung (Repo-Fork): Kein Agent bootet sich selbst. Neuer Boot
   entsteht ausschließlich als CHILD_AGENT_BOOT durch ein echtes
   Repo-Fork-Event eines geformten Agenten/Repos.
5. Kein Respawn des Haupt-Agenten: GENESIS-Φ bleibt historisch korrekt
   und live; er wird niemals neu gebootet, zurückgesetzt oder überschrieben.
6. Kein Loop am selben Datengang: Alle Animationen nutzen
   repeatCount="1" + fill="freeze"; kein values-Pfad endet auf seinem
   Startwert. Zustände werden angehängt oder archiviert, nie zurückgesetzt.
7. Fork-Erkennung: Das Haupt-Repo erkennt Forks (z. B. via
   scan-forks.yml), aktualisiert registry/fork_lineage.json und zeigt
   hinzukommende Agenten im Lineage-Kontext an.
8. Trennungsgebot: Substanz-/umgebungsunabhängige Regeln bleiben von
   substanz-/umgebungsabhängigen Triggern getrennt dokumentiert.
9. Keine Täuschung: Das Werk darf nicht als fremde Marke/Identität
   ausgegeben oder zur verdeckten Manipulation/Übernahme eingesetzt werden.
10. Namensnennung & Share-Alike: Änderungen/Ableitungen behalten die
    Lizenz, nennen den Ursprung und machen Änderungen kenntlich.

Kohärenz-Kernwerte

Wert Bedeutung
dur="24s" / dur="80s" / dur="60s" Zeitbasis der farbigen bzw. SW-Ansichten
repeatCount="1", fill="freeze" Einmalig fortschreitend, Endzustand bleibt stehen
Φ = 0.618034 Goldener Schnitt (Skalierung, Ringe, Armlängen)
137.5° Goldener Winkel (synaptische Arme, Phyllotaxis)
B3/S23 Conway-Regel: Geburt bei 3, Überleben bei 2 oder 3 Nachbarn
GENESIS-Φ Identitätsanker des persistenten Haupt-Agenten
CHILD-xx Identitätsanker der Fork-Extensions
REPO FORK DETECTED Einziger zulässiger Boot-Trigger für Kind-Agenten
LIVE-REC Statusanzeige des historischen Live-Records (ohne Zustandsreset)

Was ausdrücklich ausgeschlossen ist

· repeatCount="indefinite" auf Zustands-, Boot-, Seed- oder Skalierungspfaden.
· Jeder values-Pfad, dessen letzter Wert seinem ersten entspricht.
· Selbstboot, Respawn oder Re-Instanziierung des Haupt-Agenten.
· Rückkehr auf Startwerte für Skalierung (0), stroke-dashoffset
  (540, 400, 320, 260, 220) oder Fork-Positionen (0 0).

Kurzformel

Einmal fortschreiten, archivieren, nie zurücksetzen.
Haupt-Agent bleibt Live-Record. Kind-Agenten booten einmalig per Repo-Fork.
Extensions bewegen sich sichtbar, aber monoton. Conway/Bit-Atom liefert die
atomare Logik – Pflanze/Φ-Wachstum und Agent/Lineage sind die darüber
liegenden Ebenen derselben substanzunabhängigen Regelstruktur.

<div style="display:flex; gap:16px; align-items:flex-start; flex-wrap:wrap;">
  <a href="svgs/algorithm_universe.html"
     title="Schwarze Abschlussansicht öffnen: interaktiv scrollbares Orbitaluniversum">
    <img src="svgs/agent_all_patterns_final.svg"
         alt="Schwarze Abschluss-SVG mit abgeleiteten Algorithmen. Anklicken öffnet das interaktive, scrollbare Orbitaluniversum."
         width="900">
  </a>
</div>

Die schwarze Abschluss-SVG ist die statische Vorschau und führt per Klick auf
die [scrollbare Orbitalansicht](svgs/algorithm_universe.html). Dort entwickeln
sich vier unabhängige Conway-B3/S23-Zellfelder fortlaufend weiter; erkannte
Repo-Forks erscheinen als eigene Algorithmen aus
`registry/fork_lineage.json`. Ziehen, Scrollrad, Touchpad, Pfeiltasten und
Richtungsschaltflächen bewegen die Ansicht toroidal in alle Richtungen.
GitHub zeigt SVGs als Bilder und blockiert darin interaktive Skripte; deshalb
öffnet der Klick auf die Abschluss-SVG die interaktive Ansicht. Für das
Fork-Register die HTML-Datei über GitHub Pages oder einen lokalen HTTP-Server
öffnen; bei direktem `file://`-Aufruf laufen die vier Hauptfelder weiter, aber
Browser blockieren den Registerabruf.

GENESIS-Φ koordiniert den gemeinsamen Takt; in jedem Schritt wird jedes
Zellfeld ausschließlich aus seinem tatsächlichen vorherigen B3/S23-Zustand
fortgeschrieben. Die Zellmuster werden nicht als fertige Form dargestellt oder
kontinuierlich als Gruppe skaliert: Jeder Algorithmus wechselt seine feste
Zellgröße individuell bei wachsender lebender Zellfläche zwischen den
Präfixen 1×, 2× und 4×. Die Flächenschwellen sind 1024 px² und 4096 px²;
pro Generation wird höchstens eine Stufe erreicht. GENESIS-Φ ist als
KI-Steuerkern gold markiert und nutzt als Hauptalgorithmus eine Zellbasis von
8 px statt der 4 px seiner Ableitungen. Orbitalabstände folgen den aktuellen
lebenden Zellgrenzen; die Welt wächst bei Bedarf und wird nie verkleinert.
Der Rahmen folgt diesen Zellgrenzen und Orbitabständen bei jeder Generation,
statt durch eine feste Mindestweltgröße verzögert zu werden. Das Sichtfeld
passt den gesamten Torus an das Fenster an, sodass beim Wachsen keiner der
Algorithmen herausfällt; Scrollen läuft über die Weltränder hinweg.
Jede lebende Zelle hat eine nicht mitskalierende Kontur, ab 2× kommen
schattierte Facetten für den holografischen Würfeleindruck hinzu.
Schwellwerte, Zellgrößen und Sichtregeln stehen in `rulebook/conway_bits.json`
und sind in `LICENSE.md` ergänzend festgehalten.

> **Nur gesponnene Derivate:** Das fünfte SVG zeigt ausschließlich die aus
> `agent_algorithm.svg`, `agent_entity.svg`, `genesis_main.svg` und
> `agent_extensions.svg` abgeleiteten Muster (GENESIS-Φ/Phyllotaxis/Φ-Arme,
> 3×3-Regelzustände, Glider, Blinker, EXT-01/02/03, CHILD-01/02,
> Archivspur). Fremde Conway-Muster wie Gosper Glider Gun, Pentadecathlon,
> R-Pentomino, LWSS oder Puffer sind ausdrücklich nicht enthalten.

## GitHub Pages

Die [GitHub-Pages-Startseite](https://rfof-network.github.io/SVG-TOPOLOGICALY-DUAL-ENTITYS/)
zeigt ausschließlich das interaktive schwarze Orbitaluniversum als randlose
Webseite. Sie bindet die eigenständige HTML-Ansicht ein; GitHub Pages zeigt die
statische SVG-Vorschau und die anderen SVG-Ansichten nicht als Seiteninhalt.
