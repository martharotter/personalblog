# Transcript — 2026-12-17


## 0:00 Introduction

**Analyst:** Welcome to the briefing. It's a lighter day for your core domains, but three items earn real attention: Anthropic's report on scaling teams of agents, an AI screen that flagged a David Baker Nature paper for random-number-like data, and Google DeepMind's paper on AI in science. After those we cover a state attorneys general lawsuit, agent privacy risks and a governance framework for medical imaging AI.

**Editor:** The rest is quick hits. The recruitment-operation report, a handful of policy and security headlines, and two saved opinion pieces get a sentence or two each, and some items are left out.


## 0:41 Anthropic: 43,000 agents and the 'team scaling factor'

**Analyst:** Start with Anthropic's own post, Evidence from scaling agents at Anthropic, reference 1 in the show notes. The headline number is about 43,000 agents running concurrently in October 2026, against roughly 5,300 employees. That figure comes from Anthropic's own page and was checked against the primary. The post also says agents author over 90% of merged code changes, but only a secondary source supports that one.

**Editor:** So the scale claim is solid as a statement of what Anthropic says, and the code-authorship figure is softer. What's actually new here? Plenty of companies say agents write most of their code.

**Analyst:** The new part is what they call the team scaling factor. Across 14 internal tests, larger teams reached performance levels much faster. The example given is that a 100-agent team reached 95% of its final score about ten times faster than a 10-agent team. That reframes the question. It stops being whether agents can do a task and becomes how time-to-quality changes as you add agents. That framing is useful even if you distrust the numbers, because it's a measurement design you could borrow for your own multi-agent work.

**Editor:** And the numbers do deserve distrust. Everything is measured internally with no replication. Claude itself estimates the work durations, and the author concedes that volume overstates productivity. It's also a promotional post. A tenfold speedup in reaching 95% of a final score says nothing on its own about whether that final score is any good, and the ten-times figure is not independently checkable.

**Analyst:** For your life sciences interest, the post describes early tests in antibody design and microscopy, presented as showing benefits beyond AI R&D. These are not validated lab outcomes. Read them as a signal of where Anthropic wants to point agent teams, not as evidence that agent-designed antibodies work.

**Editor:** Reading advice, then: it's worth your time for the scaling factor method and the antibody-design test, with scepticism about the self-reported metrics. Take away the measurement approach, not a productivity number.


## 2:52 AI screen flags about 500 papers, including a Baker Nature paper, for random-number-like data

**Analyst:** Next, a research-integrity story. India Today's science desk, reference 2, reports that Blacklight Science, using an AI-assisted review of over a million papers, flagged about 500 whose reported numbers appear reproducible by pseudorandom number generators. Among them is a May 2026 Nature paper co-authored by David Baker, the Nobel winner.

**Editor:** The headline says AI flags fraud. Does the article actually say that?

**Analyst:** No, and that's the central tension. The body states that the patterns do not by themselves establish misconduct. Baker apologised and shared interim remeasured data. The article says his team is investigating, though whether he has opened a formal investigation is unconfirmed. There are two other threads. Ole Kiehn reportedly acknowledged that a random number generator overwrote original data in his Nature Communications paper, and Dan Elton independently found similar anomalies.

**Editor:** The Kiehn acknowledgment is the interesting detail, because it suggests a mechanical explanation exists in at least one case. But that tells us nothing about the other roughly 500, so I'd resist generalising from it in either direction.

**Analyst:** Agreed. The methodology is unpublished and no primary report is linked. Coverage is mostly Indian and tech outlets, with no independent expert reaction. So the claim rests on a startup's unpublished screening plus statements from the people involved. If Blacklight publishes its method and it holds up, it could affect trust in structural biology and protein design data, which is why this sits close to your area.

**Editor:** My advice: read it for the story, but hold off on conclusions about any specific structural biology or protein design dataset until the method is out. If you track one thing, track whether that report appears.


## 4:44 Google DeepMind's 'AI in science: early insights'

**Analyst:** Third lead item, reference 3: Tyler Cowen on Marginal Revolution, quoting the abstract of Google DeepMind's paper AI in science: early insights. It draws on about 1 million Gemini interactions, over 185,000 Antigravity agent trajectories, a database of more than 22,000 specialised AI tools and a survey of more than 1,600 scientists.

**Editor:** That's a big dataset, but the usage logs come from Google's own products, so it describes Google's users, not science as a whole.

**Analyst:** Right. The paper reports broad adoption across tasks and subfields. The Google blog puts it at 54% of scientific tasks. It also reports complementarity between LLMs, agents and specialised tools, and self-reported savings of about 8 hours a week, which we couldn't verify. The more interesting claim is that bottlenecks are shifting downstream toward verification. If generating analyses gets cheap, checking them becomes the limiting step.

**Editor:** That sits well beside the Blacklight story, although the paper doesn't make that link. Cowen's post adds nothing beyond the abstract, so skip it and skim the full paper, focusing on the task-level breakdowns and the verification-bottleneck discussion.


## 6:03 State attorneys general say existing law already covers frontier AI

**Analyst:** Now to law. TechCrunch's Rebecca Bellan, reference 4, reports that bipartisan state attorneys general have sued major US and Chinese AI firms in federal court. Their argument is that no new legislation is needed. Existing doctrines, namely public nuisance, negligence, abnormally dangerous activity and COPPA, already cover frontier AI harms.

**Editor:** And what remedy are they seeking? That's where this gets aggressive.

