# PACK 2026-12-09 anthropic-claude-cryptanalysis-ban

## 0. Meta
- Seed URL / post id: https://x.com/Sam_McCandlish/status/2130348692603597277
- Mode: research
- Status: COMPLETE
- Time window: 2026-12-02 to 2026-12-09 (NSA advisory through policy update and reactions)
- What was skipped: Full text of NSA advisory PDF (summarized from press release + secondary coverage); exact mathematical details of the privately disclosed weaknesses (intentionally unpublished by Anthropic/OpenAI); independent verification of the 0.006% figure (company estimate only); OpenAI's parallel safeguard implementation details.

## 1. Question
Why did Anthropic ban Claude from developing new cryptanalytic attacks on widely used cryptography (including the underlying math) on 8 Dec 2026, applying even to Cyber Verification Program users, and what does this reveal about the tension between AI math capabilities, defensive research, and government pressure?

## 2. Timeline
- 2026-07-28: Anthropic publishes "Discovering cryptographic weaknesses with Claude" detailing Mythos Preview attacks on HAWK (keysize halved) and reduced-round AES (200-800× speedup). Source: https://www.anthropic.com/research/discovering-cryptographic-weaknesses
- 2026-12-02: NSA press release advises immediate acceleration of transition to post-quantum cryptography for National Security Systems, citing "Frontier SI companies" that "responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use." Source: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- 2026-12-02: Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle supporting PQC transition. Source: https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
- 2026-12-04: Shafi Goldwasser (Turing Award) op-ed in Fortune: "Slowing legitimate research will not prevent adversaries from making similar discoveries." Source: https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/
- 2026-12-05: Anthropic and OpenAI joint statement: unreleased models independently found long-standing mathematical weaknesses in some internet cryptography (not NIST PQC standards, not immediate public threat). They restricted access to findings, tightened model security, and are increasing commercial/internal safeguards against developing new attacks. Migration of their own systems accelerated to H1 2027. Source: https://www.anthropic.com/news/joint-statement-cryptography and https://openai.com/index/joint-statement-recent-advances-cryptography/
- 2026-12-08: Anthropic updates Usage Policy with new "Do Not Develop Cryptographic Attacks" section and expands real-time cyber safeguards on Opus 5.5, Fable 5.2, Mythos 5.2. Expected impact <0.006% of Opus sessions. Applies to all customers including Cyber Verification Program. Source: https://claude.com/changelog/cyber-safeguards-cryptanalysis and https://www.anthropic.com/legal/aup
- 2026-12-08 ~17:08 GMT: Sam McCandlish (Responsible Scaling Officer / Co-Founder) posts announcement on X. Source: https://x.com/Sam_McCandlish/status/2130348692603597277

