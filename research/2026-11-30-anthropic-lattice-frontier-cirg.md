# PACK 2026-11-30 anthropic-lattice-frontier-cirg

## 0. Meta
- Seed URL / post id: https://x.com/AndrewCurran_/status/2127127873802911864
- Mode: research
- Status: COMPLETE
- Time window: 2026-11-16 to 2026-11-30 (workshop + 14 days post)
- What was skipped: Full video of any session (none public); direct interview with organizers (invitation-only); Anthropic internal model details

## 1. Question
Did Anthropic present a new theoretical cryptanalysis result (likely lattice-related) at the closed MIT CSAIL Lattice Frontier Workshop on 17 Nov 2026, and what does the subsequent formation of the 21-member Cryptography Incident Review Group and the scrubbing of a panel title imply about the state of AI-assisted cryptanalysis versus deployed systems?

## 2. Timeline
- 2026-07-28: Anthropic publishes "Discovering cryptographic weaknesses with Claude" detailing Mythos Preview attacks on HAWK (lattice isomorphism) and reduced-round AES. Source: anthropic.com/research/discovering-cryptographic-weaknesses
- 2026-09-19: Stephen A. Weis (Anthropic Secure Frameworks) publishes factorization of RSA-896 (896-bit, 270-digit challenge number) using Claude to port CADO-NFS to GPUs and orchestrate ~30 GPU-years on up to 2048 idle GPUs over ~10 days. Explicitly states no meaningful improvement to GNFS runtime and no impact on deployed RSA-2048. Sources: saweis.net/posts/rsa-896.html; multiple independent reports (postquantum.com, datastudios.org)
- 2026-11-15: GitHub repo zkpstandard/latticefrontier created for workshop site. Source: FourWeekMBA analysis of commit history
- 2026-11-16 15:20 UTC: Commit by Giacomo Fenzi replaces "To be announced" with "Understanding the Anthropic results" for Day 2 12:00–12:30 panel. Source: GitHub commit 3c054e8
- 2026-11-16–17: Lattice Frontier Workshop held at MIT Stata Center Room 32G-575, invitation-only, co-organized by MIT CSAIL and ZKProof.org. Organizers: Dan Boneh (Stanford), Alessandro Chiesa & Giacomo Fenzi (EPFL), Jonathan Rouach (ZKProof). Hosts: Yael Kalai, Vinod Vaikuntanathan. Day 1 panel includes NIST Ray Perlner & Yi-Kai Liu on "Public Perception and Responsible (Non)Disclosure". Day 2 includes talks on AI for lattices (Peikert, Jain, Vaikuntanathan). Source: latticefrontier.org
- 2026-11-28/29: cirg.org goes live with 21 members, "Forthcoming statement". Source: cirg.org; multiple news
- 2026-11-29 08:29 UTC approx: Steve Weis shares CIRG link on X; later clarifies independent, not Anthropic group. Source: CellCog timeline summary
- 2026-11-29 14:00 UTC: Vinod Vaikuntanathan thread: speculation about AI labs breaking crypto is mixed ("some blown up, others flat out wrong"); urges using frontier AI for cryptanalysis, public funding, new foundations, Plan B/C. Source: https://x.com/Vinod_MIT/status/2127039884200468856
- 2026-11-29 15:33 UTC: Commit fc671dd by Giacomo Fenzi changes panel title from "Understanding the Anthropic results" to "Discussion". Source: GitHub; FourWeekMBA; MLQ.ai
- 2026-11-29 19:49 UTC: Andrew Curran post (11k+ likes, 2.9M views) synthesizes the above into claim of major Anthropic theoretical cryptanalysis breakthrough. Source: X
- 2026-11-29–30: Coverage in FourWeekMBA, Cointelegraph, The Block, SiliconANGLE, BeInCrypto, TokenPost, etc. Consensus: schedule edit verified; no Anthropic or organizer confirmation of a new break; CIRG statement still forthcoming.

