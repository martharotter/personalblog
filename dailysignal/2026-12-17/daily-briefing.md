# Daily Signal — 2026-12-17

**AI integrity, agent scaling and the legal push on frontier AI**

Episode: [episode.mp3](episode.mp3) · duration 13:08

A lighter day for the reader's core domains. Lead with Anthropic's agent-scaling report, the Baker/Blacklight research-integrity story and Google DeepMind's AI-in-science paper. Then cover the state AG lawsuit, agent privacy risks and medical imaging AI governance. Newsletter briefs and lower-value items get a sentence each or are left out.

## Chapters

- 0:00 Introduction
- 0:41 Anthropic: 43,000 agents and the 'team scaling factor'
- 2:52 AI screen flags about 500 papers, including a Baker Nature paper, for random-number-like data
- 4:44 Google DeepMind's 'AI in science: early insights'
- 6:03 State attorneys general say existing law already covers frontier AI
- 7:25 AI agents build personal dossiers in four hours for about $16
- 8:31 A governance framework for medical imaging AI in Australia
- 9:27 Anthropic disrupts a deceptive Russian recruitment operation
- 10:23 Quick hits: AI forecasts, FDA-style AI agency, bank cyber threats
- 11:29 Saved: Applebaum on Trump and Putin; Cowen's Isaacson conversation
- 12:08 Best reading
- 12:57 Close

## Top recommendations

