# Changelog

## v1.0.5 — Washington extractor re-synced to the hardened engine; 2 new reports ingested (LOCAL, 2026-12-02)

**Status:** PUBLISHED. Concept DOI `10.5281/zenodo.22652057` (unchanged); version DOI `10.5281/zenodo.24769974`, confirmed minted via Zenodo's GitHub integration (record labeled `version: 1.0.5`).

`src/wa_trueblood.py` was re-synced to the analysis pipeline's hardened table-finding engine (the version behind the academic-paper analysis), replacing the earlier pdfplumber-based table detection. The regenerated Washington panel reproduces exactly (`src/verify.py` PASSED, 0 failures) and now matches the paper analysis panel on every shared key.

- **Two new source reports ingested:** `Trueblood-Report-2026-09.pdf` and `Trueblood-Report-2026-10.pdf` (added to `data/raw/wa/`, URLs confirmed live, SHA-256 in `SOURCES.csv`; PII/sealing review in `SAFETY_REVIEW.md`).
- **Data changes are confined to the pre-2023 early period; the recent/headline series is unchanged.** 14 early-2018 facility completions the old detector missed are now read; 25 placeholder zeros (24 OCRP + 1 WSH) are now correctly blank, since OCRP outpatient completions are not broken out in that monthly table; source-page/table attribution is realigned to the hardened engine on ~169 rows. No value in the 2023-2026 range changed.
- No change to `config.py` / `verify.py` / `_util.py`, or to the Oregon / California / Colorado / Texas datasets.

## v1.0.4 — New Washington and Colorado reports ingested (PUBLISHED, 2026-09-13)

**Status:** PUBLISHED. Concept DOI `10.5281/zenodo.22652057` (unchanged); version DOI
`10.5281/zenodo.22740722`, confirmed live by direct query against Zenodo's own API (correctly
labeled `version: 1.0.4` in Zenodo's own metadata).

Two new source reports landed since v1.0.3 and are now reflected in the dataset:

- **Washington**: `Trueblood-Report-2026-07.pdf` and `Trueblood-Report-2026-08.pdf` — both dropped
  into `data/raw/wa/` and picked up automatically by the existing extractor (`dashboard_months()`
  is an open-ended axis; no code change needed). Adds periods 2026-06 and 2026-07 (22 new rows: 11
  facility/stage/setting combinations × 2 months). Every new row was hand-verified directly against
  the source PDF tables before this release. Per this project's report-redundancy convention, 12
  already-published periods (2025-06 through 2026-05) had their citation move to the newer,
  now-authoritative report; 6 of those (all period 2026-05) also had their underlying value shift
  by ±1 — a source-side revision Washington's own reports explicitly disclose ("data highlighted in
  lavender indicate a data value that has matured and has been updated during the most recent
  reporting period"), not a pipeline defect.
- **Colorado (JBC)**: `fy2026-27_humbrf1.5b.pdf`, a newer Office of Civil and Forensic Mental
  Health staff budget briefing (December 2025), uses different prose phrasing than every existing
  pattern in `src/co_jbc.py` — it contributed 0 rows on the first run, confirming this needed a
  real code change, not just a new file. Added 3 new regex patterns matching the same existing
  metrics under their new wording, each verified directly against the source page. Recovers a much
  fresher restoration-waitlist reading (354 as of 2025-12-01, superseding the prior 391 from
  2024-01) and updated consent-decree fines figures ($12.5M FY2025-26 cap, $32.1M FY2024-25
  uncapped estimate).

Both ingestions verified via a clean `src/verify.py` run: **PASSED — 0 failure(s)**, including the
full per-row citation audit, in an isolated venv with only the pinned `requirements.txt` installed.

