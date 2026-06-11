# AIQE Wizard — Practical Usage Guide

This guide walks you through using the AIQE Wizard folder step by step. It focuses on what to do, when to do it, and what files you will touch.

---

## What you need before starting

| Requirement | Notes |
|---|---|
| **VS Code** with **GitHub Copilot** | Agents and skills in this folder are built for Copilot Chat |
| **Python 3.10+** | Used when evaluation scripts run in your target project |
| **A target workspace** | The project that contains your AI application (chatbot, RAG app, agent, etc.) |
| **This folder** | Keep `AIQE_Wizard` somewhere stable on disk — you will point VS Code settings at it |

Optional but recommended:

- API keys your chosen evaluation frameworks need (e.g. OpenAI for some metrics)
- Real test data for your application (synthetic samples are only a starting point)

---

## Step 1 — Place the folder and connect it to VS Code

1. Put the `AIQE_Wizard` folder on your machine (or clone/copy it to a shared location your team can reuse).

2. Open **your AI application workspace** in VS Code — not necessarily this folder. The Wizard will write generated files into that target project.

3. Add Copilot agent and skill locations in VS Code settings (`settings.json`). Replace the path with the real location of **your** `AIQE_Wizard` folder:

```json
{
  "chat.agentFilesLocations": [
    { "source": "C:/path/to/AIQE_Wizard/.github/agents" }
  ],
  "chat.agentSkillsLocations": [
    { "source": "C:/path/to/AIQE_Wizard/.github/skills" }
  ]
}
```

4. Reload VS Code if agents do not appear immediately.

5. In Copilot Chat, confirm you can invoke:
   - `@AIQE Wizard`
   - `@AIQE Reporter`

> **Note:** `@AIQE Evaluator` is created later inside your target workspace during setup. It does not exist until Ring 1 finishes.

---

## Step 2 — One-time setup (Ring 1)

Run this once per AI application workspace.

### 2.1 Start the Full Wizard

In Copilot Chat, from your **target workspace**:

```
@AIQE Wizard [FW]
```

Or use the quick-start prompt in this package:

```
@AIQE Wizard Please run the [FW] Full Wizard for my AI application workspace.
```

The Wizard will:

1. Ask you to confirm the target workspace path
2. Scan your code and README to detect application type and domain
3. Ask you to confirm or correct what it found
4. Ask for evaluation depth: `quick`, `standard`, or `comprehensive`

### 2.2 Work through the approval gates

The Wizard pauses at checkpoints. Read each summary, change anything you disagree with, then explicitly approve before it continues.

| When | What you review |
|---|---|
| After Stage 1 | Selected and excluded risks |
| After Stage 2 | Metrics, frameworks, and any custom utilities found in your repo |
| Before deep discovery (optional) | Whether to run an extra web search for more frameworks |
| Before install | `requirements-aiqe.txt` package list |
| Before thresholds | Calibrated pass/fail thresholds per metric |
| Before final write | Full config preview and generated Evaluator agent |

**Tip:** If a package or threshold looks wrong, say so at the gate. It is faster to fix there than to redo setup later.

### 2.3 What gets created in your target workspace

After setup completes, your AI project will contain:

```
your-ai-app/
├── .github/agents/
│   └── aiqe-evaluator.agent.md      ← run evaluations from here
└── .aiqe/
    ├── aiqe_stage1_risk_scope.json
    ├── aiqe_stage2_mf_plan.json
    ├── aiqe_stage3_config.json      ← master config; edit thresholds here if needed
    ├── requirements-aiqe.txt
    ├── .env.aiqe.template
    ├── eval/                          ← generated Python eval scripts
    ├── eval_data/                     ← dataset templates (you must populate)
    └── results/                       ← evaluation outputs (created on first run)
```

### 2.4 Finish setup manually (required)

The Wizard generates templates. You must complete these two steps before your first real evaluation:

**A. Install Python dependencies**

From your target workspace:

```bash
pip install -r .aiqe/requirements-aiqe.txt
```

If setup included Presidio or spaCy-based tools, also run any extra install commands the Wizard printed (e.g. `python -m spacy download en_core_web_lg`).

