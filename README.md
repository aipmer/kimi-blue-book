# 《Kimi 实战蓝皮书：K3.1 多智能体协作、垂直行业与 PPT/3D 指南》

![Kimi 蓝皮书](./images/kimi_cover.jpg)

[在线沉浸阅读 (book.pmer.cn/kimi/)](https://book.pmer.cn/kimi/) | [下载中文版 PDF](./kimi_blue_book_zh.pdf) | [Download English PDF](./kimi_blue_book_en.pdf) | [AI 协作规则生成器](https://book.pmer.cn/generator) | [English Version](#english-version)

> **版本 v1.0.0 · 更新于 2026年12月29日**
> 聚焦百万字中文与专业文档深读、高性价比开源私有化部署，涵盖 Kimi K3.1 Pro、Kimi Code（CLI/Web/ACP 跨 IDE）、金融/法律/医药零幻觉审计、Kimi PPT、网页版 3D Make 折叠台灯实战与开放平台 API。
>
> 本指南为 [pmer.cn](https://pmer.cn) 主理人 Hunk Wu（[@ai_pmer](https://x.com/ai_pmer)）独立编写的开源工程实战手册，非官方出版物。

---

## 全书章节目录（中文）

- [Ch.01 3 万亿参数开源新纪元：Kimi K3 / K3.1 Pro 架构与选型心智](./kimi/ch01_k31_architecture_cli.md)
- [Ch.02 全协议互联：`config.toml`、`kimi acp` 跨 IDE 直连与多源容灾矩阵](./kimi/ch02_acp_config_failover.md)
- [Ch.03 分层子代理（`explore / plan / coder`）与 多智能体并行全栈实战](./kimi/ch03_subagents_swarm.md)
- [Ch.04 MoonViT-V2 视觉工程流：录屏诊断、Figma 还原与前端精修](./kimi/ch04_moonvit_video_figma.md)
- [Ch.05 金融投研与量化工程实战：百万 Token 财报审计与自动建模](./kimi/ch05_finance_audit_modeling.md)
- [Ch.06 法律合规与生物医药实战：超长文献交叉推理与零幻觉引用校验](./kimi/ch06_legal_medical_citations.md)
- [Ch.07 Kimi PPT 实战 · 把 12 份试用反馈做成四页评审稿](./kimi/ch07_kimi_slides_decks.md)
- [Ch.08 网页版 3D Make 实战 · 做一盏能折叠的台灯](./kimi/ch08_3d_make_blender_freecad.md)
- [Ch.09 政企合规与商业化落地：vLLM / SGLang 私有化部署与垂直 Agent 产品化](./kimi/ch09_vllm_self_hosting_saas.md)
- [Ch.10 2026 前沿瞭望：四模型混合军团协同策略与官方情报追踪](./kimi/ch10_four_agent_hybrid_frontier.md)
- [Ch.11 Kimi API 开放平台实战 · 长文档里，哪一句才是验收标准？](./kimi/ch11_open_platform.md)

---

## 配套可运行工程与工具

- **[examples/kimi-k3-kit](./examples/kimi-k3-kit)**：包含 `~/.kimi-code/config.toml` 基线配置、零依赖原文引用核验器 `verify_citations.py` 与参数化 FreeCAD 叶轮脚本 `freecad_turbine_blade.py`。

---

## AI 编程实战蓝皮书系列

本仓库属于 **[AI 编程实战蓝皮书系列](https://book.pmer.cn/)**（总站源码仓：[aipmer/ai-coding-blue-books](https://github.com/aipmer/ai-coding-blue-books)），配套 [AI 协作规则生成器](https://book.pmer.cn/generator) 与 [工具对比总表](https://book.pmer.cn/compare)：

| 蓝皮书 | 在线阅读 | GitHub 仓库 | 核心聚焦 |
| :--- | :--- | :--- | :--- |
| Codex 蓝皮书 | [在线阅读](https://book.pmer.cn/codex/) | [aipmer/codex-blue-book](https://github.com/aipmer/codex-blue-book) | 深度推理、科研计算、后端与运维排错、0 到 1 工程交付 |
| Claude 蓝皮书 | [在线阅读](https://book.pmer.cn/claude/) | [aipmer/claude-blue-book](https://github.com/aipmer/claude-blue-book) | 需求沟通、方案规划、系统架构、高质量前端与大型代码库安全重构 |
| Gemini 蓝皮书 | [在线阅读](https://book.pmer.cn/gemini/) | [aipmer/gemini-blue-book](https://github.com/aipmer/gemini-blue-book) | 多模态视觉调试、方案双审、数据洞察与 Google 办公/云端算力 |
| **Kimi 蓝皮书（本仓）** | [在线阅读](https://book.pmer.cn/kimi/) | [aipmer/kimi-blue-book](https://github.com/aipmer/kimi-blue-book) | 百万字中文与专业文档深读、开源私有化部署、跨 IDE 与高并发协作 |

---

## English Version

# Kimi Practical Blue Book: K3.1 Multi-Agent Collaboration, Regulated Verticals & Slides/3D

[Read Online (book.pmer.cn/en/kimi/)](https://book.pmer.cn/en/kimi/) | [Download English PDF](./kimi_blue_book_en.pdf) | [Download Chinese PDF](./kimi_blue_book_zh.pdf) | [Rules Generator](https://book.pmer.cn/en/generator)

> **Version v1.0.0 · Updated December 29, 2026**
> Focuses on 1M-token deep document analysis, cost-effective open-weight self-hosting, Kimi Code CLI/Web/ACP IDE integration, finance/legal/medical citation checks, a folding lamp review in Kimi Slides and 3D Make, and the Kimi API.
>
> Independently authored by Hunk Wu ([pmer.cn](https://pmer.cn) / [@ai_pmer](https://x.com/ai_pmer)). Not affiliated with or endorsed by the model vendor.

## Chapters (English)

- [Ch.01 The 2.8T Open-Weight Generation: Kimi K3.1 Pro & Kimi Code CLI](./en/kimi/ch01_k31_architecture_cli.md)
- [Ch.02 Protocol-First Connectivity: `config.toml`, `kimi acp` & Multi-Provider Failover](./en/kimi/ch02_acp_config_failover.md)
- [Ch.03 Tiered Subagents (`explore / plan / coder`) & Parallel Multi-Agent Refactors](./en/kimi/ch03_subagents_swarm.md)
- [Ch.04 MoonViT-V2 Visual Engineering: Video-to-Fix & Figma MCP Fidelity](./en/kimi/ch04_moonvit_video_figma.md)
- [Ch.05 Financial Research & Modeling: 1M-Context Audits & Formula Spreadsheets](./en/kimi/ch05_finance_audit_modeling.md)
- [Ch.06 Legal Compliance & Biomedical Evidence: Zero-Hallucination Citation Gates](./en/kimi/ch06_legal_medical_citations.md)
- [Ch.07 Kimi Slides · Turn 12 responses into a four-slide review](./en/kimi/ch07_kimi_slides_decks.md)
- [Ch.08 3D Make on the web · Build a folding desk lamp](./en/kimi/ch08_3d_make_blender_freecad.md)
- [Ch.09 Enterprise Self-Hosting with vLLM / SGLang & Vertical Agent SaaS](./en/kimi/ch09_vllm_self_hosting_saas.md)
- [Ch.10 2026 Frontier Finale: Four-Agent Hybrid Strategy & Official Tracking](./en/kimi/ch10_four_agent_hybrid_frontier.md)
- [Ch.11 Kimi API in practice · Which line in a long brief defines acceptance?](./en/kimi/ch11_open_platform.md)

## Companion Kits & Resources

- **[examples/kimi-k3-kit](./examples/kimi-k3-kit)**: Production `config.toml`, zero-dependency `verify_citations.py` citation gate, and parametric `freecad_turbine_blade.py` CAD script.

## AI Coding Blue Books Series

Part of the **[AI Coding Blue Books](https://book.pmer.cn/en/)** series (hub repo: [aipmer/ai-coding-blue-books](https://github.com/aipmer/ai-coding-blue-books)), with the interactive [Rules Generator](https://book.pmer.cn/en/generator) and [Tool Comparison](https://book.pmer.cn/en/compare):

| Blue Book | Online Reading | GitHub Repo | Core Focus |
| :--- | :--- | :--- | :--- |
| Codex Blue Book | [Read Online](https://book.pmer.cn/en/codex/) | [aipmer/codex-blue-book](https://github.com/aipmer/codex-blue-book) | Deep reasoning, research computing, backend/DevOps debugging, 0-to-1 delivery |
| Claude Blue Book | [Read Online](https://book.pmer.cn/en/claude/) | [aipmer/claude-blue-book](https://github.com/aipmer/claude-blue-book) | Requirements alignment, architecture, high-craft frontend, Hooks & safe legacy refactors |
| Gemini Blue Book | [Read Online](https://book.pmer.cn/en/gemini/) | [aipmer/gemini-blue-book](https://github.com/aipmer/gemini-blue-book) | Multimodal UI debugging, dual-review planning, data insights, Workspace & Colab |
| **Kimi Blue Book (this repo)** | [Read Online](https://book.pmer.cn/en/kimi/) | [aipmer/kimi-blue-book](https://github.com/aipmer/kimi-blue-book) | 1M-token document audits, open-weight self-hosting, ACP IDE workflows, Slides & 3D |

## Contributing & License

- Issues, errata, and topic requests are welcome in this repository's Issues tab.
- Full-site source and cross-book PRs live in [aipmer/ai-coding-blue-books](https://github.com/aipmer/ai-coding-blue-books) (see [CONTRIBUTING.md](./CONTRIBUTING.md)).
- Licensed under MIT & Apache-2.0. See [LICENSE](./LICENSE).
