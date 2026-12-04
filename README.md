### Hi, I'm Vaibhav 👋

I build AI for compliance in Indian banking. Founder of **[Corrobo](https://corrobo.ai)**: models that read KYC documents, screen names against sanctions and PEP lists, and help analysts investigate cases, on the bank's own hardware.

Before Corrobo I spent 2.5 years as a data scientist at a Singapore bank, working on name screening, transaction monitoring and document AI. Master of Computing in AI at NUS on the OCBC AI scholarship.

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

- [invoice2data](https://github.com/invoice-x/invoice2data/pull/806): IBAN type with mod-97 check (merged)
- [Presidio](https://github.com/data-privacy-stack/presidio/pull/2478): Malaysian MyKad recognizer (under review)

**Elsewhere:** [website](https://lonewarrior96.github.io) · vaibhavda@corrobo.ai