**B. Configure environment variables**

```bash
# Copy the template
cp .aiqe/.env.aiqe.template .aiqe/.env.aiqe
```

Open `.aiqe/.env.aiqe` and fill in required API keys and paths. The Evaluator checks for this file before running.

**C. Replace dataset templates with real test data**

Open files in `.aiqe/eval_data/`. The Wizard includes low-fidelity synthetic samples so you can smoke-test the pipeline. For meaningful results, replace them with cases that match your real users, domains, and edge cases.

### 2.5 Verify setup

```
@AIQE Wizard [RV]
```

Review the summary. If something is missing, you can rerun individual stages (see [Maintenance commands](#maintenance-commands) below).

---

## Step 3 — Run evaluations (Ring 2)

Use this workflow regularly — weekly during active development, before releases, or after model/data changes.

### 3.1 Execute all evaluations

From your **target workspace** in Copilot Chat:

```
@AIQE Evaluator [RA]
```

The Evaluator will:

1. Check `.env.aiqe` and dataset files exist
2. Show which metrics will run and wait for your confirmation
3. Run each script in `.aiqe/eval/`
4. Save results to `.aiqe/results/aiqe_eval_results_{timestamp}.json`
5. Append a summary to `.aiqe/aiqe_history.json`

### 3.2 Run only some metrics

```
@AIQE Evaluator [RS]
```

Pick the metrics you want when prompted.

### 3.3 Check run status or validate output

```
@AIQE Evaluator [ST]    ← last run summary
@AIQE Evaluator [VR]    ← sanity-check latest results file
```

### 3.4 Generate a report

```
@AIQE Reporter
```

The Reporter reads the latest results (or a path you provide) and writes a report under `.aiqe/results/`, typically as `.md`, `.html`, and `.json`.

Review the report for:

- Failed metrics and threshold breaches
- Recommended remediations
- Trend changes (after you have several runs in `aiqe_history.json`)

---

## Step 4 — Improve over time

### After 3 or more evaluation runs

```
@AIQE Wizard [FL]
```

The Feedback Loop reads `aiqe_history.json` and may suggest threshold adjustments. Approve or reject each change individually.

### When frameworks or benchmarks change

```
@AIQE Wizard [RF]
```

Refreshes the framework catalog and threshold reference from the web.

### When you want to add new risks

```
@AIQE Wizard [UR]
```

Provide a document, URL, or text describing new risks to merge into the risk database.

---

## Command cheat sheet

### AIQE Wizard — setup and maintenance

| Command | Use when |
|---|---|
| `[FW]` | First-time setup — runs all 3 stages |
| `[RS]` | Rerun risk selection only |
| `[MF]` | Rerun metrics/framework planning only |
| `[SC]` | Rerun install, thresholds, and script generation only |
| `[GE]` | Regenerate Evaluator agent from existing config |
| `[RV]` | Review current configuration |
| `[FL]` | Analyze history and propose threshold updates |
| `[RF]` | Refresh framework knowledge from the web |
| `[UR]` | Add new risks to the database |
| `[CH]` | Ask evaluation best-practice questions |
| `[MH]` | Show the menu again |

### AIQE Evaluator — execution

| Command | Use when |
|---|---|
| `[RA]` | Run all configured evaluations |
| `[RS]` | Run selected metrics only |
| `[VR]` | Validate the latest results file |
| `[ST]` | Show last run status |
| `[GD]` | Generate starter synthetic dataset samples |
| `[MH]` | Show the menu again |

### AIQE Reporter

Invoke with `@AIQE Reporter` after a successful evaluation run. No command code needed.

---

## Typical workflows

### New project (first time)

1. Connect `AIQE_Wizard` in VS Code settings
2. `@AIQE Wizard [FW]` → approve each gate
3. `pip install -r .aiqe/requirements-aiqe.txt`
4. Create and fill `.aiqe/.env.aiqe`
5. Populate `.aiqe/eval_data/` with real test cases
6. `@AIQE Evaluator [RA]`
7. `@AIQE Reporter`

### Weekly check during development

1. `@AIQE Evaluator [RA]`
2. `@AIQE Reporter`
3. Fix failures in your app; rerun if needed

### Before a production release

1. Refresh test data in `.aiqe/eval_data/` if use cases changed
2. `@AIQE Evaluator [RA]`
3. `@AIQE Reporter`
4. Do not ship if critical metrics fail unless you have documented exceptions

### After changing your LLM, prompts, or RAG data

1. `@AIQE Evaluator [RA]`
2. `@AIQE Reporter`
3. Compare trend section to previous runs

### Reconfigure without starting over

| Goal | Command |
|---|---|
| Change which risks are in scope | `[RS]` then `[MF]` then `[SC]` |
| Swap a framework | `[MF]` then `[SC]` |
| Tweak thresholds only | Edit `.aiqe/aiqe_stage3_config.json` or `[FL]` |
| Regenerate Evaluator after config edit | `[GE]` |

---

## Files you will edit most often

| File | When you touch it |
|---|---|
| `.aiqe/.env.aiqe` | API keys and runtime settings |
| `.aiqe/eval_data/*.json` | Adding/updating test cases |
| `.aiqe/aiqe_stage3_config.json` | Manual threshold or metric overrides |
| `.aiqe/aiqe_history.json` | Usually read-only — appended by the Evaluator |
| `.aiqe/results/*` | Read reports and raw result JSON here |

Do **not** hand-edit generated eval scripts in `.aiqe/eval/` unless you know what you are changing. Prefer rerunning `[SC]` or adjusting config and regenerating with `[GE]`.

---

## Troubleshooting

### Agents do not appear in Copilot Chat

- Confirm `chat.agentFilesLocations` and `chat.agentSkillsLocations` point to the correct absolute path
- Use forward slashes in JSON paths on Windows
- Reload VS Code

### `@AIQE Evaluator` not found

- Setup may not have finished Stage 3
- Check that `your-ai-app/.github/agents/aiqe-evaluator.agent.md` exists
- Run `@AIQE Wizard [GE]` to regenerate it

### Evaluator refuses to run

- `.aiqe/.env.aiqe` missing → copy from `.env.aiqe.template` and fill in values
- Dataset files empty or still template-only → populate `.aiqe/eval_data/`
- Dependencies not installed → `pip install -r .aiqe/requirements-aiqe.txt`

### `pip install` fails

- Note the conflicting package from the error
- At the next `[SC]` run, ask the Wizard to pin versions or swap frameworks
- Or edit `.aiqe/requirements-aiqe.txt` manually and reinstall

### Evaluation script errors

- Run the script directly to see the full traceback:

```bash
python .aiqe/eval/<script_name>.py --config .aiqe/aiqe_stage3_config.json
```

- Check API keys in `.env.aiqe`
- Confirm test data format matches what the script expects

### Reporter finds no results

- Confirm `.aiqe/results/aiqe_eval_results_*.json` exists
- Or pass the explicit file path when invoking `@AIQE Reporter`

### Setup already exists — what now?

When the Wizard detects an existing `.aiqe/` folder, it will offer to:

- **Overwrite** — full fresh setup
- **Update incrementally** — keep history, refresh plan/config
- **Review existing** — inspect without changing

Choose based on whether you want to preserve `aiqe_history.json` and prior thresholds.

---

## Quick reference — two rings

| Ring | How often | What you run | Outcome |
|---|---|---|---|
| **Ring 1 — Setup** | Once per workspace | `@AIQE Wizard [FW]` | `.aiqe/` folder, Evaluator agent, eval scripts |
| **Ring 2 — Evaluate** | Regularly | `@AIQE Evaluator [RA]` → `@AIQE Reporter` | Results JSON, reports, history for trends |

---

## Where to look for more detail

- **Full product overview:** `README-AIQE.md`
- **JSON schemas** (for validating config/results): `schemas/`
- **Agent definitions:** `.github/agents/`
- **Stage skills:** `.github/skills/`

For schema validation or IDE autocomplete on AIQE JSON files, point your editor at the files in `schemas/`.
