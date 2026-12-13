### Hi, I'm Vaibhav 👋

I build AI for document understanding and compliance: models that read IDs, statements and invoices, and screen names against sanctions lists.

Before this I spent 2.5 years as a data scientist at a Singapore bank, working on name screening, transaction monitoring and document AI. Master of Computing in AI at NUS on an AI scholarship from a leading Singapore bank.

**What I work on**

- **Document AI.** Fine-tuning vision-language models to read IDs, statements and invoices, and measuring them on documents they have never seen.
- **Name screening.** Matching names across scripts and naming conventions, and building watchlists from primary sources.
- **Agents with receipts.** Investigation agents that cite their evidence, plus evals that show when they are wrong.

**Open source I maintain**

| Project | What it does |
|---|---|
| [finsieve](https://github.com/lonewarrior96/finsieve) | Bank statements and invoices to JSON on your own machine: local OCR + a small local model, every value cited to its page and box, with sum checks. |
| [quadscore](https://github.com/lonewarrior96/quadscore) | Scores OCR engines on document pages: box and polygon IoU, word accuracy, reading order, and how much each loses when the page is tilted. |
| [sqlite-audit-chain](https://github.com/lonewarrior96/sqlite-audit-chain) | Tamper-evident, hash-chained audit log for SQLite. Zero dependencies, 100% test coverage, safe with many writer processes. |
| [ml-from-scratch](https://github.com/lonewarrior96/ml-from-scratch) | ML and deep-learning building blocks in NumPy and PyTorch, each tested against a trusted reference. |
| [ilp-rl](https://github.com/lonewarrior96/ilp-rl) | Inductive logic programming plus reinforcement learning: an agent that learns readable rules and plans with them. |

**Contributions upstream**

Merged:
- [docTR #2258](https://github.com/mindee/doctr/pull/2258): layout regions follow `export_as_straight_boxes`, one geometry rule per page ([write-up](https://lonewarrior96.github.io/blog/doctr-changes-requested-to-merged/))
- [vidyut #276](https://github.com/ambuda-org/vidyut/pull/276): Sanskrit transliteration keeps a vowel mark before an independent vowel, so "sāī" becomes साई ([write-up](https://lonewarrior96.github.io/blog/vidyut-sai-became-si/))
- [vidyut #280](https://github.com/ambuda-org/vidyut/pull/280): sandhi rules copied by mistake from the t-sandhi set are removed from the n-sandhi rules
- [invoice2data #806](https://github.com/invoice-x/invoice2data/pull/806): IBAN field type with mod-97 check ([write-up](https://lonewarrior96.github.io/blog/invoice2data-iban-one-character-short/))

In review:
- [RapidOCR #792](https://github.com/RapidAI/RapidOCR/pull/792): `rapidocr benchmark` command to measure OCR speed
- [Presidio #2478](https://github.com/data-privacy-stack/presidio/pull/2478): Malaysian MyKad recognizer

**Elsewhere:** [website](https://lonewarrior96.github.io) · [blog](https://lonewarrior96.github.io/blog/) · [LinkedIn](https://www.linkedin.com/in/vaibhav-d-a-v/)
