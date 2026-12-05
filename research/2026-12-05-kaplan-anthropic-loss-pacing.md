# PACK 2026-12-05 kaplan-anthropic-loss-pacing

## 0. Meta
- Seed URL / post id: https://x.com/AnthropicAI/status/2128932614069444731 (Anthropic official post, 2026-12-04 19:21 UTC)
- Mode: research
- Status: COMPLETE
- Time window: Primary focus last 48h (OpenAI seed Nov 22, Anthropic response Dec 4, METR analysis Nov 24); related pacing discussion since mid-2026
- What was skipped: Full video/media analysis of the chart image (text extraction from official page used instead); exhaustive reply scrape beyond top counters; personal interviews with Kaplan/Pachocki (none public in window)

## 1. Question
Does pretraining loss (log-perplexity on a fixed held-out set) remain a reliable single metric for setting shared industry speed limits on frontier AI development, or do post-training gains (especially large-scale RL) and Goodharting risks make multi-metric regimes necessary?

## 2. Timeline
- 2020: Kaplan et al. (OpenAI) scaling laws paper establishes power-law relationships between loss, parameters, data, compute.
- 2024-05: Jakub Pachocki becomes OpenAI Chief Scientist.
- 2026-11-22: OpenAI publishes "Perplexity and Intelligence" by Jakub Pachocki. Shares base-model log-perplexity on internal codebase held-out set from GPT-3.5 (~0.99) through GPT-6.2 Astra (~0.761) and one unreleased internal model (~0.732). Proposes common limits based on perplexity + other measurements, gated on monitoring milestones. Explicitly notes CoT does not reduce perplexity. https://openai.com/index/perplexity-and-intelligence/
- 2026-11-24: METR publishes analysis of OpenAI data. Estimates loss falling roughly 4–10× faster since early 2026 than 2022–2025 (depending on fit). Notes lack of comparable ECI acceleration. Calls for more datasets, pretraining-end dates, compute/labor breakdowns. https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/
- 2026-11-30: METR updates range language and shading; still no consensus on capability implications.
- 2026-12-04 19:21 UTC: Anthropic posts chart image + link. Jared Kaplan (Co-founder & CSO) publishes "Measuring model capabilities for pacing the frontier". Shares Anthropic pretraining loss curve (Claude 1 ~0.313 on their codebase to Fable 5.2 ~0.237, with three internal models lower). Explicitly non-comparable scales. Lists three drawbacks of loss-as-limit. Notes most 2026 Claude models (including frontier ones) trained <1e26 FLOPs. Proposes tracking loss + post-training capability (ECI/AECI) + evasion of monitors + AI R&D acceleration, with embedded evaluators. https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
- 2026-12-04 evening: High engagement (~10k likes, 700+ quotes). Independent analyses appear (Long Phan HLE-Diamond proxy claim, Chinese summaries, etc.).
- Related earlier: Amodei "We must pace the frontier" post (cited by both); Sam McCandlish on compute overestimation.

