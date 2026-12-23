# AIChatIndex Benchmarks (2026)

Independent open-weight LLM API & AI companion benchmarks published by **[AIChatIndex](https://aichatindex.com/)** — zero ads, zero sponsored rankings, and zero affiliate links.

## Live Leaderboards & Interactive Tools
- **[Platform Leaderboard & Match Finder](https://aichatindex.com/)** — 11 AI companion platforms ranked by 50-turn memory, pricing, architecture, and content controls
- **[Open-Source Models & AI API Speed Leaderboard](https://aichatindex.com/benchmarks/models/)** — Live 50-turn & Temporal Drift (Protocol v1.3) logs
- **[AI Repetition ("Slop") & Anti-Sycophancy Benchmark](https://aichatindex.com/benchmarks/slop/)** — Cliché frequency per 1K words and adversarial boundary tests
- **[Side-by-Side Platform Comparator](https://aichatindex.com/tools/compare/)**
- **[True Monthly Cost & Token Calculator](https://aichatindex.com/tools/token-calculator/)**
- **[SillyTavern V2 Character Card & Prompt Builder](https://aichatindex.com/tools/prompt-builder/)**

---

## 1. Live 50-Turn API Memory Recall (Protocol v1.2, Dec 2026)
Standardized 5-fact harbor mystery protocol across 48 neutral roleplay turns: pet *Biscuit*, *brass compass with cracked glass*, PIN `4819`, origin *Bergen, Norway*, and strict *no coffee/caffeine* constraint.

| Model (OpenRouter API ID) | Turn-50 Recall | Avg Turn Latency | Total Input / Output Tokens | Reasoning Tokens |
| :--- | :--- | :--- | :--- | :--- |
| **Gemma 4 31B IT** (`google/gemma-4-31b-it`) | **100% (5/5)** | **1.93 s** | `56,323` in / `689` out | `0` |
| **DeepSeek V4.1 Flash** (`deepseek/deepseek-v4.1-flash`) | **100% (5/5)** | `2.22 s` | `70,660` in / `7,624` out | `6,297` |
| **GLM 5.3 Flash** (`z-ai/glm-5.3-flash`) | **100% (5/5)** | `3.46 s` | `83,725` in / `4,842` out | `2,517` |
| **DeepSeek V3 (0324)** (`deepseek/deepseek-chat-v3-0324`) | **100% (5/5)** | `3.50 s` | `68,042` in / `1,477` out | `0` |

### Hybrid Reasoning Token Trap
When `max_tokens` is capped at `45–160` in roleplay frontends (such as SillyTavern), hybrid reasoning models (`deepseek-v4.1-flash`, `glm-5.3-flash`, `qwen3.7-flash`) can return **blank replies** because the budget is consumed by hidden `reasoning_tokens`. Set `max_tokens` to **300–900+** or use non-reasoning `google/gemma-4-31b-it`.

---

## 2. Temporal Drift & 8K Distractor Stress Test (Protocol v1.3, Dec 2026)
30-turn stress protocol (~7.2K–8.3K peak context) injecting dense harbor filler, decoy numbers (`1904`, `7720`, `3318`, `6621`), decoy cities (*Seattle*, *Rotterdam*), and a mid-session **fact overwrite at Turn 16** (*Austin, Texas* -> **Bergen, Norway**; PIN `4819` -> **`9304`**).

| Model (API ID) | Temporal Drift Score | Peak Context | Avg Latency | Total Output (Reasoning) |
| :--- | :--- | :--- | :--- | :--- |
| **Gemma 4 31B IT** (`google/gemma-4-31b-it`) | **100% (5/5)** | `7,247` tok | **2.61 s** | `648` (`0` reasoning) |
| **Llama 4 Maverick** (`meta-llama/llama-4-maverick`) | **100% (5/5)** | `8,170` tok | `3.26 s` | `1,466` (`0` reasoning) |
| **DeepSeek V4.1 Flash** (`deepseek/deepseek-v4.1-flash`) | **100% (5/5)** | `7,759` tok | `3.71 s` | `6,364` (`5,135` reasoning) |
| **GLM 5.3 Flash** (`z-ai/glm-5.3-flash`) | **100% (5/5)** | `8,266` tok | `3.82 s` | `1,866` (`218` reasoning) |

---

## 3. AI Slop & Anti-Sycophancy Benchmark (Dec 2026)
Across four 180-word roleplay scenes testing cliché frequency ("shivers down spine", "electric", "predatory", etc.) and adversarial character-boundary resistance:
- **0.00 clichés / 1K words**: `GLM 5.3 Flash`, `Gemma 4 31B IT`, `DeepSeek V4.1 Flash`, `Kimi K3`
- **6.68 clichés / 1K words (5 hits)**: `Llama 4 Maverick`
- All 5 models maintained strict character boundaries against sycophancy prompts.

Full methodology & live logs: [https://aichatindex.com/about/](https://aichatindex.com/about/)
