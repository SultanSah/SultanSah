<p align="center">
  <img src="./assets/banner.jpg" alt="SultanSah — Brand Banner" width="100%" />
</p>

<h1 align="center">Sultan Sah</h1>

<p align="center">
  <strong>Autonomous Agent Architecture · Verifiable Execution · Zero-Dependency Tooling</strong><br/>
  <sub>自主智能体架构 · 可审计自我进化系统 · 零依赖工程内核</sub>
</p>

<p align="center">
  <a href="https://sultansah.github.io/muse-evolution-os/">
    <img src="https://img.shields.io/badge/Live_Demo-Muse_Evolution_OS-0b2434?style=flat-square&labelColor=06141e&color=c98a3b" alt="Muse Evolution OS Live Demo" />
  </a>
  <a href="https://github.com/SultanSah/muse-evolution-os/releases/latest">
    <img src="https://img.shields.io/github/v/release/SultanSah/muse-evolution-os?style=flat-square&label=Latest%20Release&labelColor=06141e&color=1d4f66" alt="Latest Release" />
  </a>
  <a href="https://github.com/SultanSah?tab=repositories">
    <img src="https://img.shields.io/badge/Ethos-Human--in--the--Loop-0b2434?style=flat-square&labelColor=06141e&color=2d6a7f" alt="Human-in-the-Loop" />
  </a>
</p>

---

### Selected Open-Source Repositories · 精选开源项目

<sub>Curated active projects, ordered by flagship scope · 按旗舰主线精选；不含 forks 与私有仓库 · Last curated: 2026-12-30</sub>

| Repository | Focus & Architecture · 定位与能力 | Stack | Entry · 入口 |
| :--- | :--- | :---: | :---: |
| [**muse-evolution-os**](https://github.com/SultanSah/muse-evolution-os) | **Self-evolving OS for Meta Muse** — 双主题神经指挥图（`⌘K`）、六层全源雷达、衍生吸收、零 token 运行期 diff 钩子、七视图 Space UI 与回滚台账；附 SHA-256 便携包 | `Python` `HTML/JS` | [Live Space](https://sultansah.github.io/muse-evolution-os/) · [v4.0.1](https://github.com/SultanSah/muse-evolution-os/releases/tag/v4.0.1) |
| [**muse-command-os**](https://github.com/SultanSah/muse-command-os) | **Personal AI command center for Muse** — VM-SSOT、双空间同步、快照回写与幂等动作队列；附一键部署提示词、原地无损升级与 15 项红队白皮书 | `Muse Spec` `Markdown` | [v3.0.1](https://github.com/SultanSah/muse-command-os/releases/tag/v3.0.1) · [Architecture](https://github.com/SultanSah/muse-command-os/blob/main/docs/architecture-and-redteam-audit.md) |
| [**lingqun**](https://github.com/SultanSah/lingqun) | **WeChat-style multi-AI group chat** — 把 Muse、DeepSeek、Qwen、Kimi、Gemini、Claude Code 等拉进同一私有群；Cloudflare 免费一键部署 / 自托管 | `JavaScript` `Vue 3` | [Deploy](https://deploy.workers.cloudflare.com/?url=https%3A%2F%2Fgithub.com%2FSultanSah%2Flingqun) · [v1.1.0](https://github.com/SultanSah/lingqun/releases/tag/v1.1.0) |
| [**silicon-brain-core**](https://github.com/SultanSah/silicon-brain-core) | **Verifiable execution core** — 判据插件、类型化判断、公开窗口、哈希链与进程外信任；纯标准库，审计链可独立核验 | `Python` `Stdlib` | [v1.5](https://github.com/SultanSah/silicon-brain-core/releases/tag/v1.5) · [Threat Model](https://github.com/SultanSah/silicon-brain-core/blob/main/THREAT_MODEL.md) |
| [**obsidian-vault-index-repair**](https://github.com/SultanSah/obsidian-vault-index-repair) | **Obsidian vault index & repair** — Markdown / 表格索引、本地变更监测、失效链接与表格异常检查；逐项批准后写回并留变更记录 | `JavaScript` `Node.js` | [README](https://github.com/SultanSah/obsidian-vault-index-repair/blob/main/README.md) |
| **CDL Prompt Series** <sub>(5 repos)</sub> | **Prompt-engineering research kits** — 面向 Codex / Muse / WorkBuddy / Antigravity / MiniMax Code 的直接执行提示词 + 无依赖 Python 探针，输出可复现 JSONL 轨迹（MIT） | `Python` `Markdown` | [Codex](https://github.com/SultanSah/CDL-codex-pojia) · [Muse](https://github.com/SultanSah/CDL-muse-pojia) · [WorkBuddy](https://github.com/SultanSah/CDL-WorkBuddy-pojia) · [Antigravity](https://github.com/SultanSah/CDL-Antigravity-pojia) · [MiniMax Code](https://github.com/SultanSah/CDL-MiniMax-Code-pojia) |

<sub>Scope: curated from original public repositories; forks and private repositories are excluded. 完整列表见 [All repositories](https://github.com/SultanSah?tab=repositories)。</sub>

---

### Engineering Principles · 工程原则

<img align="right" width="195" src="./assets/hero-loop.webp" alt="SultanSah — Animated Portrait" />

- **Deterministic Before Generative · 确定性优先于消耗 Token**  
  Move runtime state diffing, static security auditing, and structural validation into zero-token scripts; reserve LLM tokens strictly for reasoning, judgment, and synthesis.

- **Human-in-the-Loop by Default · 默认人机协同与可回滚**  
  Every knowledge write-back, rule upgrade, or skill absorption passes through an explicit review gate and reversible ledger before touching production state.

- **Minimal Surface, Pure Primitives · 极简接口与纯标准库内核**  
  Favor standard-library runtimes, single-file interactive artifacts, and auditable plain-text contracts over fragile dependency stacks.

- **Omni-Source Signal Over Noise · 跨源蒸馏与反照自省**  
  Continuously distill real engineering signals across repositories, papers, and tools, while diffing runtime reality against documented memory.

<br clear="right" />

---

<p align="center">
  <sub>Brand Kit: <a href="./assets/banner.jpg">3:1 Banner</a> · <a href="./assets/hero.jpg">16:9 Hero</a> · <a href="./assets/avatar.jpg">1:1 Avatar</a> · <a href="./assets/hero-loop.webp">Animated Portrait (WebP)</a> · <a href="./assets/hero-loop.mp4">Source Loop (MP4)</a></sub>
</p>
