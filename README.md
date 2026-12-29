# skills

A collection of reusable AI agent skills organized by target harness.

## Master Index

| Skill | Harness | Description |
| --- | --- | --- |
| [antigravity-prompt-master](gemini/antigravity-prompt-master/SKILL.md) | Gemini | Reconstructs raw user prompts into high-signal, ready-to-paste instructions—prioritizing Google Antigravity `/swarm` orchestration with explicit model pinning (Gemini Neon Extra for coordinator/reviewer, Gemini Helium High for workers), with secondary tracks for Claude and Google Flow visual/video prompts. |

## Repository Layout

```text
skills/
├── README.md                  # Master index table (skill, harness, description)
├── LICENSE
├── antigravity/               # Antigravity-specific skills & workflows
│   └── <skill-name>/
│       └── SKILL.md
└── gemini/                    # Gemini app skills
    └── <skill-name>/
        └── SKILL.md
```

## License

This repository is licensed under the [MIT License](LICENSE).
