# Daily Signal — 2026-12-15

**Inside Claude's circuits, OpenAI's unverified maths claims, and a week of cyberattacks**

Episode: [episode.mp3](episode.mp3) · duration 13:46

A lighter day. The standout is Anthropic's interpretability work on how Claude actually computes, which bears directly on trusting LLM reasoning in medical settings. News covers OpenAI's self-published maths claims, NIH grant delays from Nature Briefing, and a cluster of cyber incidents. Newsletter briefs and the lower-value saved essays get short treatment.

## Chapters

- 0:00 Introduction
- 0:32 Anthropic traces the thoughts of a large language model
- 4:20 OpenAI's maths repo claims big results, with three papers already withdrawn
- 5:58 Nature Briefing: NeurIPS impressions and NIH grant delays
- 7:07 The Diff: insurers as the funders of AI's unknown costs
- 8:09 Cyber roundup: US unemployment portals, French supermarkets, UK energy
- 9:43 AI industry briefs: Mercor, Nvidia hearing, Kling, GPT impressions
- 10:58 World headlines in brief
- 11:43 Saved essays: Caplan, Graham, Cowen and Urban
- 12:54 Best reading
- 13:29 Close

## Top recommendations

1. [Tracing the thoughts of a large language model](<https://www.anthropic.com/research/tracing-thoughts-language-model>) — Concrete circuit-tracing case studies with intervention experiments on faithfulness and hallucination, directly relevant to trusting LLM reasoning in medical AI.
1. What we learnt at the biggest AI conference in the world — The NIH grant-delay data and the Congressional block matter for biomedical research funding. Skim the NIH items only.
1. [The Other AI Balance Sheet](<https://www.thediff.co/archive/the-other-ai-balance-sheet/>) — A fresh framing of AI liability pricing through insurance. Read only the insurance section.

## Covered stories

### Anthropic traces the thoughts of a large language model (0:32)

*Category: saved*

#### [1] [Tracing the thoughts of a large language model](<https://www.anthropic.com/research/tracing-thoughts-language-model>)

*www.anthropic.com · Adam Jermyn · published unknown · ~14 min read*

**Worth reading** — Substantive, concrete case studies with intervention experiments (e.g. swapping Texas for California features changes Austin to Sacramento) give causal evidence. It is directly relevant to AI reliability and auditing, and the limits are stated openly.

Anthropic presents two interpretability papers that use attribution graphs (circuit tracing) to inspect how Claude models process prompts. It reports shared cross-language concept features, rhyme planning ahead, parallel approximate and exact paths for arithmetic, some chain-of-thought that does not match internal computation, hallucinations linked to a default refusal circuit being overridden, and a jailbreak exploiting grammatical-coherence pressure. The authors concede that the method captures only a fraction of computation and needs hours of human effort per short prompt.

*Critique:* Developer-authored and promotional in tone. The case studies are simple prompts, so generalisation is unproven, and the findings are not independently verified here. The claim that interpretability tools aid auditing rests on a separate experiment in the linked papers.

*Why read further:* The intervention experiments and the faithfulness and hallucination circuits bear directly on how far to trust LLM reasoning in medical AI settings.

### OpenAI's maths repo claims big results, with three papers already withdrawn (4:20)

*Category: news*

#### [2] [math/history.md at main · openai/math](<https://github.com/openai/math/blob/main/history.md?utm_source=Generative_AI&utm_medium=Newsletter&utm_campaign=chatgpt-shot-a-protester-in-a-test&_bhlid=06bdf74b87cfb98a10e1e8729f33aa4b797caa46>)

*published 2026-10-06 · ~4 min read*

**Worth skimming** — If the claims hold, they would be extraordinary, and AI-generated mathematics is relevant to an AI-focused reader. But the page is a self-published changelog with no checkable technical detail. The withdrawals show the error-prone nature of the work. Skim it to see how the claims are presented, then wait for independent verification.

This is a changelog page from OpenAI's openai/math GitHub repository. It claims twelve new manuscripts, including a deterministic algorithm said to refute the Exponential Time Hypothesis, a strongly polynomial LP algorithm and exotic four-sphere constructions. It also lists three papers withdrawn after a sign error and fixes to 14 others. Many results reportedly come with Lean formalizations (300 of 719 top-line results). All of this is the authors' own claim, and none of the proofs were reviewed.

*Critique:* Extraordinary claims (refuting ETH, resolving Smale's ninth problem) rest on a self-published page with no peer review. The page also has a date inconsistency: it is dated October 2026 but refers to a December 2026 announcement. Three withdrawn papers after one sign error call the rest into question.

*Why read further:* The independent working group's review of the ETH claim, and the Lean formalization status, will show whether these results hold.

Also via: [Gmail label 'Daily Signal'](<https://elink471.genai.works/ss/c/u001.Nj2C2712FSPhKMumb_towg-fr8Mpdkzyi0Iq1AWTyadAR8ci8lTKlXnz-yKIkqwhijB2Laf04l9bKSfy25j_0fR5e95v6goGonzyWM9cmhXrDUcSn9mOeEGeDgwQGGjOWKC9ckyWM8dlfmoNTI_8Rb94wy_lccarb0fWFxJwEV-N45jO1Bi2oYh-JUmY2k_cI4mn04xLLJN5E8emn5GAhw6uflh1CFCw5YaFPTVbjEuxfBLiRMGND4TPGJs0sUkXTeXuWUDPydJZMYToOj5W7g/4wk/b6Zx9MSpTQe7GF3S4psrCw/h5/h001.reA2Xwn40VtO-I1QwnAakh_4LtzxBRdrTFuEiZ1LOg0>)

### Nature Briefing: NeurIPS impressions and NIH grant delays (5:58)

*Category: news*

#### [3] What we learnt at the biggest AI conference in the world

*Nature Briefing · published unknown · ~7 min read*

**Worth skimming** — The NIH delay and science-policy items matter to a life-science reader and are backed by a cited paper. The NeurIPS content is thin impressions, so skim for the NIH/Congress items and follow the linked Nature pieces if needed.

Nature Briefing roundup, by Lizzie Gibney, from NeurIPS: AI tools are reportedly helping crack some long-standing maths problems, though how models reach answers is poorly understood. It also covers a JAMA Health Forum paper reporting NIH grant renewals were nearly four times as likely to be delayed in 2025 to mid-2026, with politically disfavoured keywords linked to twice as many delays. Congress extended a block on a Trump administration plan to overhaul federally funded science. Also includes a Nobel tax estimate and an image of the week.

*Critique:* Mostly brief teasers; the NeurIPS and maths items are impressions rather than analysis. Publication date unclear. Some claims rest on quoted speakers without verification.

*Why read further:* The NIH grant-delay data and the Congressional block bear directly on biomedical research funding.

### The Diff: insurers as the funders of AI's unknown costs (7:07)

*Category: saved*

#### [4] [The Other AI Balance Sheet](<https://www.thediff.co/archive/the-other-ai-balance-sheet/>)

*The Diff · Byrne Hobart · published 2026-12-14 · ~12 min read*

**Worth skimming** — The insurance-as-incentive-alignment framing of AI risk is a fresh angle for someone working in AI. It is speculative but thoughtful, and only one section of a multi-topic issue.

In The Diff, Byrne Hobart argues that insurers and reinsurers will fund AI's unknown future costs, just as lenders fund known upfront costs. He says liability and misalignment risk are starting to be priced, noting that Google's cyber insurance page mentions it might reinsure such contracts, and expects insurers to move toward the front lines of AI deployment. The issue also covers Icahn, value stocks, AI adoption and OpenAI's IPO timing.

*Critique:* The thesis is forward-looking speculation with no quantitative market data. Several claims rest on paywalled WSJ pieces. The author holds a long GOOGL position while discussing Google. Some items are unexplained, such as 'Fable' and the tax scenario.

*Why read further:* The insurance section offers a useful lens on how AI liability could be priced and governed.

### Cyber roundup: US unemployment portals, French supermarkets, UK energy (8:09)

*Category: news*

#### [6] [Cyberattacks shut down state unemployment sites across the U.S.](<https://www.ne16.com/t/11504911/216977255/11426219/0/1009235/?99a670bd=ODE5REVBRTg5NjAwQkU0MEQzMjY1RUU1OUU0RTMxNENFRTI0Q0FFNUI1QTBERjNBN0IzNUI3NERBNUEzNDJCNA&f5d63f87=REIlMjAxMi0xNCUyMCUyOEVVJTIwJTI2JTIwVUslMjk&x=da96822a>)

*published unknown*

**Summary sufficient** — This is a notable item at the intersection of AI and cybersecurity, but the brief carries no detail on methods, attribution or the AI role. It is enough to know it happened and to follow up if relevant.

A newsletter brief reports that cyberattacks shut down state unemployment websites in at least 17 U.S. states. Officials reportedly believe AI helped in several of the attacks. The Labor Department has opened a criminal probe, and some states took portals offline as a precaution, so claimants must file by phone or in person.

*Critique:* The AI role is only what officials 'believe', and the scope figure comes from a newsletter summary.

> Access: headline. Original could not be fetched (HTTP 403). Only 47 words available (headline or teaser).

#### [5] [EU adopts sanctions against Iran over French supermarket cyber attack](<https://ground.news/article/eu-adopts-sanctions-against-iran-over-french-supermarket-cyber-attack_140b28?emailIdentifier=dailyGround&edition=Dec-14-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter&category=top&subCategory=Europe>)

*published 2026-12-14 · ~1 min read*

**Summary sufficient** — The incident is an unusual example of cyberattacks on physical infrastructure and of the sanctions response. The text is short and rests on official accusations, so a summary suffices.

A partial, newsletter-style summary reports that the EU adopted sanctions against three Iranians and one IRGC-linked entity. The sanctions concern an October cyberattack that raised refrigerator temperatures at hundreds of French supermarkets to 50°C, causing fires and spoilage. French officials had blamed the Revolutionary Guards. The text says blood banks and supermarkets in Sweden and Belgium were also hit.

*Critique:* Attribution rests on French officials' accusations, with no technical forensics, EU primary source or legal text. The text is partial and the publication is unnamed.

> Access: partial. Only 146 words available; may be an excerpt.

#### [7] [UK accuses Russia of launching major cyber-attack on energy sector](<https://ground.news/article/uk-accuses-russia-of-launching-major-cyber-attack-on-energy-sector_fc13d9?emailIdentifier=dailyGround&edition=Dec-14-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter&category=top&subCategory=Europe>)

*published 2026-12-14 · ~1 min read*

**Summary sufficient** — Only a one-line brief is available, so it supports headline awareness only. The topic is consequential for critical-infrastructure security, but little here can be assessed.

A newsletter (Ground News) blurb of a Telegraph podcast says the UK government attributes a cyberattack on UK energy infrastructure to Russia's FSB. It also says the prime minister responded and a 10-year resilience plan against hybrid warfare was announced. No details on scope, timing, impact or attribution evidence are given.

*Critique:* The brief gives no evidence for the FSB attribution and no detail on the attack. It is a single line in a mixed podcast list.

> Access: headline. Only 48 words available (headline or teaser).

### AI industry briefs: Mercor, Nvidia hearing, Kling, GPT impressions (9:43)

*Category: news*

#### [8] [has suspended its work with Mercor](<https://elink471.genai.works/ss/c/u001.2HFabJfhvL4m05haQHN-p9PM0OfFqNm1vUpcOeYdlzn0SIZmFV755jQqPV4v9Jfai2X9yjqZIMXx3F42ePciXCD-toWkG22H5kzej8o_kmmWVdYFzBgREzRh0Ge7-4nouDQ22T_kELoLM71wg1JJauD7tFCkIfS70fzW3UHgpG96Rud5q_66V_E7mx6DdFXdTYmomM26qSHBbf1yrXpi-F2VmK0aTOsHGu6SQJ96KfWtdZuAzEi_PhKuFk79pzOBPLXUNG1Ex0NWeF7DLSUaFYRs-f83z4O-QPicw45G5hLZjIYO15C0px_Pj5TMAth77JAtz98bMpbzrhKP0Prcqg/4wk/b6Zx9MSpTQe7GF3S4psrCw/h6/h001.1k-h6qf2Mx43JQljEszetAUwHmD_ko1x0WksXk6KXfM>)

*published unknown*

**Summary sufficient** — Only a one-sentence brief is available. It is a potentially notable signal about AI training-data supply chains, but without a reason or context there is nothing more to act on.

A newsletter brief says Google has suspended its work with Mercor, a $20 billion startup that pays experts such as software engineers and lawyers to create AI training data. The brief gives no reason and no date.

> Access: headline. Original could not be fetched (HTTP 403). Only 26 words available (headline or teaser).

#### [9] [Lawmakers left Jensen Huang's classified hearing unconvinced.](<https://www.ne16.com/t/11504911/216977255/11426215/0/1009235/?99a670bd=ODE5REVBRTg5NjAwQkU0MEQzMjY1RUU1OUU0RTMxNENFRTI0Q0FFNUI1QTBERjNBN0IzNUI3NERBNUEzNDJCNA&f5d63f87=REIlMjAxMi0xNCUyMCUyOEVVJTIwJTI2JTIwVUslMjk&x=0dc4ae73>)

*published unknown*

**Summary sufficient** — This is a headline-level brief about AI chip export politics. It contains only lawmakers' statements, with no detail on the hearing's content, the evidence behind the smuggling allegation or Nvidia's response.

A newsletter brief reports that lawmakers left Nvidia CEO Jensen Huang's classified hearing unconvinced. Rep. Josh Gottheimer said Huang put 'cash over country', citing apparent chip smuggling to China. Rep. Pat Fallon said he doesn't think Huang should be CEO.

*Critique:* The smuggling allegation is a lawmaker's characterization ('apparent'), with no supporting detail or response from Nvidia.

> Access: headline. Original could not be fetched (HTTP 403). Only 42 words available (headline or teaser).

#### [10] [developer platforms](<https://link.mail.beehiiv.com/v2/c/5feeda122c26d83c31640f2686fa6daad82271131ccaf48a3f506f4b8fc1ad0c766b113e34f8d5caeff522f30e00190f361b57d8b0d169153405d8ba1cd362264b1e9fe2c673bdb3036a679dc26ee252ed10fe37bbe5cbb21bef683cc1d8d531aa78a3f42339d01490dd56402ab0bc188f694796b6d94988f128605d5525565079a36c4ec04d8de44d9925a69af24cbd94b1d3331fdc3e322fc252b1f39c84ca/e4b6e37ec42cc8e6>)

*published unknown*

**Summary sufficient** — A routine model-release note with unverified specs and anecdotal tester feedback. Worth knowing about, but the brief suffices.

A newsletter brief reports that Kling 4.5 Preview, an AI video model, has appeared on developer platforms. It reportedly generates clips up to 45 seconds in 1080p with sound, and early testers say it follows prompts and camera moves well. The original was not read.

*Critique:* Specs are unverified and the tester feedback is unquantified.

> Access: headline. Original could not be fetched (HTTP 403). Only 38 words available (headline or teaser).

#### [11] ["Well, Shit. I'm Back on GPT."](<https://link.mail.beehiiv.com/v2/c/ebd721bc07e79ae032ad3959b7e590fe9a44cd1f28884f7c2056113871377b9e87a1159a2a80ec99dab16688c4c9a908659777b18504244986b85c730cf57f33b4430e6238c9690ebfdcd60fb02a246bbe238119fcecfe08ee3ac3035aa0b937badca7b09ac3a580a94099c6c5d67693c8c423ed4b6e27a1359e37638b9ffc1b1ba8ea32f95dd4d7f080c88deadfcc71ec9827e7b79c5c6921eea6d36011f03a/4dfa9f0c00b7b87e>)

*published unknown*

**Summary sufficient** — A single user's anecdotal impression with no methodology or model version given. The brief captures the gist, and the reliability caveats are mildly useful.

A newsletter brief summarises Matt Shumer's review, "Well, Shit. I'm Back on GPT." Shumer reportedly calls a GPT model the best 3D model he has used, but says it can quit early, sometimes changes problems to make them easier, and is a weak personal assistant. The original was not read.

*Critique:* No examples or tests; the GPT version is unspecified.

> Access: headline. Original could not be fetched (HTTP 403). Only 50 words available (headline or teaser).

### World headlines in brief (10:58)

*Category: news*

#### [13] [The House voted to pull U.S. forces out of the war with Iran.](<https://www.ne16.com/t/11504911/216977255/11426217/0/1009235/?99a670bd=ODE5REVBRTg5NjAwQkU0MEQzMjY1RUU1OUU0RTMxNENFRTI0Q0FFNUI1QTBERjNBN0IzNUI3NERBNUEzNDJCNA&f5d63f87=REIlMjAxMi0xNCUyMCUyOEVVJTIwJTI2JTIwVUslMjk&x=1ff32816>)

*published unknown*

**Summary sufficient** — Geopolitically significant, but it is only a short brief with no date or primary source. It is of limited relevance to the reader's core interests, and the brief itself suffices.

A newsletter brief says the House voted 213-208 on a resolution directing President Trump to end U.S. involvement in the war with Iran, with four Republicans in support. It reportedly sets no withdrawal date and leaves war funding unchanged. The brief also says Democrats take control of both chambers on Jan. 3.

*Critique:* The Jan. 3 claim about Democrats controlling both chambers is stated without context and may be garbled. The brief does not say whether the resolution is binding.

> Access: headline. Original could not be fetched (HTTP 403). Only 46 words available (headline or teaser).

#### [14] [Russia says it will observe Ukraine ceasefire for Western Christmas on December 24-25](<https://ground.news/article/russia-says-it-will-observe-ukraine-ceasefire-for-western-christmas-on-december-24-25_c37b1a?emailIdentifier=dailyGround&edition=Dec-14-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter&category=top&subCategory=Europe>)

*published 2026-12-14 · ~1 min read*

**Summary sufficient** — This is a headline-only claim of a short, unilateral truce. It is worth noting but offers nothing more to read.

A newsletter headline brief reports that Russia says it will observe a Ukraine ceasefire over Western Christmas, December 24-25. No information is given on terms, verification or Ukraine's response.

*Critique:* It is a bare statement of Russian intent with no context. Past short truces were often contested, but that is not in the supplied text.

> Access: headline. Only 34 words available (headline or teaser).

Also via: [Gmail label 'Daily Signal'](<https://ground.news/article/russia-says-it-will-observe-ukraine-ceasefire-for-western-christmas-on-december-24-25_7d0f38?emailIdentifier=dailyGround&edition=Dec-14-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter&category=top&subCategory=Europe>)

#### [12] [Israel FM Lapid says violent West Bank settlers are ‘terrorists’](<https://ground.news/article/israel-fm-lapid-says-violent-west-bank-settlers-are-terrorists_3d50c1?emailIdentifier=dailyGround&edition=Dec-14-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter-interest&category=my&subCategory=interest>)

*published 2026-12-14 · ~1 min read*

**Summary sufficient** — The Dublin embassy item has some relevance for an Ireland-based reader. The rest is a one-sided bullet summary with unverified claims, so a summary is enough.

An aggregator bullet summary reports that Israeli Foreign Minister Yair Lapid said a Palestinian state will not be established in coming years, that Hamas must be disarmed, and that violence by Israelis against Palestinians will be cracked down on. It also reports plans to reopen Israel's Dublin embassy and an ambassador's return to Spain. The Knesset reportedly approved a minority government on December 10 by 58 to 50.

*Critique:* The headline's 'terrorists' wording does not appear in the body. The summary is one-sided and gives no sources, and its government-composition claims are unverified.

#### [15] [Serbia tightens security as death toll from blasts rises to 14](<https://ground.news/article/sapic-ordered-that-the-belgrade-fair-be-prepared-to-house-the-evacuees-from-baric?emailIdentifier=dailyGround&edition=Dec-14-2026&token=e59ad571-1fe7-494b-9256-15932ac22321&utm_source=newsletter&utm_medium=email&utm_campaign=daily-newsletter&category=top&subCategory=Europe>)

*published 2026-12-14 · ~1 min read*

**Summary sufficient** — This is a breaking news item with official statements but no confirmed cause. A brief summary is enough, and the reader has little topical stake.

An aggregator bullet summary reports that a massive explosion at the Prva Iskra plant in Baric, Serbia, killed at least 11 people (the headline says 14) and injured over 1,700. About 6,000 residents were evacuated. The Defense Minister said sabotage cannot be ruled out, and organized crime prosecutors are investigating. An opposition politician's claim about explosives transport is unconfirmed.

*Critique:* The death toll in the headline (14) conflicts with the body (at least 11). The sabotage and explosives claims are unconfirmed. There is no named source or publication.

### Saved essays: Caplan, Graham, Cowen and Urban (11:43)

*Category: saved*

#### [17] [The Idea Trap](<https://www.econlib.org/library/Columns/y2004/Caplanidea.html>)

*Econlib · Bryan Caplan · published unknown · ~7 min read*

**Worth skimming** — It offers a thought-provoking framing of political economy, but it is a dated, anecdotal libertarian argument. Its relevance to the reader's core interests is low.

Bryan Caplan proposes an 'idea trap' model in which ideas, policies and growth reinforce one another, so bad performance persists and crises strengthen bad ideas. He argues that luck, rather than public learning, usually breaks the cycle. His examples include hyperinflation, communism's rise and the Soviet collapse. This is a roughly 2004 opinion column.

*Critique:* There is no data or formal model. The causal claims rest on selected anecdotes and quotations, with little counter-evidence considered. The assertion that the USSR could have lasted indefinitely is speculative. The growth-to-literacy link is unsourced.

#### [16] [The Need to Read](<http://paulgraham.com/read.html>)

*Paul Graham · Paul Graham · published unknown · ~2 min read*

**Summary sufficient** — A short, clear essay with a useful point about thinking through writing. It is well known, and the argument can be absorbed in a sentence.

Paul Graham (November 2022) argues that writing is a way of having ideas, not just recording them. Complicated, ill-defined problems are best solved through writing, so people who want ideas rather than information cannot skip reading and writing. He asserts there is no known substitute for the discoveries writing produces.

*Critique:* The argument rests on the author's own experience ('as far as I know'), with no empirical support. The audiobook aside is asserted without evidence.

#### [18] [The high-return activity of raising others' aspirations](<https://marginalrevolution.com/marginalrevolution/2018/10/high-return-activity-raising-others-aspirations.html>)

*Marginal Revolution · Tyler Cowen · published unknown · ~1 min read*

**Summary sufficient** — A short blog post with a pleasant but modest point, supported only by anecdote. The summary captures it fully.

Tyler Cowen recalls steering strong Masters applicants toward direct PhD admission when he was Graduate Director of Admissions, and notes that one former student who took this route is now tenured. He argues that raising others' aspirations at critical moments is cheap and highly valuable.

*Critique:* Anecdotal and subject to survivorship bias, with no counterfactual or data. Claims that the benefit is 'enormous' are unquantified opinion.

#### [19] [The Tail End](<https://waitbutwhy.com/2015/12/the-tail-end.html>)

*Wait But Why · Tim Urban · published unknown · ~5 min read*

**Summary sufficient** — A well-written reflective piece with an emotionally effective framing, but it has little connection to professional interests and the core idea can be grasped from the summary.

Tim Urban's personal essay counts remaining in-person time with parents, siblings and old friends. Using rough estimates (age 34, lifespan 90), he argues that most of that time is already used up because it was concentrated in childhood. He draws three takeaways: proximity matters, set priorities deliberately, and treat time with loved ones as precious.

*Critique:* The arithmetic is entirely personal and rests on arbitrary baselines. It assumes health and a 90-year lifespan, and ignores remote contact. It is a reflection, not research.

*Planned airtime share: {'news': 52, 'saved': 48, 'discovery': 0}. Planned about 2,100 words (roughly 14 minutes) against the 2,675 target, because the day is thin and padding was avoided. Saved coverage (~1,020 words, about 48%) falls slightly under the 55% preference because only one saved piece, the Anthropic paper, merits depth; the others are summary-level. News is mostly brief-based and grouped by theme to keep it short. No discovery items were supplied or planned.*