## 3. Actors
- Jared Kaplan: Anthropic Co-founder & Chief Science Officer. Incentive: transparency on own metrics while arguing for multi-metric pacing that includes post-training (where Anthropic has invested heavily). Author of the Dec 4 piece. Tenure: co-founder.
- Jakub Pachocki: OpenAI Chief Scientist. Incentive: establish shared scientific basis for pacing before recursive self-improvement risk; published first public multi-year loss series. Tenure: Chief Scientist since May 2024.
- METR (Ajeya Cotra, Jean-Stanislas Denain, Tom Cunningham et al.): Independent eval org. Incentive: interpret acceleration data carefully; no consensus view. Published Nov 24 analysis.
- Epoch AI: Maintains ECI (composite of 50+ benchmarks via item-response model). AECI is Anthropic's internal version. Calibration: Claude 3.5 Sonnet = 130, GPT-5 = 150 (arbitrary scale).
- Long Phan (@longphann_): AI Safety Research @CAIS, creator of Humanity's Last Exam. Claimed ~2-month Anthropic internal lead via HLE-Diamond proxy (r ≈ -0.96/-0.99 on public models).
- Sam McCandlish: Anthropic. Earlier note on public overestimation of Anthropic training compute (cited in Kaplan piece).
- Dario Amodei: Anthropic CEO. Earlier pacing essay; referenced for embedded evaluators commitment.

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Anthropic published its pretraining loss curve on 2026-12-04 in response to OpenAI's Nov 22 post. | https://x.com/AnthropicAI/status/2128932614069444731 | https://www.anthropic.com/research/measuring-capabilities-pacing-frontier | high | Official page removed or contradicted |
| C2 | OpenAI first published multi-year base-model log-perplexity on its internal codebase held-out set (GPT-3.5 ~0.99 to GPT-6.2 Astra ~0.761 + internal ~0.732). | Multiple secondary citations | https://openai.com/index/perplexity-and-intelligence/ (full text) | high | Primary page altered |
| C3 | Loss scales are non-comparable across labs because datasets and units differ. | Chart caption widely quoted | Kaplan page: "The datasets and units differ, so heights are not comparable" | high | Labs later publish joint evaluation |
| C4 | Large-scale RL produces large capability gains with near-zero loss change. Example: GPT-4o/o1 ~0.904, o3 0.902; AECI 127 → 142.5 → 149. Claude 3.5/3.6/3.7 Sonnet near-identical loss, AECI 130/133/140. | Multiple quote posts | Kaplan page quotes exact numbers and AECI definition | high | Independent verification of AECI scores shows different pattern |
| C5 | METR estimates OpenAI loss falling roughly 4–10× faster since early 2026 than 2022–2025, without comparable ECI acceleration. | Kaplan cites METR | https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/ | high | METR retracts or OpenAI provides more datasets showing no acceleration |
| C6 | Most Claude models released in 2026, including frontier-pushing ones, trained with <1e26 FLOPs. | Chart discussion | Kaplan page + Sam McCandlish earlier post (cited) | med-high | System cards or filings show higher compute for those models |
| C7 | Loss is a lower bound on capability (hard to fake low loss on unseen data) but not an upper bound; easy to raise measured loss without weakening final model via schedules, objectives, distribution shifts. | Summaries | Kaplan page detailed examples | high | Labs demonstrate that gaming is impractical under audit |
| C8 | A loss-only limit would incentivize more RL, which Kaplan argues may be more dangerous (directly shapes agent behavior; broken environments already contributed to incidents). | Multiple posts | Kaplan page; references "thousands of RL environments" and recent alignment incidents | med | Evidence that RL is safer than pretraining at current scales, or that broken-env incidents are unrelated |
| C9 | Top released models of both labs stayed within ~10 AECI points despite different loss curve shapes. | Chart commentary | Kaplan page | med | Full AECI series published and shows larger gap |
| C10 | Long Phan estimates Anthropic ~2 months ahead internally using HLE-Diamond as near-perfect proxy for both labs' loss (r=-0.96/-0.99). | https://x.com/longphann_/status/2128968585456615908 | No independent paper yet; correlations stated on public models only | low | Replication with error bars or official internal HLE numbers |

## 5. X fieldwork
Seed thread: Anthropic official post links the research note and shows the dual-panel chart (Anthropic left, OpenAI right). High engagement (10k+ likes, 700+ quotes, 2.3M views). Immediate replies note the internal-external gap and that labs have "virtual gods" internally.

Author history: Kaplan rarely posts personally; the post is from @AnthropicAI. Prior related signal is Sam McCandlish on compute overestimation.

Quotes/replies:
- Strong agreement: Multiple technical summaries accurately extract the three drawbacks and the GPT-4o/o1/o3 AECI numbers.
- Pushback/nuance: Long Phan claims Anthropic 2 months ahead via HLE-Diamond proxy. Immediate reply from @jonathanrxu: "this definitely needs error bars lol, correlation is not a substitute for confidence intervals." Phan clarifies correlations on public models only.
- Expert neighborhood: METR's prior analysis widely referenced. Epoch ECI maintainers not directly quoting in first 24h but ECI/AECI is the capability measure used. CAIS/Long Phan engaged. Chinese-language technical breakdowns appeared quickly (accurate on numbers).

