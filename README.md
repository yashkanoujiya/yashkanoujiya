![Yash Kanoujiya • Data Analyst and Software Developer](./portfolio.svg)

I use **Python** to study how well software performs on real data. I’m especially interested in computer vision and the mistakes a single accuracy figure can hide.

[Connect on LinkedIn](https://www.linkedin.com/in/yash-kanoujiya-552780253/)  ·  [Featured project](https://github.com/yashkanoujiya/EvidenceVault-AI)  ·  [Benchmark methods](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/docs/evaluation.md)  ·  [Browse repositories](https://github.com/yashkanoujiya?tab=repositories)

## What happens when an image detector flags everything?

My first scoring rule caught all 110 edited photographs in MICC-F220. It also flagged **every original**. I removed the score from the app and built a narrower OpenCV check for regions copied within a photograph.

| On the same 220 images | First rule | Repeated-region check |
| --- | ---: | ---: |
| Edits detected | 110 / 110 | 104 / 110 |
| Originals flagged by mistake | 110 / 110 | 17 / 110 |
| Edits missed | 0 | 6 |

That means **93 fewer false alarms** at the cost of six missed edits. I used this dataset during development. My next step is to evaluate the detector on an independent collection.

[Read the analysis](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/docs/evaluation.md) · [Explore the Python code](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/ai-module/app/services/regions.py) · [Reproduce the benchmark](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/ai-module/benchmark_micc.py)

## Featured project · [EvidenceVault AI](https://github.com/yashkanoujiya/EvidenceVault-AI)

I built a research workspace for following a file from upload to review. A file can match its recorded hash even if someone edited it before upload, so the app tracks file integrity and content analysis separately.

[![EvidenceVault AI report from a synthetic inspection case](https://raw.githubusercontent.com/yashkanoujiya/EvidenceVault-AI/main/docs/report.png)](https://github.com/yashkanoujiya/EvidenceVault-AI#first-investigation)

| My work | Tools and examples |
| --- | --- |
| Data analysis | [Python, labeled data, sensitivity, specificity and error analysis](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/docs/evaluation.md) |
| Computer vision | [OpenCV, feature matching, OCR and video sampling](https://github.com/yashkanoujiya/EvidenceVault-AI/tree/main/ai-module/app/services) |
| Application development | [Angular and TypeScript](https://github.com/yashkanoujiya/EvidenceVault-AI/tree/main/frontend/src/app) · [Node.js and MongoDB](https://github.com/yashkanoujiya/EvidenceVault-AI/tree/main/backend/src) · [FastAPI](https://github.com/yashkanoujiya/EvidenceVault-AI/tree/main/ai-module/app) |
| Testing | [Browser workflow with synthetic records](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/tests/e2e/browser.cjs) · [GitHub Actions](https://github.com/yashkanoujiya/EvidenceVault-AI/actions) |

[Run the project locally](https://github.com/yashkanoujiya/EvidenceVault-AI#quick-start) · [Discuss a result or suggest a test case](https://github.com/yashkanoujiya/EvidenceVault-AI/issues)
