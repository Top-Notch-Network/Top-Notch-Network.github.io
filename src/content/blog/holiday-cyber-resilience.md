---
title: "When the Office Closes, the Network Stays Open: Holiday Resilience Lessons from This Week's Cyber Alerts"
date: 2026-12-25
summary: "Australian agencies paused online portals for the holidays, CISA set a Dec 26 deadline for four exploited flaws, Portugal's CGD restored digital banking after four days, and USPS contained an intrusion. Six practical IT checks for the holiday break."
tags: ["Security", "ITSM", "Governance"]
cover: ./images/tnn-holiday-resilience-hero.png
coverAlt: "Black graphic with bold white text reading THE OFFICE CLOSES. THE NETWORK STAYS OPEN., with the word OPEN in crimson"
draft: false
author: "Top-Notch Network"
seoTitle: "Holiday Cyber Resilience: Lessons from This Week's Security Alerts"
seoDescription: "Australian agencies paused portals, CISA set a Dec 26 KEV deadline, CGD restored digital banking, and USPS contained an intrusion. Six holiday IT checks."
---

Holiday weeks are built for slowing down. Networks, public portals, and the attackers probing them do not take the week off. Over the last few days, four very different stories from three continents showed organizations making fast security and continuity calls in the middle of the holiday stretch.

Taken together, these events are less about any single bug and more about operational resilience: how systems behave when staffing is thin, how quickly teams can patch and verify cleanup, and how services can stay safe when nobody is sitting at their desk. Everything below is current as of Dec 24, 2026.

