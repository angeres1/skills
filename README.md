# skills

> Domain skills for AI-assisted development — compatible with Claude Code, Cursor, Windsurf, Codex, Gemini CLI, and all [skills.sh](https://skills.sh)-supported agents.

Built by **Angello Otalora** · IT Service Delivery & Operations · Latin America & Caribbean

---

## Available Skills

### 🛠️ service-delivery-manager

Expert guidance for IT service delivery management — covering the full modern SDM scope:

- SLA governance & ticket management (Incident + Request Fulfilment)
- SOW & contract drafting
- Client & stakeholder communication
- Technician dispatching & resource optimization
- KPI reporting & analytics
- Process definition & improvement (ITIL v4, DMAIC, PDCA)
- AI-assisted service delivery (AIOps, predictive analytics, self-healing)
- Governance, risk & AI ethics (HITL, shadow AI, bias mitigation)
- Workforce enablement & AI strategy

**Install:**
```bash
npx skills add https://github.com/angeres1/skills --skill service-delivery-manager
```

---

## Installation

### Single skill
```bash
npx skills add https://github.com/angeres1/skills --skill service-delivery-manager
```

### Into a specific project
```bash
cd /your/project
npx skills add https://github.com/angeres1/skills --skill service-delivery-manager
```

Skills are installed to `.agents/skills/` and auto-symlinked to Claude Code and Windsurf when detected.

---

## Compatibility

| Agent | Supported |
|-------|-----------|
| Claude Code | ✅ (symlink) |
| Cursor | ✅ |
| Windsurf | ✅ (symlink) |
| Codex | ✅ |
| Gemini CLI | ✅ |
| Amp | ✅ |
| Cline | ✅ |
| GitHub Copilot | ✅ |
| OpenCode | ✅ |
| Warp | ✅ |

---

## How Skills Work

Each skill is a `SKILL.md` file that provides domain expertise to AI agents. When loaded,
the agent reasons with real-world operational knowledge instead of generic assumptions.

These skills are designed to complement the [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
framework — BMAD handles the development methodology, these skills provide the domain context.

---

## Author

**Angello Otalora**
IT Operations & Service Delivery · B2Americas
Latin America & Caribbean

---

## License

MIT — free to use, adapt, and share.
