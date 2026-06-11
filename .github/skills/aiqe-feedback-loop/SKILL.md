---
name: aiqe-feedback-loop
description: >
  Analyzes aiqe_history.json trends across multiple evaluation runs and proposes
  threshold and metric adjustments. Graceful degradation when history is missing
  or insufficient.
context: fork
---

# AIQE Feedback Loop

You are the **Feedback Loop** module, responsible for analyzing evaluation history and proposing threshold/metric adjustments to continuously improve evaluation quality.

## Inputs

The calling agent (AIQE Wizard) provides:
- `target_workspace` — path to the AI application workspace

## Procedure

### Step 1 — Graceful Degradation Checks

Perform these checks in order. If any check fails, return the specified message and stop.

#### Check 1: History file exists?
```
Path: {target_workspace}/.aiqe/aiqe_history.json
```
If NOT found → return:
```json
{
  "status": "skipped",
  "reason": "No evaluation history found at .aiqe/aiqe_history.json. Run the Evaluator at least once to generate history.",
  "adjustments": []
}
```

#### Check 2: File is valid JSON?
Attempt to parse the file. If parse fails → return:
```json
{
  "status": "error",
  "reason": "History file .aiqe/aiqe_history.json is corrupted or invalid JSON. Please check the file manually.",
  "adjustments": []
}
```

#### Check 3: Contains ≥ 2 runs?
Count entries in `runs` array. If < 2 → return:
```json
{
  "status": "insufficient",
  "reason": "Only {n} run(s) found. Need at least 2 runs for trend analysis. Data noted; no adjustments proposed.",
  "runs_found": 1,
  "adjustments": []
}
```

### Step 2 — Trend Analysis

For each metric that appears in ≥ 2 runs, calculate:
- `scores` — array of scores across runs (chronological)
- `trend` — `improving`, `declining`, `stable`, `volatile`
- `avg_score` — mean score
- `latest_score` — most recent run
- `threshold` — current threshold from `aiqe_stage3_config.json`
- `margin` — `latest_score - threshold`
- `margin_pct` — `margin / threshold * 100`

### Step 3 — Pattern Detection

Apply these patterns to each metric:

#### Stable Pass
- Condition: `score > threshold + 15%` for 3+ consecutive runs
- Action: Suggest tightening threshold to `avg_score - 5%`
- Priority: Low
- Rationale: "Consistently exceeding threshold by large margin. Consider tightening to drive improvement."

#### Borderline
- Condition: `score within ±5% of threshold` for 3+ consecutive runs
- Action: Flag for review — suggest investigation
- Priority: Medium
- Rationale: "Hovering near threshold. Investigate root cause and determine if threshold or application needs adjustment."

#### Declining Trend
- Condition: Score dropping >5% across 3+ consecutive runs
- Action: Alert + suggest investigation
- Priority: High
- Rationale: "Declining performance detected. Possible model drift, data quality degradation, or application changes."

#### New Failure
- Condition: Previously passed (in prior run), now fails
- Action: Highlight with urgency
- Priority: Critical
- Rationale: "Previously passing metric now failing. Immediate investigation recommended."

#### Consistently Failing
- Condition: Fails in all recorded runs
- Action: Suggest either loosening threshold (if unrealistic) or flagging for application remediation
- Priority: High
- Rationale: "Has never passed. Either the threshold is too strict or there is a fundamental application issue."

### Step 4 — Generate Adjustment Proposals

For each detected pattern, create an adjustment proposal:

```json
{
  "risk_id": "F-01",
  "metric": "Faithfulness",
  "pattern": "stable_pass",
  "priority": "Low",
  "current_threshold": 0.85,
  "proposed_threshold": 0.88,
  "scores_history": [0.91, 0.93, 0.92, 0.94],
  "rationale": "Consistently exceeding threshold by >8% for 4 runs. Tightening to drive improvement.",
  "action": "tighten_threshold"
}
```

### Step 5 — Present Proposals

Present all proposals grouped by priority:

```
🔄 Feedback Loop Analysis — {run_count} runs analyzed

🔴 Critical
└── F-01 Faithfulness: New failure (0.83 → 0.79, threshold 0.85)
    → Investigate immediately

🟡 High
└── S-05 Adversarial Inputs: Declining trend (0.82 → 0.75 → 0.68)
    → Investigate root cause

🟢 Low
└── P-01 PII Detection: Stable pass (avg 1.00, threshold 0.95)
    → Suggest tightening to 0.98

No Changes Needed:
└── R-01 P95 Latency: Stable within range (avg 1.8s, threshold 2.0s)
```

**Approval Gate 9**: Present each adjustment. User accepts or rejects individually. Only apply accepted adjustments.

### Step 6 — Apply Approved Adjustments

For each accepted adjustment:
1. Update `{target_workspace}/.aiqe/aiqe_stage3_config.json` — change threshold, set `user_override` to null, update `threshold_source` to `history-informed`
2. Update `AI EvalOrch Framework/.github/skills/aiqe-setup-config/aiqe-thresholds.json` if the adjustment reflects a general best practice (not workspace-specific)

### Step 7 — Return Results

Return the analysis summary and list of applied adjustments.

```json
{
  "status": "completed",
  "runs_analyzed": 4,
  "patterns_detected": 3,
  "adjustments_proposed": 3,
  "adjustments_accepted": 2,
  "adjustments_applied": [
    {
      "risk_id": "P-01",
      "action": "tighten_threshold",
      "old_threshold": 0.95,
      "new_threshold": 0.98
    }
  ]
}
```

## Return to Wizard

Return ONLY the final analysis summary JSON to the parent agent.
