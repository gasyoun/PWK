# Bug Hunt Findings — PWK-bughunt (repo: gasyoun/PWK)

_Created: 20-12-2026 · Last updated: 20-12-2026_

**Date:** 2026-12-20
**Phase:** 1 (Hunt) + 2 (Report) + 3 (Auto-Fix)
**Repo:** [gasyoun/PWK](https://github.com/gasyoun/PWK) — hunt surface `src`/`tools`/`scripts`/`plugins` equivalents: `scripts/`, `abbrev/`, `convertwork/`, `pw_ls/`, `pwkissues/`, `pwkvn/`, `verbs01/`, `vn-sch/`, `prefaces/`, `.github/workflows/` (vendored/lockfile/data giants skipped; 152-FZ stenogrammy paths out of scope — none present)
**MG Ruling:** 26-09-2026 — nightly, one repo, auto-fix HIGH
**Base:** `origin/main` @ `62c6cd1` (claimed worktree `bughunt/2026-12-20-findings`, never the shared main tree)

---

## Elapsed

Total wall time: ~27 minutes (hunt 17, report+fix+landing 10)

---

## Summary of Findings

| # | File:Line | Bug Type | Severity | Disposition |
|---|-----------|----------|----------|-------------|
| 1 | [`pwkissues/issue106/pw_7_work/remove_lines.py:214`](https://github.com/gasyoun/PWK/blob/main/pwkissues/issue106/pw_7_work/remove_lines.py#L214) | Off-by-one in `remove_lnums()` — removes the wrong lines (silent data loss) | **HIGH** | **AUTO-FIXED this run** |
| 2 | [`scripts/changelog_released_headings.py:112`](https://github.com/gasyoun/PWK/blob/main/scripts/changelog_released_headings.py#L112) | `##[1.0.0]`-style headings invisible to the released-heading deletion guard (inconsistent with sibling guard's documented contract) | LOW | Report only |

---

## Finding 1 — HIGH: `remove_lnums()` off-by-one removes the wrong lines (regression: the 18-12 fix never landed)

**File:** [`pwkissues/issue106/pw_7_work/remove_lines.py:214`](https://github.com/gasyoun/PWK/blob/main/pwkissues/issue106/pw_7_work/remove_lines.py#L214)

**Bug:** `remove_lnums()` splits its CLI argument into `ilines` and tests `if iline in ilines:` against the **0-based** `enumerate()` counter, while the function's own report line labels the removed line as `lnum = iline + 1` (**1-based**), and the usage doc [`readme.txt:160`](https://github.com/gasyoun/PWK/blob/main/pwkissues/issue106/pw_7_work/readme.txt#L160) instructs 1-based usage (`# remove lines 2 and 3`). Net effect: asked to delete lines 2 and 3, the script deletes lines 3 and 4 of the dictionary work file — a silent one-position shift in a destructive line-removal step of the issue-106 correction workflow. Data-loss class.

**Regression note:** the nightly run of 18-12-2026 diagnosed this same bug and authored the fix — but landed it only as prose in a findings file committed to an **orphan branch** (`origin/master`, root commit with no parent). `origin/main` still carried the bug; the fix never landed. This run re-fixes it on a proper worktree off `origin/main`.

**Live evidence (run in this session, pre-fix):**

```
$ remove_lnums(['a','b','c','d','e'], '2,3')     # readme example: remove lines 2 and 3
remove_lnums: line #  2
remove_lnums: line #  3
input : ['a', 'b', 'c', 'd', 'e']
output: ['a', 'c', 'e']          # removed 0-based idx 1,3 = 1-based lines 2,4... reported as 2,3
```

The readme's own recorded transcript is the smoking gun — it shows the symptom as if intended:

```
python remove_lines.py '2,3' temp_pw_7_work.txt temp_pw_7_work1.txt
 # remove lines 2 and 3 and remove 'extra' blank lines
remove_lnums: line #  3        ← asked for 2,3; script reports/acts on 3,4
remove_lnums: line #  4
```

**Auto-fix applied (Phase 3):** one-token change at line 214 — `if iline in ilines:` → `if iline + 1 in ilines:`.

**Verification (all green, run in this session):**

- `python3 -m py_compile pwkissues/issue106/pw_7_work/remove_lines.py` — OK
- Regression test, 3/3 PASS: `'1,3'` removes 1-based lines 1,3 (`['b','d','e']`); `'2,3'` (readme example) removes lines 2,3 (`['a','d','e']`); `''` is a no-op.
- Repo's own gates re-run on the fix tree: `ruff check .` (as CI invokes it) — all checks passed; changelog guards exit 0.

No other callers of `remove_lnums()` exist (`grep` over the full tree — the only call site is the script's own `__main__`), so the 1-based semantics match every documented use.

**No GTD row needed:** this is a code fix, not a credential/infra finding (no committed secrets, keys, or money rows found — see verified-green below).

---

## Finding 2 — LOW: `##[1.0.0]`-style headings are invisible to the released-heading deletion guard

**File:** [`scripts/changelog_released_headings.py:112`](https://github.com/gasyoun/PWK/blob/main/scripts/changelog_released_headings.py#L112)

**Bug:** `HEADING_RE = re.compile(r'^##[ \t]+\[?([^\]\s]+)\]?')` requires whitespace after `##`. The sibling guard [`scripts/changelog_duplicate_bullets.py:68-70`](https://github.com/gasyoun/PWK/blob/main/scripts/changelog_duplicate_bullets.py#L68-L70) explicitly documents the opposite contract: "A level-2 heading may omit the space after the hashes (`##[1.0.0]`), so the section regex accepts `##` followed by anything except a third `#`". A released section written without the space is therefore counted as a section by the duplicate guard but is **invisible** to the deletion guard — a released heading could be deleted in that style without the guard firing, defeating the exact failure class the script exists to catch (cf. its own Uprava `10f3d731` incident report).

**Live evidence (run in this session):**

```
$ python3 -c "import importlib.util as u; s=u.spec_from_file_location('rh','scripts/changelog_released_headings.py'); m=u.module_from_spec(s); s.loader.exec_module(m); print(bool(m.HEADING_RE.match('##[1.0.0] - 2026-01-01')))"
False
```

**Latency:** no live impact in this repo today — every heading in [`CHANGELOG.md`](https://github.com/gasyoun/PWK/blob/main/CHANGELOG.md) uses the spaced style, and the guard passes green (see below). Report only, per fences (MEDIUM/LOW get no code edits).

---

## What Verified Green (evidence actually run this session)

| Check | Result |
|---|---|
| `python3 -m py_compile` over all **417** repo `.py` files | 389 compile clean; **28 fails are all documented Python-2 legacy artifacts** (`print "..."`, `string.maketrans` — 2014-15 research scripts), deliberately excluded in [`ruff.toml`](https://github.com/gasyoun/PWK/blob/main/ruff.toml) — not bugs |
| `ruff check .` exactly as [`ci.yml`](https://github.com/gasyoun/PWK/blob/main/.github/workflows/ci.yml) invokes it | All checks passed |
| [`scripts/changelog_duplicate_bullets.py`](https://github.com/gasyoun/PWK/blob/main/scripts/changelog_duplicate_bullets.py) | exit 0 — no duplicated entries |
| [`scripts/changelog_released_headings.py`](https://github.com/gasyoun/PWK/blob/main/scripts/changelog_released_headings.py) | exit 0 — no released heading removed |
| [`pwkissues/markup_fix/test_markup_fix.py`](https://github.com/gasyoun/PWK/blob/main/pwkissues/markup_fix/test_markup_fix.py) | 9 passed, 0 failed |
| [`pwkissues/issue106/updateByLine.py`](https://github.com/gasyoun/PWK/blob/main/pwkissues/issue106/updateByLine.py) live end-to-end (1-based change application, the correction money path) | correct: `2 old beta → 2 new BETA` rewrote exactly line 2; all 10 repo copies byte-identical (no drift) |
| Secrets sweep (patterns: passwords, tokens, `AKIA*`, `ghp_*`, PEM blocks) across `.py`/`.yml`/`.sh`/`.md`/`.json`/`.toml` | clean — only standard `${{ secrets.GITHUB_TOKEN }}` workflow references |
| Destructive-pattern sweep (`shutil.rmtree`, `os.remove`, same-file read/write) | clean |
| Workflow wiring ([`ci.yml`](https://github.com/gasyoun/PWK/blob/main/.github/workflows/ci.yml), `f821-gate.yml`, `changelog-lint.yml`, `semgrep.yml`, `codeql.yml`, `dependabot-auto-merge.yml`) | all referenced scripts exist; jobs coherent; 2026-touched current scripts (`prefaces/build_combined.py`, `pw_ls/pwbib/jachertz/*.py`, `pwkissues/markup_fix/08_markup_fix.py`) compile clean and their regex/parsing logic read line-by-line — no real defects found |

---

## Dispositions

- **HIGH #1:** auto-fixed in this run (worktree off `origin/main`, minimal one-token fix, verified with py_compile + a 3-case regression test incl. the readme example, landed with this report). No credential/infra findings → no GTD row filed.
- **LOW #2:** report only, no code edit (per MG ruling 26-09-2026).
- **MEDIUM:** none found this run.

_Dr. Mārcis Gasūns_
