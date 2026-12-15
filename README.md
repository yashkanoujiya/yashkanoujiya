# Hi, I’m Yash.

I’m a **data analyst and software developer** with a focus on **data science**. I write Python code to explore datasets, test ideas, and build tools that help people understand the results.

In my digital forensics work, I look at where image analysis succeeds, which edits it misses, and how often it flags an original image by mistake.

[Featured project](https://github.com/yashkanoujiya/EvidenceVault-AI) · [Image analysis benchmark](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/docs/evaluation.md) · [All repositories](https://github.com/yashkanoujiya?tab=repositories)

## [EvidenceVault AI](https://github.com/yashkanoujiya/EvidenceVault-AI)

An investigation workspace that brings encrypted file storage, custody records and media analysis into one case history.

One design decision shaped this project. A file can match its recorded hash and still contain an edited image. I separated **file integrity** from **content review** so a successful hash check can’t hide a failed analysis.

### Explore the work

| Area | What I built | Code |
| --- | --- | --- |
| **Web application** | Case management, file intake and downloadable PDF reports | [Angular & TypeScript](https://github.com/yashkanoujiya/EvidenceVault-AI/tree/main/frontend/src/app/features) |
| **Backend** | A background worker that tracks analysis and registration independently | [Node.js & MongoDB](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/backend/src/services/evidence.worker.js) |
| **Computer vision** | A detector that looks for repeated regions in photographs | [Python & OpenCV](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/ai-module/app/services/regions.py) |
| **Media processing** | Local speech transcription, scanned document OCR and video frame sampling | [Python & FastAPI](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/ai-module/app/services/media.py) |
| **Integrity checks** | A registry for comparing a file’s SHA-256 hash with a recorded value | [Solidity & Hardhat](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/blockchain/contracts/EvidenceRegistry.sol) |

### What testing changed

The first image scoring rule flagged every original in a 220-image benchmark. I removed the rating from the interface and reports, then built a narrower check for copy-move edits. On the same dataset it caught **104 of 110 edits**, missed six, and flagged 17 originals. [See the experiment and its limits →](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/docs/evaluation.md)

### Project progress

- [x] Trace a file from upload through analysis to a PDF report.
- [x] Run speech recognition and document extraction locally.
- [x] Check the complete workflow in Chrome with a temporary database and blockchain.
- [ ] Evaluate the image detector on a second dataset with different editing techniques.

[Run the project locally](https://github.com/yashkanoujiya/EvidenceVault-AI#quick-start) · [Browse the end-to-end test](https://github.com/yashkanoujiya/EvidenceVault-AI/blob/main/tests/e2e/browser.cjs) · [View recent commits](https://github.com/yashkanoujiya/EvidenceVault-AI/commits/main/)