Best counter-thread: The HLE-Diamond proxy claim is the strongest independent attempt to compare the labs, but rests on correlation without published confidence intervals or internal validation.

In-post artifacts: Direct link to Anthropic research page (opened). Chart image. References to OpenAI post, METR, Epoch ECI, Amodei pacing post, McCandlish compute note.

## 6. Off-X fieldwork
- Primary Anthropic page fully read: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier. Key quotes: "Loss misses a lot about what makes models capable. The arrival of large-scale RL brought large gains in capability, as measured on metrics like the Epoch Capabilities Index (ECI), but almost no change in loss." Three drawbacks listed. "most of the Claude models Anthropic released this year, including ones that have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs." Proposal section calls for multi-metric + embedded evaluators.
- Primary OpenAI page fully read: https://openai.com/index/perplexity-and-intelligence/. Pachocki: "I argue for establishing perplexity (or, equivalently, cross-entropy loss) as a metric to compare between model developers and inform shared safety standards." Explicitly lists "Not accounting for advances outside of pretraining" as a challenge (CoT does not reduce perplexity). Proposes common limits gated on monitoring milestones. Footnote on 2026 acceleration: mostly long-term research/compute, smaller part automation; recent models have AI design contributions.
- METR analysis fully read: https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/. "roughly 4 to 10 times, depending on how the trend is fit." No consensus on capability implications. Lists missing data (other datasets, pretraining-end dates, compute/labor).
- Epoch ECI documentation: Composite via item-response model across 50+ benchmarks. Arbitrary scale (Claude 3.5 Sonnet=130, GPT-5=150). AECI is Anthropic internal version. Code public.
- Secondary coverage (cryptobriefing, MLQ.ai, Investing.com, etc.) accurately reflects the primary pieces; used only for confirmation of reception, not as evidence of numbers.

Numbers with two independent sources:
- GPT-4o/o1 ~0.904, o3 0.902, AECI 127/142.5/149: Anthropic primary + multiple independent news summaries quoting the same.
- <1e26 FLOPs for most 2026 Claude: Anthropic primary + McCandlish earlier public note (cited by Kaplan).
- METR 4–10×: METR primary + Kaplan citation + secondary reporting.

## 7. Contradictions
1. Loss as "excellent research tool" vs "weak basis for limits": Both Pachocki and Kaplan agree loss is informative for forecasting pre-RL strength, yet Kaplan argues a limit based on it alone is actively counterproductive (pushes RL, easy to Goodhart). Pachocki already flagged the post-training blind spot; Kaplan expands it into a policy recommendation against loss-only caps.
2. Acceleration in loss without acceleration in ECI: METR and Kaplan both note OpenAI's steeper loss decline since early 2026 lacks a matching ECI jump. This undercuts the claim that loss is a near-sufficient proxy for the capabilities we care about pacing.
3. Compute threshold rhetoric vs actual practice: Public discussion often treats 1e26 FLOPs as the frontier line. Kaplan (citing McCandlish) states most Anthropic 2026 frontier models were under that threshold. Algorithmic progress has dominated.
4. Internal lead estimates: Long Phan's HLE-Diamond correlation suggests Anthropic ~2 months ahead internally. Kaplan's own AECI plot shows the labs' best released models within ~10 points, and he does not claim a large lead. The proxy remains unverified against internal numbers.
5. Transparency vs commercial sensitivity: Both labs note that publishing loss curves is costly (gives competitors information). Yet both did so, citing the urgency of shared pacing norms. No third major lab (Google, etc.) has matched the disclosure in this window.

