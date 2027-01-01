<h1 align="center">Fikret İmamoğlu</h1>

<p align="center">
  Open-source maintainer building practical AI agent tooling, TypeScript developer infrastructure and MCP integrations.
</p>

<p align="center">
  <a href="https://www.npmjs.com/~fibilisim"><img src="https://img.shields.io/badge/npm-@fibilisim-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm" /></a>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MCP-Agent_Tooling-6E56CF?style=flat-square" alt="MCP / Agent Tooling" />
  <img src="https://img.shields.io/badge/Open_Source-Maintainer-2EA44F?style=flat-square" alt="Open Source Maintainer" />
</p>

I focus on **selective agent workflows, verifiable code review/fix pipelines, local-first developer tooling, and regression-driven open-source contributions**.

---

## 🚀 Featured Project

### [LeanAgents](https://github.com/Fibilisim-Tekno/leanagents)

[![CI](https://img.shields.io/github/actions/workflow/status/Fibilisim-Tekno/leanagents/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/Fibilisim-Tekno/leanagents/actions/workflows/ci.yml)
![Version](https://img.shields.io/badge/version-v0.1.0--alpha.1-orange?style=flat-square)
[![License](https://img.shields.io/github/license/Fibilisim-Tekno/leanagents?style=flat-square)](https://github.com/Fibilisim-Tekno/leanagents/blob/main/LICENSE)

**Load only the expertise a coding task actually needs.**

LeanAgents routes explicit task facts, prepares selected context, runs bounded review/fix flows and records verification evidence instead of loading every role and rule for every task.

**Available now:**
- task routing and context preparation
- TypeScript reviewer and bounded fix/apply workflow
- token-budget and validation tooling
- benchmark/evaluation infrastructure
- instruction bundles for **Codex, Kiro, Cursor and Antigravity**

**Runtime status:** Codex bootstrap loading and bounded review/fix flows have been exercised with the real Codex CLI. Kiro, Cursor and Antigravity currently have format-level validation; native runtime verification is still in progress.

→ [Repository](https://github.com/Fibilisim-Tekno/leanagents) · [Benchmarks](https://github.com/Fibilisim-Tekno/leanagents/tree/main/bench) · [Adapter status](https://github.com/Fibilisim-Tekno/leanagents/blob/main/docs/ADAPTERS.md)

---

## 📦 Maintained Projects

| Project | What it does | Status |
| --- | --- | --- |
| [**EnvForge**](https://github.com/Fibilisim-Tekno/envforge) | Zero-config local SaaS mock engine for OpenAI, Anthropic, Stripe and email-style services | MIT · npm |
| [**trtext**](https://github.com/Fibilisim-Tekno/trtext) | Zero-dependency Turkish text utilities for JS/TS: case conversion, folding, slugs and collation | MIT · npm |

---

## 🛠️ Selected Upstream Contributions

| Project | Contribution | Status |
| --- | --- | --- |
| [Trilium Notes](https://github.com/TriliumNext/Trilium) | [#13428](https://github.com/TriliumNext/Trilium/pull/13428) — made search match the Turkish dotless `ı` with `i`, so "kasim" finds "Kasım", with regression tests | [![#13428 status](https://img.shields.io/github/pulls/detail/state/TriliumNext/Trilium/13428?style=flat-square&label=%2313428)](https://github.com/TriliumNext/Trilium/pull/13428) |
| [ClaudeLint](https://github.com/pdugan20/claudelint) | [#222](https://github.com/pdugan20/claudelint/pull/222) — fixed SessionStart hook paths containing spaces/non-ASCII characters and added regression coverage | [![#222 status](https://img.shields.io/github/pulls/detail/state/pdugan20/claudelint/222?style=flat-square&label=%23222)](https://github.com/pdugan20/claudelint/pull/222) |
| [ECC](https://github.com/affaan-m/ECC) | [#3111](https://github.com/affaan-m/ECC/pull/3111) — MCP `notifications/initialized` metadata compatibility with six regression cases | [![#3111 status](https://img.shields.io/github/pulls/detail/state/affaan-m/ECC/3111?style=flat-square&label=%233111)](https://github.com/affaan-m/ECC/pull/3111) |
| [KTX](https://github.com/Kaelio/ktx) | [#368](https://github.com/Kaelio/ktx/pull/368), [#512](https://github.com/Kaelio/ktx/pull/512) — TTY/raw-mode fixes so `ktx ingest` remains interruptible with Ctrl-C, plus regression tests<br>[#511](https://github.com/Kaelio/ktx/pull/511) — made the managed Python runtime tests pass on Windows | [![#368 status](https://img.shields.io/github/pulls/detail/state/Kaelio/ktx/368?style=flat-square&label=%23368)](https://github.com/Kaelio/ktx/pull/368)<br>[![#511 status](https://img.shields.io/github/pulls/detail/state/Kaelio/ktx/511?style=flat-square&label=%23511)](https://github.com/Kaelio/ktx/pull/511)<br>[![#512 status](https://img.shields.io/github/pulls/detail/state/Kaelio/ktx/512?style=flat-square&label=%23512)](https://github.com/Kaelio/ktx/pull/512) |
| [LangWatch](https://github.com/langwatch/langwatch) | [#8125](https://github.com/langwatch/langwatch/pull/8125) — distinguish unevaluated completed runs from actual passes, with tests | [![#8125 status](https://img.shields.io/github/pulls/detail/state/langwatch/langwatch/8125?style=flat-square&label=%238125)](https://github.com/langwatch/langwatch/pull/8125) |
| [SpotifyScraper](https://github.com/AliAkhtari78/SpotifyScraper) | [#161](https://github.com/AliAkhtari78/SpotifyScraper/pull/161), [#162](https://github.com/AliAkhtari78/SpotifyScraper/pull/162) — MCP host setup and migration documentation | [![#161 status](https://img.shields.io/github/pulls/detail/state/AliAkhtari78/SpotifyScraper/161?style=flat-square&label=%23161)](https://github.com/AliAkhtari78/SpotifyScraper/pull/161)<br>[![#162 status](https://img.shields.io/github/pulls/detail/state/AliAkhtari78/SpotifyScraper/162?style=flat-square&label=%23162)](https://github.com/AliAkhtari78/SpotifyScraper/pull/162) |

I prefer contributions with a reproducible failure, explicit scope and regression coverage where practical.

---

## 🔭 Current Focus

- AI agent tooling and selective context systems
- MCP integrations and protocol compatibility
- TypeScript CLI/developer infrastructure
- regression testing, evaluation and benchmark methodology
- local-first workflows with measurable limits

---

## 📬 Contact

**npm:** [@fibilisim](https://www.npmjs.com/~fibilisim) · **Email:** [coldbira@gmail.com](mailto:coldbira@gmail.com)

<details>
<summary>🇹🇷 Türkçe kısa özet</summary>

Açık kaynak geliştirici ve maintainer olarak AI ajan araçları, TypeScript, MCP, CLI ve doğrulama/test altyapıları üzerinde çalışıyorum.

Şu an ana projem **LeanAgents**. Ayrıca **EnvForge** ve **trtext** projelerini sürdürüyor, farklı açık kaynak projelere testli hata düzeltmeleri ve dokümantasyon katkıları gönderiyorum.

</details>
