# Review: `TE Ocean Acidification Evidence` (public companion repo)

**Scope note:** I can only read the text files listed. Binary figures, external URLs, and pre-removal git history are flagged as **VERIFY** items with the exact command to check them — I have not asserted defects I cannot see.

**Things that are already right (don't "fix" these):** all five figure paths referenced in `README.md` exist in the tree; `evidence/index.md` is **currently byte-consistent** with `claims.tsv` (same 5 rows, same cell text, same header/preamble the script emits, trailing newline present); the causal hedging in README ("not proof of causality", "a nearby TE does not establish regulation") and the per-claim caveats are genuinely good and should be preserved.

---

## HIGH

**H1 — `LICENSE` (missing) — README declares MIT but no licence file exists.**
`README.md` says "MIT. Figures remain attributed to their original project sources." There is no `LICENSE`/`COPYING` in `git ls-files`, so GitHub shows no licence and the grant is legally ambiguous.
*Fix:* add a standard MIT `LICENSE` with copyright holder and year, and an explicit carve-out, e.g. "Applies to code and text in this repository. Images in `figures/` are **not** covered by this licence; see `figures/CREDITS.md`." Then change the README License section to link both files.

**H2 — `figures/coral-reef-context.jpg`, `README.md` — no attribution or licence for a third-party-looking photograph.**
The reef photo is described only as "Field context from Aka Island in Kerama National Park." No photographer, source, date, or licence appears anywhere. A photo you do not own cannot be swept under an MIT statement, and "remain attributed to their original project sources" is not attribution — nothing is named.
*Fix:* add `figures/CREDITS.md` with one row per figure: filename, creator/photographer, source (own fieldwork / collaborator / stock / URL), licence (e.g. CC BY 4.0, CC0, "used with permission"), and date. Add a credit line under the reef image in README. If permission cannot be documented, replace the image with one you own or a CC0/CC-BY image and record the source. Apply the same table to the four PNGs (authorship + which project/dataset they came from).

**H3 — git history — the "Remove private repository reference" commit implies the reference is still in history.**
`69c9097 Remove private repository reference` follows `0b3d212 Create public TE ocean acidification evidence showcase`. Deleting text in a later commit does not remove it from `0b3d212`; anyone can recover the private repo name/URL. README also promises the release excludes "private compute paths … or operational logs".
*VERIFY:* `git log -p -- README.md` and `git show 0b3d212:README.md | grep -inE 'github|/home/|/mnt/|/scratch/|internal|private'`.
*Fix:* if the exposed string is only a private repo name you are comfortable disclosing, do nothing but stop claiming scrubbing. If it contains an internal hostname, filesystem path, org name, or token, rewrite with `git filter-repo --replace-text` (3 commits, trivial), force-push, and rotate any credential that appeared. Note that forks/caches may persist — treat any leaked secret as compromised regardless.

**H4 — `evidence/claims.tsv` (E02) — the cited evidence "workflow provenance" does not exist in the public repo.**
E02's evidence cell is "Repeat landscape figure and workflow provenance", but there is no workflow, tool list, version, parameter file, or provenance document in the tree. The register therefore points at evidence a reader cannot inspect, which undercuts the repo's stated purpose ("small and inspectable").
*Fix:* add `evidence/provenance.md` listing, per figure: input dataset/accession, reference assembly + annotation version, repeat tool and version (e.g. RepeatModeler/RepeatMasker versions, library date), key parameters, and figure-generation script or command. Where a step cannot be released, change the cell to state that explicitly (e.g. "Repeat landscape figure; workflow not publicly released") rather than implying it is available.

---

## MEDIUM

**M1 — `scripts/render_evidence.py` — TSV parsed with default CSV quoting corrupts fields that begin with `"`.**
`csv.DictReader(handle, delimiter="\t")` keeps `QUOTE_MINIMAL`, so a claim such as `"TE" activity is …` is treated as a quoted field and mangled.
*Fix:* `csv.DictReader(handle, delimiter="\t", quoting=csv.QUOTE_NONE)`.

**M2 — `scripts/render_evidence.py` — no header/row validation; missing or extra columns crash or silently vanish.**
`row[column]` raises `KeyError` on a renamed/missing header; a short row yields `None` → `AttributeError: 'NoneType' object has no attribute 'replace'`; extra cells are silently collected under the `None` restkey.
*Fix:*
```python
EXPECTED = ["id", "topic", "claim", "evidence", "status", "caveat"]
reader = csv.DictReader(handle, delimiter="\t", quoting=csv.QUOTE_NONE)
if reader.fieldnames != EXPECTED:
    raise SystemExit(f"claims.tsv header {reader.fieldnames} != {EXPECTED}")
for n, row in enumerate(reader, start=2):
    if None in row or any(row[c] is None for c in EXPECTED):
        raise SystemExit(f"claims.tsv line {n}: wrong number of fields")
```
Also reject duplicate/blank `id` values (currently two `E01` rows would pass silently).

**M3 — `scripts/render_evidence.py` — cell content is not sanitised for newlines/whitespace, so a quoted multi-line field breaks the table.**
Only `|` is escaped. An embedded `\n` (legal inside a quoted TSV field) or a `\r` splits the row across lines and destroys the GFM table.
*Fix:* normalise before joining: `cell = " ".join(row[c].split())` then `cell.replace("|", "\\|")`. (If you want intentional line breaks, map them to `<br>` explicitly.)

**M4 — `scripts/render_evidence.py` — `write_text` uses platform newline translation → CRLF churn on Windows.**
`target.write_text(..., encoding="utf-8")` opens with `newline=None`, so on Windows the file is written with `\r\n`, producing a whole-file diff and a false "out of sync" result.
*Fix:* `target.write_text(text, encoding="utf-8", newline="\n")` (Python ≥3.10) or `with target.open("w", encoding="utf-8", newline="\n") as fh: fh.write(text)`. Document the minimum Python version accordingly.

**M5 — `scripts/render_evidence.py` + missing CI — nothing prevents `index.md` drifting from `claims.tsv`.**
They match today, but the generator has no check mode and there is no workflow, so a hand-edit to either file will pass unnoticed.
*Fix:* refactor into `render(rows) -> str` plus `main()` with `argparse --check`; in check mode compare the rendered string to `target.read_text(encoding="utf-8")` and `raise SystemExit(1)` with a unified diff on mismatch. Add `.github/workflows/checks.yml`:
```yaml
on: [push, pull_request]
jobs:
  evidence:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: '3.11'}
      - run: python scripts/render_evidence.py --check
```

**M6 — `scripts/render_evidence.py` — all logic runs at import time.**
No `main()` / `if __name__ == "__main__":` guard, so `import render_evidence` (e.g. from a test) rewrites `evidence/index.md` as a side effect.
*Fix:* wrap in `def main() -> int:` and guard the call; keep module level to constants only. Also derive the markdown header from `EXPECTED` instead of hard-coding `| ID | Topic | … |` a second time, so header and columns cannot diverge.

**M7 — `README.md` / repo scope — "brain transcriptome" framing vs liver content is unexplained.**
The opening line scopes the study to "the brain transcriptome", yet `regulatory-context-by-tissue.png` and claim E04 introduce liver with no statement of where liver data come from (this study? a comparison dataset?). A reader cannot tell whether liver is in-scope data or external context.
*Fix:* one sentence in README (and in E04's evidence cell) stating the liver data's origin and role — e.g. "liver is shown as a cross-tissue comparison from \<source\>; it is not part of the brain exposure design."

**M8 — `evidence/claims.tsv` (E04) — an analysis-design assumption is worded as an established finding.**
"Brain and liver **require** separate regulatory summaries **because** tissue baseline and response patterns differ" asserts a biological result; the status is only "Analysis design" and the caveat addresses causality, not this assertion.
*Fix:* reword to a design rationale, e.g. "Brain and liver are summarised separately so that tissue-specific baselines are not pooled", and extend the caveat: "Whether the tissues differ in response is not established by this display."

**M9 — `README.md` — no data availability, methods, or design specifics; the reproducibility boundary points only at an inaccessible private record.**
"the workflow described in the private research record" leaves every figure unverifiable: no accession (SRA/BioProject), assembly/annotation version, sample sizes, pH/exposure levels, or tool versions — despite the text promising "developmental and parental exposure conditions".
*Fix:* add a **Data & methods** section: public accessions if the reads are deposited (or "not publicly deposited; available on request" if not), assembly + annotation version, a small design table (condition × tissue × n), and tool versions. Link `evidence/provenance.md` (H4). If nothing can be released, say so plainly rather than referring to a private record.

**M10 — `README.md` — the script is never mentioned or documented, and there is no repo map.**
The README describes "one tiny script" but gives no path, no invocation, no Python version, and no note that `index.md` is generated (a reader may hand-edit it).
*Fix:* add:
```
## Regenerate the evidence page
Python 3.11+, standard library only (no third-party dependencies).
    python scripts/render_evidence.py          # rewrite evidence/index.md
    python scripts/render_evidence.py --check  # fail if out of sync
Edit evidence/claims.tsv, never evidence/index.md.
```
plus a short file-tree block.

**M11 — missing `CITATION.cff`.**
A public showcase that invites reuse has no citation metadata and no named authors.
*Fix:* add `CITATION.cff` (title, authors + ORCIDs, version, date-released, licence MIT, repository URL) and a "How to cite" line in README; cite the underlying study/preprint if one exists.

**M12 — figure binaries — possible embedded metadata leaking private paths, authors, or GPS.** VERIFY, not asserted.
An 805 KB JPEG straight from a camera commonly carries EXIF GPS of the field site, timestamps, and device serials; PNGs exported from matplotlib/PowerPoint/Illustrator can carry author names, absolute export paths, or private filenames in `tEXt`/XMP chunks. This directly contradicts the README's "no private compute paths" promise.
*VERIFY:* `exiftool figures/*` and `strings figures/*.png | grep -iE '/home/|/Users/|C:\\\\|/mnt/|/scratch/|private'`.
*Fix:* strip before release — `exiftool -all= figures/coral-reef-context.jpg` (re-add only the credit fields you want) and `pngcrush -rem allb -brute` or re-export PNGs without metadata; add the check to CI or a pre-commit hook. Note that stripping does not remove already-pushed blobs (see H3).

**M13 — external links — unverified, and one name mismatch.** VERIFY.
`README.md` links `kays3.github.io/research/`, `#ocean-acidification`, `/research/fish-illustrations/`, `github.com/Kays3/entacmea-research`, `github.com/Kays3/TE_Anemonefish_Symbiosis`. None can be resolved from the files. The anchor `#ocean-acidification` breaks silently if that heading changes, and the link text says **Entacmaea** while the slug says **entacmea** — one of the two is likely misspelled.
*VERIFY:* `curl -sSI <url> | head -1` for each; fetch the research page and grep for `id="ocean-acidification"`.
*Fix:* correct whichever spelling is wrong; add a scheduled link check to CI (`lychee --no-progress README.md evidence/*.md`) so rot and lost anchors surface automatically.

---

## LOW

**L1 — `evidence/claims.tsv` / `index.md` — evidence cells name figures in prose with no links.**
"Repeat landscape figure", "Aka Island reef photograph" etc. are not clickable, so the register cannot be traced to the artefacts.
*Fix:* put markdown links in the TSV evidence cells, e.g. `[Repeat landscape](../figures/repeat-landscape.png)`. The script passes markdown through untouched (it only escapes `|`), so this needs no code change — just regenerate.

**L2 — `README.md` — page weight: ~3.5 MB of images, all full-size, poster alone 2.2 MB.**
Every figure is a full-resolution self-link (`[![alt](img)](img)`), so the README downloads everything on load.
*Fix:* commit downscaled previews (e.g. `figures/preview/*-thumb.png`, ≤1600 px wide, PNG optimised with `oxipng`/`pngquant`) and use `[![alt](figures/preview/x.png)](figures/x.png)` so the full-size original is one click away. Keep the reef JPEG progressive and ≤1600 px.

**L3 — `.gitignore` — minimal; no secret/virtualenv guards.**
Only `__pycache__/`, `*.pyc`, `.DS_Store`. Nothing prevents accidentally committing an environment file or a local venv in a repo whose stated policy excludes credentials.
*Fix:* add `.env`, `.env.*`, `*.key`, `*.pem`, `.venv/`, `venv/`, `.ipynb_checkpoints/`, `*.log`, `outputs/`, `.Rhistory`. Consider a `.gitattributes` marking `figures/** binary` (and `*.tsv text eol=lf`, `*.md text eol=lf`) to prevent CRLF diffs.

**L4 — dependency declaration — do *not* add an empty `requirements.txt`.**
The script is standard-library only (`pathlib`, `csv`), so a requirements file would be misleading noise.
*Fix:* state "Python ≥3.10, no third-party dependencies" in README (M10) and pin the version in CI (M5). Add `requirements-dev.txt` only if you actually introduce lint/link tooling.

**L5 — `README.md` — duplicated outbound-link sections.**
"Related public work" and "Connected research and visuals" both link the same research site; the second section is a link dump appended after the License.
*Fix:* merge into one "Related work" section placed before License; keep the useful "Reef imagery is context, not evidence" sentence next to the reef figure where it belongs.

**L6 — `README.md` — repo/section titled "Evidence" for figures with no released data.**
The hedging text is good, but the label plus a column literally headed "Evidence" reads stronger than what is shipped (displays only, per H4/M9).
*Fix:* retitle to "TE Ocean Acidification — Evidence Displays" and add one line: "This repository ships figures and a claim register, not the underlying data or code; claims are therefore not independently verifiable here." Also add a version/date and contact so the snapshot is datable.

---

### Suggested order of work
1. H1 + H2 (licence and figure credits) — these are the only items with legal exposure.
2. H3 and M12 verification passes — decide on history rewrite **before** the repo gets forks.
3. H4 + M9 + M10 (provenance, data availability, run instructions) — makes the "inspectable" claim true.
4. M1–M6 script hardening, then M5/M13 CI to lock in sync and links.
5. M7/M8 wording, M11 citation, then the LOW polish.
