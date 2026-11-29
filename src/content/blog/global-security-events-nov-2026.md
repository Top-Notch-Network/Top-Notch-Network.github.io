---
title: "From SAP to the Cyber Front Lines: The Security Events Leaders Should Know This Week"
date: 2026-11-29
summary: "A busy stretch for security: an SAP flaw confirmed as exploited, newer attacks on Drupal and WordPress sites, and known or suspected war-linked hacking aimed at ships, supermarkets, and utilities. Here's what happened and calm, practical steps for leaders and IT teams."
tags: ["Security", "Governance", "Leadership"]
cover: ./images/tnn-global-hero.png
coverAlt: "Black graphic with bold white text reading Patch fast. Disconnect the rest. Verify first., with the word Verify in crimson"
draft: false
author: "Top-Notch Network"
seoTitle: "SAP, Drupal, WP Rocket & War-Linked Hacks: Security Events to Know"
seoDescription: "An exploited SAP flaw, new Drupal and WP Rocket attacks, and suspected war-linked hacks on ships and utilities. What happened and practical steps for leaders."
---

The last two weeks have been a busy stretch in security. A year-old SAP flaw was confirmed as exploited, newer attacks hit popular website platforms, one within a day of its patch, and governments kept warning about hacking known or suspected to be tied to the conflict involving Iran, aimed at ships, supermarkets, and utilities.

None of this calls for panic. Most of these events share the same root causes: systems that missed a patch, and equipment reachable from the internet that didn't need to be. Here's a plain-language look at what happened and the steps that help most.

## // 01 What happened