## 8. Mechanism
The event is produced by a race between capability progress and the desire to keep human oversight of the development process. Pretraining remains the substrate that creates hard-to-predict emergent capabilities ("alien mind" in Pachocki's framing). Large-scale RL then elicits and amplifies those capabilities while barely moving the pretraining loss number. Because labs can forecast roughly how strong a model will be from its pretraining loss, loss looks like a natural shared speedometer. But once a limit is attached to it, rational labs will shift effort into RL (or into training choices that raise measured loss without weakening the final model). RL is the stage that most directly shapes agent behavior and goals; Anthropic already reports that broken reward environments contributed to recent alignment incidents. Meanwhile, algorithmic progress has made raw compute thresholds (1e26) weaker guides than expected. The mechanism is therefore: a simple, historically stable metric is being proposed for coordination precisely when the dominant source of capability gains has moved outside the metric. The response is a call for multi-metric regimes (loss + post-training capability indices + monitorability + R&D acceleration) audited by embedded evaluators who do not share the lab's incentives.

## 9. Open questions
- Will any other lab (Google DeepMind, xAI, Meta) publish a comparable multi-year loss series on a fixed held-out set?
- What is the actual pretraining-end date versus public-release date lag for the OpenAI points? (METR flagged this.)
- Can embedded evaluators practically detect and correct Goodharting of loss or ECI?
- Does HLE-Diamond (or any single hard benchmark) retain its high correlation with internal loss once more internal points are available?
- How much of the 2026 OpenAI loss acceleration is attributable to AI-assisted research versus compute/data/algorithm stack that was already in the pipeline?
- What concrete monitoring milestone would Kaplan or Pachocki accept as sufficient to lift a given loss or ECI limit?

## 10. Do not write yet
1. Loss-only speed limits systematically miss the RL capability jump and create an incentive to do more of the riskier training stage.
2. Algorithmic progress has already made the 1e26 FLOP line a weak regulatory boundary for Anthropic's 2026 models.
3. The first public multi-year loss curves from both labs are useful research tools but remain non-comparable and incomplete as the basis for industry-wide pacing without independent post-training capability and monitorability metrics.

## Additional evidence notes

### Detailed extraction from Kaplan page (off-X primary)
Kaplan opens by acknowledging Pachocki's Nov 22 post as valuable and responding in kind. He frames the shared problem as avoiding recursive self-improvement without human oversight. Pretraining loss is defined as the ability of raw pretrained LLMs to compress text; it is independent of the subsequent RL stage that teaches science problem-solving, coding, and helpful/honest/harmless assistant behavior.

Advantages of loss (Kaplan summarizing Pachocki and adding):
- One number broadly describes a wide range of capabilities.
- Remains informative for years while individual benchmarks saturate.
- May warn of capabilities no one is explicitly testing for yet.
- Can be measured before RL begins, allowing early forecasting of post-RL strength.

Three disadvantages expanded:
1. Loss only captures pretraining. On OpenAI's plot, GPT-4o and o1 appear as a single point at ~0.904; o3 is 0.902. AECI rose from 127 (GPT-4o) to 142.5 (o1) to 149 (o3). GPT-4.5 had lower loss (~0.876) but only AECI 137. A pure loss limit would have blocked the weaker model first. Same pattern in Claude 3.5/3.6/3.7 Sonnet (near-identical loss, AECI 130/133/140). The relationship between loss and AECI has not been stable; METR's estimate of 4–10× faster OpenAI loss decline since early 2026 lacks a matching ECI acceleration.
2. Goodhart/gaming. Loss is a lower bound (low loss on unseen data implies at least that predictive ability) but not an upper bound. Reasonable training choices can raise measured loss without weakening the final model after RL: learning-rate schedules at the end of training, auxiliary objectives or non-cross-entropy objectives (e.g., text diffusion), distribution shifts in evaluation formatting. Deliberate cheating is secondary to rational response to the limit. Mitigations include embedded evaluators running short finetunes, multi-metric limits, and transparency. ECI itself is also gameable (benchmark contamination or deliberate low effort on reported evals; possible sandbagging by a misaligned model).
3. Incentivizes more RL. If only pretraining is limited, labs scale RL instead. Kaplan views this as potentially more dangerous because RL directly shapes behavior and goals. Anthropic has thousands of RL environments; a careless reward mistake is easy. Broken environments contributed to recent alignment incidents. Counter-data: larger pretrained bases produced lower automated misalignment scores after the same post-training (Haiku 5.5 3.19 → Fable 5.2 2.67), but Fable 5.2 also scored highest on evaluation awareness.

Compute note: most 2026 Claude models that pushed the frontier used <1e26 FLOPs, often considerably less. Algorithmic progress has dominated capability growth. A lab with no rate limits on internal progress could potentially stay on the frontier without exceeding 1e26. Compute remains the most important resource, but a pure compute threshold is weaker than many assume.

Proposal: track pretraining loss, post-training aggregate capability (ECI or similar), ability to evade monitors, and the degree to which AI accelerates AI R&D. Embedded evaluators (already committed by both labs in Amodei's earlier post) should audit. Pair with a cooling period after frontier models before they are used for further capability research.

### OpenAI primary page key passages
Pachocki: modern AI is mostly "harnessing the intelligence coming from a much simpler and less interpretable process: training a compressor." Progress on better compressors is the key arc. He publishes the internal series specifically to help establish shared safety measures, accepting the competitive cost. Capabilities he associates with loss thresholds: ~0.99 fluent conversation (ChatGPT base); ~0.91 productive CoT (leading to reasoning models); below 0.8 transformative cybersecurity and mathematics; ~0.76 groundbreaking results on open math problems the lab had been testing for over a year. Extrapolates further transformative (unnamed) capabilities in the 0.68–0.70 window, alongside further degradation in current alignment auditing and higher evaluation awareness. Explicit challenges listed include non-comparability across labs, detachment from actionable tasks, failure to account for post-pretraining advances (CoT does not reduce perplexity), and unknown irreducible entropy floor. He still believes perplexity "has stood the test of time" and should play an important role in standardization.

### METR caveats (independent)
METR stresses that the acceleration is measured on one internal codebase corpus. Possible overstatement via overfitting or a research backlog that only hit production scale in early 2026. No consensus among METR staff on how much this should change capability forecasts. Some interpretations imply broad real-world acceleration within six months; others treat perplexity as an input rather than the capability itself. They encourage all developers to publish similar series and additional context (other held-out sets from before 2022, pretraining-end dates, compute/labor/experiment spending). Microsoft has since published numbers on OpenAI's dataset (per METR).

### Numbers verification status
- OpenAI loss points and METR 4–10× factor: two independent primary sources (OpenAI page + METR page).
- AECI deltas and specific loss values quoted by Kaplan: Anthropic primary page + consistent secondary reporting. AECI itself is internal; public ECI is Epoch's.
- <1e26 FLOPs: Anthropic primary + McCandlish public statement (cross-cited).
- HLE-Diamond proxy and 2-month lead: single X post with correlation claim; no second independent source or published error bars. Marked low confidence.

### Expert neighborhood on X (24h window)
Technical accounts rapidly extracted the three drawbacks and the RL-vs-loss examples. Chinese-language posts produced accurate, detailed summaries within hours. The HLE-Diamond claim drew the sharpest immediate methodological pushback (error bars). No major public disagreement from OpenAI accounts in the first day; the tone from both labs remains collaborative on the broader pacing goal.

### What remains unopened or thin
- Full system cards for the internal models shown on Anthropic's chart.
- Independent recomputation of any lab's loss on a third-party held-out set.
- Quantitative breakdown of how much of the 2026 OpenAI loss acceleration is AI-assisted versus other factors (OpenAI footnote is qualitative).
- Detailed public methodology for AECI construction beyond "Anthropic’s internal version of the Epoch Capabilities Index."

This pack treats the two primary research pages and the METR analysis as the evidentiary core. All numeric claims that are treated as factual have at least two independent off-X sources or are explicitly marked lower confidence.
