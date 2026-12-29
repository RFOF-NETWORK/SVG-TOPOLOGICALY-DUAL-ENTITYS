# SVG-TOPOLOGICALY-DUAL-ENTITYS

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
