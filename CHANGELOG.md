# Changelog

All notable changes to CareerStar (职途星).

---

## [5.0.0] — 2026-06-17 — Platform-Agnostic Release

### 🚀 Major: Platform-Agnostic Rewrite
- **Complete de-platforming**: All WorkBuddy-specific tool references removed
- All 10 skills inlined into single `AGENT.md` — no more separate SKILL.md files
- Replaced platform-specific tools with generic capability descriptions:
  - `deliver_attachments` → "provide the file to the user"
  - `preview_url` → "open HTML in browser to verify"
  - `Skill` invocation → all content inlined directly
  - MCP-specific API calls → generic "use available business database APIs"
- Made knowledge base ID configurable (default IMA KB 7467810531846595 retained as reference)
- Added multi-platform deployment guide (Claude Code, OpenClaw, Cursor, etc.)
- Graceful degradation: all integrations made optional with clear degraded mode notices

### 📁 New Repository Structure
- Single `AGENT.md` — complete, self-contained system prompt
- `README.md` — multi-platform deployment guide
- `CHANGELOG.md` — version history
- `LICENSE` — MIT
- `.gitignore` — standard ignores

### 🔧 Removed
- `.codebuddy-plugin/` directory structure (WorkBuddy-specific)
- `plugin.json` (WorkBuddy-specific)
- `marketplace.json` references
- `scripts/` directory (platform tooling scripts)
- `templates/` Excel templates (can be generated on-demand)
- `references/` files (content inlined into AGENT.md)
- `avatars/` (unnecessary for platform-agnostic distribution)

---

## [4.5.0] — 2026-06-15 — WorkBuddy Expert v5

### Optimizations
- Token-optimized architecture: -48% total lines
- Unified KB retrieval: 3 separate calls merged into 1
- Merged workflow steps: Path A reduced from 19 to 14 steps (-26%)
- References/ on-demand loading

### Features
- 🔴 Enforced KB verification before any diagnostic/optimization work
- Interview coaching v1.1: speed mode, JD evidence-driven matching, position-specific question banks
- Knowledge card generator v2.0: 8 design styles, multi-platform support

---

## [4.0.0] — 2026-Q2

### Major
- 10-skill architecture with Skill invocation discipline
- 6 workflow paths (A-F) covering all user journeys
- Company background check v2: 8-step deep background check
- Salary risk / labor arbitration / legal rep credit special review
- Job tracking archive with Excel auto-sync

---

## [3.0.0] — 2026-Q1

### Features
- Interview coaching module: 4-dimension question design
- JD evidence-driven matching analysis
- STAR mock interview + response coaching
- Position-specific question banks (PM, Growth, Ops, BD)

---

## [2.0.0] — 2025-Q4

### Features
- Resume diagnosis with HTML diagnostic report
- Line-by-line rewriting with four-part structure
- Personal profile four-sentence structure
- Resume HTML generator with A4 single-page layout
- PDF anti-break layout rules

---

## [1.0.0] — 2025-Q3

### Initial Release
- Basic resume coaching agent
- Knowledge base retrieval integration
- Company intelligence analysis
