---
title: "People in Control: What This Week's AI Governance Push Means for Your Technology"
date: 2026-12-18
summary: "In one week, the EU, the UK, OpenAI, and the G20 all put the same idea on the table: people must stay in control of AI. Here's what was proposed, what's still undecided, and practical IT steps to keep a human in charge of the AI you already use."
tags: ["AI", "Governance", "Leadership"]
cover: ./images/tnn-control-hero.png
coverAlt: "Black graphic with bold white text reading AI CAN ASSIST. PEOPLE STAY IN CONTROL., with the word CONTROL in crimson"
draft: false
author: "Top-Notch Network"
seoTitle: "People in Control: This Week's AI Governance Push Explained"
seoDescription: "The EU, UK, OpenAI, and G20 all focused on human control of AI this week. What was proposed, what's undecided, and practical IT steps to take now."
---

Most weeks, AI news is about what the technology can do next. This week, the loudest story was about who stays in charge of it. Within a few days, the European Commission, the UK government, and OpenAI all put forward ideas built around the same principle: AI can assist, but people must stay in control. At the G20 summit, leaders disagreed on how far global AI rules should go.

None of this is law yet, and the positions differ a lot. But together they show where expectations are heading, for governments, for AI companies, and for any organization that already lets AI tools touch its data and decisions. Everything below is current as of Dec 17, 2026.

## // 01 What happened

