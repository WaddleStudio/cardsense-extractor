> **Historical / superseded / not planned (2026-09).** This design/checklist is retained for engineering reference. Unfinished work is no longer planned; existing implementations are retained. [Archive decision](https://github.com/WaddleStudio/cardsense-api/blob/master/ARCHIVED.md).

# CATHAY Source Audit Layer (PoC) — Design

> **Status:** Historical approved design; implementation cancelled by the 2026-09 archive decision.
> **Scope:** Single-bank (CATHAY) proof-of-concept for the quarterly source audit layer.
> **Date:** 2026-06-01

## Background

The current extractor over-fits to known page structures. Across `cathay_real.py` (23
`_build_manual_promotion` calls), `taishin_real.py` (42 feature-promotion functions), and
`fubon_real.py` (11), there are **77 hand-coded promotions** and **54 hard-coded
`valid_from`/`valid_until` dates**. These are snapshots transcribed by a human after reading
the bank site once. They silently go stale across year boundaries or mid-period rule changes,
and the pipeline has no way to know.

The CUBE `全支付` miss (see
[fleet-command/reviews/2026-05-16-cube-fullpay-research.md](../../../../fleet-command/reviews/2026-05-16-cube-fullpay-research.md))
was the first eruption of this structural problem: the extractor could not discover a new
benefit-plan structure (`集精選` split into a dedicated `全支付` plan) that was only exposed via
JS/app content and press releases. The fix at the time was *another* hand-coded promotion —
more over-fitting.

This design builds the first slice of CardSense-Status Open Follow-Up **"Quarterly source audit
layer"**: an independent layer that makes the gap between "what the extractor produced" and
"what the bank actually offers" **automatically detectable**, so a human can act before trusting
a quarterly refresh.

## Goal

For CATHAY: use Claude to read official sources, produce a structured checklist (source of
truth), diff it against local `promotion_current`, and emit a classified **drift report** that
correctly flags missed structures like CUBE `全支付`.

**Non-goals (this PoC):**
- Not producing publishable promotion candidates (drift detection only).
- Not touching the deterministic extractors or the 77 hand-coded promotions.
- Not writing to production data. The audit layer is read-only; reports are for humans.
- Not extending beyond CATHAY.

## Constraints (from the source-review research)

- The model does **candidate generation + diffing only**. It never directly publishes
  production money-decision data.
- Final recommendations stay on the deterministic `DecisionEngine`.
- Model output passes schema validation; deterministic tests + human approval gate high-value
  changes.

## Architecture

A new `audit/` package, fully decoupled from the deterministic extractors, orchestrated by one
job. Claude appears in exactly two modules (`discovery.py`, `checklist.py`); both validate
output against a Pydantic schema. `diff.py` and `report.py` are pure and deterministic.

```
cardsense-extractor/
├── audit/
│   ├── __init__.py
│   ├── sources.py        # load source list + fetch (reuses existing rendering)
│   ├── checklist.py      # checklist schema (Pydantic) + Claude-generated checklist
│   ├── discovery.py      # bounded web-search discovery step
│   ├── diff.py           # deterministic diff: checklist vs promotion_current
│   └── report.py         # render markdown drift report
├── audit_sources/
│   └── cathay.yaml       # CATHAY official source list (human-maintained)
├── jobs/
│   └── run_source_audit.py   # orchestrates: fetch → discover → checklist → diff → report
└── tests/
    └── audit/            # per-module fixture tests
```

### Module responsibilities

| Module | Does | Input → Output | Depends on |
|--------|------|----------------|------------|
| `sources.py` | Load `cathay.yaml`, fetch page/PDF text | URL list → `dict[url, text]` | existing Playwright/Cloudflare rendering |
| `discovery.py` | Ask Claude for plans not in the source list; return candidate new URLs | local card list + known URLs → `list[new URL]` | Claude API + web search |
| `checklist.py` | Send source text to Claude, produce schema-validated checklist | source text → `Checklist` (Pydantic) | Claude API |
| `diff.py` | Pure deterministic comparison of checklist vs `promotion_current` | checklist + DB rows → `list[Difference]` | sqlite (read-only) |
| `report.py` | Classify differences into 5 categories, render markdown | differences → `.md` file | none |

### Design principles

- `audit/` is **read-only** on the DB and writes **zero** production data. Reports go to humans;
  humans decide whether to update extractor/importer.
- Claude appears only in `discovery.py` and `checklist.py`; both outputs are Pydantic-validated.
- `diff.py` / `report.py` are pure and deterministic — fully testable offline.

## Data Flow

`run_source_audit.py --bank CATHAY`:

```
1. sources.load("cathay.yaml")                  → known official source URLs
2. sources.fetch(urls)                          → {url: text}  (failed URLs logged, not fatal)
3. discovery.find_new(local_cards, known_urls)  → new source URLs (Claude + web search, bounded)
   └─ if new URLs → sources.fetch again, merge into source text
4. checklist.build(all_source_text)             → Checklist (Pydantic validated)
5. diff.compare(checklist, db_rows)             → list[Difference]
6. report.render(differences)                   → outputs/audit/cathay-audit-YYYYMMDD.md
```

## Data Model

```python
class ChecklistItem(BaseModel):
    card_code: str | None          # filled when resolvable, else None (manual mapping later)
    plan_id: str | None            # benefit plan, e.g. CATHAY_CUBE_FULL_PAY
    title: str
    reward_type: str               # PERCENT / MILES / POINT
    reward_value: float
    valid_from: str | None
    valid_until: str | None
    payment_conditions: list[str]  # e.g. ["全支付"]
    merchant_scopes: list[str]     # e.g. ["PXMART", "全電商"]
    caps: str | None
    requires_registration: bool | None
    source_urls: list[str]         # every item must be traceable
    confidence: float              # model self-assessment

class Checklist(BaseModel):
    bank_code: str
    generated_at: str
    items: list[ChecklistItem]
```

### Diff classification

| Category | Rule | CUBE 全支付 lands in |
|----------|------|----------------------|
| `EXTRACTOR_DRIFT` | checklist has it, DB has it, but reward/date/condition mismatch | |
| `TAXONOMY_GAP` | checklist has it, but plan_id / venue not in contracts | |
| `RUNTIME_GAP` | checklist has the structure, DB has no matching promo | ✅ here |
| `EXPIRED_CLEANUP` | DB has it, checklist does not (delisted but DB still ACTIVE) | |
| `MANUAL_PATCH_OK` | difference within tolerance, or a known manual patch | |

Each `Difference` carries: category, checklist-side content, DB-side content, source_urls,
suggested action.

## Model Interaction

- Model: **Sonnet 4.6** (`claude-sonnet-4-6`) — parse/diff task; Opus not needed.
- `temperature=0` + **prompt caching**: source text as cached prefix (saves tokens across
  multiple runs / multiple cards sharing a system prompt).
- Structured output: tool/JSON schema enforces `Checklist`; on validation failure, retry once,
  then mark that segment "invalid model output" in the report without aborting.
- Secret: `ANTHROPIC_API_KEY` via `.env` (consistent with the Gitleaks guardrail — `.env.example`
  carries a comment only, never a value).

## Error Handling

All failures degrade gracefully without aborting or polluting production data.

| Failure point | Handling |
|---------------|----------|
| A source URL fetch fails | Log "source unavailable" in the report; continue with the rest |
| discovery web search fails | Skip discovery, use known sources only; report notes "discovery skipped" |
| Claude output fails schema | Retry once → still failing, mark that segment invalid |
| `promotion_current` unreadable | The only hard-fail point (diff has no baseline without it) |

## Testing

Deterministic modules use fixtures; model modules use recorded responses.

- `diff.py` / `report.py`: **pure unit tests**. A CATHAY source fixture (containing 全支付) plus
  a **doctored DB snapshot that deliberately omits 全支付** → assert diff yields one
  `RUNTIME_GAP` pointing at CUBE 全支付. This is the PoC regression guard.
- `checklist.py` / `discovery.py`: recorded/mocked Claude responses to test schema parsing and
  retry logic. **No live API** (CI-runnable, zero cost).
- One optional `@pytest.mark.live` test hits the real API for an end-to-end check (skipped by
  default).

## Success Criteria (acceptance)

1. `run_source_audit.py --bank CATHAY` runs end-to-end and produces
   `outputs/audit/cathay-audit-YYYYMMDD.md`.
2. Under the "DB deliberately missing 全支付" fixture, the report **correctly flags one
   `RUNTIME_GAP` = CUBE 全支付**.
3. All new tests green, and **the existing 170 tests are unaffected** (audit is decoupled from
   the extractor).
4. Every difference in the report is traceable (carries `source_urls`).

## Future (out of scope here)

- Extend to the other four banks once the CATHAY pattern is validated.
- Promote from drift-detection to publishable-candidate generation (the more ambitious option),
  behind schema validation + human approval.
- Gradually retire hand-coded promotions as the audit layer makes drift visible.
