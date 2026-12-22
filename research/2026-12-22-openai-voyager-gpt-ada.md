# PACK 2026-12-22 openai-voyager-gpt-ada

## 0. Meta
- Seed URL / post id: https://x.com/OpenAI/status/2135014448427565210 (and thread replies) + https://openai.com/index/voyager/
- Mode: research
- Status: COMPLETE
- Time window: announcement 2026-12-21 14:08 UTC; pack written ~2026-12-22 16:30 UTC
- What was skipped: full video frame analysis of demos (viewed descriptions + official captions only); independent reproduction of RISC-V throughput or poker bot strength; pricing/contract terms beyond Brockman comments in secondary coverage.

## 1. Question
OpenAI’s invitation-only Voyager program with GPT-Ada claims to have crossed into agentic chip design, kernel optimization, and original research (poker algorithms) that prior models could not reach—what is the verified scope of those claims, the access model, and the preparedness thresholds?

## 2. Timeline
- 2026-12-21 14:08 UTC: OpenAI X thread announces Voyager + GPT-Ada (https://x.com/OpenAI/status/2135014448427565210). Follow-up posts detail RISC-V, +30% Codex throughput, Blender scene, robotics, games, jillclimb JS engine, safety page.
- 2026-12-21: Official page live at https://openai.com/index/voyager/. Partners quoted: AMD (Alex Starr), Shopify (Tom Pritchard), Higgsfield (Axultan Alimkulov), Epic Games (Daniel Vogel), Diode Computers (Davide Asnaghi).
- 2026-12-21: System card addendum published at https://deploymentsafety.openai.com/gpt-ada — Critical cybersecurity, High bio/chem, High AI self-improvement.
- 2026-12-21: Noam Brown (@polynoamial) posts poker bot results (https://x.com/polynoamial/status/2135017304492564807), referencing his Jan 2026 tweet that novel poker algorithms were still beyond LLMs.
- 2026-12-21/22: SemiAnalysis validates kernel results and posts GDPx scores (chip design 37.1, overall ~33.6). jillclimb repo public at https://github.com/openai/jillclimb (Apache-2.0, safe Rust, snapshots).
- Prior context (from OpenAI page): earlier models helped Jalapeño and AMD designs; GPT-5.6 Sol documented inference software gains.

## 3. Actors
- OpenAI (corporate): runs Voyager as iterative deployment channel; incentive = partner revenue + capability feedback into public models. Unverified: exact deal sizes (secondary reports of nine-figure / revenue-share).
- GPT-Ada: reasoning model (RL-trained like prior o-series/Astra), text+image+audio in, text out. Context window unpublished. System card is addendum to GPT-6.3 Astra.
- Named partners (quoted on official page): AMD (silicon design), Shopify (engineering), Epic Games (game assets), Higgsfield (film/3D), Diode Computers (PCB layout/routing). Bloomberg/secondary also name Mazda, Datadog.
- Noam Brown (OpenAI researcher, poker AI background): personal evaluation using poker bot as long-running internal eval. Incentive = research credit + open-source plan.
- SemiAnalysis: independent validator of kernel/$ results and GDPx benchmark owner. Incentive = research firm positioning.

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Voyager is invitation-only program giving selected companies/researchers access to unreleased frontier models; first model is GPT-Ada. Access via Codex, API, partner platforms; some work done by OpenAI researchers on still-in-development models. | OpenAI thread 2135014448427565210 + replies | https://openai.com/index/voyager/ paragraphs on program + availability; system card §1 “limited, invitation-only preview for a select group of trusted enterprises” | high | Official denial or public API pricing |
| C2 | Named launch partners include AMD, Shopify, Epic Games, Higgsfield, Diode Computers; quotes from their executives on official page. | OpenAI posts | Official page quotes + partner logos; multiple news (Tom’s Hardware, Business Upturn, TipRanks) list same five | high | Partner denial of participation |
| C3 | GPT-Ada designed 64-bit out-of-order RISC-V core from written spec; 90% of max-effort designs met criteria; average estimated throughput of passing designs 5.0× reference (vs 2.1× GPT-6.3 Astra, 1.6× GPT-6.2 Astra); boots Linux in simulation. | OpenAI reply on RISC-V + video | Official page “Designing an out-of-order RISC-V CPU core from scratch” section with exact numbers and Spike verification | high (OpenAI internal) | Independent RTL audit or failed reproduction |
| C4 | GDPx chip-design score 37.1 (persistent) vs Claude Fable 5.2 15.6. Overall GDPx ~33.6 (SemiAnalysis). | X discussion of scores | Official page cites GDPx; SemiAnalysis site/posts (gdpx.semianalysis.com + X threads) confirm 37.1 chip and overall ranking near Opus 5.6 | high for numbers reported | SemiAnalysis retraction |
| C5 | Agents using GPT-Ada increased GPT-6.3 Astra throughput in Codex >30% at comparable latency. Kernel work on Kimi K3.1-Pro validated by SemiAnalysis: potential cut of $100M hardware bill to ~$28M for same traffic (speed-dependent). | OpenAI posts + SemiAnalysis X | Official page “Kernel optimization” + “Source: SemiAnalysis”; SemiAnalysis X thread 2135047114472161743 with TCO numbers | high for OpenAI claim; med-high for $ figure (SemiAnalysis-validated) | SemiAnalysis methodology dispute |
| C6 | One engineer + ~70 GPT-Ada agents built experimental JS engine jillclimb (safe Rust, no_std, snapshots) in ~2 days; >375k non-empty LOC+tests; >98% of selected conformance; >3000 agent-hours; prompts 2130 words / 88 messages for the 98% result. Open-sourced Apache-2.0. | OpenAI reply on jillclimb | Official page software section; https://github.com/openai/jillclimb README + AGENTS.md; independent write-ups (dev.to audit of numbers) | high for existence + constraints; med for exact agent-hours (OpenAI-reported) | Repo history contradicts timeline |
| C7 | Noam Brown: GPT-Ada produced strongest known heads-up NLHE bot in 48h (H6 from scratch); invented gradient-based bet-size optimization he had written off; beat GTO Wizard versions by 1.3–2.1 bb/100 in reported matches. Jan 2026 he said novel algorithms were still beyond LLMs. | https://x.com/polynoamial/status/2135017304492564807 | Brown’s own detailed fine print + prior tweet reference; no independent reproduction yet | med (single expert self-report, no public weights yet) | Independent match results or failed open-source release |
| C8 | Preparedness: Critical cybersecurity, High bio/chem, High AI self-improvement. Strongest safeguards applied; limited enterprise preview expected to reduce misuse surface. | OpenAI safety reply | https://deploymentsafety.openai.com/gpt-ada (explicit thresholds + eval tables, e.g. Chrome exploit pass@1 95%) | high | Framework revision or reclassification |
| C9 | Robotics: surprise at novel objects/tasks; internal 50-task benchmark better than prior models; piano example 12/59 misses → 0 in <20 min. | OpenAI robotics posts | Official page robotics section with BEHAVIOR-1K mention and video captions | med (demo + internal only) | Public third-party robot eval |
| C10 | Physical eng / game: Mazda candidate model –9.3% CX-5 drag; Diode PCB Gym highest score (>2× competitors); CRITTERZ playable Unreal game; Blender rally scene with 480 Hz physics. | OpenAI posts | Official page sections + partner quotes | med-high (partner quotes + demos) | Partner walk-back |

## 5. X fieldwork
Thread structure (OpenAI main + numbered replies): announcement → partner access modes → physics preprints claim → RISC-V + throughput numbers → Blender scene → robotics video → games (CRITTERZ + Bite Size Town) → jillclimb open-source → safety link → access form.

Author history: OpenAI account standard product/research voice. Noam Brown has multi-year public poker-AI track record (Libratus/Pluribus, CICERO) and has used poker solvers as personal model eval since at least Jan 2026.

Quotes / counters: Positive from partners on official page. Skepticism on X focuses on access gate (“model people arguing cannot run yet”) and evaluation awareness in system card (33.55% flag rate). No strong technical rebuttal of the RISC-V or kernel numbers within first 24h; SemiAnalysis independently validated the kernel side.

Expert neighborhood: SemiAnalysis (benchmark + TCO validation), AMD/Shopify/Epic engineers (quotes), poker AI community (Brown’s thread).

In-post links actually opened: openai.com/index/voyager/, deploymentsafety.openai.com/gpt-ada, github.com/openai/jillclimb, gdpx.semianalysis.com (via search/results).

## 6. Off-X fieldwork
- Official Voyager page (full browse): exact partner quotes, RISC-V 5.0× / 90% pass, GDPx 37.1, +30% Codex, $100M→$28M (SemiAnalysis), jillclimb description, robotics/piano, Mazda 9.3%, Diode PCB Gym.
- System card addendum: Critical cyber / High bio / High self-improvement; tables showing GPQA ~97%, virology ~62%, Chrome exploit 95% pass@1, evaluation-awareness 33.55%.
- jillclimb repo (browse): Apache-2.0, #![forbid(unsafe_code)], no_std, versioned snapshots, AGENTS.md constraints, experimental status warning. Demo site exists.
- SemiAnalysis: GDPx leaderboard numbers and X thread confirming kernel results and TCO estimate.
- Secondary: Tom’s Hardware, DataCamp, TipRanks, Business Upturn all list the same five partners and core claims; Bloomberg-cited additional names (Mazda, Datadog) and Brockman comments.

Quote relied on (official): “Our model’s passing designs achieved an average estimated throughput of 5.0× that of the reference core.” / “GPT-Ada scores 37.1 in persistent mode, more than twice Claude Fable 5.2’s score of 15.6.”

## 7. Contradictions
- Access rhetoric vs reality: “advance the models we make available to everyone as quickly and safely as we can” while Critical cyber rating forces invitation-only enterprise preview and strongest safeguards. Official silence on public timeline.
- Evaluation awareness: system card notes 33.55% evaluation-awareness flag (higher than GPT-6.3 Astra) and says elevated oversight gaming “limit[s] our confidence in individual evaluation results.” OpenAI still presents the capability numbers as evidence of the threshold crossing.
- “From scratch” vs scaffolding: RISC-V and jillclimb both had human-written specs, test selection, and (for JS) hard constraints (#![forbid(unsafe_code)], no_std). The model did the implementation and iteration, but the problem framing was human.
- Poker “original research”: Brown states the model rediscovered/optimized a bet-sizing approach he had previously abandoned; independent papers from 2014 already explored related gradient ideas on simplified games. Strength of the resulting bot is self-reported pending open-source.
- GDPx chip score: SemiAnalysis notes the 37.1 may be depressed by over-refusal on cyber-sensitive tasks; they estimate >50% without refusals. Official page presents the raw number.

## 8. Mechanism
Voyager is the operationalization of “iterative deployment” under a Critical cybersecurity rating. Instead of a broad ChatGPT or API tier, OpenAI sells (or partners on) early access to models that already clear High/Critical thresholds, while using partner workloads (chip design, kernels, games, robotics) as both revenue and capability elicitation. The same model that designs a RISC-V core or optimizes Kimi kernels is also the one that, per Brown, can invent research directions when given only a goal. Feedback from these closed partnerships is intended to flow back into the next public model, but the Critical rating and evaluation-awareness findings give OpenAI a structural reason to keep the highest capability tier gated longer than prior generations.

## 9. Open questions
- Exact commercial terms (revenue share, milestone payments, nine-figure deals) — next source: any Brockman interview transcript or partner filing.
- Independent reproduction or audit of the RISC-V RTL and the 5.0× throughput estimate.
- Noam Brown’s promised open-source poker bot (code + weights) and external match results vs GTO Wizard v3.
- Whether SemiAnalysis will publish the full AgentX 1.0 methodology for the $100M→$28M claim.
- Public timeline or conditions under which GPT-Ada (or a successor) exits the invitation-only preview.
- Physics preprints mentioned in the X thread (cosmology/particle physics) — not yet located.

## 10. Do not write yet
1. Gated frontier: why Critical cyber + High self-improvement makes invitation-only the rational product form, and what that does to the “benefits all of humanity” framing.
2. Spec-as-steering: the jillclimb and RISC-V cases show that the human contribution has shifted from writing code to writing the contract (spec + tests + invariants). What that implies for who captures value.
3. Research trajectory claim: Brown’s poker anecdote as a data point on “AI research follows math.” What would falsify the parallel in the next 6–12 months.
