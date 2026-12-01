# Scanners vs Scans

Interactive dashboard asking one question: **does owning more CT/MRI scanners mean a country does more imaging?**

Live: https://raushan0007.github.io/scanners-vs-scans/

- Data: OECD Health Statistics (OECD Data Explorer SDMX API) — `DF_MED_TECH` (scanners per million people, total) and `DF_DIAG_EXAM` (exams per 1,000 people and exams per scanner, total), 2012–2024, 52 countries. Stored as `data.json`; gaps are left as gaps.
- Charts: scanner density vs exam rate (CT/MRI), exams per scanner ranking (CT/MRI/PET), exam-rate trend with country picker and cross-country median.
- Stack: one static `index.html` + Chart.js 4.4.1, hosted on GitHub Pages.

Key findings: CT scanner density barely predicts CT exam volume (r ≈ 0.3); exams per CT scanner differ ~12× between countries; the median MRI exam rate roughly doubled from 2014 to 2024; 2020 shows a ~5% COVID dip.

Built by Raushan Kumar Gupta with help from Claude.
