# AIQE Custom Utilities

This directory contains evaluation utilities developed by the AIQE dev team. These are distributed as part of the AIQE Wizard package and are always available during Stage 2 (Metrics & Framework Planning).

## How It Works

During Stage 2, the Metrics & Framework Planner checks this directory for available utilities and considers them alongside open-source frameworks. Dev-team utilities take priority over open-source alternatives when they cover the same risk.

## Adding a New Utility

1. Place your Python file in this directory
2. Add a docstring at the top of the file with:
   - **Name**: Human-readable utility name
   - **Covers Risks**: List of risk IDs this utility evaluates (e.g., F-01, P-01)
   - **Dependencies**: Any pip packages required beyond the standard library
   - **Usage**: How to invoke the utility

### Example Docstring

```python
"""
AIQE Custom Utility — Semantic Similarity Checker

Covers Risks: F-04 (Query-Response Mismatch)
Dependencies: sentence-transformers>=2.0
Usage: python semantic_similarity.py --input queries.json --threshold 0.80

Computes cosine similarity between query embeddings and response embeddings
using sentence-transformers. Returns similarity scores per test case.
"""
```

## Current Utilities

_No utilities packaged yet. Add Python scripts here as they are developed._

## Priority Order

When a risk can be covered by multiple sources, the Metrics Planner uses this priority:

1. **Dev-team utilities** (this directory) — known quality, tested
2. **User workspace utilities** — already in place, avoid redundancy
3. **Open-source frameworks** from the framework catalog
4. **Newly discovered frameworks** from web search
