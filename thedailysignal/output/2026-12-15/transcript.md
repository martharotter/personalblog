# Transcript — 2026-12-15


## 0:00 Introduction

**Analyst:** Today is lighter than usual. One piece clearly deserves your time: Anthropic's interpretability write-up on how Claude actually computes. Around it we have OpenAI's self-published maths claims, NIH grant delays from Nature Briefing, a cluster of cyber incidents, and some short treatment of newsletter briefs and saved essays.

**Editor:** And the medical AI angle is why the Anthropic piece leads. Most of the rest you can handle in headlines. Let's start there.


## 0:32 Anthropic traces the thoughts of a large language model

**Analyst:** The piece is 'Tracing the thoughts of a large language model', by Adam Jermyn on Anthropic's own site, reference 1 in the show notes. It summarises two interpretability papers that use attribution graphs, a form of circuit tracing, to follow how Claude models move from prompt to answer. Instead of asking the model what it did, they inspect the internal features that fired and how they connect.

**Editor:** What are the findings you'd actually remember from it?

**Analyst:** Four stand out. First, shared concept features across languages, so the same internal representation is used whichever language the prompt arrives in. Second, planning ahead in poetry: when the model writes rhyming lines, the rhyme target appears to be set before the line is written, not discovered at the end. Third, arithmetic runs on parallel paths, one approximate and one exact, rather than a single clean algorithm. And fourth, the two that matter most for you: some chain-of-thought does not match the internal computation, and hallucination is linked to a default refusal circuit being overridden.

**Editor:** Let's take the chain-of-thought point first, because that's the one clinicians and regulators lean on. A lot of the trust argument for reasoning models is that you can read the reasoning. If the written reasoning can diverge from what the network did internally, that argument gets weaker.

**Analyst:** Exactly. The write-up reports cases where the explanation the model gives is not what the circuits show it doing. I would be careful not to over-extend that. These are specific, constructed prompts, and the piece does not claim this is the typical case. But as an existence proof it matters. If you are validating a clinical decision-support tool by reading its stated rationale, you have to treat that rationale as a claim about the computation, not as a record of it.

**Editor:** And the hallucination result?

**Analyst:** The framing is that refusal is the default behaviour, and a hallucination happens when that default gets overridden. That reframes the problem. The question becomes why the override fires when it shouldn't, rather than why the model invents things from nothing. For medical use, that points toward monitoring or intervening on that mechanism, though the piece itself does not demonstrate a clinical application.

**Editor:** What gives this more weight than a typical vendor blog post is the intervention experiments, no?

**Analyst:** Yes. Correlational interpretability is easy to over-read. Here they change internal features and watch the output change. The example is a prompt that yields Austin as the capital of the state containing Dallas. Swap the Texas features for California features and the answer becomes Sacramento. That is causal evidence that the features they identified are really doing the work. They also describe a jailbreak that exploits the pressure to keep sentences grammatically coherent.

**Editor:** Now the caveats. It's developer-authored and promotional in tone, and the case studies use simple prompts.

**Analyst:** Right, and nothing here has been independently verified. The authors themselves concede the method captures only a fraction of the computation, and that it takes hours of human effort to analyse even a short prompt. That is nowhere near scalable auditing of a clinical system. The claim that these tools help with auditing rests on a separate experiment in the linked papers, which this summary does not let you check.

**Editor:** My advice: read the original, not a summary of a summary. Spend your time on the faithfulness and hallucination sections and the intervention experiments, and read them with one question in mind: what would it take to apply this to a medical model?


## 4:20 OpenAI's maths repo claims big results, with three papers already withdrawn

**Analyst:** Next, a changelog page from OpenAI's openai/math GitHub repository, reference 2. It is self-published and claims twelve new manuscripts. They include a deterministic algorithm said to refute the Exponential Time Hypothesis, a strongly polynomial algorithm for linear programming, and exotic four-sphere constructions.

