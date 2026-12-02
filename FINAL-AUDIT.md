# CSCE 470 final report audit

December 1, 2026. The [instructor announcement](https://canvas.tamu.edu/courses/479487/discussion_topics/2218329) asks for the evaluation queries and relevance labels in the report and documentation of other project data.

## Report and data

- The report has 10 US Letter pages, meeting the written report’s 10-page maximum. Pages 1–7 retain the original report. The original HTML body compared equal after removing the appendix sections and normalizing whitespace between tags. The output of `pdftotext -layout` for pages 1–7 matched the seven-page PDF from commit `72ddb7183c1cec8a769a1acf9511cc8cbbf0710c` byte for byte.
- Appendix A, page 8, lists the 25 original queries, including their spelling, category, intent and final grade counts. Counts by category are 7 known-item, 7 exploratory, 5 typo and 6 synonym. HTML table cells and extracted PDF rows matched `eval/queries.json` and counts computed from `eval/judgments.csv`.
- Appendix B, pages 9–10, lists every pooled course under its final grade for each query. Independently decoding the level and code in both formats reproduced all 516 unique query-course pairs from the CSV. Grade 0 has 188 pairs, grade 1 has 131 and grade 2 has 197. All four entries in `eval/overrides.csv` appear at their specified grades.
- The “Other project data” section on page 8 describes and links the saved catalog pages, parsed records, crawl manifest and logs, lookup tables, search index and statistics, evaluation outputs, browser timings and interface captures. Appendix data links point to the repository revision containing the evaluated data. Public raw downloads of the three evaluation source files matched the local files byte for byte.
- All 12 metric rows were preserved. Direct three-decimal rounding of `eval/results/results.json` agrees in 47 of 48 cells. The existing no-department AP@10 cell reads 0.731. The JSON value is 0.7304825397, and the CSV shows 0.7305. The full-model and flat BM25 headline metrics agree in all eight cells.
- All 23 distinct HTML link targets returned HTTP 200. `pdfinfo -url docs/report.pdf` found all 21 expected HTTPS targets in the printed content, including the three evaluation source files and the public PDF itself.

## Build and opening checks

- Printed `web/report.html` from Chrome 157 via Playwright on US Letter paper with backgrounds enabled. Local assets were served at the report's public URL during printing so the PDF's relative link resolves to the deployed PDF. `cmp docs/report.pdf web/report.pdf` passed.
- Opened and rendered all 10 report pages and all 10 presentation pages with Poppler. Visual inspection covered the figures, tables, appendix page breaks and complete slide deck. `pdfinfo slides/CSCE470_Project_Slides_Carlos_Luna-Pena.pdf` reports 10 pages. Both slide PDF copies match byte for byte.
- `.venv/bin/python -m pytest tests/ -q` passed all 47 tests in 37.87 seconds. `git diff --check` passed for the release files. The evaluation inputs, metrics and slide deck match the baseline commit.
- No Canvas submission was made during this update.

## Published report

[Pages workflow 46779364754](https://github.com/clmoon2/aggie-course-scout/actions/runs/46779364754) passed both test and deploy jobs for report commit `ab01e106adb083e4fd6dd48fb81e943592edbe59`. At 6:34 p.m. Central on December 1, unauthenticated downloads from the public URLs returned HTTP 200.

| Published artifact | Bytes | Comparison |
|---|---:|---|
| [Report HTML](https://clmoon2.github.io/aggie-course-scout/report.html) | 56,324 | Identical to the committed and local `web/report.html` |
| [Report PDF](https://clmoon2.github.io/aggie-course-scout/report.pdf) | 366,326 | Identical to the committed and local `web/report.pdf` and to `docs/report.pdf`. The downloaded copy opened with 10 pages. |

The [published presentation PDF](https://raw.githubusercontent.com/clmoon2/aggie-course-scout/ab01e106adb083e4fd6dd48fb81e943592edbe59/slides/CSCE470_Project_Slides_Carlos_Luna-Pena.pdf) also downloaded byte-identically and opened with 10 pages.

## SHA-256

```text
811345b3e5a7b23b468d19c09ca3e724731da6b82db7b3ae942d861e1c06d9fa  web/report.html
ad7ebb85f18c908e5d936bbd9c2b05a8192dc5bea780f6303843fc1e9e154172  docs/report.pdf
ad7ebb85f18c908e5d936bbd9c2b05a8192dc5bea780f6303843fc1e9e154172  web/report.pdf
621d809ae4ee224f2e90d8e13f568a30de112c41ec5b33c428938bbaa9a0cba2  slides/CSCE470_Project_Slides_Carlos_Luna-Pena.pdf
621d809ae4ee224f2e90d8e13f568a30de112c41ec5b33c428938bbaa9a0cba2  slides/slides.pdf
d79f94203e0efbf3d2c88bb9bd40f569967fcc9495567ad6a1648715a78edb30  eval/queries.json
2bfaf891cdda8d80890dbe3cedb9ff9030057870f3f9549d61afbf1b1fdb24cb  eval/judgments.csv
c7fdf3a92c68f9eb64d45d0f65eef25b11bafa5f2fd3f772b56cadb0c6627813  eval/overrides.csv
0ba15ad20b0615b2fc7522c069bc3cc338517fd80853490ad524593a0e1601e4  eval/results/results.json
```