`SOURCES.csv` and both states' `README.md` updated with the 3 new files' provenance (URL, byte
size, SHA-256); `SAFETY_REVIEW.md` extended to cover their PII/sealing clearance. Washington's
raw-file count is now 93 (was 91); Colorado's is now 15 (was 14) — see each state's `README.md` for
the two are-they-the-same-thing-as-before details (Washington's DSHS subdomain mirroring; Colorado
JBC's blanket "all our documents are public" permission covering this newer document too).

## v1.0.3 — Three further independent audit rounds; new Texas attrition metric (PUBLISHED, 2026-09-12)

**Status:** PUBLISHED. Concept DOI `10.5281/zenodo.22652057` (unchanged); version DOI
`10.5281/zenodo.22731268`, confirmed live by direct query against Zenodo's own API. Zenodo's own
metadata for this record correctly shows `version: 1.0.3` (no repeat of the v1.0.2 off-by-one
label issue).

After v1.0.2, three further rounds of independent, differently-lensed review were run against the
private working tree (10 reviewers each, two per state): a numeric-fidelity/completeness pass, a
blind independent-rebuild/date-arithmetic pass, and a final site-integrity/fresh-reverification
pass. The last of these found zero new data-correctness issues — every fix from the prior two
rounds independently re-checked clean against the raw source PDFs. This release ports the real,
confirmed findings from all three rounds into this public archive.

- **Washington**: recovered 40 previously-missing facility/stage/setting-months (Oct 2017–Aug
  2018) that fell entirely outside every later report's own redundancy window — a font-metrics
  quirk specific to 3 report vintages (`Trueblood-Report-2018-11.pdf`, `-2018-12.pdf`,
  `-2019-01.pdf`) defeated `pdfplumber`'s default word-boundary detection for these tables'
  inpatient rows. Fixed via a dedicated extraction fallback gated on exactly those 3 files.
- **Colorado (special master)**: recovered 20 previously-missing `tier_wait_days_restoration` rows
  (10 months × 2 tiers) from a table format the extractor didn't yet parse (month-per-row rather
  than the corpus's usual tier-per-row layout), plus OCR-recovered 6 more `tier_waitlist_count`
  rows from a second cid-encoded page in `sm_2024-11-28.pdf`. Also resolved the 14 rows whose
  `is_multi_month_avg` flag (added v1.0.2) shipped blank — traced to 2 header-parsing bugs (a
  glued fiscal-year token format, and a 45px-radius header-word assignment that could satisfy two
  adjacent narrow columns at once); every row now resolves to `True` or `False`, no underlying
  `value` changed.
- **Texas**: added `removed_count` — a new metric, the number of people removed from each
  security level's waitlist per quarter (a flow figure, not previously in the dataset), with its
  own `pdf_page_removed`/`table_ref_removed` citation columns. Also hardened era-detection (the
  extractor now checks for `Table 10`'s presence rather than a hardcoded fiscal-quarter string,
  closing a break risk for the next report vintage) and table-lookup (skips sub-numbered
  cross-reference decoys like "Table 7.2." that share a match prefix with the real table).
- **Oregon**: recovered 3 more missing readings (`waitlist_count` 2025-04; `avg_wait_days` for
  2 additional periods) from narrative-text patterns not previously matched, and fixed a
  date-resolution bug where a bare month reference in a two-date sentence was resolved to the
  nearer-but-wrong of the two dates rather than the correct one.
- **California**: recovered 2 more historical Pre/Post-SIP-order waitlist readings (2020-03=869,
  2020-05=1144) from a fixed reference table not previously parsed, and fixed a latent citation
  bug where a value matched across a PDF page break could cite the wrong page (no shipped value
  was affected).
- **Colorado (JBC)**: corrected a docstring claim about the source reports' table structure;
  disclosed (not yet built) a larger monthly time series present in one report that this pipeline
  doesn't currently extract.

Also hardened several extractors against edge cases confirmed to affect no currently-shipped
value: Colorado's year-arithmetic for a glued fiscal-year header token, and removal of a
cross-token year-propagation fallback confirmed to be dead code against the current corpus (a
token now resolves a year only from its own text, never a neighboring column's).

Separately, this release corrects 9 stale or incorrect comments found by a pre-publication
comment audit — mostly comments still saying `data/raw/<state>/` (this archive's own convention)
that had been copied from the private working tree's `dashboard_data/raw/<state>/` wording, plus
one outdated file count and one already-fixed "produces 0 rows" claim for `sm_2024-11-28.pdf`
(now OCR-recovered, not blank). No functional code changed as part of that pass.

**Fixed a reproducibility gap**: `co_special_master.py`'s OCR recovery path for `sm_2024-11-28.pdf`
(added in v1.0.2, now extended to a second page of that file) depends on `pytesseract` and the
separate `tesseract` system binary — neither was declared in `requirements.txt` or `README.md`,
so a clean `pip install -r requirements.txt && python src/verify.py` following v1.0.2's own
instructions would have crashed on this one file for anyone without `tesseract` already installed.
Both are now documented; see `README.md`'s Setup section.

Full per-finding detail and independent adversarial review notes are preserved in the originating
session's working tree (not part of this public release, which carries the corrected code and
data, not the audit process itself).

## v1.0.2 — Five data-accuracy corrections from a full source-PDF audit (PUBLISHED, 2026-09-11)

**Status:** PUBLISHED. Concept DOI `10.5281/zenodo.22652057` (unchanged); version DOI
`10.5281/zenodo.22712971`, confirmed live by direct query against Zenodo's own API. Note: a
`.zenodo.json` version-field fix (1.0.1 → 1.0.2) landed just after this release was cut, so
Zenodo's own metadata for this specific record still shows `version: 1.0.1` — the archived file
contents are correctly v1.0.2; only that one label is stale by one release.

A full, from-scratch audit checked every value in every dataset against the actual printed source
PDF (not against prior code comments, metadata, or automated spot-checks) before this data was
referenced with external contacts, including court officials and journalists. Found and fixed real
defects in all five states' extractors. No fabricated numbers were found anywhere — every issue
below is a completeness gap, a wrong-row selection, or a labeling/disclosure gap, not an invented
value.

- **Texas**: `waitlist_count` for `security_level=max` was pulled from Table 10's "Maximum
  Security" row — the not-yet-facility-assigned subset of the waitlist, per HHSC's own footnote
  ("people do not directly admit from the maximum security list") — instead of the Total row,
  which is the true full MSU waitlist. Understated the count by roughly 5-19% across all 8
  affected quarters (2023-11 through 2025-08; e.g. 2025-08: 419 shown, 484 actual).
- **California**: the dashboard's most recent reading was ~9 months stale (277, Aug 2025) while a
  newer figure (256, May 2026) sat unextracted in an already-downloaded PDF. Recovered 4 missing
  readings from a "Justification"-section sentence pattern with unambiguous dated footnotes.
- **Colorado (special master)**: roughly 28 `tier_wait_days_restoration` periods were 3-month
  rolling averages formatted identically to true single-month readings, with no way for a reader to
  tell which was which. Investigated changing which value ships, but the report's own prose treats
  the rolling average as its authoritative headline figure — instead added a purely additive
  `is_multi_month_avg` disclosure column (no value changed). One glued-dash header-parsing bug in
  this same column (found by an adversarial review) was also fixed.
- **Washington**: 24 rows were silently dropped whenever a table's day/percent columns were all
  genuinely "n/a" (zero completions that month) — the pipeline required a literal "%" cell to
  anchor column positions, so even the row's real, valid orders-signed/orders-completed counts were
  lost. Fixed by borrowing the column layout from a sibling row in the same table. Also
  hand-corrected 2 cells (`pct_within_alt3`, Jun-2022) where the source itself was revised between
  report vintages in a way the pipeline's own report-redundancy self-healing couldn't reach.
- **Oregon**: recovered one missing recent reading (Feb-2026, 16.5-day average) from the newest
  report's narrative text. The same sentence also states an admissions count (90), but that figure
  exists only inside a raster-image chart, not the extractable text layer — left genuinely blank
  rather than guessed.

Full per-finding detail, source-PDF verification, and independent adversarial review notes are
preserved in the originating session's working tree (not part of this public release, which carries
the corrected code and data, not the audit process itself).

## v1.0.1 — Colorado JBC documents added, permission confirmed (PUBLISHED, 2026-09-10)

**Status:** PUBLISHED. Concept DOI `10.5281/zenodo.22652057` (unchanged, always resolves to the
latest version); version DOI `10.5281/zenodo.22697301`, confirmed live by direct query against
Zenodo's own API (`version: "1.0.1"`, `publication_date: "2026-09-10"`) after the GitHub release
(`v1.0.1`) triggered the existing GitHub-Zenodo webhook integration.

The 3 Colorado Joint Budget Committee documents held back from v1.0.0 (`jbc_memo.pdf`,
`fy2024-25_humbrf2.5.pdf`, `fy2025-26_humbrf1.5.pdf`) are now bundled in `data/raw/co/`. JBC staff
(Jessi Neuberg) confirmed by email on 2026-09-10, in reply to the request sent 2026-09-07: "Yes,
all of our documents are public documents, so you are free to include them." This is now the
strongest rights basis of any document type in this archive — explicit written permission, not an
inference from fair-use doctrine.

138 of 138 provenanced source documents are now bundled (was 135 of 138 in v1.0.0). File integrity
verified before bundling: all 3 files' SHA-256 hashes match the values already on record in
`SOURCES.csv` since v1.0.0 (these files were hashed and safety-reviewed then; only their bundling
status changes now). Updated `README.md`, `data/raw/NOTICE`, `data/raw/co/README.md`,
`SAFETY_REVIEW.md`, and `docs/SOURCES.md` to reflect the new counts and rights basis; no change to
`SOURCES.csv` (it already carried correct metadata for these 3 files) or to any derived dataset
(`colorado_jbc.csv` was already built from data extracted before this bundling change).

## v1.0.0 — published version (PUBLISHED, 2026-09-08)

**Status:** PUBLISHED. Concept DOI `10.5281/zenodo.22652057`; version DOI
`10.5281/zenodo.22652058`.

First public release. Five-state harmonized dataset (Washington, Oregon, Colorado, Texas,
California) — 138 source documents with full provenance (`SOURCES.csv`), 135 of them actually
bundled as PDF files (Colorado's 3 Joint Budget Committee documents are withheld pending a direct
confirmation request to JBC staff — see `data/raw/co/README.md`), six per-state extractors, a
re-execution gate (`src/verify.py`), and a pre-publication PII/sealing safety review
(`SAFETY_REVIEW.md`) covering all 138 reviewed documents.

Washington and Oregon's underlying source-document corpus and safety review are shared with, and
match exactly, this project's earlier two-state academic-paper deposit (concept DOI
10.5281/zenodo.21436450, v1.1.0, published 2026-08-11) — this release adds Colorado, Texas, and
California as new coverage, and packages all five states as one dataset tracking the live public
dashboard at competencyrestoration.org, independent of that paper deposit's own version history.