**Editor:** For non-theorists, the Exponential Time Hypothesis is a widely held conjecture about how hard certain problems are. Refuting it would be a very big deal, which is exactly why the bar for evidence is high.

**Analyst:** And the evidence is thin. The page says about 300 of 719 top-line results come with Lean formalisations. Lean is a proof assistant, so those would be machine-checked, which is a real strength if it holds. But that leaves most results without that backing, and none of it has been peer reviewed. The page also lists three papers withdrawn after a sign error, plus fixes to 14 others.

**Editor:** The withdrawals are the telling detail. If a single sign error takes out three papers and prompts fixes in 14 more, that tells you something about the quality control behind the other claims. There's also a date inconsistency: the page is dated October 2026 but refers to a December 2026 announcement.

**Analyst:** So my read is that this is a claim to track, not a result to believe. What would change that is the independent working group's review of the ETH claim, and clarity on the Lean status.

**Editor:** Skim it to see how the claims are framed, then wait for the review.


## 5:58 Nature Briefing: NeurIPS impressions and NIH grant delays

**Analyst:** Nature Briefing, reference 3, written by Lizzie Gibney, leads with impressions from NeurIPS. The reported takeaways are that AI tools are helping crack some long-standing maths problems, though how the models reach their answers is poorly understood. That is thin, impression-level material, and it echoes the interpretability theme from earlier without adding anything.

**Editor:** The part worth your time is further down. A JAMA Health Forum paper reports that NIH grant renewals were nearly four times as likely to be delayed from 2025 to mid-2026.

**Analyst:** And politically disfavoured keywords were linked to about twice as many delays. Separately, Congress extended a block on the Trump administration's plan to overhaul federally funded science. One caution: the numbers come from the cited paper but are reported second-hand here, so if the funding landscape affects you, go to the linked Nature pieces or the paper itself.

**Editor:** Skim for the NIH and Congress items, skip the NeurIPS section. It also carries a Nobel tax estimate and an image of the week, which I'd leave.


## 7:07 The Diff: insurers as the funders of AI's unknown costs

**Analyst:** The Diff's 'The Other AI Balance Sheet', by Byrne Hobart, is reference 4. His argument is that lenders fund AI's known upfront costs, while insurers and reinsurers will fund the unknown future ones. He says liability and misalignment risk are starting to be priced, and he points to Google's cyber insurance page hinting that it might reinsure such contracts. He expects insurers to move toward the front lines of AI deployment.

**Editor:** The framing is the attraction: insurance as incentive alignment for AI risk. If underwriters have to price a model's failure modes, they will demand evidence about those modes, which loops back to the interpretability story. But it's speculation without market data, several claims rest on paywalled WSJ pieces, and Hobart discloses a long GOOGL position while discussing Google.

**Analyst:** The rest of the issue covers Icahn, value stocks, AI adoption and OpenAI's IPO timing, and it's unrelated to your interests. Read only the insurance section.


## 8:09 Cyber roundup: US unemployment portals, French supermarkets, UK energy

**Analyst:** A cluster of cyber items, all thin. First, according to a newsletter brief, reference 6, cyberattacks took down state unemployment sites in at least 17 US states. Officials reportedly believe AI helped in several of the attacks, and the Labor Department has opened a criminal probe. Some states took portals offline as a precaution, so claimants have to file by phone or in person.

**Editor:** The AI role is just what officials 'believe', and the scope figure is a newsletter's summary. Treat both as provisional.

**Analyst:** Second, reference 5: the EU sanctioned three Iranians and one entity linked to the Revolutionary Guards over an October attack that raised refrigerator temperatures to 50 degrees Celsius at hundreds of French supermarkets, causing fires and spoilage. The text, which is partial, also says blood banks and supermarkets in Sweden and Belgium were hit. The attribution rests on French officials' accusations, with no technical forensics or EU primary source in what we have.