**1. The EU proposed that algorithms should not decide dismissals or significant discipline (Dec 15).** The European Commission [proposed the Quality Jobs Act](https://employment-social-affairs.ec.europa.eu/news/commission-proposes-quality-jobs-act-strengthen-workers-rights-and-give-businesses-clearer-rules-2026-12-15_en), which includes rules for what it calls "human-centric algorithmic management." Under the proposal:

- Algorithms could not decide whether to dismiss a worker or impose significant disciplinary measures. Those decisions would stay with a person.
- Workers could ask for an explanation of major decisions made using algorithms and request a human review without undue delay.
- Employers could not use these tools to process workers' brain data, infer sensitive personal information, or predict how individual workers might behave or use their rights.

The Commission estimates about 48 million EU workers are already subject to intensive algorithmic management, meaning software that tracks, assigns, and evaluates their work. In [her remarks](https://ec.europa.eu/commission/presscorner/detail/en/speech_26_2839), Executive Vice-President Roxana Mînzatu gave a simple example: a conveyor belt breaks for twenty minutes, a worker packs fewer parcels, and the system cuts his score and his bonus. "The system counted the parcels. It missed the reality of the day."

**2. The UK set out four guardrails for "Trusted AI" (Dec 15) and published its ten-year plan (Dec 17).** The UK government [named four principles](https://www.gov.uk/government/news/prime-minister-plan-for-britain-will-treat-ai-as-foundational-to-the-economy) it will champion at home and abroad: human control (people can spot when AI goes wrong and step in), transparency (risks are shared and incidents reported quickly), independent verification (outside experts can check how risks are managed), and keeping AI away from those who would do harm. It also said that when AI plays a material part in an important public-service decision, people should know it was used, get an explanation they can understand, and be able to reach someone who can fix a mistake. The [No 10 announcement of the plan on Dec 17](https://www.gov.uk/government/news/prime-minister-launches-hope-for-britain-a-ten-year-plan-to-put-people-and-places-back-in-control) also promises a public register of every AI tool the police use.

**3. OpenAI asked for a new US agency to oversee the most powerful AI (Dec 14 to 15).** After raising the idea with world leaders on the sidelines of the G20, OpenAI's leaders took it to Washington. In [its own post](https://openaiglobalaffairs.substack.com/p/advancing-at-the-pace-of-human-control), OpenAI said "AI should advance only as fast as people can control it," and proposed a federal agency that would set limits on the capabilities of the most powerful AI systems, require safety checkpoints before going beyond them, and have authority to inspect AI development directly or through independent experts. It also proposed a companion international body to work on common safety standards ([Axios](https://www.axios.com/2026/12/15/exclusive-openai-pitches-new-federal-global-ai-agencies), [AP](https://apnews.com/article/ai-regulation-trump-congress-openai-14e2ef3f802a02e266c9feddda746e7a)).

**4. At the G20, the US rejected a global rulebook but left the door open to guardrails (Dec 15).** [AP reports](https://apnews.com/article/trump-g20-energy-production-ai-352bf4ae9f84a5f7ffdd1d71f727cd84) that President Trump said he "totally rejects" any broad global regulatory regime for AI, while saying he was open to discussing guardrails with China and perhaps other countries. Several other leaders at the summit pressed for stronger safeguards.

![Timeline of this week's AI governance news: Dec 14 OpenAI raises its proposal at the G20, Dec 15 EU Quality Jobs Act proposal, UK Trusted AI guardrails, and the US position at the G20, Dec 17 UK ten-year plan published.](./images/tnn-control-timeline.png)

## // 02 Why it matters

Strip away the politics and these proposals share three ideas.

- **A person owns the decisions that matter.** The EU would require it for firing and discipline. The UK wants someone reachable who can correct a mistake. OpenAI wants humans to decide whether and how AI research moves forward.
- **You should be able to explain what the AI did.** The EU proposal gives workers a right to an explanation. The UK wants explanations people can understand and quick reporting when things go wrong.
- **Someone outside should be able to check.** Both the UK guardrails and OpenAI's proposal lean on independent experts to verify that risks are being managed.

What's still undecided matters too. The EU proposal now goes to the European Parliament and member governments, and once adopted, countries would have two years to put it into national law. OpenAI's agency would need Congress, and AP notes there is little consensus on how to proceed. And at the G20, the US and other leaders were divided. So there's no new compliance deadline today. What there is, is a clear direction. Customers, staff, partners, and regulators are increasingly going to ask the same question: when your AI makes a call, who can see it, explain it, and stop it?

> The question is no longer only what AI can do. It's who can see it, explain it, and stop it.

## // 03 What to do now

These are practical IT steps, not legal advice. They line up with the shared ideas above and with the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), a free, voluntary US framework many organizations already use.

1. **Make a list of the AI you already use.** Include chat assistants, AI features switched on inside existing software, scheduling and monitoring tools, and any AI agents with access to email, files, or systems. You can't keep control of tools you don't know about. The UK's promised public register of police AI tools is the same idea at a national scale.
2. **Mark the decisions that need a person.** For each tool, note whether it only suggests or actually acts. Anything that affects someone's job, pay, access, money, or safety should end with a named person approving it.
3. **Give AI tools their own limited access.** Run agents and automations under their own accounts, not a shared admin login, with only the permissions they need. That makes it possible to see what they did and to switch them off without breaking everything else.
4. **Keep records you can explain.** Turn on logging for AI actions and approvals, and keep it somewhere the AI tool itself can't change. If someone asks why a decision was made, you want an answer that doesn't start with "the system decided."
5. **Build in a stop button.** Know how to pause or disable each AI tool quickly, who is allowed to do it, and what the manual fallback is. Practice it once.
6. **Plan for mistakes.** Decide how people can flag an AI error, who reviews it, and how fixes are tracked. Treat AI problems like any other incident in your IT service management process.
7. **Get a second set of eyes.** Have someone outside the team that runs a tool review its access, logs, and approval steps once a year or when it changes.

![Checklist titled Keep people in control: list your AI, mark human decisions, limit access, log and explain, build a stop button, plan for mistakes, get a second set of eyes.](./images/tnn-control-checklist.png)

## // 04 How to stay ahead

- **Watch the EU proposal.** It still has to pass the European Parliament and member governments, and details can change along the way. If you have staff or customers in the EU, it's worth tracking.
- **Watch for the UK's AI standards.** The UK says its AI Security Institute has published first drafts of three voluntary technical standards to put its four guardrails into practice, offered for consultation with international partners.
- **Watch Washington and the states.** OpenAI said it will keep working with California and other states whether or not Congress creates a new agency.
- **Revisit your AI list every quarter.** New AI features show up inside existing software all the time, often switched on by default. A short quarterly review keeps your list, permissions, and approval steps current.

## How Top-Notch Network helps

Top-Notch Network exists to elevate those who elevate the world. As AI becomes part of everyday systems, that means helping organizations use it with confidence and keep people in charge:

- **AI and automation consulting:** AI stewardship and automation strategy, including inventories of AI tools and where human approval belongs
- **Security and process governance:** reviews of access, logging, and approval steps, plus IT service management processes for handling AI incidents
- **Organizational governance advisory:** clear ownership and oversight for the technology decisions that matter

## Let's talk

If this week's news has you wondering where AI is already making decisions in your environment, or how you'd stop it if you needed to, we'd be glad to talk it through. Reach out anytime at [contact@top-notchnetwork.com](mailto:contact@top-notchnetwork.com).

## Sources

Every claim above links to its source. Full list with dates checked is kept with this post.

- [European Commission: Commission proposes Quality Jobs Act, Dec 15](https://employment-social-affairs.ec.europa.eu/news/commission-proposes-quality-jobs-act-strengthen-workers-rights-and-give-businesses-clearer-rules-2026-12-15_en)
- [European Commission: Remarks by Executive Vice-President Mînzatu on the Quality Jobs Act, Dec 15](https://ec.europa.eu/commission/presscorner/detail/en/speech_26_2839)
- [GOV.UK: Plan for Britain will treat AI as foundational to the economy, Dec 15](https://www.gov.uk/government/news/prime-minister-plan-for-britain-will-treat-ai-as-foundational-to-the-economy)
- [GOV.UK: Prime Minister launches Hope for Britain, a ten-year plan, Dec 17](https://www.gov.uk/government/news/prime-minister-launches-hope-for-britain-a-ten-year-plan-to-put-people-and-places-back-in-control)
- [OpenAI Global Affairs: Advancing at the Pace of Human Control, Dec 15](https://openaiglobalaffairs.substack.com/p/advancing-at-the-pace-of-human-control)
- [Axios: OpenAI pitches new federal, global AI agencies, Dec 15](https://www.axios.com/2026/12/15/exclusive-openai-pitches-new-federal-global-ai-agencies)
- [AP: OpenAI's leaders are pushing for a new federal agency to regulate AI tech, Dec 15](https://apnews.com/article/ai-regulation-trump-congress-openai-14e2ef3f802a02e266c9feddda746e7a)
- [AP: Trump says he's open to AI guardrail talks but rejects establishing broad global regulation, Dec 15](https://apnews.com/article/trump-g20-energy-production-ai-352bf4ae9f84a5f7ffdd1d71f727cd84)
- [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
