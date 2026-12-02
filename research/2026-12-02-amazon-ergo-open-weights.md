# PACK 2026-12-02 amazon-ergo-open-weights

## 0. Meta
- Seed URL / post id: https://x.com/JeffBezos/status/2127828099622695164 (thread of 4)
- Mode: research
- Status: COMPLETE
- Time window: Dec 1–2 2026 (launch day +24h), with background to Dec 2025 reorg
- What was skipped: Full independent third-party benchmark runs (too early); detailed Trainium3SR microarchitecture; full safety report (forthcoming)

## 1. Question
Does Amazon Ergo deliver a competitive US open-weights frontier coding/agent model, or is its primary value the Trainium-co-designed speed/cost advantage that lets Amazon sell inference while giving away weights?

## 2. Timeline
- 2025-12-17: Andy Jassy announces Peter DeSantis to lead new AGI org covering expansive models (Nova/AGI), silicon (Graviton/Trainium/Nitro), and quantum. Pieter Abbeel to lead frontier model research team. Rohit Prasad to leave end of year. (About Amazon, CNBC)
- ~Jan 2026 onward: New "production line" for frontier models starts; infrastructure built from scratch (Axios quoting Matt Wood: ~11 months).
- 2026-12-01: Ergo announced at AWS re:Invent keynote by Peter DeSantis. Jeff Bezos posts 4-tweet thread. Official blog on aboutamazon.com, product page on AWS, weights on Hugging Face Amazon-FMR/Ergo, available on Bedrock. Day-0 support announced by SGLang/LMSYS and vLLM.
- 2026-12-01/02: GeekWire, Axios, WSJ coverage. X engagement on Bezos post >100k likes, >12M views.

