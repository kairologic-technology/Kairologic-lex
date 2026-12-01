# Phase 0 Report: Spike and Benchmark

**Date:** 2026-12-01  
**Branch:** `phase0-spike`  
**Scope:** `phase0/` only (`git diff main -- court_ocr/` is empty)

## 1. Machine & Environment

| Item | Value |
| --- | --- |
| OS | Windows 11 (`Windows-11-10.0.26300-SP0`) |
| CPU | Intel64 Family 6 Model 186 Stepping 3, 8 logical CPUs |
| RAM | 7.71 GB |
| Python | 3.14.6 (`.venv`), PyMuPDF 1.28.2, pypdf 7.2.0, psutil 7.2.2 |
| Tesseract | `C:\Program Files\Tesseract-OCR\tesseract.exe` (`eng`, `osd` system; `hin`, `mar` downloaded to `phase0/tessdata/` from `tessdata_fast`) |
| Docker / WSL | Not installed on this host |

## 2. Phase 0 Task Results (1–10)

| # | Task | Status | Evidence |
| --- | --- | --- | --- |
| 1 | Docker image (`python:3.11-slim`, `eng`/`hin`/`mar`, Ghostscript, `qpdf`, non-root) | **BLOCKED** | `phase0/Dockerfile` created; `docker build` blocked (`docker` and WSL not installed on host, see `phase0/evidence/docker_build.log`). |
| 2 | `phase0/run_job.py` + subprocess timeout wrapper | **PASS** | `phase0/run_job.py`, `phase0/run_wrapper.py` |
| 3 | Parallel isolation & temp cleanup (including killed job) | **PASS** | `phase0/evidence/isolation.json` (`no_mix=true`, `clean_work=true`, `kill_clean_work=true`) |
| 4 | Synthetic samples (20, 100, 278 pages + 10p `eng`/`hin`/`mar` + failures) | **PASS** | `phase0/make_samples.py`, `phase0/samples/` |
| 5 | Performance benchmark (`20`, `100`, `278` pages; `ocr.jobs` = 1, 2, 4; `OMP_THREAD_LIMIT=1`) | **PARTIAL** | `phase0/evidence/benchmark.json` (9/9 indicative host runs passed; Docker `--cpus 2 --memory 4g` and `--cpus 4 --memory 8g` container cgroup runs **BLOCKED** due to no Docker). |
| 6 | OCR accuracy (`eng`, `hin`, `mar`) + missing language pack | **PASS** | `phase0/evidence/ocr_accuracy.json` (`eng` CER `0.0`, `hin` CER `0.2828`, `mar` CER `0.1413`; missing-pack code path traced and probed). |
| 7 | Package verification (`verify_package.py` + engine report) | **PASS** | `phase0/verify_package.py`, `phase0/evidence/benchmark.json` (9/9 `verify_ok=true`) |
| 8 | Failure cases (corrupt, encrypted, zero-byte, killed timeout) | **PASS** | `phase0/evidence/failures.json` (4/4 clean non-zero exit, 0 work leftovers) |
| 9 | Dependency & licence audit (flagging AGPL/GPL) | **PASS** | `phase0/evidence/licences.json` (2 AGPL-3.0 dependencies flagged) |
| 10 | Reproducible runner `phase0/run_all.sh` | **PASS** | `phase0/run_all.sh` (Ubuntu-ready, LF line endings, `bash -n` verified) |

## 3. Performance Benchmark — Indicative Only (Unconstrained Windows Host, `OMP_THREAD_LIMIT=1`)

> **Important:** The numbers below were measured on an **unconstrained Windows host** (8 logical CPUs, 7.71 GB RAM) without Docker `--cpus` or `--memory` cgroup limits. They are **indicative only** and do not establish container performance or final worker sizing.

All synthetic cases use 50% born-digital and 50% 150-DPI raster pages, with cover page, synthetic test seal, pagination, and 42-page / 19.6 MB split rules. Every output passed `verify_package.py`.

| Case | `ocr.jobs` | Wall Time (s) *(indicative)* | Peak RSS (MB) *(indicative)* | Output Size (MB) | Parts | `verify_package.py` |
| --- | --- | --- | --- | --- | --- | --- |
| `case_20` (20p) | 1 | 16.71 | 175.06 | 6.52 | 1 | PASS |
| `case_20` (20p) | 2 | 8.76 | 365.07 | 6.52 | 1 | PASS |
| `case_20` (20p) | 4 | 7.64 | 652.54 | 6.52 | 1 | PASS |
| `case_100` (100p) | 1 | 79.65 | 230.21 | 32.73 | 3 | PASS |
| `case_100` (100p) | 2 | 25.23 | 545.16 | 32.73 | 3 | PASS |
| `case_100` (100p) | 4 | 17.88 | 825.45 | 32.73 | 3 | PASS |
| `case_278` (278p) | 1 | 138.92 | 411.55 | 91.38 | 7 | PASS |
| `case_278` (278p) | 2 | 60.99 | 811.04 | 91.38 | 7 | PASS |
| `case_278` (278p) | 4 | 49.80 | 942.64 | 91.38 | 7 | PASS |

**Note:** Synthetic 150-DPI pages are lighter than real 300-DPI dense scans (desktop 278-page baseline was 9m 13s).

## 4. OCR Accuracy & Missing Language Pack (`phase0/evidence/ocr_accuracy.json`)