## 3. Actors
- Sam McCandlish: Responsible Scaling Officer / Co-Founder, Anthropic. Announced the policy. Incentive: Responsible Scaling Policy compliance, defending model misuse risks while maintaining defender advantage. Tenure: co-founder (unverified exact join date in this pack).
- Anthropic: Model provider. Incentive: avoid facilitating catastrophic cyber risk, align with USG signals, protect commercial position of frontier models.
- OpenAI: Parallel lab. Made same private discoveries, joined joint statement, increasing own safeguards. Incentive: similar risk management.
- NSA / US government: Issued urgency advisory citing AI discoveries; consulted on disclosure. Incentive: protect National Security Systems, accelerate PQC without public panic.
- Shafi Goldwasser: Turing Award cryptographer (MIT/Berkeley). Publicly argued against slowing legitimate research. Incentive: scientific integrity of cryptography field.
- Cyber Verification Program participants: Vetted security professionals who previously received adjusted safeguards for dual-use cyber work; now explicitly included in the cryptanalysis ban.
- Critics on X (Tim Sweeney, Lance Fortnow, cryptographers): Highlight overbreadth into legitimate math/number theory/complexity research. Incentive: academic freedom, practical research utility.

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | On 8 Dec 2026 Anthropic updated Usage Policy to prohibit developing novel/improved methods to break widely used cryptography or solve the math problems its security relies on. | Sam McCandlish post | Official changelog + full AUP text ("Do Not Develop Cryptographic Attacks") | high | AUP page altered without changelog |
| C2 | Expanded real-time safeguards live on Claude Opus 5.5, Fable 5.2, and Mythos 5.2. | Same post | Changelog explicitly lists the three models | high | Anthropic status page or model cards contradict |
| C3 | Safeguards expected to affect less than 0.006% of sessions on Opus. | Multiple quoting posts | Changelog statement | medium | Independent measurement of block rate published |
| C4 | Policy and safeguards apply to all customers, including Cyber Verification Program participants (no exemption). | Multiple posts | Changelog: "safeguards apply to all customers, including those in the Cyber Verification Program" | high | CVP FAQ or support article grants exception |
| C5 | Not intended to restrict adding encryption to apps, developing non-cryptographic quantum algorithms, or finding bugs in cryptography code. | McCandlish post | Changelog and AUP exception clause | high | User reports of systematic blocks on pure defensive tasks confirmed by Anthropic |
| C6 | May block some non-violative work including design of new cryptography and math research overlapping it (number theory, computational complexity). | Lance Fortnow post quoting changelog | Changelog text | high | False-positive rate data shows negligible overlap |
| C7 | Triggered by recent independent discoveries of long-standing mathematical weaknesses by Anthropic and OpenAI unreleased models (reported to USG). | Context in replies and news | Joint statement 5 Dec + NSA 2 Dec press release referencing "Frontier SI companies" | high | Companies retract the joint statement |
| C8 | Weaknesses are in underlying mathematics, always existed, do not affect NIST PQC standards, not immediate public threat. | News quotes | Joint statement text | high | Independent cryptographer demonstration of practical break |
| C9 | Both companies increasing commercial/internal safeguards and accelerating own systems migration to PQC to H1 2027. | — | Joint statement | high | Delayed migration timeline published |
| C10 | Anthropic previously published (Jul 2026) concrete AI-assisted cryptanalysis results on HAWK and reduced-round AES that did not affect production systems. | — | Research blog post with technical details and cost estimates (~$100k, 60h) | high | Paper retraction |
| C11 | NSA advisory of 2 Dec cited AI discoveries as one reason for immediate PQC acceleration for NSS, alongside quantum concerns. | — | NSA press release | high | NSA clarifies no AI component |
| C12 | Goldwasser argued slowing legitimate research will not stop adversaries from independent discovery. | — | Fortune op-ed cited in joint statement | high | Goldwasser retracts |

## 5. X fieldwork
Seed post by Sam McCandlish (2130348692603597277, ~1.7k likes, 244 reposts, 473 quotes, 953 replies, 816k+ views at fetch). Thread structure is announcement + expected false positives + defense of defender edge.

Author history: Responsible Scaling Officer / Co-Founder. Prior posts on safety and scaling not exhaustively fetched in this pass; bio consistent with role.

Best counter-thread / reactions:
- Tim Sweeney: "Thank you for protecting composite numbers from being inappropriately factored by mathematicians." (high engagement)
- Lance Fortnow (complexity theorist): Quoted the number theory / complexity overlap sentence and noted "Never thought my research could be so dangerous."
- Multiple posts framing it as "banning math" or creating an intellectual underclass.
- Cryptographer @alinush rewrote the announcement sarcastically as locking out researchers to favor gatekeepers/NSA.
- International Cyber Digest and others emphasized the no-exemption for CVP.

Expert neighborhood: Cryptographers and complexity researchers (Fortnow, implied others) focused on overbreadth. Defenders of the policy less visible in high-engagement replies. Quotes largely amplify the "math ban" framing rather than engage the joint statement's "not immediate threat" claim.

In-post links: Changelog URL and (implicit) usage policy. No paper links in the seed post itself.

