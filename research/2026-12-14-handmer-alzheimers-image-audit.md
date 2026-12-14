# PACK 2026-12-14 handmer-alzheimers-image-audit

## 0. Meta
- Seed URL / post id: https://x.com/dummerspast39/status/2132068267481075890 (viral Dec 13) and primary source https://x.com/CJHandmer/status/2130950298705498204 (Dec 10 writeup)
- Mode: research
- Status: COMPLETE
- Time window: Dec 7–14 2026 (Handmer teaser to viral post + initial replies)
- What was skipped: Full visual verification of every side-by-side image pair in the original writeup (pixel overlays shown but not re-downloaded here); institutional responses beyond Ferrer’s public agreement; any non-open-access figures.

## 1. Question
Did a sub-$100 automated GPU screen of open-access figures from the 200 most-cited Alzheimer’s research groups actually surface clear cross-paper image reuse in 17 of them, and what does the gap between the viral framing and the original audit’s disclaimers reveal about the feasibility and limits of AI-driven literature forensics?

## 2. Timeline
- 2016: Elisabeth Bik et al. hand-screen 20,621 biomedical papers, find problematic figures in 3.8% (cited by Handmer as baseline).
- 2024 Sep: Science article by Charles Piller + dossier flags image issues in 132 papers by Eliezer Masliah (then NIA neuroscience director); NIH finds misconduct in two papers involving figure reuse/relabel.
- 2024–2026: Masliah retractions climb to 32 (Retraction Watch, Nov 17 2026).
- 2026 Dec 7: Handmer posts teaser that image comparison is now trivially cheap and “come clean” window is closing.
- 2026 Dec 10: Handmer publishes full writeup at science.caseyhandmer.com/alzheimers/ detailing 17/200 groups, methods, specific cases, and disclaimers. Opens GitHub repo CHandmer/figure-screen.
- 2026 Dec 10–13: Writeup circulates; viral post by @dummerspast39 on Dec 13 reaches ~18k likes / 1M+ views with stronger “caught labs recycling / copy-paste scam” framing.
- 2026 Dec 13–14: Secondary coverage (Sach Suno, AI.info, etc.) notes Ferrer’s agreement to seek retractions/corrections and that most candidate matches were innocent.

