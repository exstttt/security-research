# TARGET: tursodatabase/turso #8273 — IN constraints dropped for TVF scans ($ bounty class)

## CONFIRMED LIVE REPRO (current main, 2026-08-22)
- SELECT count(*) FROM json_each WHERE json = '[1,2,3]'   → 3 ✓ (control)
- ... WHERE json IN ('[1,2,3]')                            → 0 ✗
- ... WHERE json IN (SELECT '[1,2,3]')                     → 0 ✗
- Same defect class unbounded-scans generate_series (per issue body)
- Issue fresh (Aug 6), UNCLAIMED, zero cross-referenced PRs

## Root cause (from issue + code recon)
SQLite rewrites `col IN (list)` into per-value SQLITE_INDEX_CONSTRAINT_EQ loops
for xBestIndex. Turso's TVF constraint collector silently drops In-list
expressions → vtab module receives no argument constraint → json_each yields no
rows. generate_series has working best_index handling (core/series.rs L57+) so
the mechanism exists — the WHERE→constraint extraction just skips In lists.

## Fix plan
1. Read core/json/vtab.rs (json_each best_index/filter) + series.rs best_index
2. Find the constraint-collection site in translate that builds the constraint
   vec passed to best_index (grep callers of best_index outside tests)
3. Add In-list handling: expand InList into per-value EQ constraints (matching
   SQLite's loop-per-value semantics), or minimally convert single-element +
   subquery forms into EQ constraints
4. Regression test in the series/vtab test style

## Payout path
- Fix PR → tursodatabase/turso (trust gate still applies — fork lane, resubmit
  when account matures or via aged account). Correctness-class = $200-1000 tier.
- Alternative immediate value: report confirmed-alive status on issue #8279-style
  comment builds oxalphaa contribution history.

## Files
- issue body saved: runs/bounty_oss/issue_8273.md
- repro script: trio_tests/test_8273.sql

## CODE RECON COMPLETE (night session)
Pipeline confirmed end-to-end:
1. core/translate/optimizer/constraints.rs::to_ext_constraint_op — maps ONLY
   Equals/Lt/Le/Gt/Gt/Ge/Ne. InList/InSelect → None → silently dropped ← ROOT CAUSE
2. Chosen constraints flow to core/translate/main_loop/open.rs (VirtualTable branch):
   each surviving constraint translates an expr into consecutive registers → VFilter
3. json_each best_index (core/json/vtab.rs L81+) already handles Eq on COL_JSON/COL_ROOT
   correctly once constraints arrive

## FIX DESIGN (for implementation session — 2-4h est)
SQLite semantics: xBestIndex receives Eq per IN value; engine re-invokes xFilter once
per value with omit=1 on that column.
Implementation options ranked:
A. open.rs VirtualTable branch: detect In-list constraints, materialize values into
   ephemeral table reg, nest the scan loop per value (matches SQLite exactly; touches
   loop structure — highest risk)
B. Translate-level pre-expansion: rewrite tvf_col IN (v1..vn) → OR of EQs before
   optimization (relies on OR-analysis supporting vtab scans — verify AnalyzedTerm path)
C. vtab-side: extend turso_ext ConstraintOp with an In variant + whopper-style value
   iteration inside VFilter cursor (API change, upstream discussion needed)
Recommend B after verifying OR-path vtab support, else A.
Repro/regression: trio_tests/test_8273.sql + add integration test in tests/integration/

## IMPLEMENTATION SPEC (Option A refined — follow existing idioms)
Reference pattern: open.rs Subquery/EphemeralTable branch (materialized CTE
Rewind/Next loops already exist in the codebase — copy that structure).

VirtualTable branch changes:
1. Pre-scan surviving constraints: any whose expr is Expr::InList/InSelect?
   (constraints vec comes from optimizer; In-forms currently never survive —
   ALSO patch to_ext_constraint_op to map In→Eq with omit=1 flag semantics)
2. If IN present on column C with argv_index A:
   - allocate ephemeral table cursor (see materialized CTE cursor creation)
   - before main loop: translate each IN value expr → INSERT into ephemeral
     (for InSelect: translate subquery with QueryDestination::EphemeralTable)
   - emit Rewind on ephemeral cursor
   - VFilter arg register A reads current ephemeral row value INSIDE the nested loop
   - main-loop pc_if_empty for VFilter jumps to ephemeral Next (not loop_end)
   - loop_end for ephemeral = original loop_start continuation
3. Non-IN constraints keep existing single-bind behavior

Tests:
- trio_tests/test_8273.sql cases (EQ control, IN literal, IN subquery)
- generate_series equivalents: SELECT value FROM generate_series WHERE value IN (...)
- OR-of-EQ case may need separate OR-path fix (documented broken separately)

## FINAL ROOT CAUSE REFINEMENT (night session)
generate_series handles IN correctly NOT via vtab constraints but via fallback
semantics: its visible columns yield regardless, and plain WHERE filtering applies.
json_each CANNOT use that fallback: its hidden `json` column is the source
argument — unbound ⇒ module yields zero rows.
⇒ Fix requires real per-value argument looping at codegen (spec above).
⇒ Scheduled: dedicated implementation session (est 2-4h incl. tests).