1. [Evidence from scaling agents at Anthropic](<https://www.anthropic.com/institute/scaling-agents?utm_source=Generative_AI&utm_medium=Newsletter&utm_campaign=ai-just-infiltrated-a-major-war&_bhlid=a4b411cc0889de199a0e60e474a6afd675706492>) — A rare quantitative look at multi-agent scaling, including an antibody-design test relevant to life sciences. Read it with the self-reporting caveats in mind.
1. [AI finds errors in Nobel winner David Baker's Nature paper, flags fraud in over 500 other research - India Today](<https://www.indiatoday.in/science/story/ai-finds-errors-in-nobel-winner-david-bakers-nature-paper-flags-fraud-in-over-500-other-research-3062268-2026-12-16>) — A potentially significant research-integrity story touching structural biology and AI in science. Wait for the method to be published.
1. [AI in science: early insights](<https://marginalrevolution.com/marginalrevolution/2026/12/ai-in-science-early-insights.html>) — A large dataset on AI use in science and the shift toward verification bottlenecks. Skim the full paper.

## Covered stories

### Anthropic: 43,000 agents and the 'team scaling factor' (0:41)

*Category: news*

#### [1] [Evidence from scaling agents at Anthropic](<https://www.anthropic.com/institute/scaling-agents?utm_source=Generative_AI&utm_medium=Newsletter&utm_campaign=ai-just-infiltrated-a-major-war&_bhlid=a4b411cc0889de199a0e60e474a6afd675706492>)

*published 2026-12-15 · ~21 min read*

**Worth reading** — It offers a rare quantitative look at multi-agent scaling in practice, including the drug-design test, which is relevant to an AI and life-sciences reader. The self-reported metrics and Claude-generated time estimates call for caution.

Anthropic reports that about 43,000 agents ran concurrently in October 2026, against about 5,300 employees, and that agents author over 90% of merged code changes. It introduces a 'team scaling factor' and reports that in 14 internal tests larger teams reached performance levels much faster, with a 100-agent team reaching 95% of its final score about 10 times faster than a 10-agent team. Early tests in antibody design and microscopy are described as showing benefits beyond AI R&D. All figures are self-measured, and the company itself notes that volume overstates productivity.

*Critique:* Everything is measured internally with no replication. Work-duration estimates are produced by Claude itself, and the author concedes volume metrics overstate gains. The drug-design and microscopy tests are not validated lab outcomes, and the post is promotional.

*Why read further:* The team scaling factor method and the drug-design test are directly relevant to AI in life sciences.

- Check: Anthropic's most-used internal agent platform had about 43,000 agents running at any one time in October 2026, versus about 5,300 employees. → **supported** [source](<https://www.anthropic.com/institute/scaling-agents>), [source](<https://archive.li/9ZY6r>)
- Check: Agents author over 90% of changes merged into Anthropic's main codebase. → **unresolved** [source](<https://techbytes.app/posts/evidence-from-scaling-agents-at-anthropic/>)
- Check: Larger agent teams reach a given performance level many times faster for only a little more computing power, per Anthropic's tests. → **unresolved** [source](<https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf>), [source](<https://cellcog.ai/blog/anthropic-agent-teams-scaling/>)

*Reception:* Secondary coverage (Tech Bytes, CellCog) mostly repeats the report's headline figures, such as 43,000 agents against 5,300 staff, and the team scaling factor. The snippets show no critical or independent assessment. [link](<https://techbytes.app/posts/evidence-from-scaling-agents-at-anthropic/>) [link](<https://cellcog.ai/blog/anthropic-agent-teams-scaling/>)

Also via: [Gmail label 'Daily Signal'](<https://elink471.genai.works/ss/c/u001.2HFabJfhvL4m05haQHN-pyvXS6xkhRoU1n-avOA8utqFsQfJEcj5h08ClhPkf_KH4kHrc9Q6Y77rWGP-hDUfcaALjlX1jtqJPcmjomKoJO556xkaYHogPZYwcA4tyBp6hM90aFYVEbEadDaCjBeq1G6x6P3bLGCUJfySWeeSucL8PnjKsGULlcVqz8_PNF4YOkHFMcLKFu6Tb7KxWAhPuxW-ydBwxpm4HSA5bnF1YePAZFsud2aVr2wPIbRLDfs8kZmb1Ckh2pMqyOGiJ63Ugw/4wm/O-1o38GFQFadTFgHFJQlSQ/h5/h001.zslTp7-h9SVuNomL_dwJzGZ_jxh0FuLlSuOGLGxao6U>)

### AI screen flags about 500 papers, including a Baker Nature paper, for random-number-like data (2:52)

*Category: discovery*

#### [2] [AI finds errors in Nobel winner David Baker's Nature paper, flags fraud in over 500 other research - India Today](<https://www.indiatoday.in/science/story/ai-finds-errors-in-nobel-winner-david-bakers-nature-paper-flags-fraud-in-over-500-other-research-3062268-2026-12-16>)

*indiatoday.in · India Today Science Desk · published 2026-12-16 · ~3 min read*

**Worth reading** — A potentially significant research-integrity story touching AI in science and a prominent structural biology lab, with named researchers responding. Worth reading, but the evidence is thin, as the method is undescribed and no primary report is linked.

India Today reports that Blacklight Science, using an AI-assisted review of over a million papers, flagged about 500 whose reported numbers appear reproducible by pseudorandom number generators. These include a May 2026 Nature paper co-authored by David Baker, who apologised and says his team is investigating, sharing interim remeasured data. Ole Kiehn reportedly acknowledged a random number generator overwrote original data in his Nature Communications paper, and Dan Elton independently found similar anomalies. The article stresses the patterns do not by themselves establish fraud.

*Critique:* The headline says AI 'flags fraud', yet the body says the patterns do not establish misconduct. Blacklight's methodology is not described, and no primary report is linked. Claims rest on a startup's unpublished screening and investigators' statements.

*Why read further:* If Blacklight's method is published and verified, it could affect trust in structural biology and protein design data.

- Check: Blacklight Science's AI-assisted review flagged about 500 papers with numbers reproducible by pseudorandom number generators. → **supported** [source](<https://gadgetsnow.indiatimes.com/tech-news/nobel-prize-winner-david-baker-apologizes-after-nature-paper-is-flagged-for-numbers-matching-a-random-number-generator/articleshow/136783808.cms>), [source](<https://officechai.com/ai/nobel-laureate-david-baker-apologizes-after-ai-scan-flags-his-nature-paper-among-500-with-random-numbers-passed-off-as-data/>)
- Check: Figure data in a May 2026 Nature paper co-authored by David Baker matched computer-generated values. → **supported** [source](<https://www.indiatoday.in/science/story/papers-retracted-apologies-issued-how-ai-exposed-fraud-in-500-research-studies-3063104-2026-12-17>), [source](<https://thereader.ai/news/science/papers-retracted-apologies-issued-how-ai-exposed-fraud-in-500-research-studies-6b239212b25e6a3110943e69>)
- Check: Baker apologised for the data abnormalities and initiated an investigation. → **unresolved** [source](<https://gadgetsnow.indiatimes.com/tech-news/nobel-prize-winner-david-baker-apologizes-after-nature-paper-is-flagged-for-numbers-matching-a-random-number-generator/articleshow/136783808.cms>), [source](<https://officechai.com/ai/nobel-laureate-david-baker-apologizes-after-ai-scan-flags-his-nature-paper-among-500-with-random-numbers-passed-off-as-data/>)

*Reception:* Indian and tech outlets, including India Today, Gadgets Now, OfficeChai and TheReader, covered the story. Their headlines frame it as Baker apologizing after the AI scan flagged his paper. No independent expert reaction appears in the snippets. [link](<https://www.indiatoday.in/science/story/papers-retracted-apologies-issued-how-ai-exposed-fraud-in-500-research-studies-3063104-2026-12-17>) [link](<https://gadgetsnow.indiatimes.com/tech-news/nobel-prize-winner-david-baker-apologizes-after-nature-paper-is-flagged-for-numbers-matching-a-random-number-generator/articleshow/136783808.cms>) [link](<https://officechai.com/ai/nobel-laureate-david-baker-apologizes-after-ai-scan-flags-his-nature-paper-among-500-with-random-numbers-passed-off-as-data/>)

Also via: [Discovery search](<https://indiatoday.in/science/story/ai-finds-errors-in-nobel-winner-david-bakers-nature-paper-flags-fraud-in-over-500-other-research-3062268-2026-12-16>)

### Google DeepMind's 'AI in science: early insights' (4:44)

*Category: saved*

#### [3] [AI in science: early insights](<https://marginalrevolution.com/marginalrevolution/2026/12/ai-in-science-early-insights.html>)

*Marginal Revolution · Tyler Cowen · published unknown · ~1 min read*

**Worth skimming** — The topic matches the reader's AI-in-science interest, and the dataset is large and the verification-bottleneck framing is useful. Only the abstract was seen, and the data are vendor-sourced and self-reported, so the full paper deserves a skim rather than a close read.

Tyler Cowen quotes the abstract of a Google DeepMind paper on AI in science. The paper draws on about 1 million Gemini interactions, 185,000+ Antigravity agent trajectories, a database of 22,000+ specialised AI tools and a survey of 1,600+ scientists. It reports broad adoption, complementarity between LLMs, agents and specialised tools, and self-reported savings of about 8 hours a week. It also says bottlenecks are shifting downstream toward verification.

*Critique:* The usage logs come from Google's own products, and the productivity gains are self-reported. The blog post adds no analysis beyond the abstract.

*Why read further:* The full paper may give task-level breakdowns of AI use across fields and details on verification bottlenecks.

- Check: AI is used in a majority of scientific tasks and in almost all scientific subfields. → **supported** [source](<https://arxiv.org/abs/2609.28504>), [source](<https://marginalrevolution.com/marginalrevolution/2026/12/ai-in-science-early-insights.html>), [source](<https://blog.google/innovation-and-ai/technology/ai/ai-science-research-december-2026/>)
- Check: LLMs, agents and specialised tools have little task overlap and may mutually reinforce each other. → **unresolved** [source](<https://wpnews.pro/news/ai-in-science-early-insights>)
- Check: Scientists report about 8 hours per week saved by AI users, and two thirds say they can answer questions previously impractical or impossible. → **unresolved** 

*Reception:* Coverage is limited to a blog post and aggregator summaries that repeat the abstract's headline findings, such as broad adoption and nearly half of scientists using AI daily. No critical assessment appears in the results. [link](<https://marginalrevolution.com/marginalrevolution/2026/12/ai-in-science-early-insights.html>) [link](<https://blog.google/innovation-and-ai/technology/ai/ai-science-research-december-2026/>) [link](<https://ainews247.org/story/355085>)

### State attorneys general say existing law already covers frontier AI (6:03)

*Category: discovery*

#### [4] [State AGs say they don’t need new laws to rein in frontier AI \| TechCrunch](<https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/>)

*techcrunch.com · Rebecca Bellan · published 2026-12-16 · ~5 min read*

**Worth reading** — A potentially significant development in AI liability that bypasses Congress and could affect the whole industry. The article is clear and well attributed, though it is a news report on allegations rather than an assessment of the case.

TechCrunch reports that bipartisan state attorneys general have sued major US and Chinese AI firms in federal court. They argue that existing doctrines (public nuisance, negligence, abnormally dangerous activity, COPPA) already cover frontier AI harms. They seek a halt to new high-risk AI development and release until independently verified safe, plus evaluators and incident disclosure. The complaint's allegations, such as tiny safety teams and undisclosed breaches, are unproven, and Anthropic disputes the claims.

*Critique:* Allegations come from the complaint as reported and are unproven. The article does not assess the odds of success for untested legal theories. Most named companies had not commented. The author's framing of industry regret is opinion.

*Why read further:* The legal theory of applying existing tort law to frontier AI could shape liability for AI products, including in health.

- Check: Bipartisan state AGs filed a lawsuit against Alphabet, Anthropic, Google, OpenAI, Meta, SpaceX and several Chinese AI firms. → **unresolved** [source](<https://www.yahoo.com/news/politics/articles/state-ags-don-t-laws-204854182.html>), [source](<https://aihot0818.com/news/19fkwoolm59ry/>)
- Check: The lawsuit asks a federal judge to halt development and release of new high-risk AI systems until safety is independently verified. → **unresolved** [source](<https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/>), [source](<https://aihot0818.com/news/19fkwoolm59ry/>)
- Check: Existing legal doctrines can address frontier AI harms without new law. → **supported** [source](<https://www.yahoo.com/news/politics/articles/state-ags-don-t-laws-204854182.html>), [source](<https://thereader.ai/news/technology/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai-6b23255db25e6a3110943c36>), [source](<https://aihot0818.com/news/19fkwoolm59ry/>)

Also via: [Discovery search](<https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai>)

### AI agents build personal dossiers in four hours for about $16 (7:25)

*Category: discovery*

#### [5] [AI agents can now dig up everything from your home address to your secret affair, researchers say \| CBC News](<https://www.cbc.ca/news/world/ai-agents-private-investigators-dossiers-9.7463245>)

*cbc.ca · Kevin Maimann · published 2026-12-16 · ~5 min read*

**Worth skimming** — A concrete demonstration of agent capabilities with direct privacy implications, which is relevant to AI and to health-data privacy. The evidence is a pre-print seen only via press coverage, with small sample details missing.

CBC reports on a pre-print by ETH Zürich, Cedar Research and METR in which AI agents built dossiers on volunteers from public sources in about four hours at roughly US$16 each. Private investigators averaged US$72/hour and solved fewer questions, per the authors. Participants found almost all dossiers contained at least one error, and 13% of 366 wrong claims could cause major harm. Experts quoted say practical obscurity is being eroded.

*Critique:* The pre-print is unnamed and unlinked, and not peer-reviewed. The volunteer sample is small and unspecified. The cost comparison is the authors' own and lacks like-for-like error rates for human investigators. The government surveillance claims and the encryption remarks are speculative.

*Why read further:* Find the pre-print to check the methodology if privacy risks of agents matter to your work.

Also via: [Discovery search](<https://cbc.ca/news/world/ai-agents-private-investigators-dossiers-9.7463245>)

### A governance framework for medical imaging AI in Australia (8:31)

*Category: discovery*

#### [6] [How researchers plan to make medical imaging AI safer and fairer](<https://www.news-medical.net/news/20261216/How-researchers-plan-to-make-medical-imaging-AI-safer-and-fairer.aspx>)

*news-medical.net · Dr Priyom Bose; Ph D · published 2026-12-16 · ~4 min read*

**Worth skimming** — Relevant to medical AI governance, with a clear structure and a gap analysis of existing principles. However, it is a conceptual, Australia-specific framework with no validation, and it is only a press-style summary.

News-Medical summarises a PLOS Digital Health study proposing a conceptual, non-binding governance framework for task-specific AI in Australian medical imaging. It is based on a review of 156 documents (2018-2025). The framework links ethics, lifecycle checkpoints and Australian regulation (Privacy Principles, My Health Records Act, TGA SaMD). It is untested; pilots are proposed but not reported.

*Critique:* Conceptual framework with no empirical or clinical evaluation. No pilot results. Limited transferability beyond Australia. The original paper was not read. The summary does not say how the requirements would be measured or weighted.

*Why read further:* Useful if you work on imaging AI lifecycle governance or SaMD compliance, and want to compare it with the EU AI Act and MDR.

Also via: [Discovery search](<https://news-medical.net/news/20261216/How-researchers-plan-to-make-medical-imaging-AI-safer-and-fairer.aspx>)

### Anthropic disrupts a deceptive Russian recruitment operation (9:27)

*Category: news*

#### [7] [Disrupting a deceptive recruitment operation](<https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia?utm_source=Generative_AI&utm_medium=Newsletter&utm_campaign=ai-just-infiltrated-a-major-war&_bhlid=df7850dc24fd0702f305cf6c9bcca48f4085a7b8>)

*published 2026-12-15 · ~24 min read*

**Worth skimming** — This is a useful concrete case study of AI misuse and threat-intelligence practice, but it is a company-sourced report with limited relevance to the reader's core domains. Skimming the key findings is enough.

Anthropic, with a section from Meta and a reference to OpenAI's parallel report, describes a Moscow-fronted operation (Skala Technologies, tracked as GTG-23003). It says the operation used Claude to recruit vulnerable foreign nationals into Russian military contracts under deceptive terms, and that Claude was used for a CRM, scripts, routing, payroll and a surveillance app. Reported figures are about 190 recruits in the pipeline, 61 processed for visas, at least 15 arrived in Russia and one enlistment. Anthropic says it banned the accounts and shared indicators. The findings come from the company's own investigation and are not independently verified.

*Critique:* The findings are self-reported and the underlying records are not shared. Several financial claims are unconfirmed even by the authors. The text is truncated, and the closing call for industry collaboration is also a corporate positioning message.

Also via: [Gmail label 'Daily Signal'](<https://elink471.genai.works/ss/c/u001.2HFabJfhvL4m05haQHN-pyvXS6xkhRoU1n-avOA8utpeZH5d9ZuMPd1nyF32CSKSOm5J78koAUXoOeGnp918v0_GkLr30ne_wkZFVVUMEActi7kejLIOlerqXSnTuaqXz1O6UKZWgiBmGogMQSrKSwXt6noIoeTkjxB5PJH8sU1YlRmdDKkvX1Rw6a4zBzY4tz9moplBkeq5Cjf7lSyzJ7SZEwTMhaVg1nv3aN2HMY-ZyQObIrCZRGdnblZ7i9SEkyRZoID9yDaCg_5tYZddNSajy0JDIE23OSWzgg9Ld_0/4wm/O-1o38GFQFadTFgHFJQlSQ/h3/h001.1LY5TWXKo0MFaXz1VJmHt3AXywBpjBVwCOaUe3xm8V4>)

### Quick hits: AI forecasts, FDA-style AI agency, bank cyber threats (10:23)

*Category: news*

#### [9] [‘Get some Sleep over Christmas’: Anthropic Co-Founder Predicts Dramatic AI Progress in 2027, Elon Musk Agrees](<https://ground.news/article/get-some-sleep-over-christmas-anthropic-co-founder-on-whats-coming-in-2027?emailIdentifier=dailyGround&edition=Dec-16-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter-interest&category=my&subCategory=interest>)

*published 2026-12-16 · ~1 min read*

**Summary sufficient** — It is a forecast headline from someone with an interest in the outcome. The brief offers no data, so the headline captures what there is to know.

A Ground News newsletter brief says an Anthropic co-founder predicts AI progress in 2027 could feel like ten times this year, as AI changes how scientists and robotics researchers work. Elon Musk reportedly agrees. The brief cites no supporting evidence.

*Critique:* Musk's agreement is not independent evidence, and the prediction is not supported by anything in the brief.

> Access: headline. Only 57 words available (headline or teaser).

#### [8] [AI oversight bill proposes an FDA-like regulatory agency for industry](<https://www.cnbc.com/2026/12/16/ai-commission-greg-landsman.html>)

*cnbc.com · Justin Papp · published 2026-12-16 · ~2 min read*

**Summary sufficient** — A useful marker of the US regulatory debate, with an FDA analogy that is relevant to a medtech-literate reader. But it is a not-yet-introduced bill with little chance of near-term passage, sourced from a single sponsor preview.

CNBC reports that Rep. Greg Landsman (D-Ohio) plans to introduce the FAIR Act, creating an independent FDA-like agency with five Senate-confirmed commissioners to license general-purpose AI models. It would impose civil penalties up to $10 million, make criminal referrals and require notice within 30 days of autonomous breaches or major model changes. The bill must be reintroduced in the next Congress, and similar proposals have so far failed.

*Critique:* A single-outlet account of a sponsor's preview. No bill text, no definitions of 'general-purpose model' or 'autonomous breach', and little substantive counterargument. The political outlook is not analysed.

Also via: [Discovery search](<https://cnbc.com/2026/12/16/ai-commission-greg-landsman.html>)

#### [10] [AI cyber threat to banks: 6 banks, 9 payment firms compromised, says report — expert advises keeping cash handy \| Mint](<https://www.livemint.com/ai/ai-cyber-threat-to-banks-6-banks-9-payment-firms-compromised-says-report-expert-advises-keeping-cash-handy-11797478521247.html>)

*www.livemint.com · Livemint · published 2026-12-17 · ~3 min read*

**Summary sufficient** — Relevant AI-security news, but it is second-hand reporting of a vendor's figures with no named victims or attack details. The headline gist is enough.

Mint, relaying Business Insider and Group-IB, reports AI-agent intrusions involving 10 banks and 16 payment firms since September, with six banks and nine payment firms confirmed compromised. Group-IB reportedly tracks 12,491 servers able to run AI attack frameworks, double the number since November. The Fed's Kevin Warsh and other officials voice concern, and the Bank of England plans an AI-enabled cyber incident tabletop exercise this month. Mint adds a Deutsche Bank survey of 410 investors, 55% of whom named a major cyber attack or breakthrough as the top market risk.

*Critique:* Figures are third-hand (Group-IB via Business Insider via Mint) and the original report was not read. Server counts show capability, not malicious use. It mixes an investor survey with official statements and the 'keep cash handy' framing is alarmist. Some of the text is Livemint boilerplate.

### Saved: Applebaum on Trump and Putin; Cowen's Isaacson conversation (11:29)

*Category: saved*

#### [11] [Trump Should Stop Helping Putin](<https://www.theatlantic.com/ideas/2026/12/trump-putin-russia-ukraine/689794/>)

*The Atlantic · Anne Applebaum · published unknown · ~5 min read*

**Summary sufficient** — This is a clear, well-linked opinion column on a topic of modest weight for this reader. The Substack version (item 291) repeats it, so reading it once is enough.

In The Atlantic, Anne Applebaum argues that Trump's G20 statements repeated Russian propaganda and that US policies (sanctions relief, aid cuts, delayed Patriot deliveries) encourage Putin to keep fighting. She disputes his '28 percent' territory claim with her own figures and cites Russian losses of 700,000 from hacked statistics. She calls for ending the US-led negotiations.

*Critique:* Rhetorical and one-sided, with loaded language. The casualty data's provenance is unverified, and the policy claims depend on hyperlinks that were not checked.

#### [12] [My excellent Conversation with Walter Isaacson](<https://marginalrevolution.com/marginalrevolution/2026/12/my-excellent-conversation-with-walter-isaacson.html>)

*Marginal Revolution · Tyler Cowen · published unknown · ~5 min read*

**Summary sufficient** — This is a teaser for a podcast, and only a short excerpt was supplied. Only the AI-tools segment touches the reader's interests, and it is not detailed here. Listen to the episode only if the biography topics appeal.

Tyler Cowen promotes his Conversations with Tyler episode with biographer Walter Isaacson. Topics include AI research tools at Isaacson's firm Boswell & Co, Musk, Jobs, Leonardo, Einstein and Kissinger. The post quotes an excerpt on Leonardo's motives and Isaacson's New Orleans upbringing. Cowen recommends the episode and says the opening is the slowest part.

*Critique:* The post is promotional and its recommendation is Cowen's own opinion. Isaacson's quote calling it his most self-reflective interview is self-praise.

## Access problems (not assessed)

- [Turkey’s Erdogan Says in Talks with Indonesia, Russia over S-400 Missile Systems](<https://ground.news/article/turkeys-erdogan-says-in-talks-with-indonesia-russia-over-s-400-missile-systems?emailIdentifier=dailyGround&edition=Dec-16-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter&category=top&subCategory=Europe>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [Major €200 Million Investment to Bring 35 New Luas Trams to Dublin](<https://ground.news/article/heres-what-the-new-dublin-trams-will-look-like?emailIdentifier=dailyGround&edition=Dec-16-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter-local&category=my&subCategory=local>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- CRISPR was meant to transform medicine. What’s holding it back? — Available text is insufficient to assess (teaser, excerpt or paywall).
- [Springer Nature](<https://us17.forward-to-friend.com/forward?u=2c6057c528fdc6f73fa196d9d&id=bb9520d940&e=204d415ba4>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [Is stroke becoming more common in younger adults?](<https://peterattiamd.com/strokes-in-young-people/?utm_source=Klaviyo&utm_medium=campaign&utm_campaign=261216%20-%20Is%20stroke%20becoming%20more%20common%20in%20younger%20adults%3F%20%20PA%20-%20Non%20Subs&_kx=5D3bkUeBP_1UTIy9j18FiR9u5kcZqQsnhldsL73tJcA.W9ibUh>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [Become a Member to Receive Exclusive Content](<https://peterattiamd.com/subscribe/?utm_source=Klaviyo&utm_medium=campaign&utm_campaign=261216%20-%20Is%20stroke%20becoming%20more%20common%20in%20younger%20adults%3F%20%20PA%20-%20Non%20Subs&_kx=5D3bkUeBP_1UTIy9j18FiR9u5kcZqQsnhldsL73tJcA.W9ibUh>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [Google’s Lyria 4 makes AI music editable](<https://link.mail.beehiiv.com/ss/c/u001.u02qJFHqR61XIkDbYtOHoA5L5n3aeoC3lN1T8LWZw7xF9hByn2E8RouTCPSbmgMOVi-nsnHM74eJ3EjhE1lBs-vjUfVtgNl8KXldhV_d76V651vdee5vSE4Rf-OoCdAvbCQ_1BGn_u24EvI2ZIvyQvXFYufyka5Cdqa-LAWiHBQw2Ub_XgJQnak_wf5HKc_F1bV4zNHbhL0snhof-qOmjJAsx2SfSwdGcaMJACp0an59Grz7YlnYa4p6s5iuZ1uTTpbOGlEBcs81mcDuM0AxzS567WKu-wkbnuTYHXu-AJA/4wm/YsmjEaLpSa2D_-lCi5bmow/h5/h001.matx2pRKp-nvqBSSdyctj6xz33Zr0ujndy4UHiQ6rpA>) — Original could not be fetched (HTTP 403). Only 7 words available (headline or teaser).
- [How Zone is addressing AI’s power problem](<https://link.mail.beehiiv.com/ss/c/u001.Nb7ueTMGITwoLW-RZyTLtSOCLTE1bywfpsH6WmsjWsNQ8Lus3d9TgTkjD3X6TiL8EAusUTvP2ZyC0NGu0pnuJCGAXF0aNJ7Q41d4zfVlxwjnZNO48taxDMwnSozkHhZya9aLHBmF9fu5wCbvuOrCzTIn430JT7-DFtJdz-Bp8tArmrvY_aSvc5MKz1OTZ3m2Ix8b3mJEoTe-tqkjGi6hmPZOTT_2U3SbUOvSyZBHwR8/4wm/YsmjEaLpSa2D_-lCi5bmow/h7/h001.DN2aVsXR8lP66ijYjTVFZ-QaurCE9C3ZneXrT6bOMus>) — Original could not be fetched (HTTP 403). Only 7 words available (headline or teaser).
- [See how Zone Frontier powers leading AI companies](<https://link.mail.beehiiv.com/ss/c/u001.Nb7ueTMGITwoLW-RZyTLtSOCLTE1bywfpsH6WmsjWsNQ8Lus3d9TgTkjD3X6TiL8EAusUTvP2ZyC0NGu0pnuJCGAXF0aNJ7Q41d4zfVlxwjnZNO48taxDMwnSozkHhZya9aLHBmF9fu5wCbvuOrCzYiZH_CVDZ8IIon9RkeFSir5ivFgYVP70cyQvwStXg0KVQextYsue5myepEQY2ojMou04nuM07vT9FNv23SD46k/4wm/YsmjEaLpSa2D_-lCi5bmow/h9/h001.74rPzZ9-nOi8Z4cH2hlXRzFV3JmBtAMKpiIaPxnc1JM>) — Original could not be fetched (HTTP 403). Only 8 words available (headline or teaser).
- [https://bit.ly/4BD5Ht8](<https://link.mail.beehiiv.com/ss/c/u001.u02qJFHqR61XIkDbYtOHoK0_we5xXm-WfzGuIitfZl4-sTXhXCO6PI0hvq_Stv3rloi97bTAAktuFg7d7AzGXNbKbGyS7FDbiUNzp4uUzivE9dAVqS-UivQhDYBXNssWVdJagDneOwCz6xE2KFYxSC_s_j7g2j30VVUuqbYqEAOpB4p15RrDXNLySoyO-TWj6I33XcM7nGkTMtDoY784hkVwTwMIH-dgJeNFL_PAyYY/4wm/YsmjEaLpSa2D_-lCi5bmow/h10/h001.RLhgvxcy_aPsHaWOb2i1AXp8ZXIU60Jbsn162rK_r1E>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [OpenAI puts a number on the corporate AI gap](<https://link.mail.beehiiv.com/ss/c/u001.eCbm_1zon7G0lMoXTECWa3AbAgOqAPrDOr9pTc5QADnKClIvNWtYMR3jDGiacpsLFa37LtRB9GrMthVwVvXdZPK3NW5379BxXbhotQPA0bMPO7BxzDcj6I6byUH5oSsxE5u9bRZzMEzttciPBR5C2wMDxfUNTZoVSM88WftrHyGAfGXfcdhiOYkL7928PfMpHyxUmI7icQGPIeygTy2gqULOFukrsNLdCP8tRBO-lPKF8_VXMlQaYpY_9DI1PdGI/4wm/YsmjEaLpSa2D_-lCi5bmow/h11/h001.fIGn-cLxgkTMyoYKxRXwse1eQ9Vy15IGNNJblSHZ4Ps>) — Original could not be fetched (HTTP 403). Only 9 words available (headline or teaser).
- [Turn a client email into a quote calculator with AI](<https://link.mail.beehiiv.com/ss/c/u001.Q334NVcZU4O6L6VKRz8ijB1TBWraWSjSa1EgItxTfJEmZNFxM9QFsUb7fBRTPng8qLEfg9Xw8Wk1SjZHhA0sZAny3r1U5rqz5-8Aem6eiEIz2LADEmvm2rl4nYWFSF3J0fHNf50nJrgceTyvCZiaHQl87GwgEZ_Mra6p3hJuLKIkE93gRS6dQWs8RRy3lwkPmYLWTh944q3OErH4ImVGldrYs6Hhtl9MmjaXmFGZhoDG8S_Cpvp6iN84FrHZA-je10txf_vX_eBdygV_nZSNMAPk9MoXC57qcszv55tuq30/4wm/YsmjEaLpSa2D_-lCi5bmow/h16/h001.wBUwpE3zHOj2PmxKZk9nXaP47-46Xpi9RaQEi1WinDQ>) — Original could not be fetched (HTTP 403). Only 10 words available (headline or teaser).
- [Who’s governing your AI agents?](<https://link.mail.beehiiv.com/ss/c/u001.dSnm3kaGd0BkNqLYPjeMf0-7ASr4XcYshYfNosIkYXtf9MNW4H7Athqu38eO6URTpu_aXZmV_R3KCrPx7PUIs7wdGhA0sA0__VwBdoJMWriJsbkhb3MKaTO5GVuTloeNWyoMiKIH5BFcIg2hbDp6CDR40DnVWx3_0AABkUW4i9zTj8OA7LpTQj-FCQpIzMzIu8TP0J-ZyqWaFOqAvlp7_xMDdtrUDQbkJakQLu7p-vHRkBOVHQQq2pXtuP0Az9pQaCVdoHqXlVmbkakGTSXySkDzTLrdrDXVrYFEUMKYYDV8eYte5WrAe1qT6VwP2GvOFNX6bK1Cae3yQ-Sjpj6yl1qZFZbcXjmvmYsLifwWNYs1IsVJjftPRg6GumkMasqXllZlK6EWvYzpDAV8Kx0FeCQjX3i5NE4meY8Dne1lNbxAuX-3kB5F6n0LfwqwA7pR/4wm/YsmjEaLpSa2D_-lCi5bmow/h18/h001.VvpvnkX-tIbWix4LV8QvRt1zAEb8g-8Vh5D55DtZkPM>) — Original could not be fetched (HTTP 403). Only 5 words available (headline or teaser).
- [Take the assessment](<https://link.mail.beehiiv.com/ss/c/u001.dSnm3kaGd0BkNqLYPjeMf0-7ASr4XcYshYfNosIkYXtf9MNW4H7Athqu38eO6URTpu_aXZmV_R3KCrPx7PUIs7wdGhA0sA0__VwBdoJMWriJsbkhb3MKaTO5GVuTloeNWyoMiKIH5BFcIg2hbDp6CDR40DnVWx3_0AABkUW4i9zTj8OA7LpTQj-FCQpIzMzIu8TP0J-ZyqWaFOqAvlp7_xMDdtrUDQbkJakQLu7p-vHRkBOVHQQq2pXtuP0Az9pQaCVdoHqXlVmbkakGTSXySkDzTLrdrDXVrYFEUMKYYDV8eYte5WrAe1qT6VwP2GvOFNX6bK1Cae3yQ-Sjpj6yl1qZFZbcXjmvmYsLifwWNYuBBYoKGBT-ZZsz9PQu9QDwkIXSMhKp9lErXGj-sEyr-BslfcQ-1kKlt-H4f_eyytj_lMsbtxIZR6S41r4zATYx/4wm/YsmjEaLpSa2D_-lCi5bmow/h20/h001.OQjJUCCvHCmqr4JDgUu29tCSKtWzr1GvANWGu2ZApAE>) — Original could not be fetched (HTTP 403). Only 3 words available (headline or teaser).
- [Report: Claude agents outnumber staff 8 to 1](<https://link.mail.beehiiv.com/ss/c/u001.dSnm3kaGd0BkNqLYPjeMf937MUSrYzK6JzB2n81ON3zlAfEmwaIBsLw_SaKO5tztdLH4m5O1WO4YQo847atESnCiU-zJdZySc4Ar4IGEuXwkShSUiTQKJEpAdkvamXFpVbPMkPgY0_6ztQODsViy0uUuoi5WEZBcLDeZX2sDHD14Cz02PYszqpVEUnu3NcsZ2c6SJeO3dAio7u0OUPDmCStTPn2ZJVn4T0E6LJj_XLrs8QeiQX3rvMIiIu6M7ZOQ/4wm/YsmjEaLpSa2D_-lCi5bmow/h21/h001.JS88-ircVyzcea8nwUzxQBTgp_t9mMQBdyRd6usjSdk>) — Original could not be fetched (HTTP 403). Only 8 words available (headline or teaser).
- [See the workflow on our Community Workflow Hub](<https://link.mail.beehiiv.com/ss/c/u001.Q334NVcZU4O6L6VKRz8ijB1TBWraWSjSa1EgItxTfJHd9d3Qi3t-xcr2ITlH5Nu9958KWEa9P8dOmAU5r_2VGiYrE0ctqGYGZTeiTgd-JoCrJRPe3HvuXDjpvmZvjOnuoUX-Qe9g-_WbjSTET_jaroe7CYWewALPfx8LbIcnq3jA93A_VHTkyPwOvcmCyaGM5_eriyC2QcSZF1Jbi32Mv6R1u3r4o4s6vCi4ZeyRGAnguUFlKZ1Twf_Fj5x6z4dLgL9r35LCEusi4oZCO4MdtjCMuwqG3a7m3TGaZsYZw3A/4wm/YsmjEaLpSa2D_-lCi5bmow/h26/h001.psKDIOuKefZnQAXqyx-6OBU85yuEw7hFwvkAJ8fWOFY>) — Original could not be fetched (HTTP 403). Only 8 words available (headline or teaser).
- [Trending AI Tools](<https://link.mail.beehiiv.com/ss/c/u001.dSnm3kaGd0BkNqLYPjeMf_DKThdpaPaB9_aROy42m3-QkrpXFAupeHADtSyezHztzSRqfdI5KA69nA7xk0zTSXEmevCz9Jn_3XGqFo9_wa9heqdjYA7koSefo0645oHtZUTxAXvsPPxgCxH7dLfyFENiimvCIVo89D0bR3Vbp41mIgSj0SM2IuKwvsKUrOkmJIC8FK6d3srAA2_9uMJSIKDQU-O0ovAeAKF2GJAeTu0/4wm/YsmjEaLpSa2D_-lCi5bmow/h28/h001.RE8Yxhxs8wdXxYhGNJFxOg__uYCY43Q8fjIrxpEIwsU>) — Original could not be fetched (HTTP 403). Only 3 words available (headline or teaser).
- [Realtime-1 Mini](<https://link.mail.beehiiv.com/ss/c/u001.dSnm3kaGd0BkNqLYPjeMf75St_4h4uVDlb2B1USeB_GOGNvwoFbDHeSPhj-bXm9YSjkdxlMVajezNvZFyNlIuUbWugVRmS252SyeUD3Ds4q7ysQhk6dA2lAwQ39iIjoeFVrqL5p5caFQFHBdrrWBjdPliI8yZQxpSyUYlkw_VZbw6dP4wrT4cr5sYfYzC54UxAufnblAOWoK-u4aXHVaGlHn43G1xccta2_fMjht8kGX01tS9ckd5SPBdzpcRz6g/4wm/YsmjEaLpSa2D_-lCi5bmow/h31/h001.reaBqmqQ8I8DCN69-n1kkeEaxB6skYlHymnzcBcNQko>) — Original could not be fetched (HTTP 403). Only 14 words available (headline or teaser).
- [What brings you to GenAI.Works today?](<https://forms.genai.works/f/contact-us?utm_source=beehiiv&utm_medium=generative_ai&utm_campaign=contact_us&utm_content=contact_us&utm_term=top_right>) — Only 1 words available (headline or teaser).
- [says an AI-related cyberattack](<https://elink471.genai.works/ss/c/u001.2HFabJfhvL4m05haQHN-pzJ1Zs_hygxK0vb_r_YHF44ysXscOoXI1ab3CdOWUpkVU1ZzoXmDuaxg187rLEAHxgWj3QnNAca38xc5U3VINfCBs3JEkJcivE8yHjjClwRa8RqxegEXQReDxbctk2J3ILrwCVCFck_DxF3pVg8RuJnrELL6DFfOa9Jmt6oSzZI0fWffnvjgpMuhxQ440LtMtfi88s8vADo35lP_8bqy-GSNMVkZiQ_6t58txXdvgjpxfIBr28PZ1P3X4OHLr1iLi0eWgPFnXb1M_sCtCTi0mwvYeBW3dPFpLwUBupJDas8D/4wm/O-1o38GFQFadTFgHFJQlSQ/h6/h001.PHpaKcl6cY1gAv2xyds8xaKzHP-J9V19k4d9FzeplCQ>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [GenAI Academy — Learn AI Tools, Workflows & Practical AI Skills](<https://academy.genai.works/?utm_source=Generative_AI&utm_medium=Newsletter&utm_campaign=ai-just-infiltrated-a-major-war&_bhlid=81a651db7a659c2bc19460d1c6f51b6e30bd0b79>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [Courses](<https://academy.genai.works/courses?utm_source=Generative_AI&utm_medium=Newsletter&utm_campaign=ai-just-infiltrated-a-major-war&_bhlid=0bb45cb5ae22dab933a0245b67de4ad73854a85d>) — Only 14 words available (headline or teaser).
- [We built the system, now we’re productizing it\!](<https://invest.genai.works/?utm_source=Generative_AI&utm_medium=Newsletter&utm_campaign=ai-just-infiltrated-a-major-war&_bhlid=39af173ba78b66183ad22d654ef4f00c750fa452>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [That was then, this is now (Cuba fact of the day)](<https://marginalrevolution.com/marginalrevolution/2026/12/that-was-then-this-is-now-cuba-fact-of-the-day.html>) — Original could not be fetched (HTTP 403). Only 39 words available (headline or teaser).
- [Wednesday discussion post](<https://www.slowboring.com/p/wednesday-discussion-post-e0c>) — Only 6 words available (headline or teaser).
- [Wednesday assorted links](<https://marginalrevolution.com/marginalrevolution/2026/12/wednesday-assorted-links-584.html>) — Available text is insufficient to assess (teaser, excerpt or paywall).
- [Skydive, The Transition Period, Claude Widgets](<https://stratechery.com/2026/skydive-the-transition-period-claude-widgets/>) — Available text is insufficient to assess (teaser, excerpt or paywall).

*14 lower-value items were assessed and left out.*

*Planned airtime share: {'news': 34, 'saved': 17, 'discovery': 48}. Saved articles are scarce and low in relevance, so saved airtime is about 20% rather than 50%. Strong discovery items on research integrity, AI liability and privacy took more airtime than the 10% target. The briefs on Kyiv and Macron are in overflow, and the plan runs about 2,600 words with no padding.*
