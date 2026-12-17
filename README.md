<div align="center">
  <img src="https://raw.githubusercontent.com/GeneralMalit/herdr-fluid/main/docs/assets/banner-1.0.svg" alt="herdr-fluid 1.0 — a fluid workspace for terminals, agents, and notes" width="100%">

  <h1>General Malit</h1>

  <p><strong>Rust systems, AI-agent tooling, and full-stack products with real workflows.</strong></p>

  <p>
    <a href="https://github.com/GeneralMalit"><img src="https://img.shields.io/badge/Manila-UTC%2B08-0f766e?style=flat-square" alt="Location: Manila, UTC+8"></a>
    <a href="mailto:generalmalit07@gmail.com"><img src="https://img.shields.io/badge/Email-generalmalit07%40gmail.com-2563eb?style=flat-square" alt="Email generalmalit07@gmail.com"></a>
    <img src="https://img.shields.io/github/followers/GeneralMalit?style=flat-square&logo=github&label=followers" alt="GitHub followers">
    <img src="https://img.shields.io/github/stars/GeneralMalit/herdr-fluid?style=flat-square&logo=github&label=herdr--fluid%20stars" alt="herdr-fluid stars">
  </p>

  <p>
    <img src="https://img.shields.io/badge/status-shipping%20herdr--fluid-7cc7bb?style=flat-square" alt="Currently shipping herdr-fluid">
    <img src="https://img.shields.io/badge/open%20to-async%20remote-2563eb?style=flat-square" alt="Open to async remote work">
  </p>
</div>

---

## Featured — herdr-fluid

<p align="center">
  <img src="https://raw.githubusercontent.com/GeneralMalit/herdr-fluid/main/docs/assets/editor.png" alt="Two omp agent panes stacked on the left and a Notion-style note on the right in herdr-fluid" width="92%">
</p>

> **Herdr tracks processes. herdr-fluid tracks context.**

**herdr-fluid** is a native desktop workspace for terminals, AI agents, and notes. It keeps Herdr's terminal and agent engine, then replaces the shell around it with a context-first workspace. Rebuilt in Rust and GPUI, shipped as a standalone v1.0 Windows app under Apache-2.0.

- **Context is the unit of work.** Spaces hold tabs and notes; named workspace slots keep context for later and resume agent threads with `--resume`.
- **Attention stays visible.** Agents are grouped as *Needs you / Working / Done / Idle*, unfocused panes dim, and the attention queue jumps to the agent waiting on you.
- **Panes keep a useful shape.** `tiled`, `columns`, `rows`, and `master` arrangements rebalance on every split and close, with per-pane zoom from 0.5× to 3.0×.
- **Notes live beside the work.** `notion-md` is a native GPUI Markdown editor — live rendering, `/` menu, block drag-reorder, to-dos, tables, and file-backed notes. No webview, no separate preview window.

[Repository](https://github.com/GeneralMalit/herdr-fluid) ·
[v1.0.0 release](https://github.com/GeneralMalit/herdr-fluid/releases/latest) ·
[Architecture](https://raw.githubusercontent.com/GeneralMalit/herdr-fluid/main/docs/assets/stack.svg) ·
[Build and install](https://github.com/GeneralMalit/herdr-fluid#installation)

<details>
<summary><b>Under the hood</b> — layers, stack, and source map</summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/GeneralMalit/herdr-fluid/main/docs/assets/stack.svg" alt="herdr-fluid architecture: desktop shell, fluid mod layer, Bun CLI, notion-md, and the Herdr engine" width="100%">
</p>

| Layer | What it does | Where |
|---|---|---|
| Desktop shell — Rust / GPUI | focus routing, pane zoom and arrangement, native editor host, app identity, packaging | `fork/herdr-app/src/` |
| Fluid mods — TypeScript / QuickJS | sidebar, context bar, settings, attention queue, save/load, search, notes library | `mods/fluid-*` |
| notion-md — Rust / GPUI | vendored native Markdown editor with block controls and live rendering | `fork/herdr-app/vendor/notion-md/` |
| CLI — Bun / TypeScript | slots, search, notes, launcher, isolated scratch-instance tests | `fluid/` |
| Herdr engine — Rust / Ghostty | spaces, tabs, terminal and agent panes, mod runtime | `fork/herdr-app/` |

</details>

---

## Selected work

- **[treeCRM](https://github.com/GeneralMalit/treeCRM)** — full-stack CRM and support platform: customer portal, ticketing, chat, roles, workflow rules, and admin flows on Next.js, Express, Supabase, and PostgreSQL.
- **[RedditPulse](https://github.com/GeneralMalit/n8n-reddit-pulse)** — AI-assisted Reddit digest product: n8n orchestration, a Next.js operator UI, model routing, and Supabase-backed runs and digests.
- **[netscope](https://github.com/GeneralMalit/netscope)** — live network connectivity diagnostics in a terminal; a Rust TUI.

---

## Stack

<p align="center"><sub>systems and desktop</sub><br>
  <img src="https://img.shields.io/badge/Rust-f26522?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/GPUI-7cc7bb?style=flat-square" alt="GPUI">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Bun-f9f1e6?style=flat-square&logo=bun&logoColor=black" alt="Bun">
  <img src="https://img.shields.io/badge/Node.js-3c873a?style=flat-square&logo=node.js&logoColor=white" alt="Node.js">
</p>

<p align="center"><sub>product and data</sub><br>
  <img src="https://img.shields.io/badge/React-087ea4?style=flat-square&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/Next.js-111111?style=flat-square&logo=next.js&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Tauri-24c8db?style=flat-square&logo=tauri&logoColor=white" alt="Tauri">
  <img src="https://img.shields.io/badge/Supabase-3ecf8e?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Spring_Boot-6db33f?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
</p>

<p align="center"><sub>AI and automation</sub><br>
  <img src="https://img.shields.io/badge/AI_agents-7c3aed?style=flat-square" alt="AI agents">
  <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/LLM_workflows-4f46e5?style=flat-square" alt="LLM workflows">
  <img src="https://img.shields.io/badge/AI--assisted_dev-0ea5e9?style=flat-square" alt="AI-assisted development">
  <img src="https://img.shields.io/badge/n8n-ef6c00?style=flat-square&logo=n8n&logoColor=white" alt="n8n">
</p>

---

## How I work

- Local-first over cloud-first where it counts; Markdown and files stay the source of truth.
- Real workflows over demo pages: auth, roles, approvals, retries, audit trails.
- Tools that stay out of the way, with visible state instead of hidden automation.
- AI as a collaborator in design, review, and prototyping — never a source of invented facts.

---

## Contact

- Email: generalmalit07@gmail.com
- GitHub: [GeneralMalit](https://github.com/GeneralMalit)
