<p align="center">
  <a href="https://lonewarrior96.github.io"><img src="banner.svg" alt="Vaibhav D A. AI engineer. Document AI, OCR evaluation and compliance." width="100%"></a>
</p>

<p align="center">
  <a href="https://lonewarrior96.github.io"><img src="https://img.shields.io/badge/Website-lonewarrior96.github.io-111?style=flat-square&logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://lonewarrior96.github.io/blog/"><img src="https://img.shields.io/badge/Blog-write--ups-b5532a?style=flat-square" alt="Blog"></a>
  <a href="https://www.linkedin.com/in/vaibhav-d-a-v/"><img src="https://img.shields.io/badge/LinkedIn-vaibhav--d--a--v-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

I build AI for document understanding and compliance: models that read IDs, statements and invoices, and screen names against sanctions lists.

Before this I spent 2.5 years as a data scientist at a Singapore bank, working on name screening, transaction monitoring and document AI. Master of Computing in AI at NUS on an AI scholarship from a leading Singapore bank.

### What I work on

- **Document AI.** Fine-tuning vision-language models to read IDs, statements and invoices, and measuring them on documents they have never seen.
- **Name screening.** Matching names across scripts and naming conventions, and building watchlists from primary sources.
- **Agents with receipts.** Investigation agents that cite their evidence, plus evals that show when they are wrong.

### Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/lonewarrior96/finsieve">finsieve</a></h4>
      Bank statements and invoices to <b>JSON on your own machine</b>: local OCR plus a small local model, every value cited to its page and box, with sum checks.
      <br><br><a href="https://github.com/lonewarrior96/finsieve">Code</a>
      <br><sub>Python · local OCR · local LLM · no cloud APIs</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/lonewarrior96/quadscore">quadscore</a></h4>
      <b>Scores OCR engines</b> on the same pages: box and polygon IoU, word accuracy, reading order, and how much each loses when the page is tilted.
      <br><br><a href="https://github.com/lonewarrior96/quadscore">Code</a> · <a href="https://pypi.org/project/quadscore/">PyPI</a>
      <br><sub>Python · OCR evaluation</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/lonewarrior96/sqlite-audit-chain">sqlite-audit-chain</a></h4>
      <b>Tamper-evident, hash-chained audit log</b> for SQLite. Zero dependencies, 100% test coverage, safe with many writer processes.
      <br><br><a href="https://github.com/lonewarrior96/sqlite-audit-chain">Code</a>
      <br><sub>TypeScript · node:sqlite · better-sqlite3</sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/lonewarrior96/ilp-rl">ilp-rl</a></h4>
      <b>Inductive logic programming plus reinforcement learning</b>: an agent that learns readable rules in grid mazes and plans with them.
      <br><br><a href="https://github.com/lonewarrior96/ilp-rl">Code</a>
      <br><sub>Python · clingo · RL</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4><a href="https://github.com/lonewarrior96/ml-from-scratch">ml-from-scratch</a></h4>
      ML and deep-learning building blocks in NumPy and PyTorch, <b>each tested against a trusted reference</b> (torch and scikit-learn).
      <br><br><a href="https://github.com/lonewarrior96/ml-from-scratch">Code</a>
      <br><sub>Python · NumPy · PyTorch</sub>
    </td>
  </tr>
</table>

### Open-source contributions

| Project | Pull request | What it does | Status |
| --- | --- | --- | --- |
| [docTR](https://github.com/mindee/doctr) | [#2258](https://github.com/mindee/doctr/pull/2258) | Layout regions follow `export_as_straight_boxes` ([write-up](https://lonewarrior96.github.io/blog/doctr-changes-requested-to-merged/)) | ![](https://img.shields.io/github/pulls/detail/state/mindee/doctr/2258?style=flat-square&label=) |
| [vidyut](https://github.com/ambuda-org/vidyut) | [#276](https://github.com/ambuda-org/vidyut/pull/276) | Transliteration keeps a vowel mark before an independent vowel, so "sāī" becomes साई ([write-up](https://lonewarrior96.github.io/blog/vidyut-sai-became-si/)) | ![](https://img.shields.io/github/pulls/detail/state/ambuda-org/vidyut/276?style=flat-square&label=) |
| [vidyut](https://github.com/ambuda-org/vidyut) | [#280](https://github.com/ambuda-org/vidyut/pull/280) | Removes t-sandhi rules copied by mistake into the n-sandhi rules | ![](https://img.shields.io/github/pulls/detail/state/ambuda-org/vidyut/280?style=flat-square&label=) |
| [invoice2data](https://github.com/invoice-x/invoice2data) | [#806](https://github.com/invoice-x/invoice2data/pull/806) | IBAN field type with a mod-97 check ([write-up](https://lonewarrior96.github.io/blog/invoice2data-iban-one-character-short/)) | ![](https://img.shields.io/github/pulls/detail/state/invoice-x/invoice2data/806?style=flat-square&label=) |
| [RapidOCR](https://github.com/RapidAI/RapidOCR) | [#792](https://github.com/RapidAI/RapidOCR/pull/792) | `rapidocr benchmark` command to measure OCR speed | ![](https://img.shields.io/github/pulls/detail/state/RapidAI/RapidOCR/792?style=flat-square&label=) |
| [Presidio](https://github.com/data-privacy-stack/presidio) | [#2478](https://github.com/data-privacy-stack/presidio/pull/2478) | Malaysian MyKad recognizer | ![](https://img.shields.io/github/pulls/detail/state/data-privacy-stack/presidio/2478?style=flat-square&label=) |
| [Mesa](https://github.com/mesa/mesa) | [#4629](https://github.com/mesa/mesa/pull/4629) | Bounded `HexGrid` accepts points inside its edge cells | ![](https://img.shields.io/github/pulls/detail/state/mesa/mesa/4629?style=flat-square&label=) |

### Daily tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Ollama-000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
</p>

<sub>Master of Computing in AI, NUS</sub>
