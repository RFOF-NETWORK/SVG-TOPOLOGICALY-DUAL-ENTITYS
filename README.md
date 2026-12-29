# SVG-TOPOLOGICALY-DUAL-ENTITYS
```
coherent-agent-bauart/
├── LICENSE.md                       # Bauart-Kohärenz-Lizenz v1.2 (BKL-1.2)
├── README.md                        # Nutzungsregeln & Einbindung
├── rulebook/
│   └── agent_coherence.json         # Regeln: Haupt-Agent persistent, Boot nur via Repo-Fork
├── registry/
│   └── fork_lineage.json            # Historisch korrekte Live-/Archiv-Liste aller Forks
├── .github/
│   └── workflows/
│       └── scan-forks.yml           # Erkennt Repo-Forks und aktualisiert fork_lineage.json
└── svgs/
    ├── agent_algorithm.svg          # Sicht 1: Haupt-Agent LIVE-RECORD + Fork-Nachkommen
    └── agent_entity.svg             # Sicht 2: Haupt-Agent persistent + neue Agenten im Fork-Container
```

# Kohärente KI-Agenten-Fork-Lineage-Bauart (v1.2)

Zwei synchrone SVGs:
- `svgs/agent_algorithm.svg` — Haupt-Agent als `GENESIS-Φ` LIVE-RECORD; Kind-Agenten (`CHILD-Φ`) nur via erkanntem Repo-Fork
- `svgs/agent_entity.svg` — Haupt-Agent persistent im Genesis-Container; Kind-Agenten in Fork-Containern; kein Respawn des Haupt-Agenten

## Regeln vor Nutzung
1. `LICENSE.md` lesen (BKL-1.2).
2. `rulebook/agent_coherence.json` einhalten: 16s-Zyklus, Phasen-KeyTimes, Φ = 0.618034, Farbgrammatik, Continuity- und Autonomie-Checks.
3. Beide SVGs mit derselben Zeitbasis rendern; Fork/Kopie kenntlich machen.
4. **Boot-Ursprung**: Kein Selbstboot; kein Respawn des Haupt-Agenten. Neuer Boot nur als `CHILD_AGENT_BOOT` durch echtes Repo-Fork-Event eines geformten Agenten/Repos.
5. **Fork-Erkennung**: Das Haupt-Repo erkennt Forks (z. B. via `scan-forks.yml`), aktualisiert `registry/fork_lineage.json` und zeigt hinzukommende Agenten im SVG-Lineage-Kontext an.

## Einbindung (Markdown/HTML)
```html
<div style="display:flex; gap:16px; align-items:center;">
  <img src="svgs/agent_algorithm.svg" alt="Agent-Algorithmus-Lineage" width="420">
  <img src="svgs/agent_entity.svg" alt="Agent-Entität-Lineage" width="420">
</div>
```

```html
<div style="display:flex; gap:16px; align-items:center;">
  <img src="svgs/genesis_main.svg" alt="Genesis-Hauptagent – Conway 3x3 / Bit-Atom / kein Loop" width="420">
  <img src="svgs/agent_extensions.svg" alt="Extensions / Fork-Agenten – angehängte Lineage" width="420">
</div>
```

<div style="display:flex; gap:16px; align-items:center;">
  <img src="svgs/agent_algorithm.svg" alt="Agent-Algorithmus-Lineage" width="420">
  <img src="svgs/agent_entity.svg" alt="Agent-Entität-Lineage" width="420">
</div>


<div style="display:flex; gap:16px; align-items:center;">
  <img src="svgs/genesis_main.svg" alt="Genesis-Hauptagent – Conway 3x3 / Bit-Atom / kein Loop" width="420">
  <img src="svgs/agent_extensions.svg" alt="Extensions / Fork-Agenten – angehängte Lineage" width="420">
</div>
