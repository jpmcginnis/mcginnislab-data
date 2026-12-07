# GBM atlas site-side CHANGELOG

Site-side (data.mcginnislab.org/gbm-atlas) changes, distinct from the atlas-tree's own `CHANGELOG.md` which tracks scoring / matrix / methods work. The site-side changes are UI tunes and content layered on top of the generated viewer that live only here and need to survive rebuilds.

Keep every meaningful UI change logged here so a future rebuild knows what to preserve.

---

## 2026-12-06 — Merged v2026-12-06 scored data + ⚠ AMP badge into hand-tuned UI (commit `d6a7762`)

Swapped the v2026-12-06 scored-data payload (`TAB_DATA`, `EXPANSION`, `DISPLAY_LABEL`, `CT_LIST`, `ATLAS_FPC_SCALE`, `ATLAS_CPM_SCALE`) from the atlas-tree build output into the hand-tuned `top-1000.html`. All Nov-24-onward UI tunes preserved — collapsible big scatter closed by default, scatter-explorer promoted, pared caveats, per-row scatter, layout tunes from 09b6303 / 69700f8 / 53b34c5 / a3ae7b4 / 013a2ac / 26c7eb5 / b2db34c / 68b916e / 688b0e8.

New data: master parquet md5 `e3f5c2fdc87f21d5821f25bb22cad6a7`, AT9 excluded inline at matrix-column parse (`n_eval_neuron = 44`, was 45), pooled `malignant` dropped from Neftel-subtype specificity denominator, top-1000 per-tab filter requires both `is_distal` AND `top_celltype_primary == tab` (except myeloid + 4 subtypes).

Tooltip change: expansion-panel per-cohort detection header now reads "any patient in cohort with ≥1 Tn5 fragment at this peak" (was "≥ 0.5 CPM"), matching the v2026-12-06 build.

⚠ AMP badge: `ampAdjacent()` replaced by `ampLocus()` which returns the specific amplicon label (`EGFR amp` / `MDM2 amp` / `MYC amp` / `CDKN2A del`) for peaks within ±1 Mb; badge now shows `⚠ AMP` with the locus-specific tooltip "Within ±1 Mb of the &lt;locus&gt;. Informational only — row stays in rankings." Rankings unchanged — the badge is informational only.

Header + release strings bumped from v2026-11-10 to v2026-12-06. Dated snapshot written to `top-1000.2026-12-06.html`; `top-1000.html` points at the same content.

---

## 2026-12-06 — Reverted an accidental template regression

Commit `4cb25f8` reverts `top-1000.html` back to commit `688b0e8` after commit `8e2c7dd` replaced it with the atlas-tree's generator output and lost ~15 commits of site-side UI work. See the pending item above for the correct merge.

---

## Change log convention

- Every commit that touches `top-1000.html` (or `top-1000-explorer.html`, or any other viewer HTML) should get one line here with the commit hash and what visual change it makes.
- When the atlas-tree ships new scored data, log here whether the data was merged in (and how) — don't let the atlas-tree generator overwrite the site HTML wholesale.
- Dated versioned snapshots (`top-1000-v2026-MM-DD.html`, `top-1000.YYYY-MM-DD.html`) are preserved alongside; `top-1000.html` is the current pointer.

