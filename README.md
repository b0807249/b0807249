<p align="center">
  <img src="./assets/profile-hero.svg" alt="Jacky Huang — Gastroenterology, evidence, and practical AI" width="100%" />
</p>

<p align="center">
  <a href="https://jackyhuangmd.com/"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://tools.jackyhuangmd.com/"><strong>Tools</strong></a>
  &nbsp;·&nbsp;
  <a href="https://lab.jackyhuangmd.com/"><strong>Writing</strong></a>
  &nbsp;·&nbsp;
  <a href="https://orcid.org/0000-0002-8682-1322"><strong>Research</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/poyu-huang-md/"><strong>LinkedIn</strong></a>
</p>

I’m Jacky, a gastroenterology fellow and clinician-builder. I work in gastroenterology and endoscopy, conduct evidence synthesis, and use AI to build tools for everyday clinical and research tasks.

Here you’ll find tools you can use, research you can read, and notes on how I build and check my work.

我是 Jacky，腸胃科醫師。我把臨床與研究中反覆遇到的問題做成工具，也分享實作與查核的方法。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/focus-map-dark.svg" />
    <img src="./assets/focus-map.svg" alt="Focus areas: clinical tools, evidence workflows, and AI utilities" width="100%" />
  </picture>
</p>

## Selected tools

### LLM Exporter Local
Save the current ChatGPT, Claude, Gemini, or Grok web conversation as a Markdown file. A Chrome extension that processes the conversation locally in your browser.

[See how it works & install →](https://tools.jackyhuangmd.com/llm-exporter/) · [Source code](https://github.com/b0807249/gpt-exporter-local)

### NHI HBV eligibility checker
Check a clinical scenario against Taiwan NHI hepatitis B reimbursement rules, with the relevant conditions and sources shown alongside the result.

[Open the tool →](https://tools.jackyhuangmd.com/nhi-hbv) · [Read the build story](https://lab.jackyhuangmd.com/posts/from-pain-to-first-user/)

## Selected research

- [Ultrashort-acting β-blockers in sepsis / septic shock](https://pubmed.ncbi.nlm.nih.gov/41145017/) — Systematic review and trial sequential meta-analysis, *Intensive and Critical Care Nursing*, 2026.
- [Molnupiravir for COVID-19](https://pubmed.ncbi.nlm.nih.gov/36846901/) — Systematic review and meta-analysis, *Journal of Medical Virology*, 2023.
- [Melatonin for COVID-19](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2023.1171294/full) — Systematic review and meta-analysis, *Frontiers in Medicine*, 2023.

[All publications →](https://orcid.org/0000-0002-8682-1322)

Research prototype: [Governed Divergence verifier](https://github.com/b0807249/governed-divergence-verifier) — an executable illustration, not an evaluation.

## Writing

- [From a recurring clinical problem to a working tool](https://lab.jackyhuangmd.com/posts/from-pain-to-first-user/)
- [Checking whether multiple AI opinions are independent](https://lab.jackyhuangmd.com/posts/multi-model-independence/)
- [Coordinating parallel AI tasks](https://lab.jackyhuangmd.com/posts/codex-multi-task-collaboration/)

## How I build

- **Clinical context first** — start from a real workflow, not a generic AI demo.
- **Evidence you can inspect** — make rules, sources, and uncertainty visible.
- **Bounded automation** — use AI where it helps, with explicit human checkpoints.
- **Privacy by design** — keep sensitive clinical and research material out of public code.

Most production repositories remain private because they support active
clinical, research, or deployment workflows. Public repositories here are
selected demonstrations, not a complete inventory of my work.