Measured on 10 synthetic rendered PNGs per language using `phase0/tessdata/` (`eng` from system Tesseract; `hin` and `mar` from `tesseract-ocr/tessdata_fast`):

| Language | Pages Tested | Mean CER | Min CER | Max CER | Status |
| --- | --- | --- | --- | --- | --- |
| `eng` | 10 | `0.0` (0.0%) | `0.0` | `0.0` | PASS |
| `hin` | 10 | `0.2828` (28.3%) | `0.2724` | `0.3511` | PASS (measured) |
| `mar` | 10 | `0.1413` (14.1%) | `0.1404` | `0.1486` | PASS (measured) |

**Observation:** `hin` (`28.3%` CER) and `mar` (`14.1%` CER) with `tessdata_fast` on synthetic `Nirmala.ttc` renders show noticeable Devanagari character errors; real-like scans or `tessdata_best` should be evaluated before production use of `hin`/`mar` OCR.

### Code Path When a Language Pack Is Missing
1. **In `court_ocr/pipeline.py` (`Pipeline.run`, lines 362–370):**
   - Reads `lang = str(self.cfg.get("ocr.language", "eng") or "eng")`.
   - Calls `tesseract_languages(tesseract)` (`court_ocr/toolcheck.py:147-159`), which runs `tesseract --list-langs`.
   - Checks `missing = [c for c in lang.split("+") if installed and c not in installed]`.
   - If `missing` is non-empty: appends `"Tesseract language pack(s) {missing} not installed - using 'eng' instead"` to `report.warnings` and **falls back to `lang = "eng"`**.
   - At `court_ocr/pipeline.py:589`, `report.ok = all(step.ok for step in report.steps) and not report.warnings` evaluates to **`False`** because `report.warnings` is non-empty, causing `phase0/run_job.py` to exit `1`.
2. **In `court_ocr/ocr_engine.py` (if called directly without `Pipeline.run`):**
   - `_worker_chunk` calls `_ocr_page()` (`line 215`) → `pix.pdfocr_tobytes(..., language=language, tessdata=tessdata)` (`line 160`).
   - PyMuPDF/Tesseract raises an exception, caught at `lines 242–244`, marking the chunk failed and copying raw non-OCRd pages into the output.
3. **In `tesseract` CLI directly (`xyz_missing` probe):**
   - Exits with return code `1` and stderr `Error opening data file ... Failed loading language 'xyz_missing'`.

## 5. Failure Handling (`phase0/evidence/failures.json`)

| Case | Exit Code | Timed Out | Report `ok` | Work Leftovers | Result |
| --- | --- | --- | --- | --- | --- |
| `corrupt` | 1 | false | false | 0 | PASS (`ValueError: No readable documents were found...`) |
| `encrypted` | 1 | false | false | 0 | PASS (`ValueError: No readable documents were found...`) |
| `zero_byte` | 1 | false | false | 0 | PASS (`ValueError: No readable documents were found...`) |
| `killed_timeout` | -9 | true | null | 0 | PASS (process tree killed at 1.61s, work dir cleaned) |

## 6. Dependency & Licence Audit (`phase0/evidence/licences.json`)

- **Python dependencies (permissive):** `fire` (Apache-2.0), `fonttools` (MIT), `lxml` (BSD-3-Clause), `numpy` (BSD-3-Clause/MIT/0BSD), `opencv-python-headless` (Apache-2.0), `pdf2docx` (MIT), `pillow` (MIT-CMU), `psutil` (BSD-3-Clause), `pypdf` (BSD-3-Clause), `python-docx` (MIT), `termcolor` (MIT), `typing_extensions` (PSF-2.0).
- **System dependencies (permissive):** `tesseract-ocr` + `eng`/`hin`/`mar` (Apache-2.0), `qpdf` (Apache-2.0).
- **Flagged AGPL/GPL:**
  1. **`pymupdf` (1.28.2)** — **AGPL-3.0** (or commercial Artifex licence). Used by `court_ocr` for all PDF operations.
  2. **`ghostscript` (apt)** — **AGPL-3.0**. Only used when `compress.engine = "levels"`; default `adaptive` engine does not invoke Ghostscript.

## 7. Recommended Worker Size

- **Pending container measurement:** Worker sizing (`2 vCPU / 4 GB` vs. `4 vCPU / 8 GB`) **cannot be recommended yet** until `phase0/run_all.sh` is executed on a Linux/Docker host with `--cpus 2 --memory 4g` and `--cpus 4 --memory 8g` cgroup limits.

## 8. Go / No-Go Verdict

- **Queue-and-worker architecture design:** **GO (design validated on host).** The engine wraps cleanly in `phase0/run_job.py` with zero edits to `court_ocr/`, parallel jobs stay isolated, all failure modes exit cleanly with zero leftover temp files, and `verify_package.py` passes on all outputs.
- **Phase 0 Exit Gate:** **AMBER / PARTIAL (NOT YET MET).** Before starting Phase 1, run `bash phase0/run_all.sh` on an Ubuntu/Docker host to complete Task 1 (`docker build`) and Task 5 (`--cpus 2 --memory 4g` and `--cpus 4 --memory 8g` container benchmarks), and confirm Decision **D4** (PyMuPDF AGPL-3.0 vs. commercial licence).
