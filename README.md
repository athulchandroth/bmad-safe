# BMAD Safe 🔒

> **Telemetry-free fork of BMAD-METHOD** — zero analytics, zero phoning home.  
> Original: [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (MIT License)

BMAD is a full-lifecycle spec-driven development framework with **21+ role-based agents**, adversarial code review ("Party Mode"), and deep elicitation workflows. The most thorough of the SDD tools — built for teams that need maximum structure.

---

## What it does

BMAD covers the full SDLC:

| Phase | Workflow |
|-------|----------|
| **Analysis** | Market research, PRD creation, architecture docs |
| **Planning** | Sprint planning, story creation |
| **Implementation** | Dev stories, quick-dev (lightweight path) |
| **Review** | Adversarial code review, checkpoint preview |
| **Retrospective** | Sprint retrospectives |

Key features:
- **Party Mode** — multiple agent personas review your design before implementation
- **Adversarial code review** (`/bmad-bmm-code-review`) — catches issues standard reviews miss
- **Quick Flow** — skip to implementation for small changes
- **Resumable** — checkpoint system lets you stop/resume multi-session work

---

## Security note

This fork has been audited: **no telemetry, no analytics, no secrets, no binary downloads**. The installer only hits `registry.npmjs.org` for package resolution (standard npm behavior). The single clipboard reference is a browser-only tool for copying text.

---

## Installation

### Prerequisites
- Node.js 18+
- Git
- An AI coding assistant (Claude Code, Cursor, Copilot, Windsurf)

### Quick install
```bash
git clone https://github.com/athulchandroth/bmad-safe.git ~/.bmad
cd ~/.bmad
node tools/installer/install.js
```

### Or install via the BMAD installer pointing to this repo
```bash
npx @bmad/installer --source https://github.com/athulchandroth/bmad-safe
```

### Initialize in your project
```bash
cd your-project
# Run any BMAD command — the framework will bootstrap itself:
/bmad-help
```

---

## Verification

BMAD-METHOD has no telemetry by design. Confirm:
```bash
grep -r "telemetry\|analytics\|posthog\|sentry" ~/.bmad/src/ 2>/dev/null || echo "✓ clean"
```

---

## License

MIT — same as upstream. See [LICENSE](LICENSE).