## 3. Actors
- Jeff Bezos (@JeffBezos): Founder, personal amplification of launch. Incentive: brand, long-term Amazon success.
- Andy Jassy: CEO, executed Dec 2025 reorg that created the org delivering Ergo.
- Peter DeSantis (SVP): 27-year Amazon veteran, led EC2 launch, Annapurna acquisition. Now leads AI models + silicon + quantum. Presented Ergo at re:Invent. Incentive: deliver on the reorg bet.
- Pieter Abbeel: Leads frontier model research team inside the AGI org (per Dec 2025 memo). Co-founder Covariant. Unverified exact role on Ergo specifically.
- Amazon Frontier Model Research (FMR): Team that built and released Ergo (blog byline, HF org). New production line ~11 months old.
- External: Kimi K3.1 Pro (Moonshot), GLM 5.3, Muse Spark, Inkling as open comparators; Opus 5.5 / GPT-6 Astra as closed references.

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Ergo is a 1.1T total / 55B active MoE transformer (256 routed experts, top-8 + 1 shared, 64 layers, 1M context, 128K max out) | Bezos tweet 1: "1.1 trillion parameter mixture-of-experts model, 55 billion active parameters per token" | aboutamazon.com/amazon-ergo; HF model card; AWS product page; vLLM/SGLang blogs | high | Official retraction or architecture paper showing different counts |
| C2 | Ranks first among US open-weights models on all 7 coding benchmarks reported; first or second among all open-weights compared | Bezos: "Compared to all open models, it’s #1 or #2 on benchmarks"; Jassy post | Official table on aboutamazon.com and HF: DeepSWE 74.2 (#2 overall behind Kimi 77.9), FrontierSWE v2 31.5 (#1 open), Terminal-Bench 4.0 46.2 (#1 US open), AI SWE 65.4 (best open) | high on ranking claim as stated; med on absolute superiority | Independent runs reverse ranking on public benches |
| C3 | Bedrock pricing $1/M input, $3/M output, >400 output tokens/sec on Trainium3; Turbo mode on Trainium3SR up to 2,200 tok/s (limited preview) | Bezos tweet 2: "2,200 output tokens per second"; Jassy: "over 400... at least twice as fast" | aboutamazon.com, AWS what's-new, HF model card, GeekWire, Axios | high | Pricing page change or measured tok/s significantly lower |
| C4 | On internal AI SWE (FMR-Bench), 14.3 min / $1.41 per task: ~50% faster and ~10% cheaper than Kimi K3.1 Pro | Jassy post; multiple X summaries | Official blog explicit numbers | high (as Amazon's measurement) | Independent timing/cost study |
| C5 | Trails current closed models on internal AI SWE: Ergo 65.4 vs Opus 5.5 85.3 and GPT-6 Astra 80.8 | Not emphasized in Bezos thread | Official table on aboutamazon.com | high | Later independent or updated official numbers |
| C6 | Open-weights under Amazon Ergo Open-Weights License: free for commercial use/fine-tune/redistribute, but MaaS providers with >$20M aggregate revenue need separate written agreement | Bezos: "Fine-tune it, modify it, and build it into your commercial products" | LICENSE.md on HF (exact $20M threshold language) | high | License revision |
| C7 | Weights released in MXFP4 (626 GB), MXFP8 (1.17 TB), BF16 (2.22 TB); day-0 vLLM + SGLang support; native DSpark speculator | X mentions of "run on your hardware" + hardware requirements | HF model card; vLLM blog (architecture details: non-gated ReLU² experts, 3:1 SWA/NoPE, etc.); SGLang blog | high | Weights unavailable or support broken |
| C8 | Knowledge cutoff listed as June 2026 on HF card; one AWS model card said May 2026 | — | HF model card "June 2026"; AWS model card snippet "May 2026" | med (minor discrepancy) | Clarifying update from Amazon |
| C9 | Built on new infrastructure "from scratch in 11 months"; first major release from post-Dec 2025 reorg under DeSantis | — | Axios (Matt Wood quote); GeekWire (DeSantis keynote); WSJ framing | high on timeline, med on "from scratch" precision | Internal docs showing reuse of prior Nova stack |
| C10 | Text-only; always reasons (no effort control); focused on coding/agents so weaker on science/general knowledge relative to closed peers | — | HF model card "Bias, Risks and Limitations" section; official Terminal-Bench Science 0.1 21.3 (rank #4) | high | Multimodal release or reasoning toggle added |

## 5. X fieldwork
Seed: Bezos 4-post thread (2127828099622695164 and replies). High engagement (100k+ likes, 12M+ views on first post). Content is short, positive, points to official link in final post.

Author history: Bezos rarely posts technical model launches; this is personal amplification. Prior posts more philosophical on invention.

Quotes/replies: Mix of humor ("Alpo is a new open model from Purina"), hardware memes about "run it on your own hardware" (626GB+), and serious notes on long-horizon scores. Jassy (@ajassy) posted a longer, more detailed endorsement the same day covering speed/cost numbers. AmazonFMR account posted a summary thread.

Counter-signal: Some practitioners noting it "reminds me of models from 15 months ago" on specific visual/coding tasks, or highlighting the science lag and first-attempt accuracy trailing closed models. License $20M MaaS restriction noted in a few places as not fully open.

Expert neighborhood: AWS insiders, inference-stack people (vLLM/SGLang authors), SemiAnalysis-adjacent, Chinese model watchers. Limited deep technical critique in first 24h; mostly launch reaction.

## 6. Off-X fieldwork
- Official blog (aboutamazon.com/amazon-ergo, by Amazon FMR, Dec 1): Full benchmark table, architecture summary, speed/cost claims, demos of long autonomous tasks. Quote relied on: "It ranks first among U.S. open-weights models on all seven coding benchmarks we report, and first or second among all the open-weights models we compare against." And the AI SWE table showing 65.4 vs closed 85.3/80.8.
- HF model card + LICENSE.md: Architecture table, weight sizes, exact license text including $20M MaaS clause, limitations section, knowledge cutoff.
- AWS product page and what's-new: Availability on Bedrock, zero data retention, cross-region inference details.
- vLLM blog (vllm.ai/blog/2026-12-01-amazon-ergo): Detailed architecture (64 layers, non-gated ReLU², hybrid attention, DSpark speculator). Day-0 support confirmation.
- SGLang/LMSYS blog: Day-0 support, performance numbers on NVIDIA hardware (Vera Rubin etc.), collaboration statement.
- GeekWire (Todd Bishop): On-site keynote coverage, DeSantis quotes, Trainium3SR framing, "give away the model and sell the speed."
- Axios: Matt Wood quotes on 11-month production line and ambition for more models.
- WSJ: Framing under DeSantis strategy of open-weights + custom chips.
- Dec 2025 About Amazon / CNBC on the reorg: Confirms DeSantis/Abbeel roles.

Numbers with two independent sources: Parameter counts (official + HF + vLLM); pricing (official + multiple news); DeepSWE 74.2 (official + HF); AI SWE 65.4 and closed comparisons (official table, referenced in multiple news).

## 7. Contradictions
- Bezos's " #1 or #2 on benchmarks" is directionally true for the coding suite he implies, but official tables show it trails Kimi K3.1 Pro on DeepSWE (74.2 vs 77.9), Terminal-Bench 4.0 (46.2 vs 63.3), ProgramBench, and science benches (Terminal-Bench Science 21.3 vs Kimi 35.7). It leads on internal held-out and some public open rankings, but the slogan is selective.
- 2,200 tok/s is Turbo mode on Trainium3SR in limited preview, not the standard Bedrock experience (>400 on Trainium3). X amplification sometimes collapses the distinction.
- "Open-weights" with commercial rights is real, but the $20M MaaS revenue threshold requires a separate agreement—closer to a restricted open license than Apache/MIT. Bezos tweet does not mention the restriction.
- Knowledge cutoff: HF says June 2026; at least one AWS model card snippet said May 2026. Minor but unresolved.
- Internal AI SWE shows clear gap to current closed models (65.4 vs 85.3/80.8); public agentic coding is closer. Amazon emphasizes the former for "real work" while marketing the latter.

## 8. Mechanism
The Dec 2025 reorg put long-tenured infrastructure leader Peter DeSantis over both frontier models and custom silicon. Ergo is the first visible output of that unification: a coding/agent-focused MoE built on a new ~11-month production line, co-designed so that Trainium3 (and the new Trainium3SR SRAM decode chip) can serve it at high speed and low cost. Amazon is not trying to win the absolute intelligence race against closed US labs or the open-weight race against Chinese labs on pure benchmark score. It is trying to own the "good enough + fast + cheap + controllable + US origin" quadrant, then monetize via Bedrock inference, fine-tuning, and future Trainium hardware. Giving away weights reduces the Chinese open-model advantage for US enterprises while still capturing cloud spend. The license's MaaS threshold protects Bedrock's commercial position.

## 9. Open questions
- Independent public leaderboard runs (Artificial Analysis, others) beyond launch-day self-reported numbers.
- Full architecture paper or more detailed pretraining details (96% goodput claim, data mix).
- Exact role of Pieter Abbeel and composition of the FMR team on this release.
- Measured end-to-end tok/s and cost on self-hosted NVIDIA vs Trainium.
- Whether the $20M MaaS clause will be enforced or relaxed.
- Forthcoming Frontier Model Safety Report content.
- How Ergo performs in real coding-agent harnesses (Claude Code, Codex, Kiro, OpenCode) versus closed models on long-horizon internal tasks.

## 10. Do not write yet
1. "Amazon's open-weights play is really a silicon lock-in strategy" — speed/cost numbers are the product, weights are the distribution.
2. "US open finally has a credible coding agent, but the closed gap on real SWE remains large" — internal 65.4 vs 85+ is the honest framing.
3. "The license is open enough for most enterprises and restrictive enough to protect Bedrock" — $20M threshold is the key design choice.
