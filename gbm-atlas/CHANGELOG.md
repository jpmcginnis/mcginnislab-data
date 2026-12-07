# GBM atlas site-side CHANGELOG

Site-side (data.mcginnislab.org/gbm-atlas) changes, distinct from the atlas-tree's own `CHANGELOG.md` which tracks scoring / matrix / methods work. The site-side changes are UI tunes and content layered on top of the generated viewer that live only here and need to survive rebuilds.

Keep every meaningful UI change logged here so a future rebuild knows what to preserve.

---

## Pending — 2026-12-06 — merge v2026-12-06 data + AMP flag into hand-tuned UI

The atlas-tree build (`gbm-atlas-analysis-v5-2`) produced v2026-12-06 scored data (new `v4_master_scores.parquet` md5 `e3f5c2fdc87f21d5821f25bb22cad6a7`; AT9 excluded inline; pooled `malignant` dropped from Neftel subtype comparator; top-1000 filter alignment) plus a ⚠ AMP badge in its `build_atlas_v4_html.py` output. A naive push of that output (commit `8e2c7dd`) overwrote the hand-tuned UI layered onto `top-1000.html` since Nov 24 — collapsible big scatter, scatter-explorer promotion, caveat pruning, per-row scatter, several layout tunes. Reverted to pre-regression state in commit `4cb25f8`.

**Still needs to happen:**

1. Take the current `top-1000.html` (= commit 688b0e8 state, with all the UI work intact).
2. Swap in the v2026-12-06 scored-data payload: new `EXPANSION` const (from the v2026-12-06 build at `~/Desktop/GBM WT enhancer atlas/GBM WT snATACseq atlas/reports/atlas_v4/top-1000.2026-12-06.html`), updated per-CT row sets from the 15 new TSVs, updated expansion-panel tooltip text ("≥ 1 Tn5 fragment" — already matches the atlas-tree build).
3. Add the ⚠ AMP badge UI: tag peaks within ±1 Mb of EGFR (chr7:54.5-56 Mb), MDM2 (chr12:68-70 Mb), MYC (chr8:127-129 Mb), CDKN2A (chr9:21-22.5 Mb). Locus-specific tooltip: "Within ±1 Mb of the <locus> amplicon. Informational only — row stays in rankings."
4. Keep the Nov-24 hand-tuned UI as-is: collapsible big scatter (closed by default per 688b0e8), scatter explorer promoted to main, per-row scatter, pared-down caveat block, layout tunes from 09b6303 / 69700f8 / 53b34c5 / a3ae7b4 / 013a2ac / 26c7eb5 / b2db34c / 68b916e.

**Owner:** site-side session (Preprint numbers GBM, ref `a4d149`, `local_0fc33717-76bf-471d-8683-d73db9d36811`) — it maintains the UI layer; the atlas-tree build is not the source of truth for the published HTML.

---

## 2026-12-06 — Reverted an accidental template regression

Commit `4cb25f8` reverts `top-1000.html` back to commit `688b0e8` after commit `8e2c7dd` replaced it with the atlas-tree's generator output and lost ~15 commits of site-side UI work. See the pending item above for the correct merge.

---

## Change log convention

- Every commit that touches `top-1000.html` (or `top-1000-explorer.html`, or any other viewer HTML) should get one line here with the commit hash and what visual change it makes.
- When the atlas-tree ships new scored data, log here whether the data was merged in (and how) — don't let the atlas-tree generator overwrite the site HTML wholesale.
- Dated versioned snapshots (`top-1000-v2026-MM-DD.html`, `top-1000.YYYY-MM-DD.html`) are preserved alongside; `top-1000.html` is the current pointer.

