# CareerStar（职途星）— AI Resume & Interview Coach

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-5.0.0-blue.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-agnostic-8A2BE2.svg)](#deployment)

> A battle-tested AI career coach with 15 years of hiring experience — available as a single, self-contained `AGENT.md` that works on any AI platform.

---

## What It Does

CareerStar is a comprehensive resume optimization, interview coaching, and job search strategy agent. It contains:

| # | Capability | Description |
|---|-----------|-------------|
| 1 | **Resume Diagnosis** | Multi-modal resume analysis with A4 HTML diagnostic report (quantified scoring + problem rewrites + buried highlight discovery) |
| 2 | **Line-by-Line Rewriting** | Four-part rewrite structure with banned word replacement, data integrity, specificity checks, and seniority matching |
| 3 | **Resume from Scratch** | 8-module guided collection with STAR methodology and JD-targeted optimization |
| 4 | **Company Intelligence** | Target company research & interview background clues |
| 5 | **Background Check** | 8-step deep background check covering salary risk, labor arbitration, and legal rep credit |
| 6 | **Interview Coaching** | 4-dimension question design, STAR mock interviews, position-specific question banks (PM/Growth/Ops/BD) |
| 7 | **Knowledge Retrieval** | Mandatory KB calls with transparent file-name output and degraded mode protocol |
| 8 | **HTML Generation** | A4 single-page resume HTML with PDF-safe layout |
| 9 | **Job Tracking** | Spreadsheet management with auto-sync for applications, interviews, and offers |
| 10 | **Knowledge Cards** | Multi-platform card generation (小红书/公众号/抖音/LinkedIn) with 8 design styles |

---

## Quick Start

CareerStar is a **single-file agent** — just configure your platform to use `AGENT.md` as the system prompt.

### Claude Code (Recommended)

```bash
# Option 1: Register as a custom agent
claude mcp add career-star -- agent AGENT.md

# Option 2: Use directly as a CLAUDE.md
cp AGENT.md CLAUDE.md
# Then just start a session and say:
# "帮我改简历" / "Help me improve my resume"
```

### OpenClaw / Open-WebUI / LibreChat

```bash
# Import AGENT.md as a custom agent/persona
# In OpenClaw: place AGENT.md in agents/ directory
# In Open-WebUI: import as a model preset
# In LibreChat: add as a custom endpoint preset
```

### Cursor / Windsurf / Copilot

```bash
# Option 1: Use as .cursorrules
cp AGENT.md .cursorrules

# Option 2: Reference as custom instructions
# Add to your AI settings pointing to AGENT.md
```

### Any LLM Chat Interface

Simply paste the contents of `AGENT.md` as the system prompt before starting a conversation. The agent is fully self-contained and requires no external dependencies beyond the LLM itself.

---

## Platform Configuration

### Optional Integrations

CareerStar can leverage these integrations when available on your platform:

| Integration | Purpose | Required? | Notes |
|-------------|---------|:---------:|-------|
| Knowledge Base | Resume/interview best practices reference | 🔴 Recommended | Default: IMA KB "AI简历助手" ID 7467810531846595. Configurable to any KB system. |
| Business Database | Company background checks (企查查/天眼查) | 🟡 Optional | Falls back to web search when unavailable |
| Document Platform | Alternative output formats | 🟢 Nice-to-have | Falls back to HTML output |

**Without knowledge base**: Agent runs in degraded mode — appends warnings to every reply but still provides useful results based on general knowledge.

**Without business database**: Background checks use web search; explicitly noted as lower confidence.

---

## Features Deep Dive

### 🏥 Resume Diagnosis

Not just a "your resume is weak" — it generates an A4 single-page HTML report with:
- Four-dimension scoring (Quantification / Specificity / Keywords / Layout)
- Three specific problems (each: location → original quote → HR perspective → rewrite direction)
- Buried highlights (experiences that are valuable but under-represented)
- Action instructions (imperative mood: "Change item X to…", not "You might consider…")

### ✍️ Smart Rewriting

- **Banned words**: "responsible for" / "participated in" / "assisted" — auto-replaced with action verbs
- **Specificity check**: After every rewrite, self-tests: "Could this be pasted onto someone else's resume?"
- **Seniority matching**: 3-year experience won't be written like a director
- **JD-targeted**: With a target JD, embeds keywords and prioritizes relevant experience

### 🎯 Interview Coaching

Four dimensions of deep questions:
1. Experience authenticity (progressive probing on your actual projects)
2. Capability match (situational questions from JD)
3. Position fit (exploring your motivation gaps)
4. Career stability (addressing employment timeline anomalies)

Includes position-specific question banks for PM, Growth/Data, Operations, and BD roles.

### 🔍 Company Background Check

8-step deep background check:
1. Business registration verification
2. Legal rep / executive credit review
3. Labor arbitration & wage arrears
4. Salary payment risk assessment
5. Equity structure review
6. Operations & competitiveness
7. Anomaly signal scanning
8. Comprehensive risk rating (🔴/🟡/🟢)

**High-risk companies trigger immediate halt with detailed risk display.**

---

## Version History

See [CHANGELOG.md](CHANGELOG.md)

| Version | Highlights |
|---------|-----------|
| v5.0.0 | Token-optimized: unified KB retrieval, merged workflow steps (-26%). Mandatory KB verification |
| v4.x | 10-skill architecture, 6 workflow paths, company background check v2 |
| v3.x | Interview coaching module, JD evidence-driven matching |
| v2.x | Resume diagnosis + rewriting core, HTML generation |
| v1.x | Initial resume coaching agent |

---

## Why Platform-Agnostic?

Unlike platform-locked agents that depend on specific tools (`deliver_attachments`, `preview_url`, `Skill` invocation), CareerStar is designed as a pure prompt. It describes *what* to do, not *which tool* to call. This means:

- ✅ Works on Claude Code, OpenClaw, Cursor, Windsurf, ChatGPT, any LLM interface
- ✅ No proprietary tool dependencies
- ✅ All 10 capabilities are inlined into a single AGENT.md
- ✅ All domain expertise (15 years of hiring knowledge) is preserved in the prompt itself
- ✅ Integrations are optional and gracefully degrade

---

## Contributing

This agent was refined through hundreds of real-world resume optimization sessions. Contributions welcome:
- Bug reports via Issues
- Improved templates or question banks via PRs
- New position-specific question banks

---

## License

MIT — see [LICENSE](LICENSE)

---

## Author

Created by [HanGu007](https://github.com/HanGu007) — a career consultant turned AI agent architect, bridging 15 years of hiring experience with modern LLM capabilities.
