<div align="center">
  <img src="assets/banner.svg" alt="Actant Lab — Engineering Reliability & Audit Skills for ML Research" width="100%" />

  <br/><br/>

  <a href="https://github.com/actant0706/ml-pitfall-audit/releases">
    <img src="https://img.shields.io/github/v/release/actant0706/ml-pitfall-audit?style=for-the-badge&color=38BDF8&labelColor=0F172A" alt="Latest Release" />
  </a>
  <a href="https://github.com/actant0706/ml-pitfall-audit/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/actant0706/ml-pitfall-audit/ci.yml?style=for-the-badge&label=CI&labelColor=0F172A" alt="CI Status" />
  </a>
  <a href="https://github.com/actant0706/ml-pitfall-audit/stargazers">
    <img src="https://img.shields.io/github/stars/actant0706/ml-pitfall-audit?style=for-the-badge&color=818CF8&labelColor=0F172A" alt="Stars" />
  </a>
  <a href="https://github.com/actant0706/ml-pitfall-audit/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-34D399?style=for-the-badge&labelColor=0F172A" alt="MIT License" />
  </a>
</div>

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/actant0706/ml-pitfall-audit">ml-pitfall-audit</a></h4>
      <p><strong>Zero-dependency AST pre-scanner + composable agent skills (<code>SKILL.md</code>)</strong> for catching silent bugs in ML training, evaluation, and benchmark repos before they corrupt your metrics.</p>
      <ul>
        <li>Covers 12 objective pitfall classes across Eval, Data Splits, Silent Fallbacks, and Train Loops</li>
        <li>Two-stage anti-false-positive gate: AST candidate scan &rarr; mandatory minimal reproduction</li>
        <li>Works with Claude Code, Codex CLI, Cursor, and any Markdown-skill agent</li>
      </ul>
      <p>
        <a href="https://github.com/actant0706/ml-pitfall-audit">
          <img src="https://img.shields.io/github/stars/actant0706/ml-pitfall-audit?style=flat-square&color=38BDF8&labelColor=0F172A" alt="ml-pitfall-audit stars" />
        </a>
        <a href="https://github.com/actant0706/ml-pitfall-audit/releases">
          <img src="https://img.shields.io/github/v/release/actant0706/ml-pitfall-audit?style=flat-square&color=34D399&labelColor=0F172A" alt="ml-pitfall-audit release" />
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/actant0706/Actant">Actant</a></h4>
      <p><strong>Research-driven, human-gated workflow harness</strong> for long-horizon AI engineering and scientific workflows.</p>
      <ul>
        <li>Explicit stage boundaries: plan &rarr; adversarial review &rarr; scoped codeflow &rarr; fresh-evidence check</li>
        <li>Treats silent fallbacks and swallowed errors as first-class engineering risks</li>
        <li>Core fallback-audit &amp; evidence-gating ideas now distilled into <code>ml-pitfall-audit</code></li>
      </ul>
      <p>
        <a href="https://github.com/actant0706/Actant">
          <img src="https://img.shields.io/github/stars/actant0706/Actant?style=flat-square&color=818CF8&labelColor=0F172A" alt="Actant stars" />
        </a>
        <img src="https://img.shields.io/badge/stage-v0.6_alpha-64748B?style=flat-square&labelColor=0F172A" alt="Actant stage" />
      </p>
    </td>
  </tr>
</table>

---

### How Our Audit Workflow Works

```mermaid
flowchart LR
    A[ML Repo] --> B[scripts/pre_scan.py<br/>Stdlib AST Scan]
    B --> C[Domain SKILL.md<br/>Deep Context Read]
    C --> D[verify-and-repro<br/>Minimal Runnable Test]
    D -->|Reproduces Discrepancy| E[CONFIRMED]
    D -->|Unverified / Intentional| F[NEEDS_CHECK / DISMISSED]
```

---

### Focus & Ecosystem

<div align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=0F172A" alt="HuggingFace" />
  <img src="https://img.shields.io/badge/Python_3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Claude_Code-0F172A?style=for-the-badge&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Codex_CLI-0F172A?style=for-the-badge&logoColor=white" alt="Codex CLI" />
  <img src="https://img.shields.io/badge/Cursor-0F172A?style=for-the-badge&logoColor=white" alt="Cursor" />
</div>
