# PACK 2026-12-03 openai-spacex-grok-build-deal

## 0. Meta
- Seed URL / post id: https://x.com/build/status/2128274521883054094 (Grok Build announcement) and https://x.com/OpenAI/status/2128275305320399293 (OpenAI confirmation)
- Mode: research
- Status: COMPLETE
- Time window: April 2026 (option) through December 2, 2026 (deal announcement); focus past 24h + full episode context
- What was skipped: Full video of Grok Build announcement (view_x_video not required as text claims dominate); detailed SEC 8-K full text (summarized from secondary reports citing filings)

## 1. Question
Why did OpenAI reverse its August 2026 decision to cut model supply to SpaceX-owned Grok Build (formerly Cursor) and instead agree to provide the full GPT-6 family including Astra and Sol 6.2, and what does this reveal about distribution control, anti-distillation safeguards, and competitive incentives in AI coding tools?

## 2. Timeline
- 2026-04-21: SpaceX announces partnership with Cursor (Anysphere); option to acquire for $60B or pay $10B for joint work. Source: SpaceX X post, AP News.
- 2026-06-16: Definitive merger agreement signed. Source: secondary reports citing 8-K.
- 2026-08-14: SpaceX closes $60B all-stock acquisition of Cursor; folds into SpaceXAI. Source: Cursor/SpaceX announcements, Bloomberg-linked reports, 8-K summaries.
- 2026-08-28: OpenAI notifies SpaceX of intent to wind down Cursor model contract, proposed shutoff Nov 12; cites change-of-control clause, past Musk company ToS violations (X and xAI distillation admission under oath), and Astra accountability. Source: OpenAI official blog.
- 2026-08-28: Michael Truell states OpenAI models serve ~5% of Cursor traffic. Source: X replies and secondary reporting (Wired).
- 2026-11-12: OpenAI temporarily extends access beyond Nov 12 deadline. Source: OpenAI blog update.
- 2026-11-17: OpenAI launches GPT-6.2 Astra and Sol. Source: OpenAI announcement.
- 2026-11-20: OpenAI publishes "Combatting adversarial distillation"; reports protected reasoning extraction ASR drop from 54.0% (GPT-6 Astra original) to 0.2% (GPT-6.2 Astra updated), aggregated across six attacker models. Source: OpenAI official post.
- 2026-11-30: Cursor rebranded as Grok Build; rewritten for speed. Source: Grok Build X post.
- 2026-12-02: OpenAI and SpaceX announce new agreement; models including Astra available in Grok Build. Grok Build confirms full GPT-6 family (Astra, Sol 6.2). Source: both X posts + OpenAI blog update.

## 3. Actors
- OpenAI (Sam Altman-led): Frontier model lab; incentive to protect ToS, prevent distillation of high-capability models (Astra cyber risk), grow API revenue pre-IPO, maintain developer distribution. Tenure: multi-year Cursor partner.
- SpaceX / SpaceXAI / Elon Musk: Acquirer; owns Grok models and Colossus compute; incentive to offer multi-model choice in coding tool, potentially train on developer traces, compete with Anthropic/OpenAI coding agents.
- Michael Truell: Cursor co-founder, now SpaceX SVP AI software; incentive to preserve product continuity and model choice. Unverified beyond public statements.
- Developers / Grok Build users: Want model variety; OpenAI was minority traffic but high-signal for some.
- Anthropic / Google: Alternative model suppliers already in the tool; potential beneficiaries of OpenAI absence, now continuing competitors.

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
| C1 | SpaceX acquired Cursor (Anysphere) for ~$60B all-stock, closed Aug 14 2026. | SpaceX/Cursor X posts | AP News, Bloomberg-cited 8-K summaries, multiple secondary reports consistent on valuation and close date | high | Conflicting primary filing or official denial |
| C2 | OpenAI notified SpaceX Aug 28 of plan to wind down Cursor contract, proposed Nov 12 cutoff, citing ToS confidence issues and change-of-control. | OpenAI blog shared on X | Official OpenAI blog post (exact wording on ToS, Musk companies, Astra) | high | Retracted or altered primary post |
| C3 | OpenAI models accounted for ~5% of Cursor traffic per Truell. | Truell X statement referenced | Wired reporting of the claim | medium | Independent traffic data or Truell retraction |
| C4 | Access extended past Nov 12; new deal Dec 2 restores models including Astra. | OpenAI and Grok Build X posts Dec 2 | OpenAI blog Dec 2 update; Reuters, TechCrunch confirm | high | Contradictory official statements |
| C5 | Deal includes stronger protections on model/output use + OpenAI safeguard improvements. | OpenAI X and blog | Official OpenAI blog update linking to distillation post | high | Contract details showing otherwise |
| C6 | GPT-6.2 Astra protected reasoning extraction ASR fell from 54.0% to 0.2% in internal adaptive black-box eval (earlier request), across 6 attackers. | Referenced in discussions | OpenAI "Combatting adversarial distillation" post (primary numbers) | high (self-reported) | Independent reproduction or OpenAI correction |
| C7 | Full GPT-6 family including Astra and Sol 6.2 available in Grok Build. | Grok Build X post | Grok Build announcement + secondary coverage (TokenPost, etc.) | high | Product docs or user reports showing absence |
| C8 | Neither party disclosed financial terms of the new agreement. | Implicit (no numbers in posts) | Reuters: "Neither company disclosed financial terms" | high | Official term sheet or filing |
| C9 | OpenAI walked away from estimated >$1B annual revenue from Cursor partnership. | Not direct on X | Wired reporting (internal estimate) | medium | Official revenue disclosure or denial |
| C10 | Astra had preliminary evaluation suggesting possible Critical cyber capability under Preparedness Framework. | Referenced in context | OpenAI Aug 7 disclosure (linked from blog) | medium-high | Updated official assessment |