**The SAP event.** On Nov 20, the US Cybersecurity and Infrastructure Security Agency (CISA) [added](https://www.cisa.gov/news-events/alerts/2026/11/20/cisa-adds-four-known-exploited-vulnerabilities-catalog) an SAP NetWeaver Enterprise Portal flaw, CVE-2025-42884, to its Known Exploited Vulnerabilities (KEV) catalog, meaning it has evidence of real-world attacks. [SecurityWeek reports](https://www.securityweek.com/sap-netweaver-cisco-expressway-flaws-exploited-in-attacks/) that the flaw is rated medium (CVSS 6.5), can let an attacker who isn't logged in leak or modify server information, and was patched in SAP's November 2025 updates. The same CISA update also flagged exploited flaws in Cisco Expressway, VMware vCenter, and Apache Roller.

The lesson: a "medium" rating doesn't mean low priority once attackers start using a flaw, and a patch released a year ago only helps if it was installed.

**Newer events since SAP.** Several confirmed events have followed:

- **Drupal websites (Nov 19 onward).** Drupal rated its installer flaw, CVE-2026-132165, "highly critical" and later [said](https://www.drupal.org/sa-core-2026-017) it had received a report of exploitation on live sites as early as Nov 19, one day after the fix. It can lead to a site takeover or remote code execution. CISA added it to KEV on Nov 24. A second, related takeover flaw, CVE-2026-136716, is also [being exploited](https://www.bleepingcomputer.com/news/security/drupal-warns-of-new-access-bypass-flaw-exploited-in-attacks/), and CISA added it on Nov 27. Drupal warns that any site that left its installer reachable after the first fix may still have been compromised.
- **WordPress sites using WP Rocket.** The plugin's maker [says](https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/) CVE-2026-125812 lets an attacker run code on affected sites without logging in, with active automated exploitation attempts reported. It's fixed in version 3.24.2, released Nov 19.
- **Business and building systems (Nov 25).** CISA [added 10 exploited flaws](https://www.cisa.gov/news-events/alerts/2026/11/25/cisa-adds-10-known-exploited-vulnerabilities-catalog) in one day, including Danfoss AK-SM 800A refrigeration controllers, Mitel MiCollab collaboration software, HPE Juniper Session Smart routers, and Vates Xen Orchestra.
- **Mapping servers (Nov 27).** CISA [added](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog) two exploited GeoServer flaws. The GeoServer project [advises](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) updating to 3.0.2, 2.28.6, or 2.27.7.

![Timeline titled Two weeks of confirmed events, from Equinor detecting an attack on Nov 17 to CISA adding GeoServer and a second Drupal flaw to its exploited list on Nov 27](./images/tnn-global-timeline.png)

## // 02 The war's cyber front

Alongside these everyday vulnerabilities, governments and reporters are tracking hacking that is tied to, or being investigated for links to, the conflict involving Iran, with infrastructure as the main target:

- **US officials' view.** In [written testimony](https://homeland.house.gov/wp-content/uploads/2026/11/2026-11-18-HRG-Testimony-Mullin.pdf) to the House Homeland Security Committee on Nov 18, the Department of Homeland Security said Iranian government cyber actors and pro-Iran cybercriminals have targeted US critical infrastructure since February, increasingly in transportation, healthcare, water, energy, and financial services. It noted these operations have historically had localized, minimally disruptive effects on poorly secured industrial devices, but that weak cyber hygiene could lead to bigger consequences.
- **Ships at sea.** On Nov 24, [NPR reported](https://www.npr.org/2026/11/24/nx-s1-6052994/hack-commercial-vessels-iran) that the US government has intelligence suggesting up to 50 commercial vessels were recently compromised, activity officials are investigating as potentially linked to Iran. According to a US official, attackers used known vulnerabilities in Fortinet FortiGate firewall and VPN devices. The FBI and Coast Guard said there were no current reports of operational disruptions, danger to crews, or environmental impacts. The official called them "not sophisticated attacks" that "could be mitigated with some pretty basic cyber hygiene."
- **Supermarket refrigeration.** On Nov 9, [France attributed](https://therecord.media/france-blames-iran-for-fridge-cyberattacks) an October attack on refrigeration systems at around 700 French grocery stores to a cyber unit of Iran's Islamic Revolutionary Guard Corps, citing extensive food losses and at least 15 fires. Iran routinely denies conducting such operations. A second wave in early November, which France's report did not address, hit businesses in at least 11 European countries. CISA and partner agencies issued a [fact sheet](https://www.cisa.gov/news-events/news/cisa-fbi-hhs-usda-and-dot-urge-critical-infrastructure-strengthen-industrial-refrigeration-and-cold) on Nov 5 warning of ongoing activity against refrigeration and cold-chain systems, and Singapore's Cyber Security Agency [noted](https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-014/) that weak or default passwords and outdated software were identified as potential weaknesses.
- **Water and energy controllers.** A joint US [advisory](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-097a), last updated in July, warns that Iranian-affiliated actors have disrupted internet-exposed industrial controllers in water, energy, and local government systems.
- **Elsewhere.** In the Russia-Ukraine war, Ukraine's air force said on Nov 1 that its air alert app had been [compromised](https://www.cnbc.com/2026/11/02/russia-ukraine-cyberattack-zelenskyy-putin.html) to send false nuclear and chemical warnings, and Russia reported a similar attack on its own emergency app. It wasn't clear whether the two were linked. Separately, and with no link to any conflict established, Norwegian energy company Equinor [said](https://www.equinor.com/news/20261711-equinor-detected-cyber-attack) on Nov 20 that it had stopped a cyberattack it first detected on Nov 17, with production normal and no indication that data was stolen or altered. Equinor has not publicly named who was responsible.

It's also worth knowing what isn't an attack. At the same Nov 18 hearing, officials [said](https://therecord.media/tech-disruptions-house-homeland-committee-testimony) that a recent run of major tech outages was not the result of a coordinated foreign attack. Not every outage is a cyberattack, and calm verification beats guesswork.

## // 03 How to fix it

If your organization runs any of the products named above, these steps come first:

1. **Patch SAP.** Find any SAP NetWeaver Enterprise Portal systems and confirm SAP's November 2025 fix for CVE-2025-42884 is installed.
2. **Update your websites.** Move Drupal to the latest release and, if that can't happen right away, block access to the installer (`/core/install.php`) as Drupal advises. Drupal also recommends checking that the main administrator account's email address is one you control. Update WP Rocket to 3.24.2 or later, or turn off the two affected features until you can.
3. **Work through the KEV list.** Check whether you run Cisco Expressway, VMware vCenter, Apache Roller, Mitel MiCollab, HPE Juniper Session Smart, Xen Orchestra, GeoServer, or Danfoss AK-SM 800A controllers, and follow each vendor's guidance.
4. **Patch your edge devices.** According to a US official, the ship intrusions began with known FortiGate flaws. Firewalls and VPN gateways sit on the front door, so keep them current first.
5. **Look back, not just forward.** A patch stops new attacks but doesn't undo an earlier one. If a system sat exposed and unpatched, have your IT team or provider check it for signs of compromise.

## // 04 How to stay safe

The bigger pattern is the same in nearly every story above: attackers find what's exposed and unpatched. A few steady habits reduce most of that risk:

- **Know what you have.** Keep an up-to-date list of systems, including equipment a vendor or contractor installed and manages, such as refrigeration, HVAC, and building controls.
- **Take control systems off the open internet.** Government guidance is consistent: put remote access behind a secure gateway and firewall, change default passwords, and limit who can connect.
- **Use the KEV catalog to prioritize.** [CISA's KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) is free and shows which flaws attackers are actually using. It's a practical way to decide what to patch first.
- **Ask your vendors and providers.** Check how remote access to your equipment is secured and how quickly they apply urgent fixes.
- **Watch for early warning signs.** On the affected ships, odd email problems and failed logins were among the first clues. Make it easy for people to report anything that seems off.
- **Verify before reacting.** When an outage hits, confirm the cause before assuming the worst, and keep a simple plan for who decides what.

![Checklist titled What to do now: patch what's exploited, protect the edge, get controls offline, know your vendors, look back, and verify first](./images/tnn-global-checklist.png)

> Most of this month's headlines started with something exposed and unpatched. Closing those doors is still the best defense.

## How Top-Notch Network helps

Top-Notch Network exists to elevate those who elevate the world. In a season of fast-moving threats, that means helping service-driven leaders and organizations protect what they've built and keep serving their people well:

- **Cybersecurity Auditing:** a clear view of what's exposed to the internet, which systems are behind on patches, and how well remote access and passwords are protected
- **IT & Cloud Consulting:** patch and update routines, secure remote access for vendors and contractors, and continuity plans for when systems go down
- **AI & Automation:** using automation to track assets and patch status, so urgent fixes don't slip through the cracks
- **Executive Leadership Coaching:** supporting leaders as they build calm, prepared cultures that verify first and respond with confidence

## Let's talk

If this month's news has you wondering what's exposed in your environment, or you'd like a second look at your patching and remote access, we'd be glad to talk it through. We offer a trusted outside perspective to help your impact reach the next level.

Reach out anytime at [contact@top-notchnetwork.com](mailto:contact@top-notchnetwork.com).