## 3. Actors
- Andrew Curran (@AndrewCurran_): AI commentator, ~127k followers. Incentive: audience/engagement. Unverified technical depth.
- Vinod Vaikuntanathan (MIT CSAIL): Host, lattice cryptography expert, co-founder Duality/RESI. CIRG member. Incentive: academic rigor + industry (Duality). Thread cautions against overblown claims.
- Steve Weis (Anthropic Secure Frameworks): Engineer who published RSA-896 factorization and prior HAWK work. Shared CIRG; clarified independence. PhD MIT under Rivest.
- Giacomo Fenzi (EPFL): Organizer who made both schedule commits. CIRG member.
- Dan Boneh, Chris Peikert, Matthew Green, Yael Kalai, Nadia Heninger, etc.: CIRG members with lattice/ZK expertise. Personal capacity.
- Anthropic: No public statement on the workshop panel or new results as of 30 Nov 2026. Prior published work on HAWK and RSA-896.

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Day 2 12:00 panel was titled "Understanding the Anthropic results" then changed to "Discussion" on 29 Nov | Curran post + screenshots; Heilman GitHub link | GitHub commit fc671dd (15:33 UTC 29 Nov) and prior 3c054e8 (16 Nov); FourWeekMBA, MLQ.ai independent reads | high | Organizers claim edit was unrelated error |
| C2 | Workshop was invitation-only at MIT CSAIL Stata Center 16-17 Nov 2026 with NIST participation on disclosure panel | Curran; multiple posts | latticefrontier.org program; FourWeekMBA; no CSAIL public listing found | high | Official denial of event |
| C3 | 14 of academic organizers/hosts/speakers are founding CIRG members (21 total) | Curran | cirg.org roster vs latticefrontier.org names; FourWeekMBA count of 14/17 named | high | Roster mismatch on recount |
| C4 | CIRG formed ~28 Nov with only "Forthcoming statement" | Weis share; Curran | cirg.org live; The Block, SiliconANGLE, BeInCrypto | high | Statement published denying context |
| C5 | Anthropic presented major new theoretical cryptanalysis advance (lattice or related) at the workshop | Curran synthesis; some replies | No Anthropic statement; no paper; organizers silent; Vaikuntanathan cautions overblown claims | low | Official Anthropic/CIRG confirmation or paper |
| C6 | Result shifts SOTA without practical attack on deployed systems | Curran inference | Consistent with prior Anthropic HAWK (non-production) and RSA-896 (no 2048 impact) statements | medium | Demonstration of practical break |
| C7 | Steve Weis used Claude to factor RSA-896 in Sep 2026 | Curran reference | saweis.net post; independent multiplications confirm factors; postquantum.com etc. | high | Weis retracts |
| C8 | Vinod Vaikuntanathan wrote that future of crypto cannot depend solely on existing assumptions surviving AI | Curran quote | Full thread on X; Cointelegraph, TokenPost quotes | high | N/A |
| C9 | All workshop academic names are CIRG members | Curran "14 of 14" | Matches for academics; NIST staff not included (as expected) | high | - |
| C10 | Elon Musk "heard" RSA-2048 break rumor | Secondary posts | CellCog timeline; Musk reply exists but is hearsay | low | Primary source denial |

## 5. X fieldwork
Seed thread by @AndrewCurran_ (29 Nov 19:49 UTC) includes receipts: workshop URL, CIRG screenshot, Vaikuntanathan thread quote. High engagement (11k likes, 850 quotes, 2.9M views). Replies include skepticism and amplification. @Ethan_Heilman linked the exact GitHub commit with "Hmmm". Author history: AI-focused commentator, not primary cryptographer. Semantic/keyword searches surface Vaikuntanathan cautionary thread, Weis CIRG share, and secondary rumor amplification (including Musk hearsay). Expert neighborhood: lattice cryptographers (Vaikuntanathan, Peikert, Boneh) dominate CIRG; no strong counter-thread from them denying the panel title. Best pushback is Vaikuntanathan's "flat out wrong" on some speculation. No video of the session public.