## 6. Off-X fieldwork
- Official changelog (opened): Exact scope, models, <0.006% estimate, CVP inclusion, false-positive acknowledgment, allowed defensive work. Quote: "Starting today, our Usage Policy will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on."
- Full AUP (opened): New section "Do Not Develop Cryptographic Attacks" with precise bullets and exception for learning/teaching published work, implementing crypto, designing new schemes, unrelated math. Quote matches changelog.
- Joint Anthropic/OpenAI statement (opened on both sites): Independent discoveries of mathematical weaknesses, not PQC, not immediate threat, reported to USG, methods unpublished, safeguards increasing, own migration to H1 2027. Explicitly cites Goldwasser.
- NSA press release (opened): "Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use." Immediate acceleration for NSS.
- Prior Anthropic research blog (opened): Concrete prior results on HAWK and AES-reduced, cost/time figures, responsible disclosure process, CryptanalysisBench partnership. Demonstrates capability trajectory that motivated the later private findings and public policy.
- Secondary coverage (TechCrunch, Verge, Reuters, Computerworld, Ars): Consistent reporting of policy text, CVP inclusion, and linkage to the 5 Dec joint statement and 2 Dec NSA advisory. No independent confirmation of the private mathematical details.

Numbers (0.006%, model names, dates) have two independent sources (changelog + news outlets quoting it, or dual official pages).

## 7. Contradictions
- Policy claims "not intended to restrict defensive work" (auditing, bug-finding, adding encryption) while simultaneously acknowledging it "may block some non-violative work" including number theory and complexity, and applies with no exemption even to previously privileged CVP users. Tension between stated intent and predicted false-positive surface.
- Joint statement and Goldwasser argue that slowing legitimate research will not stop adversaries, yet the commercial policy restricts exactly the class of novel cryptanalytic method development that both labs just performed internally. Labs can still do it privately; external researchers cannot use the public models.
- Earlier public research (Jul 2026) celebrated AI-assisted cryptanalysis on non-production targets as strengthening standards; Dec policy treats further advancement of methods against widely used systems as prohibited. Distinction between "candidate/reduced-round" and "widely used / deployed" is real but fuzzy in practice for researchers.
- NSA/USG emphasized "no immediate and widespread threat" (via joint ONCD/NSA/CISA language reported in coverage) while simultaneously issuing "immediate" acceleration advisory citing the discoveries. Urgency vs. reassurance tension.
- No public method or algorithm names for the private discoveries; companies and NSA maintain secrecy while asking the broader ecosystem to accelerate PQC. Information asymmetry between labs+government and independent researchers.

## 8. Mechanism
Frontier model math/cryptanalysis capability crossed a threshold where unreleased models independently rediscovered or improved attacks on long-standing mathematical assumptions underlying deployed public-key cryptography (distinct from quantum threat and from NIST PQC). Labs reported to USG under responsible disclosure norms. USG (NSA) used the existence of the discoveries (without details) to accelerate PQC timelines for National Security Systems. Labs responded by (1) keeping methods private, (2) accelerating their own PQC migration, and (3) raising commercial-model safeguards and usage-policy prohibitions so that external users cannot use the same models to develop further novel attacks. The Cyber Verification Program, designed for dual-use defensive cyber work, received no carve-out for this specific class of research. Real-time classifiers enforce the boundary, with acknowledged overbreadth into adjacent pure math. The system is capability-driven risk containment + government coordination + asymmetric access (labs retain internal capability).

## 9. Open questions
- Exact mathematical nature of the privately disclosed weaknesses (which schemes, reduction factors, practicality estimates)?
- Independent measurement of the actual block rate and false-positive distribution on Opus/Fable/Mythos after 8 Dec?
- How OpenAI is implementing its parallel "increasing safeguards" on commercial models (classifier, policy, or both)?
- Whether any CVP or academic users have successfully obtained temporary exceptions or whether the "no exemption" is absolute in practice?
- Status of Anthropic's earlier public CryptanalysisBench and whether similar external evaluation of cryptanalytic capability remains possible under the new policy?
- Next primary source: NSA advisory PDF full text + any subsequent CISA/ONCD clarifications, and Anthropic's response to false-positive reports after the first week.

## 10. Do not write yet
1. Capability threshold + information asymmetry: Labs proved the models can find the weaknesses, then locked the same capability for everyone else while keeping internal access.
2. False-positive surface as the real policy: The interesting object is not the prohibition on "breaking encryption" but the unavoidable bleed into number theory and complexity research once classifiers are tuned to catch novel cryptanalysis.
3. Defender edge claim vs. research slowdown: McCandlish's "give defenders a long-term edge" coexists with Goldwasser's "slowing legitimate research won't stop adversaries" and the CVP non-exemption.