## 3. Actors
- Casey Handmer (@CJHandmer): Physicist (Caltech, ex-JPL, Hyperloop, Terraform Industries founder). Incentive: public audit of scientific literature via his “science error discovery engine”; audience growth + open-source method. Tenure: independent since leaving JPL.
- Isidro Ferrer (Univ. Barcelona / IDIBELL / CIBERNED): Neuropathologist, rank ~49 on Handmer’s citation list, corresponding author on multiple flagged papers. Incentive: reputation / grants. Response (per Handmer and secondary reports): agreed with four points; will request two retractions and two corrections; blot came from same donor (2020 paper had wrong sex/age).
- Eliezer Masliah: Former NIA Division of Neuroscience director (2016–2024). Incentive while in post: oversight of large AD portfolio. Now: 32 retractions after NIH misconduct finding on figure reuse. Not a subject of Handmer’s new screen but context.
- @dummerspast39: Viral amplifier. Incentive: engagement. Framing stronger than source.
- Elisabeth Bik and image-forensics community: Prior human baseline. No direct public reply located in last 48h.
- Journals / institutions: Frontiers issued a 2022 correction on one Ferrer paper that left the reused figure untouched (PubMed). MDPI investigating per secondary report. No broad institutional statements yet.

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Automated screen of ~86,000 open-access figure images from ~14,700 papers by top-200 most-cited Alzheimer’s groups found clear cross-paper image reuse in 17 groups. | Handmer Dec 10 post + writeup link; viral Dec 13 post. | science.caseyhandmer.com/alzheimers/ (Dec 10); GitHub METHODS.md. | high | Independent re-run of the open code on the same corpus yields substantially different count. |
| C2 | Cost was under $100 in tokens + a few days on one desktop GPU. | Handmer and viral posts. | Writeup + GitHub README (GPU assumed 16 GB+, ~4 s/paper feature extraction). | high | Token/compute invoices or independent cost reconstruction contradict. |
| C3 | NIH spends roughly $124 per second on Alzheimer’s research (~$3.9 B/yr). | Viral post and Handmer writeup. | alz.org (FY2026 ~$3.9 B after $100 M increase); Statista/NIA professional judgment budgets ~$3.6–3.9 B range. 3.9e9 / (365.25×86400) ≈ 123.6. | high | Official FY2026 final appropriation materially below $3.6 B. |
| C4 | Six groups reused images under different experimental descriptions that bear on claims; three more where it matters less. | Writeup structure. | Full writeup cases (Ferrer confocal fields pixel corr. up to 0.88; Tackenberg/Nitsch dendrite rotated 46° and recolored). | med | Authors or journals produce original files proving the pairs are distinct experiments. |
| C5 | Isidro Ferrer agreed with all four points raised and will ask journals to retract two papers and correct two more. | Secondary reports citing Handmer’s pre-publication contact. | Sach Suno (Dec 14) and daily.dev summaries; Handmer states he wrote authors/journals before publishing. | med | Ferrer or MDPI public denial or different characterization of the reply. |
| C6 | Same Western blot lane described as woman aged 82 in 2020 paper and man aged 68 in 2022 paper (Ferrer group). | Writeup + viral examples. | Writeup text + side-by-side; Ferrer’s reported explanation is same donor + labeling error. | high (on published mismatch) | Primary sources show captions do not mismatch. |
| C7 | Only ~half of the researchers’ PMC papers had figure files; retracted papers lose figures. Recall test with 42 known flagged papers returned nothing useful. | Writeup. | Writeup + GitHub limits section. | high | PMC bulk download logs show near-complete figure coverage. |
| C8 | ~90% of research errors remain undiscovered (extrapolated from Bik 2016 3.8% rate + current retraction counts). | Handmer writeup. | Bik et al. 2016 (PMC4941872); writeup’s own estimate 2,900–4,300 papers with duplicated images. | low | Large-scale independent image screen of Alzheimer’s literature finds rate near the already-retracted fraction. |
| C9 | Masliah (ex-NIA neuroscience head) has 32 retractions after NIH found figure-reuse misconduct in two papers. | Context in viral and secondary posts. | Retraction Watch (Nov 17 2026); NIH statement (Sep 2024); Science 2024 dossier. | high | Retraction Watch count is later revised downward. |
| C10 | Viral framing (“caught top labs recycling images… copy-paste scam… peer review caught none”) overstates the audit’s claims of intent or fraud. | @dummerspast39 post vs Handmer disclaimer. | Handmer “Standard disclaimer” section: not saying why, who, or that conclusions are wrong; most candidates innocent. | high | Handmer later endorses the stronger viral language. |

## 5. X fieldwork
Seed thread structure: Handmer Dec 7 teaser (“come clean… 48 hours”) → Dec 10 writeup link + “not good… purify the literature”. Viral Dec 13 post by @dummerspast39 compresses three concrete examples (rotated/recolored untreated brain as treated, blot sex/age mismatch, mouse graph reused for different drugs) and adds “Even the guy who ran US government Alzheimer’s research was caught with dozens of retracted papers” + NIH $124/sec framing. Engagement: ~18.7k likes, 1M+ views.

Author history: Handmer has posted on scientific incentives, Alzheimer’s spending (“10 Manhattan projects”), and image forensics for years (e.g., Nov 2024 “cabal of… frauds”). Bio: physicist, ex-JPL, Terraform founder. Not a biomedical specialist; positions himself as general-purpose auditor.

Quotes / counters: Limited high-engagement pushback in first 48h. One reply notes Western blots can look similar from the same tech; Handmer replies “they are far more similar than chance.” No major expert (Bik, PubPeer regulars) public dismissal located. Amplifiers treat it as proof the field is rotten; cautious replies note Handmer’s disclaimer.

Expert neighborhood: Image-forensics people (Bik 2016 baseline explicitly cited). Retraction Watch / Charles Piller already active on Masliah. No immediate coordinated counter-thread from Alzheimer’s societies or major journals in the window.

In-post links: science.caseyhandmer.com/alzheimers/, GitHub figure-screen, prior teaser.

