<p align="center">
  <a href="https://jackyhuangmd.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-pixel-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-pixel-light.svg" />
      <img src="./assets/hero-pixel-light.svg" alt="Jacky Huang — Gastroenterologist and clinician-builder" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://jackyhuangmd.com/"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://tools.jackyhuangmd.com/"><strong>Tools</strong></a>
  &nbsp;·&nbsp;
  <a href="https://lab.jackyhuangmd.com/"><strong>Writing</strong></a>
  &nbsp;·&nbsp;
  <a href="https://jackyhuangmd.com/#research"><strong>Research</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/poyu-huang-md/"><strong>LinkedIn</strong></a>
</p>

Gastroenterologist &amp; clinician-builder. Turning recurring clinical and evidence-synthesis problems into inspectable, local-first tools.<br />
我是 Jacky，腸胃科醫師。把臨床與研究中反覆遇到的問題，做成能直接使用、查得到依據的工具。

## Selected Tools

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tools.jackyhuangmd.com/llm-exporter/">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/preview-llm-exporter-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/preview-llm-exporter-light.svg" />
          <img src="./assets/preview-llm-exporter-light.svg" alt="LLM Exporter Local interface preview" width="100%" />
        </picture>
      </a>
      <br /><br />
      <strong>LLM Exporter Local</strong> &nbsp;<code>v1.3.0</code><br />
      <sub><code>Chrome MV3</code> · <code>Local DOM</code> · <code>Zero-cloud</code></sub>
      <p>Export the active ChatGPT, Claude, Gemini, or Grok web conversation as portable Markdown—processed locally in your browser with no backend or API key.</p>
      <a href="https://tools.jackyhuangmd.com/llm-exporter/"><strong>See how it works &amp; install →</strong></a> &nbsp;·&nbsp; <a href="https://github.com/b0807249/gpt-exporter-local">Source code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://tools.jackyhuangmd.com/nhi-hbv">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/preview-nhi-hbv-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/preview-nhi-hbv-light.svg" />
          <img src="./assets/preview-nhi-hbv-light.svg" alt="NHI HBV Eligibility Checker interface preview" width="100%" />
        </picture>
      </a>
      <br /><br />
      <strong>NHI HBV Eligibility Checker</strong> &nbsp;<code>Live</code><br />
      <sub><code>Web App</code> · <code>Taiwan NHI 10.7.3 / 10.7.4</code> · <code>Rule-cited</code></sub>
      <p>Check a clinical scenario against Taiwan NHI hepatitis B reimbursement rules, with matched clauses and specialty quick routes shown alongside the result.</p>
      <a href="https://tools.jackyhuangmd.com/nhi-hbv"><strong>Open the tool →</strong></a> &nbsp;·&nbsp; <a href="https://lab.jackyhuangmd.com/posts/from-pain-to-first-user/">Read the build story</a>
    </td>
  </tr>
</table>

## System Map

```mermaid
flowchart LR
  A1["Clinical Rules"] --> B1["Deterministic Engine + Clause Citations"] --> C1["NHI HBV Checker"]
  A2["PubMed & SRMA Exports"] --> B2["Exact Dedup + Conflict Isolation"] --> C2["med-info-triage-kit"]
  A3["Web AI Conversations"] --> B3["Local DOM Parser + Human Checkpoints"] --> C3["LLM Exporter & Verifier"]
```

## Selected Research & Prototypes

| Year | Work | Type / Venue |
|---|---|---|
| `2026` | [Ultrashort-acting β-blockers in sepsis / septic shock](https://pubmed.ncbi.nlm.nih.gov/41145017/) | SRMA + TSA · *Intensive and Critical Care Nursing* |
| `2023` | [Molnupiravir for COVID-19](https://pubmed.ncbi.nlm.nih.gov/36846901/) | SRMA · *Journal of Medical Virology* |
| `2023` | [Melatonin for COVID-19](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2023.1171294/full) | SRMA · *Frontiers in Medicine* |
| `Demo` | [governed-divergence-verifier](https://github.com/b0807249/governed-divergence-verifier) — executable illustration, not an evaluation | Python 3.12 · stdlib |
| `Tool` | [med-info-triage-kit](https://github.com/b0807249/med-info-triage-kit) — offline PubMed `.nbib` dedup & conflict triage | Single HTML · Zero-backend |

[All publications on ORCID →](https://orcid.org/0000-0002-8682-1322)

## Writing

- [From a recurring clinical problem to a working tool](https://lab.jackyhuangmd.com/posts/from-pain-to-first-user/) — NHI HBV build log
- [Checking whether multiple AI opinions are independent](https://lab.jackyhuangmd.com/posts/multi-model-independence/) — verification patterns
- [Coordinating parallel AI tasks](https://lab.jackyhuangmd.com/posts/codex-multi-task-collaboration/) — handoff & scope boundaries

---

<sub>Most active clinical, research, and deployment repositories remain private; public repositories here are selected tools and demonstrations.</sub>
