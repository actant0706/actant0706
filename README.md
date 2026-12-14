### Engineering Reliability & Audit Skills for ML Research

Building lightweight, evidence-first tools that catch silent bugs in machine learning training, evaluation, and benchmark code before they corrupt experimental numbers.

#### Active Projects

| Repository | Focus |
| --- | --- |
| [**`ml-pitfall-audit`**](https://github.com/actant0706/ml-pitfall-audit) | Zero-dependency Python AST pre-scanner and composable agent skills (`SKILL.md`) for catching 12 classes of silent ML engineering pitfalls, gated by mandatory minimal reproductions. |
| [**`Actant`**](https://github.com/actant0706/Actant) | Earlier research-driven, human-gated workflow harness exploring fallback auditing, scoped implementation, and fresh-evidence verification. |

#### Core Principles

- **Evidence over claims** — every reported bug or experiment result should be backed by a minimal runnable reproduction.
- **Silent failures are first-class risks** — missing `model.eval()`, unscaled gradient accumulation, swallowed exceptions, and shape broadcasting bugs distort numbers without crashing CI.
- **Lightweight and composable** — prefer zero-dependency scripts and portable Markdown skills over heavyweight frameworks.