![Timeline of this week's holiday cyber resilience events from Dec 19 to Dec 24, 2026](./images/tnn-holiday-resilience-timeline.png)

## // 01 What happened this week

**1. Australian government agencies paused online portals for the holiday break (Dec 23).** Following advice from the Australian Signals Directorate (ASD) to reduce their attack surface while staffing levels are low, Australia's corporate regulator, the [Australian Securities and Investments Commission (ASIC), suspended online services until January 4](https://www.abc.net.au/news/2026-12-23/asic-government-agencies-offline-cyber-attack-holiday/107531722), alongside other agencies including the [Australian Taxation Office (ATO)](https://www.theguardian.com/australia-news/2026/dec/23/several-government-bodies-shut-down-online-services-over-christmas-break-amid-australias-cyber-attack-crisis). ASIC paused company registrations, register lookups, and document lodgements as a precaution—and waived late fees caused by the pause—after ASD reported a 70% jump in domestic cyber incidents since July 1 (from 639 to 1,089).

**2. CISA added four actively exploited flaws to its KEV catalog with a Dec 26 deadline (Dec 23).** On December 23, [CISA added four vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) under Binding Operational Directive (BOD) 26-04:

- **Quantum CatDV Server:** [Two zero-day flaws](https://www.securityweek.com/cisa-orders-urgent-fixes-for-two-quantum-catdv-zero-days/)—`CVE-2026-156441` (CVSS 9.1, missing authentication allowing remote attackers to create unauthorized administrator accounts) and `CVE-2026-156442` (CVSS 7.7, SQL injection)—fixed in version 10.8.1.
- **Six Apart Movable Type:** [Two exploited flaws](https://cryptobriefing.com/cisa-kev-movable-type-quantum-catdv/)—`CVE-2026-125615` (CVSS 9.8, OS command injection) and `CVE-2026-144980` (observable discrepancy in the Data API).

Federal civilian agencies were given until **December 26** to remediate—a three-day window right across the holiday. Just as important, Quantum noted that attackers created unauthorized admin accounts on vulnerable CatDV servers. Installing the patch closes the door, but it does not automatically remove accounts an attacker already created.

**3. Portugal's largest state-owned bank restored digital channels after four days offline (Dec 20–24).** After a cyberattack on December 20, Caixa Geral de Depósitos (CGD) took its website and mobile app offline as a precaution while keeping branch operations, ATMs, and card payments available. On December 24, [CGD restored its mobile app and online banking](https://eco.sapo.pt/2026/12/24/app-e-homebanking-da-caixa-ja-estao-disponiveis-apos-ciberataque/) (and told customers to update the app for security) and stated there was no evidence of customer data compromise or impact to customer accounts.

**4. The U.S. Postal Service confirmed a contained cyber incident (Dec 22).** Three days after a new extortion group calling itself "The Cabal" claimed on December 19 to have stolen internal databases, [USPS confirmed it detected suspicious server activity, contained the intrusion, and implemented remediation measures](https://cyberscoop.com/usps-confirms-cyberattack-the-cabal-extortion-group-data-theft/). USPS reported no indication of a widespread attack and kept holiday operations running. The extortion group's data-theft claims remain unverified.

## // 02 Why holiday weeks test IT resilience

None of these four events is identical, yet they point to the same set of realities for any organization running connected systems:

- **Attack surface matters most when monitoring is thinnest.** Taking non-essential portals offline—as ASIC did—is an unusual move, and it highlights a real trade-off: every public login page, API, or legacy web app left exposed over a long weekend is one more system that needs watching when fewer people are on shift.
- **Urgent patches arrive on the attacker's calendar, not yours.** A December 23 KEV listing with a December 26 deadline leaves no room to figure out who owns a server, where the vendor credentials live, or how to approve an emergency change.
- **Patching is not the same as cleanup.** Under BOD 26-04 and in Quantum's CatDV guidance, the lesson is clear: when an exploited flaw allows account creation or command execution, teams also have to check whether an attacker got in *before* the patch landed.
- **Containment works better when services are decoupled.** CGD's ability to keep ATMs, card payments, and branch services running while isolating its web and mobile channels shows the value of separating customer-facing front doors from core operations.
- **Confirmed facts and attacker claims are not the same thing.** Extortion groups routinely publish exaggerated or unverified claims to force a quick reaction. A calm, repeatable incident process lets teams investigate, contain, and communicate verified facts without chasing rumors.

## // 03 Six practical IT checks before a holiday break

You do not need a massive security team to borrow the best lessons from this week. Six straightforward IT and service-management checks go a long way before any holiday or long weekend:

![Six-card holiday readiness playbook covering public edge, patch plus persistence checks, on-call authority, decoupled containment, immutable backups, and verified communications](./images/tnn-holiday-resilience-checklist.png)

1. **Trim the public edge.** Review which web portals, admin panels, and remote-access endpoints truly need to be reachable from the internet while offices are closed. Pause, geo-restrict, or put behind VPN anything that can wait until staff are back.
2. **Patch exposed systems—and check for persistence.** Watch CISA's KEV catalog for anything internet-facing in your inventory. When a flaw allows account creation or command execution, pair the patch with an audit of admin accounts, active sessions, and recent config changes.
3. **Confirm who holds the escalation keys.** Write down one primary and one backup on-call contact, verify their phone numbers, and make sure someone on the roster has clear authority to isolate a host or pause a public portal without waiting for a committee.
4. **Know your containment seams.** Document how to take a public website, API, or single application offline cleanly without disrupting email, payments, or core internal operations.
5. **Verify backups before people log off.** Confirm that recent backups completed, that immutable or offline copies are intact, that more than one person knows how to restore them, and test a restore.
6. **Keep an incident update template ready.** If something does happen—or if an outside group makes a noisy claim—know who verifies the facts, who approves updates, and how you will reach staff or customers if primary tools are affected.

## // 04 How Top-Notch Network helps

At Top-Notch Network, we consult on IT, cybersecurity, and leadership so organizations can build steady systems and clear processes before an urgent alert arrives. That includes:

- **IT and security assessments:** identifying exposed portals, legacy software, and single points of failure across your environment
- **System administration and vulnerability management:** practical patching workflows, account hygiene, and post-patch verification habits
- **IT service management (ITSM) and incident readiness:** clear on-call ownership, emergency change paths, and containment runbooks
- **Resilience and governance advisory:** aligning backup, recovery, and communication plans with the way your team actually works

## Let's talk

If this week's alerts have you thinking about how your systems hold up when your team steps away—or what you would do if a critical patch dropped over a holiday weekend—we would be glad to talk it through. Reach out anytime at [contact@top-notchnetwork.com](mailto:contact@top-notchnetwork.com).

## Sources

Every claim above links to its source. Full list with dates checked is kept with this post.

- [ABC News: ASIC, government agencies to go offline to avoid cyber attack over holiday period, Dec 23](https://www.abc.net.au/news/2026-12-23/asic-government-agencies-offline-cyber-attack-holiday/107531722)
- [The Guardian: ATO among key government bodies to shut down online services over Christmas, Dec 23](https://www.theguardian.com/australia-news/2026/dec/23/several-government-bodies-shut-down-online-services-over-christmas-break-amid-australias-cyber-attack-crisis)
- [CISA: CISA Adds Four Known Exploited Vulnerabilities to Catalog, Dec 23](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog)
- [SecurityWeek: CISA Orders Urgent Fixes for Two Quantum CatDV Zero-Days, Dec 24](https://www.securityweek.com/cisa-orders-urgent-fixes-for-two-quantum-catdv-zero-days/)
- [Crypto Briefing: CISA adds four actively exploited flaws in Movable Type and Quantum CatDV to its KEV catalog, Dec 24](https://cryptobriefing.com/cisa-kev-movable-type-quantum-catdv/)
- [ECO: App e homebanking da Caixa já estão disponíveis após ciberataque, Dec 24](https://eco.sapo.pt/2026/12/24/app-e-homebanking-da-caixa-ja-estao-disponiveis-apos-ciberataque/)
- [CyberScoop: USPS confirms cyberattack after extortion group claims theft of customer, employee data, Dec 22](https://cyberscoop.com/usps-confirms-cyberattack-the-cabal-extortion-group-data-theft/)