**Analyst:** A halt to new high-risk AI development and release until independently verified safe, plus independent evaluators and incident disclosure. The complaint's allegations, such as tiny safety teams and undisclosed breaches, are unproven, and Anthropic disputes the claims. Verification could confirm that this is the AGs' stated position, but not the full defendant list or the bipartisan makeup, so treat those details as reported rather than confirmed.

**Editor:** The limits matter. This reports allegations and does not assess whether untested legal theories will succeed. Most named companies had not commented, and the framing of industry regret is the author's opinion. Even so, it's worth reading for the legal theory. If tort doctrines like negligence and abnormally dangerous activity get applied to AI products, that could shape liability for health applications too.


## 7:25 AI agents build personal dossiers in four hours for about $16

**Analyst:** Reference 5: CBC News, by Kevin Maimann, on a pre-print from ETH Zürich, Cedar Research and METR. AI agents built dossiers on volunteers from public sources in about four hours, at roughly US$16 each. The authors say private investigators averaged US$72 an hour and solved fewer questions.

**Editor:** The error rate seems the more telling number.

**Analyst:** Yes. Participants found almost all dossiers contained at least one error, and 13% of 366 wrong claims could cause major harm. So it's cheap, and wrong in ways that matter. Experts quoted say practical obscurity is being eroded.

**Editor:** The caveats are substantial. The pre-print is unnamed and unlinked, and not peer-reviewed. The volunteer sample is small, and the cost comparison is the authors' own, without like-for-like error rates for human investigators. The government surveillance and encryption remarks are speculative. Skim the CBC piece, and find the pre-print if agent privacy matters to your health-data work.


## 8:31 A governance framework for medical imaging AI in Australia

**Analyst:** Reference 6: News-Medical, by Dr Priyom Bose, summarising a PLOS Digital Health study. It reviewed 156 documents from 2018 to 2025 and proposes a non-binding governance framework for task-specific AI in Australian medical imaging. The framework links ethics, lifecycle checkpoints and Australian regulation, including the Privacy Principles, the My Health Records Act and TGA rules for software as a medical device.

**Editor:** Any evidence it works?

**Analyst:** None yet. It's conceptual and untested, pilots are proposed but not reported, and transferability beyond Australia is limited. The original paper wasn't read, and the summary doesn't say how requirements would be measured or weighted. Skim it only if you want a comparison point against the EU AI Act and MDR.


## 9:27 Anthropic disrupts a deceptive Russian recruitment operation

**Analyst:** Reference 7 is Anthropic's own report on disrupting a deceptive recruitment operation. Anthropic says a Moscow-fronted operation, Skala Technologies, tracked as GTG-23003, used Claude to recruit vulnerable foreign nationals into Russian military contracts under deceptive terms. Claude was used for a CRM, scripts, routing, payroll and a surveillance app. Reported figures are about 190 recruits in the pipeline, 61 processed for visas and at least 15 arrived in Russia. Anthropic says it banned the accounts and shared indicators.

**Editor:** It's self-reported, the underlying records aren't shared, and some financial claims are unconfirmed even by the authors. The text is truncated, and the closing call for industry collaboration doubles as corporate positioning. It's a useful misuse case study but peripheral to your domains, so skim only the key findings.


## 10:23 Quick hits: AI forecasts, FDA-style AI agency, bank cyber threats

**Analyst:** Three quick hits. First, a Ground News newsletter brief, reference 9. According to that brief, an Anthropic co-founder predicts AI progress in 2027 could feel ten times this year's, and Elon Musk agrees. We saw only the brief, and it offers no supporting evidence.

**Editor:** Second, CNBC's Justin Papp, reference 8. Representative Greg Landsman plans to introduce the FAIR Act, creating an FDA-like agency with five Senate-confirmed commissioners to license general-purpose AI models, with civil penalties up to $10 million. It's not yet introduced, there's no bill text, and similar proposals have failed.

**Analyst:** Third, Mint, relaying Business Insider and Group-IB, reference 10. It reports AI-agent intrusions involving 10 banks and 16 payment firms since September, with six banks and nine payment firms confirmed compromised. The figures are third-hand, server counts show capability rather than malicious use, and the keep-cash-handy framing is alarmist. The headlines are enough for all three.


## 11:29 Saved: Applebaum on Trump and Putin; Cowen's Isaacson conversation

**Editor:** Two saved items. Anne Applebaum in The Atlantic, reference 11, argues that Trump's G20 remarks echoed Russian propaganda and that US policy encourages Putin to keep fighting. It's one-sided opinion, and the provenance of the casualty data is unverified.

**Analyst:** Tyler Cowen's post on his Walter Isaacson conversation, reference 12, is a promotional teaser that touches on AI research tools at Boswell and Co. Skip both unless you follow Ukraine policy or Isaacson's biographies. The Atlantic column is clear if you want the argument. The Kyiv missile attack and Macron's Freyja remarks appeared only in newsletter briefs and were left out.


## 12:08 Best reading

**Editor:** Best use of your reading time, in order. First, Anthropic's scaling post, reference 1. It's a rare quantitative look at multi-agent scaling, with an antibody-design test relevant to life sciences. Read it with the self-reporting caveats in mind.

**Analyst:** Second, the India Today piece on Blacklight and the Baker paper, reference 2. It's a potentially significant research-integrity story touching structural biology and AI in science, but wait for the method to be published before drawing conclusions. Third, the DeepMind paper behind reference 3. Skim the full paper rather than the blog post, for the task-level breakdowns and the shift toward verification bottlenecks. If you have time left, the TechCrunch piece on the state attorneys general is worth reading for the liability theory.


## 12:57 Close

**Editor:** That's the briefing. Everything else today can stay at headline level.

**Analyst:** Full references are in the show notes. Thanks for listening.