## 6. Off-X fieldwork
- Primary writeup: https://science.caseyhandmer.com/alzheimers/ (opened full). Quote relied on: “After burning less than $100 of tokens, I found pretty obvious image recycling in 17 of the top 200 most-cited research groups.” And the full Ferrer confocal example with “pixel correlation up to 0.88”.
- Methods / code: https://github.com/CHandmer/figure-screen (README + METHODS.md). Pipeline uses SIFT/RootSIFT on GPU, all-against-all within author, RANSAC, human eye check on contact sheets. Explicit limits: only OA figures, ~half coverage, most candidates innocent.
- NIH spending: alz.org Feb 2026 (“total annual federal investment… approximately $3.9 billion”); NIA professional judgment budgets and Statista series confirm multi-billion range. $124/sec is arithmetic from ~$3.9 B.
- Masliah: Retraction Watch Nov 17 2026 (“passes 30 retractions… 32 to date”); NIH Sep 2024 statement (“falsification and/or fabrication involving re-use and relabel of figure panels… in two publications”); Science 2024 dossier of 132 papers.
- Secondary: Sach Suno Dec 14 notes Ferrer agreement and that viral posts went further than the audit; AI.info summary stresses “does not establish why… or whether any paper’s conclusions are wrong.”
- Bik baseline: 2016 mBio paper (PMC4941872) 3.8% problematic figures in 20k biomedical papers.

## 7. Contradictions
- Viral claim vs source disclaimer: Viral post presents the work as “caught top Alzheimer’s research labs recycling images” and implies systemic scam that peer review missed; Handmer’s own text repeatedly states he is not claiming intent, fraud, or that conclusions are wrong, and that most of the 1,600+ candidate pairs were innocent (atlases, credited reviews, correction notices).
- Coverage gap: “Top 200 groups” and “86k figures” sound comprehensive, yet writeup and GitHub both state only ~half of PMC papers had figure files, retracted papers lose their figures, and the planted recall test failed for that reason. Clean result ≠ clean lab.
- Extrapolation: ~90% of errors undiscovered rests on applying a 2016 human screen rate from general biomedicine to Alzheimer’s + current low retraction counts. The new screen itself is the first large cross-paper test; its own yield is lower than a naive 3.8% would predict once human filtering is applied.
- Author response vs framing: Ferrer’s reported agreement to seek retractions is treated in viral posts as confirmation of guilt; Handmer presents it as the proper institutional process after he contacted authors before publishing.

## 8. Mechanism
The event is produced by a sudden drop in the cost of cross-paper image matching. Prior human screens (Bik et al.) required thousands of person-hours and still only sampled. Open-access figure files in PMC + commodity GPUs + local feature matching (SIFT-style) make exhaustive within-author comparison cheap enough for an individual. Publish-or-perish incentives plus weak image-level peer review (journals historically check only intra-paper duplication) left a residue of honest assembly errors and occasional misconduct. Alzheimer’s has already had high-profile cases (Lesné, Masliah, etc.), so the prior on finding more is elevated. The viral layer then amplifies the strongest examples while dropping the audit’s own statistical and disclaimer guardrails. The system that “produced” the finding is therefore cheap compute + open data + residual figure hygiene problems, not a sudden collapse in scientific standards.

## 9. Open questions
- Will any of the six “bears on claims” cases receive formal expressions of concern or retractions in the next 30–60 days? (Ferrer’s stated intent is the leading indicator.)
- Can an independent party re-run the open GitHub pipeline on the same OpenAlex top-200 list and recover a comparable set of high-correlation pairs?
- What fraction of the 17 groups’ NIH grants (Handmer’s floor of $225 M is noted but not fully sourced here) sit on the specific papers with reused figures?
- Will journals begin routine cross-paper figure screening of back catalogs, or will they treat this as an isolated external audit?
- Does the same pipeline applied to other high-stakes fields (cancer, climate, psychology) produce similar yields?

## 10. Do not write yet
1. Cost collapse of image forensics: from Bik-scale human effort to sub-$100 GPU screen, and what that does to the expected residual error rate in any image-heavy field.
2. The coverage hole: open-access figure files are incomplete, retracted papers disappear from the bucket, and therefore every “clean” result is conditional.
3. Incentive alignment: why an external physicist with a general audit engine finds these cases faster than the journals and institutions that already had the files, and what changes if they start running the same check themselves.