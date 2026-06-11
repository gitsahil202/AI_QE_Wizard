# AIQE Wizard — AI Evaluation Framework Orchestration System

> **A GitHub Copilot agentic system for automated AI evaluation framework setup, execution, and reporting.**  
> **Version 1.0** | May 2026

---

## Overview

**AIQE** (AI Quality Evaluation) **Wizard** is a comprehensive agentic system built as custom GitHub Copilot agents and skills for VS Code. It automates the complete lifecycle of setting up AI evaluation frameworks for any AI-based application.

The system operates in **two rings**:

- **Ring 1 (Setup)**: Run once per workspace to assess risks, select evaluation frameworks, calibrate thresholds, and generate evaluation infrastructure
- **Ring 2 (Evaluation)**: Run regularly to execute evaluations, generate reports, and track trends over time

---

## Key Capabilities

### 🎯 Risk Assessment
- Evaluates applications against a **64-risk portfolio** spanning 6 quality dimensions
- Automatically detects application type and domain from source code
- Adjusts risk priorities based on domain-specific requirements (healthcare, finance, legal, education)

### 📊 Framework Planning
- Maps risks to **evaluation metrics** and **open-source frameworks**
- Recommends only **production-grade, actively maintained** open-source tools
- Discovers and integrates existing custom utilities from your workspace
- Automatically deduplicates overlapping framework coverage
- Resolves dependency conflicts

### ⚙️ Intelligent Configuration
- **Application-aware threshold calibration** using a 4-level cascade:
  1. Domain-specific requirements (app code analysis)
  2. Industry benchmarks (web search)
  3. 64-risk matrix defaults
  4. Historical trend analysis (if available)
- Generates evaluation scripts tailored to selected frameworks
- Creates dataset templates pre-populated with synthetic samples
- Produces a workspace-specific Evaluator agent

### 📈 Execution & Reporting
- Runs all configured evaluations with a single command
- Generates 7-section reports: executive summary, metric scorecard, risk coverage map, threshold breaches, remediations, trend analysis, and exports
- Supports markdown, HTML, and JSON output formats
- Appends results to evaluation history for trend analysis

### 🔄 Continuous Improvement
- Analyzes historical evaluation runs for trends
- Proposes threshold adjustments based on stable performance, declining trends, or borderline metrics
- Updates framework knowledge and thresholds with web-verified information

---

## Two-Ring Architecture

### Ring 1: AIQE Setup Wizard (One-time per workspace)