## 6. Off-X fieldwork
- latticefrontier.org: Full program confirms dates, location, NIST panel, Day 2 12:00 now "Discussion", talks on AI+lattices (Peikert "Probing Lattices with AI Models", Jain "AI for Code-Based Cryptanalysis", Vaikuntanathan "Cryptography via Publicly Available Models").
- cirg.org: 21 members listed, mission statement on reviewing advances and advising disclosure/resilience, "Forthcoming statement".
- GitHub zkpstandard/latticefrontier commits: Direct evidence of title change by organizer Fenzi.
- anthropic.com/research/discovering-cryptographic-weaknesses: Official July 2026 post on HAWK attack (reduces effective keysize ~2x via automorphism, still exponential, non-production) and reduced AES; CryptanalysisBench with ETH/Tel Aviv.
- saweis.net: Weis bio confirms Anthropic role, PhD under Rivest, RSA-896 post details (Claude ported CADO-NFS, no GNFS improvement, RSA-1024 potentially vulnerable to large fleets but not 2048).
- FourWeekMBA (30 Nov): Independent verification of commits, 14/17 overlap, 4h16m from edit to Curran post. Quotes relied on: panel title history, no confirmation of content.
- News (The Block, SiliconANGLE, Cointelegraph, BeInCrypto): Consistent reporting that CIRG exists, Vaikuntanathan cautions, no confirmed break of deployed systems. Quoted lines: Vaikuntanathan "some are blown up, others flat out wrong"; CIRG mission.

No paper or official Anthropic confirmation of a new "results" specific to the 17 Nov panel.

## 7. Contradictions
- Curran presents the panel title + CIRG overlap + Vaikuntanathan thread as implying a major new Anthropic advance. Vaikuntanathan (host + CIRG) explicitly labels some AI-lab-break speculation "flat out wrong" and frames the response as proactive research rather than reaction to a specific break. Tension between viral synthesis and the cryptographer's caution.
- Schedule edit is factual and recent (12 days post-workshop), yet organizers/Anthropic remain silent. Silence can mean responsible non-disclosure of something real, or simple cleanup of a placeholder that overstated. Both interpretations fit the data; neither is confirmed.
- Prior Anthropic results (HAWK, RSA-896) are real and AI-assisted but explicitly non-impactful on production/deployed systems. Curran's "major breakthrough" language is stronger than those published statements. Gap between documented capability growth and claimed new shift.
- CIRG formed by the same community that organized the workshop, with "forthcoming statement," while Vaikuntanathan emphasizes public funding and broad testing rather than secret lab results. Possible coordination for future readiness vs response to a specific incident.

## 8. Mechanism
The event is produced by the intersection of frontier-lab AI cryptanalysis capability (already shown on HAWK and RSA factoring orchestration) and the closed academic workshop culture around lattice/post-quantum standards. Invitation-only format + NIST presence on disclosure panels creates natural information asymmetry. When a schedule title referencing "Anthropic results" is later scrubbed, and the same academics immediately stand up a disclosure-advice group, the system produces rumor because primary sources (paper, lab statement, organizer quote) are absent while secondary signals (GitHub history, roster overlap) are public and verifiable. The mechanism is classic responsible-disclosure friction amplified by X velocity: academics prioritize controlled communication; commentators fill the vacuum with synthesis. AI capability growth makes the hardness evidence ("no one has broken it") weaker over time, prompting both proactive groups (CIRG) and speculative posts.

## 9. Open questions
- What exactly was presented in the 12:00–12:30 slot on 17 Nov? (Needs organizer or Anthropic statement, or CIRG forthcoming statement.)
- Is there a new unpublished lattice or related result beyond the July HAWK and September RSA-896 work?
- Timing of CIRG formation relative to any specific result (before, during, or after the workshop).
- Whether OpenAI or others have parallel findings (Curran speculation, unconfirmed).
- Content of the CIRG statement when published.

## 10. Do not write yet
1. Schedule archaeology as primary evidence: treat GitHub diffs as the hard artifact and map what "results" could refer to from Anthropic's public record only.
2. Community coordination: CIRG as institutional response to AI-cryptanalysis capability growth rather than proof of a specific break.
3. Capability vs impact gap: document the real AI-assisted records (HAWK keysize reduction, RSA-896 orchestration) while holding the line that no deployed system has been shown broken.
