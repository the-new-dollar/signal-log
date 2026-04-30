# The New Dollar — Signal Log

A public, append-only record of every structural call published in 
The New Dollar.

Every entry is timestamped at the moment of publication via git 
commit. No entries are edited after commit. Resolutions append new 
rows; they do not overwrite originals. Every change to this log is 
visible in the commit history.

The canonical record is the commit history. If the displayed log 
and the commit history disagree, the commit history wins.

## Tiers

- **T1 — Tactical** (validation within ~30 days): near-term, 
  falsifiable claims about specific named instruments or flows.
- **T2 — Structural** (validation within ~90 days): regime-level 
  claims about market structure, issuer behaviour, or capital 
  routing.
- **T3 — Compression / regime** (validation within 6-12 months): 
  long-horizon claims about structural shifts. T3 calls must 
  include T1 or T2 intermediate checkpoints that, if all wrong, 
  invalidate the long call early.

## Statuses

- **active** — call published, validation date not yet reached.
- **confirmed** — validation date reached, condition met.
- **invalidated** — validation date reached, invalidation condition 
  triggered.
- **unknown** — validation date reached, data ambiguous, 
  unavailable, or contested.

## Entry format

Each entry contains:

- **Call ID** — TND-YYYY-NNN format (e.g., TND-2026-001)
- **Published** — ISO date of publication
- **Tier** — T1, T2, or T3
- **Source piece** — link to the published Substack piece
- **Named instrument(s)** — specific tickers, products, contracts
- **Structural claim** — one sentence, falsifiable
- **Invalidation condition** — one sentence, mechanically testable
- **Validation date** — specific calendar date
- **Data source** — which CSV, API, or document validates the claim
- **Status** — active / confirmed / invalidated / unknown
- **Resolution date** — filled when status changes
- **Resolution note** — one sentence explaining what happened

## Editing rules

- Entries are append-only after first commit
- Status changes append a new row to the log; original entries are 
  not modified
- All changes are visible in git commit history
- This log defers to the commit history as canonical