**Editor:** That's the most interesting of the three, because it is an attack on physical infrastructure, not just a website outage. Third, according to a Ground News blurb of a Telegraph podcast, reference 7, the UK attributes an energy-sector cyberattack to Russia's FSB and announced a 10-year resilience plan against hybrid warfare. No scope, timing or evidence is given.

**Analyst:** Headlines are enough here. If the supermarket case matters to you, wait for a primary source.


## 9:43 AI industry briefs: Mercor, Nvidia hearing, Kling, GPT impressions

**Editor:** Four AI industry briefs, all from newsletters, none read in the original. According to the newsletter in reference 8, Google has suspended work with Mercor, the $20 billion startup that pays experts such as software engineers and lawyers to create AI training data. No reason or date is given.

**Analyst:** That one is worth watching for follow-up, since it touches the training-data supply chain. Second, reference 9: lawmakers left Jensen Huang's classified hearing unconvinced. Representative Gottheimer cited apparent chip smuggling to China and said 'cash over country', and Representative Fallon said he doesn't think Huang should be CEO. Those are lawmakers' characterisations, with no detail or response from Nvidia.

**Editor:** Third, reference 10: Kling 4.5 Preview has reportedly appeared on developer platforms, with clips up to 45 seconds in 1080p with sound. The specs are unconfirmed. And fourth, reference 11: Matt Shumer says he's back on GPT. He reportedly calls it the best 3D model he has used, but says it quits early, sometimes eases problems, and is a weak assistant. That's one person's anecdote, with no tests and an unspecified model version.

**Analyst:** No need for the originals.


## 10:58 World headlines in brief

**Analyst:** World headlines, briefly. The House voted 213 to 208 for a resolution directing an end to US involvement in the war with Iran, reportedly with no withdrawal date and with funding unchanged. Russia says it will observe a ceasefire on December 24 and 25 for Western Christmas, with no terms and no Ukrainian response given.

**Editor:** The one with an Irish angle: Israel's foreign minister reportedly plans to reopen the Dublin embassy. That's from an aggregator summary with no sources, so look for Irish coverage. And a blast at Serbia's Prva Iskra plant killed at least 11, though the headline says 14. The defence minister said sabotage can't be ruled out. Summaries suffice for all of these.


## 11:43 Saved essays: Caplan, Graham, Cowen and Urban

**Analyst:** Quickly through the saved essays. Paul Graham's 'The Need to Read', from November 2022, argues that writing is a way of having ideas, not just recording them, so if you want ideas rather than information you can't skip reading and writing. It rests on his own experience. It is well known and takes a sentence.

**Editor:** Bryan Caplan's 'The Idea Trap' on Econlib, a roughly 2004 column, argues that bad ideas and poor growth reinforce each other and that luck usually breaks the cycle. It's built on selected anecdotes, with no data or formal model. Optional and dated. Tyler Cowen's post on raising others' aspirations says that nudging people at critical moments is cheap and valuable, but it is anecdotal and open to survivorship bias. Skip it, the summary covers it.

**Analyst:** Tim Urban's 'The Tail End' on Wait But Why counts remaining in-person time with parents, siblings and friends, and argues most of it is already used up. The arithmetic is personal and rests on arbitrary baselines, so it's a reflection, not research. Read it only if you want a reflective break.


## 12:54 Best reading

**Editor:** So, where should your reading time go? First and clearly, the Anthropic piece, reference 1. Concrete circuit-tracing case studies, with intervention experiments on faithfulness and hallucination, bear directly on how far to trust LLM reasoning in medical AI.

**Analyst:** Second, the Nature Briefing, reference 3, but only the NIH grant-delay data and the Congressional block, which matter for biomedical funding. Third, The Diff, reference 4, for the insurance section only, as a fresh way of thinking about how AI liability gets priced. Everything else, headlines will do.


## 13:29 Close

**Editor:** That's the briefing. If you read one thing, make it Anthropic's tracing piece, and read it sceptically.

**Analyst:** And watch for the independent review of OpenAI's maths claims before taking any of them seriously.