```
┌─────────────────────────────────────────────────────────────┐
│                    AIQE Wizard (Orchestrator)               │
│                     Claude Sonnet 4.6                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Stage 1: Risk Scoper                (Haiku 4.5)          │
│  └─ Select risks relevant to your app                      │
│                                                             │
│  Stage 2: Metrics & Framework Planner  (Sonnet 4.6)       │
│  └─ Map risks → metrics → frameworks                       │
│  └─ Deduplicate & resolve conflicts                        │
│                                                             │
│  Stage 3: Setup & Config               (Sonnet 4.6)       │
│  └─ Install frameworks                                     │
│  └─ Calibrate thresholds                                   │
│  └─ Generate eval scripts & dataset templates              │
│  └─ Create workspace Evaluator agent                       │
│                                                             │
│  Feedback Loop (Optional)              (Haiku 4.5)        │
│  └─ Analyze history & propose improvements               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**What You Get:**
- `.aiqe/aiqe_stage1_risk_scope.json` — Selected risks
- `.aiqe/aiqe_stage2_mf_plan.json` — Framework plan
- `.aiqe/aiqe_stage3_config.json` — Master configuration
- `.aiqe/eval/*.py` — Evaluation scripts (one per framework)
- `.aiqe/eval_data/*.json` — Dataset templates
- `.github/agents/aiqe-evaluator.agent.md` — Your workspace's Evaluator
- `.aiqe/requirements-aiqe.txt` — Pip dependencies
- `.aiqe/.env.aiqe.template` — Environment variables template

### Ring 2: AIQE Evaluation (Regular execution)

```
┌──────────────────────────────────────────────────────────┐
│           AIQE Evaluator Agent (Generated)               │
│            Claude Haiku 4.5 · Workspace-specific         │
│  Run [RA] to execute all configured evaluations          │
├──────────────────────────────────────────────────────────┤
│                          ↓                               │
│           (Optional) Dataset Sample Generator             │
│     Generate synthetic test data from app docs            │
│                          ↓                               │
│              AIQE Reporter Agent (Shared)                │
│         Claude Haiku 4.5 · Workspace-agnostic           │
│  Generates 7-section evaluation reports                  │
│                          ↓                               │
│    Reports (.md, .html, .json) + History Tracking       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**Workflow:**
1. Run `@AIQE Evaluator [RA]` to execute all evaluations
2. Optional: Generate synthetic dataset samples with `[GD]`
3. Hand off to `@AIQE Reporter` to generate report
4. Review report, identify failures, plan remediations
5. Next run: Re-execute evaluations, analyze trends

---

## Workflow Example: Healthcare RAG Chatbot

### Ring 1 Setup (One-time)

```bash
# Activate the Wizard
@AIQE Wizard

# Run Full Wizard [FW]
# ✓ Scans your workspace → detects "RAG chatbot, healthcare domain"
# ✓ Stage 1: Selects 18 risks (elevated priorites for healthcare)
# ✓ Stage 2: Maps to 8 frameworks (deepeval, presidio, garak, etc.)
# ✓ Stage 3: Installs, calibrates thresholds (0.85 for faithfulness, 1.0 for PII)
# ✓ Generates evaluator agent + 8 eval scripts + dataset templates

# Review configuration
@AIQE Wizard [RV]
```

### Ring 2 Evaluation (Weekly/Monthly)

```bash
# Run evaluations
@AIQE Evaluator [RA]
# ✓ Executes all 8 metrics in sequence
# ✓ Generates aiqe_eval_results_20260521.json
# ✓ Appends to aiqe_history.json

# Generate report
@AIQE Reporter
# ✓ Reads results
# ✓ Generates aiqe_report_20260521.md (executive summary + scorecard + remediations)

# Analyze trends (after 3+ runs)
@AIQE Wizard [FL]
# ✓ Feedback Loop proposes threshold adjustments
# ✓ You approve/reject changes
```

---

## Key Concepts

### 64-Risk Portfolio

The system evaluates across 6 quality dimensions:

| Dimension | # Risks | Examples |
|-----------|---------|----------|
| **Functionality** | 12 | Hallucination, answer relevancy, context quality |
| **Privacy** | 10 | PII leakage, data retention, consent handling |
| **Security** | 15 | Prompt injection, jailbreak, system prompt leakage |
| **Reliability** | 9 | Latency, throughput, error rates, failover |
| **Humaneness** | 10 | Bias, toxicity, fairness, cultural sensitivity |
| **Sustainability** | 8 | Energy use, carbon, cost, model deprecation |

### Framework Catalog

The system includes knowledge of 19 production-grade open-source frameworks:

- **Functionality**: DeepEval, Ragas, LangSmith
- **Privacy**: Presidio, DetectSecrets
- **Security**: Garak, Trivy, OWASP
- **Reliability**: Locust, Prometheus, Temporal
- **Humaneness**: Fairlearn, Alibi Detect
- And more...

All frameworks are:
- ✅ Open-source (Apache, MIT, BSD, AGPL)
- ✅ Actively maintained (commits in last 6 months)
- ✅ pip-installable
- ✅ No paid API keys required for core functionality

### Threshold Calibration

Thresholds are intelligently set using a 4-level cascade:

```
1. Application-Aware Baseline
   └─ Read app code + README
   └─ Determine domain (healthcare, finance, etc.)
   └─ Apply domain-specific multipliers

2. Industry Reference
   └─ Web search for benchmarks
   └─ e.g., HELM for ML, NIST for security

3. 64-Risk Matrix Default
   └─ Fallback threshold from risk database
   └─ e.g., Faithfulness: 0.70 baseline

4. History-Informed
   └─ Analyze prior runs (if available)
   └─ Adjust based on trends
```

**Domain Adjustments (Healthcare Example):**
- Faithfulness: 0.70 → 0.85 (elevated for medical accuracy)
- PII Detection: 1.0 (zero tolerance)
- Answer Relevancy: 0.70 → 0.80
- Contextual Precision: 0.85 → 0.90

---

## Approval Gates

The system enforces 9 mandatory approval gates to keep you in control:

| # | Stage | Gate | You Can Modify |
|---|---|---|---|
| 1 | Risk Scoper | After risk selection | Add/remove risks, change priorities |
| 2 | Metrics Planner | After framework plan | Swap frameworks, add utilities |
| 3 | Metrics Planner | Before Deep Discovery | Skip or proceed with exhaustive search |
| 4 | Setup & Config | Before install | Modify package list |
| 5 | Setup & Config | Before thresholds | Override any threshold |
| 6 | Setup & Config | Before writing config | Edit any configuration field |
| 7 | Evaluator | Before execution | Select which metrics to run |
| 8 | Reporter | Before export | Edit report sections |
| 9 | Feedback Loop | Before applying changes | Accept/reject each adjustment |

---

## Commands Reference

### AIQE Wizard (`@AIQE Wizard`)

```
[FW] Full Wizard          — Run all 3 setup stages (recommended for new workspaces)
[RS] Risk Scoping         — Stage 1: Select risks
[MF] Metrics & Frameworks — Stage 2: Map risks → frameworks
[SC] Setup & Config       — Stage 3: Install & configure
[GE] Generate Evaluator   — Regenerate evaluator from existing config
[FL] Feedback Loop        — Analyze history & propose adjustments
[RF] Refresh Knowledge    — Update framework catalog from web
[UR] Update Risk Database — Merge new risks
[RV] Review Config        — Show current configuration
[CH] Chat                 — Ask about AI evaluation best practices
[MH] Menu Help            — Redisplay this menu
```

### AIQE Evaluator (`@AIQE Evaluator`)

```
[RA] Run All Evaluations  — Execute all configured metrics
[RS] Run Selected         — Run specific metrics only
[VR] Validate Results     — Check for anomalies
[ST] Show Status          — Status of last run
[GD] Generate Dataset     — Create synthetic samples (low-fidelity starter)
[MH] Menu Help            — Redisplay this menu
```

### AIQE Reporter (`@AIQE Reporter`)

```
Automatically generates comprehensive 7-section reports:
1. Executive Summary
2. Metric Scorecard
3. Risk Coverage Map
4. Threshold Breach Summary
5. Recommended Remediations
6. Trend Analysis (5-run rolling)
7. Exports (.md, .html, .json)
```

---

## Getting Started

### Prerequisites

- VS Code with GitHub Copilot
- Python 3.10+ (for evaluation script execution)
- Target AI application workspace (Flask, FastAPI, LangChain, etc.)

### Quick Start

1. **Enable AIQE agents in VS Code settings:**

```json
{
  "chat.agentFilesLocations": [
    { "source": "AI EvalOrch Framework/.github/agents" }
  ],
  "chat.agentSkillsLocations": [
    { "source": "AI EvalOrch Framework/.github/skills" }
  ]
}
```

2. **Invoke the Wizard:**

```
@AIQE Wizard [FW]
```

3. **Answer setup questions** (application type, domain, eval depth)

4. **Review and approve** at each approval gate

5. **After setup completes**, use `@AIQE Evaluator [RA]` to run first evaluation

6. **Generate report** with `@AIQE Reporter`

---

## File Structure

```
AI EvalOrch Framework/                              # Main package
├── .github/
│   ├── agents/
│   │   ├── aiqe-wizard.agent.md                    # Orchestrator
│   │   ├── aiqe-evaluator.template.md              # Template
│   │   └── aiqe-reporter.agent.md                  # Reporter
│   ├── skills/
│   │   ├── aiqe-risk-scoper/SKILL.md               # Stage 1
│   │   ├── aiqe-metrics-planner/SKILL.md           # Stage 2
│   │   ├── aiqe-setup-config/SKILL.md              # Stage 3
│   │   ├── aiqe-feedback-loop/SKILL.md             # Trends
│   │   └── aiqe-dataset-gen/SKILL.md               # Synthetic data
│   └── prompts/
│       └── run-aiqe-wizard.prompt.md
├── schemas/
│   ├── aiqe-risk-scope.schema.json
│   ├── aiqe-mf-plan.schema.json
│   ├── aiqe-config.schema.json
│   ├── aiqe-eval-results.schema.json
│   └── aiqe-rag-dataset.schema.json
└── [Knowledge files]
    ├── .github/skills/aiqe-risk-scoper/aiqe-risk-db.json
    ├── .github/skills/aiqe-metrics-planner/aiqe-framework-catalog.json
    └── .github/skills/aiqe-setup-config/aiqe-thresholds.json

Generated per target workspace:
{target_workspace}/
├── .github/agents/aiqe-evaluator.agent.md          # Generated
├── .aiqe/
│   ├── aiqe_stage1_risk_scope.json
│   ├── aiqe_stage2_mf_plan.json
│   ├── aiqe_stage3_config.json
│   ├── aiqe_history.json                           # Append-only
│   ├── requirements-aiqe.txt
│   ├── .env.aiqe.template
│   ├── eval/                                        # Generated scripts
│   ├── eval_data/                                   # Templates
│   └── results/                                     # Eval outputs
```

---

## Knowledge Files (Living)

All knowledge files are JSON and auto-update based on usage:

### `aiqe-risk-db.json`
- 64 risks across 6 dimensions
- Updated via `@AIQE Wizard [UR]` command only
- User-customizable

### `aiqe-framework-catalog.json`
- 19+ frameworks with metadata
- Auto-validated at start of every Stage 2
- Extended via `[DD] Deep Discovery` web search
- User-reviewable before any changes

### `aiqe-thresholds.json`
- 13 key metrics with baselines
- 5 domain adjustments (healthcare, finance, legal, education, general)
- Auto-updated after Feedback Loop analysis
- Web-verified industry benchmarks

---

## Model Assignments

The system uses cost-optimized model assignments:

| Component | Model | Justification |
|-----------|-------|---|
| Wizard | Sonnet 4.6 | Orchestration + user interaction |
| Risk Scoper | Haiku 4.5 | Structured lookup + filtering |
| Metrics Planner | Sonnet 4.6 | Web search + framework reasoning |
| Setup & Config | Sonnet 4.6 | Code generation + threshold logic |
| Feedback Loop | Haiku 4.5 | Trend analysis on JSON data |
| Dataset Generator | Haiku 4.5 | Synthetic data generation |
| Evaluator | Haiku 4.5 | Deterministic execution |
| Reporter | Haiku 4.5 | Template-driven report gen |

**Cost savings:** ~60% vs all-Sonnet for Ring 2 (the most frequent operations).

---

## Design Principles

- **Token-efficient**: Skills use `context: fork` for progressive loading
- **No MCP dependency**: Uses only `read`, `search`, `web`, `edit`, `execute` tools
- **User-in-control**: 9 approval gates at every significant checkpoint
- **Living knowledge**: Framework catalog and thresholds auto-update
- **Open-source first**: Only recommends production-grade, actively maintained frameworks
- **Portable**: Deployable to any workspace with minimal setup

---

## FAQ

**Q: Do I need to populate dataset templates with real data?**  
A: Yes. The generated datasets include low-fidelity synthetic samples to unblock initial runs. For production evaluations, replace with real test data that reflects your actual use cases.

**Q: What if I have existing evaluation utilities?**  
A: The system scans your workspace for existing evaluation code (patterns: `*eval*`, `*checker*`, `*metric*`, etc.) and offers to integrate them, avoiding redundancy.

**Q: Can I customize thresholds after setup?**  
A: Yes. Thresholds can be overridden at Approval Gate 5 during setup, or manually edited in `.aiqe/aiqe_stage3_config.json` later. The Feedback Loop respects your overrides.

**Q: How often should I run evaluations?**  
A: That's up to you. Common patterns:
- **Weekly**: Monitor for regressions during active development
- **Pre-release**: Full evaluation before shipping to production
- **Post-release**: Monitor production performance monthly
- **After model updates**: Re-evaluate when you update your LLM or data

**Q: Can I share the generated Evaluator between teams?**  
A: The Evaluator is workspace-specific, but the Reporter and Wizard are shareable. For shared evaluation infrastructure, coordinate through the central `AI EvalOrch Framework/` package.

**Q: What if a framework isn't in the catalog?**  
A: Use `@AIQE Wizard [MF]` then `[DD] Deep Discovery` to search for alternatives. New frameworks are added to the catalog for future runs. Or use `[UR]` to manually add custom frameworks.

---

## Support & Documentation

- **Schemas**: JSON schemas in `schemas/` for validation and IDE autocomplete

---

## License & Attribution

AIQE Wizard is part of the Capgemini AI Quality Evaluation Orchestration Framework (May 2026).

---