## 5. X fieldwork
Seed: Grok Build @build post 2128274521883054094 (Dec 2, ~23:46 UTC): "OpenAI models will now be available in Grok Build, including the entire GPT 6 family of models (Astra, Sol 6.2). We are committed to supporting a variety of third-party models..." Video attached. High engagement (~5k likes, 370k views early).

OpenAI confirmation 2128275305320399293 (~3 min later): "Good news for builders, the teams at OpenAI and SpaceX have worked hard to reach a new agreement that brings OpenAI models, including Astra, to @Build (formerly Cursor). Together, we've made important technical progress..."

Replies/quotes: Speculation on compute deals ("I can smell spacex compute for OpenAI", "They’re selling you compute, aren’t they?"); "Most unlikely partnership of 2026"; positive "we’re so back" from employees. Counter: some note irony of feud + cooperation; others question pricing/access tiers.

Author history: OpenAI prior posts on Astra launch Nov 17, science uses, cyber safeguards. Grok Build/Cursor history of multi-model support. Truell (mntruell) post on acquisition close.

Keyword/semantic: Consistent narrative of reverse from August cutoff; expert neighborhood (builders, AI commentators) focused on distribution, anti-distillation timing, and developer choice. No strong counter-thread denying the deal; skepticism mainly on motives (revenue vs. compute vs. safeguards).

Artifact pass: Linked OpenAI blog and distillation post opened off-X.

## 6. Off-X fieldwork
- Official OpenAI blog "Our decision on Cursor following its acquisition by SpaceX" (Aug 28, updated Nov 12 and Dec 2): Exact text confirms notification, proposed shutoff, ToS reasons citing X contract break and Musk under-oath xAI distillation admission, change-of-control window, Astra accountability. Dec 2 update: new agreement, stronger protections, expand Astra access, links to distillation safeguards.
- OpenAI "Combatting adversarial distillation" (Nov 20): Primary source for 54.0% → 0.2% ASR on earlier-request protected reasoning extraction; 22.9% → 0.9% for current; aggregated across six attacker models in adaptive black-box. Ties reasoning to conversation history; older models blocked from reading new reasoning.
- Reuters (Dec 2/3): Confirms deal reverses cutoff plan, stronger protections, no financial terms disclosed, temporary extension past Nov 12.
- TechCrunch (Dec 2): Confirms announcement wording, notes history of Musk-Altman feud, speculation on revenue or neocloud angles.
- Acquisition primary signals: AP News on $60B option; multiple reports (Bloomberg-linked, 8-K summaries) on Aug 14 close, share conversion (~389M SpaceX Class A shares), implied $60B equity value. SpaceX 10-Q later books lower consideration with large goodwill.
- Wired: OpenAI internal estimate of Cursor partnership >$1B annual revenue; Truell 5% traffic claim.
- Model launch: openai.com/index/introducing-gpt-6-2-astra-sol confirms Nov 17 availability, pricing, benchmarks.

Numbers with two independent sources: $60B valuation (AP + multiple SEC-citing reports); Nov 12 proposed date (OpenAI blog + Reuters); 54.0%/0.2% (OpenAI primary + multiple independent outlets quoting it); deal date Dec 2 (X posts + Reuters/TechCrunch).

## 7. Contradictions
- OpenAI's August position (cannot be confident in ToS compliance given Musk companies' history, including sworn distillation admission) vs. December agreement restoring access including Astra. Official resolution is "stronger protections" + technical progress on safeguards, but no public contract text or independent audit of compliance mechanisms. Tension remains between past violations cited and willingness to proceed.
- Traffic share: Truell ~5% (minor) vs. Wired >$1B revenue estimate (material). Possible if high-value or high-token usage, but unresolved without volume data.
- Motive narratives on X: pure commercial (API revenue, pre-IPO) vs. compute speculation (SpaceX as neocloud) vs. pure safeguard enablement. Official statements emphasize technical progress and protections; financial terms undisclosed. Compute angle unconfirmed.
- Self-reported distillation metrics (0.2%) enable the deal in commentary, yet are internal and unreproduced externally; OpenAI links them in the blog update as the "improvements".

## 8. Mechanism
The episode is driven by a change-of-control clause in OpenAI's Cursor contract that created a narrow exit window after the $60B SpaceX acquisition. OpenAI exercised it citing historical ToS breaches by Musk entities and the rising stakes of Astra (possible Critical cyber capability). Developers had multi-model alternatives, so traffic impact was limited (per Truell). Parallel technical work on anti-distillation (tying protected reasoning to conversation state, classifiers, API controls) reduced extraction success dramatically on GPT-6.2. This lowered the residual risk enough for a new agreement with stronger contractual protections. Commercially, restoring access preserves API volume in a high-usage coding surface while SpaceX keeps multi-model choice as a product differentiator. The system is contractual exit rights + capability-gated distribution + anti-distillation engineering converging on continued commercial availability.

## 9. Open questions
- Exact contractual language of the new agreement (usage restrictions, audit rights, distillation prohibitions).
- Financial terms or volume commitments.
- Independent verification of the 0.2% ASR figure.
- Whether SpaceX is or will be a significant OpenAI compute customer.
- Actual post-deal traffic share of OpenAI models in Grok Build.
- Status of Astra's cyber capability evaluation relative to Preparedness Framework.

## 10. Do not write yet
1. Safeguards as the enabling condition: how internal distillation metrics timed with the reverse.
2. Distribution as the scarce asset: why both sides preferred continued access over pure verticalization.
3. The unresolved ToS history: what "stronger protections" actually change versus past violations.
