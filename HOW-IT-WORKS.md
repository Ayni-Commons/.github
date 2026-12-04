# How it works
Version 0.9 · Ayni Commons, in incubation · 2026-12-04

A community agreement, written in plain words. It will grow with the people who join.

Welcome. This guide tells six short stories. It adds no rule. Ayni Commons is a home for open software and open hardware, and a community of the people who make and use them. A project on its list of member projects has committed to nine promises. If a story and a rule disagree, the rule is right. Please tell us, and we will fix the story.

The rules are in the [Social Contract](SOCIAL-CONTRACT.md) and the files it links to. If a word is new to you, the [Glossary](GLOSSARY.md) explains it.

## 1. A person who uses a product and reads its card

Ana buys a small open-hardware weather station called Nimbo. Nimbo is invented for this story. The box does not say "approved" or "tested". On the maker's page she reads that Nimbo is a member project of Ayni Commons. Anyone can say that. So she looks for Nimbo in the list in [Official places](OFFICIAL.md), Member projects. It is there. She is not an engineer. Its README gives the card in brief, and she opens the full card.

```
Ayni Commons card: Nimbo weather station (an invented example). A small weather station for your home. Member since January 2027.

Owner: Nimbo Makers, a group of three volunteers.
State: Released. You can build one, or buy one ready-made, today.
Openness: Open source. All the project makes is published. One part, by the chip's maker, is closed.
Licence: Copyleft · CERN-OHL-S-2.0 and Permissive · MIT. The first covers the design files (open hardware): changed versions must stay open. The second covers the program (open source): anyone may reuse it. Guides: CC-BY-SA-4.0, free to share and change.
Free version: the design files to build one, the program that runs it and the guides.
Paid parts: Only the device itself and optional extras. Ready-made stations; an online map, with a monthly fee.
Only in the paid version: Nothing. The map's program is published too; you pay for the project to run it.
Closed parts: Only another maker's piece. The radio program, by the chip's maker. The project loads it onto the chip. Its source is not published and no open one exists. Without it the station still measures, keeps its readings and gives them over its cable. Only the paid online map needs the radio program.
Collects your data: Only if you turn it on, with an account or when you buy. Readings and location, for the map; orders and payments. The map asks first. The station alone collects nothing.
Device or software: A device. It works without an account. Nobody can switch it off from a distance.
How to contribute: Anyone can send a change. First-timers are welcome.
Report a problem: the project's page for problems. Security problems: privately, as its security page says.

Every member project promises a free version that is complete for individuals, with its source published. This card shows what differs between projects.

This card is the project's own public promise. It is not a certificate: Ayni Commons does not test or audit projects. A project is a member only while it is on the list of member projects.
```

Ana learns what she is buying and who owns it. She also knows what membership does not say. Nobody tested Nimbo for her. The card is a public promise she can check.

Nimbo needs no account for its main job. If one feature needs the network, the project says exactly what for. Months later, Ana wonders how it measures wind. The first guide is short and plain. Deeper guides are linked from it. She reads two pages and stops. That is fine.

The optional map asks Ana clearly before it collects anything. Telemetry, which is the station reporting on how she uses it, is off until she turns it on. Years later, the project ends support. The station keeps working. It never had a way to be switched off from a distance.

Rules: [Social Contract](SOCIAL-CONTRACT.md), promises 1 to 6. The card: [Projects](PROJECTS.md), The project card.

## 2. A new contributor

Bruno is learning to code. He is not sure his English is good enough. He finds a repository, the place where a project keeps its files. He reads its contribution guide.

He fixes a small mistake in a guide. He sends it as a pull request, which is a message saying "please add my change". He writes it in the language he can, with some help from a machine translator. Nobody corrects his English.

He adds a sign-off line to his commit, which is his saved change. The line says that he wrote it, or that he may share it under the project's licence. He keeps his copyright.

Bruno used an AI tool for one sentence. He says so in the pull request. He understands what he submitted.

A maintainer is the person who decides what is added. She reads Bruno's change after a few days. She asks one question, and Bruno answers. Then she merges it, which means adding it to the project. Bruno is now a contributor.

Mistakes are normal here. If Bruno had forgotten the sign-off, the maintainer would have shown him the one command to fix it.

Rules: [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Contributing and AI tools. Language: see the [README](README.md), Language.

## 3. Someone who helps without programming

Elena is a teacher. She does not program. She reads the Social Contract and likes it.

A project's first guide has a sentence she cannot follow. She opens an issue, which is a public note, saying which sentence and why. A maintainer thanks her and rewrites it.

Elena speaks Spanish. She offers to translate a short guide. The translation says at the top that it is a translation, and links to the English text.

Later she tests a device with only its first guide. She writes down every step where she got stuck. That list helps the project more than code would.

Elena never writes a line of code. She is still a contributor.

Rules: [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Contributing. Ideas for what to do: [Official places](OFFICIAL.md), Help wanted now.

## 4. A project joins and later leaves

Carla builds a small sensor kit. She wants a home and some visibility. She opens an issue in the organisation's `.github` repository, proposing the project.

People comment for 14 days. The founder decides and gives reasons. The project joins.

Carla keeps the checklist. It has an accepted licence, a clear README, a data note and a way to report security problems. She labels any closed part honestly. She adds the project card: the full card in a file at the top of her repository, and a short version in her README. In return, the project gets a home, visibility and a line in the list of member projects.

Two years later, Carla adds a feature that breaks a promise. Someone tells her in public. They talk first. If it were not fixed, she would get a written notice and 30 days to fix it.

Later still, Carla decides to leave. She is free to go at any time. Her repository goes back to her own account. The founder never keeps it. Users of her services get 90 days of notice and a way to export and delete their data. She keeps her code, her name and her income. The list now says that her project left, when, and why. She no longer says it is a member project.

Rules: [Projects](PROJECTS.md), sections 1 to 5.

## 5. A paid service

Diego's project makes an invented product, a sensor dashboard. Its free version does everything one person needs, with their own data. A paid edition adds company sign-on, which only organisations need. His card lists it by name.

```
Openness: Open core.
Paid parts: Only parts for organisations. The Company edition.
Only in the paid version: company sign-on (SAML: one login for all of a company's tools).
Closed parts: Only code in paid parts. The company sign-on code, labelled "closed part: paid edition".
```

A person at home loses nothing by staying on the free version. Security fixes and data export reach it the same day. This is the rule "complete for individuals". Diego may also sell hosting and support.

The dashboard collects an email address. So before it starts, Diego publishes a data note and people comment for 14 days. It asks for consent in plain words. If you refuse, the free downloads and updates still work.

Diego keeps what the service earns. The Collective takes no share.

Rules: [Who owns what](OWNERSHIP.md), May a project earn money; [Data and privacy](DATA-AND-PRIVACY.md), sections 3, 6 and 7.

## 6. An app that does not fit yet

Eli has a note-taking app. It has a free tier and a Pro tier that a key unlocks. It sends usage analytics to an outside service from the first launch. It asks for an email before the download. Two modules that Eli wrote are closed.

As it is, the app cannot join. Eli asks in an issue first. Together they find the changes. The Pro features that one person needs go into the open repository. Functions that matter just to organisations may stay paid. Eli also sells hosted sync and support. Analytics become opt-in, through a tool that only follows Eli's instructions. The download needs no email. Eli opens the two modules.

Eli publishes a data note and proposes the project. People comment for 14 days. It joins.

Rules: [Projects](PROJECTS.md), the table at the top. [Who owns what](OWNERSHIP.md), May a project earn money. [Data and privacy](DATA-AND-PRIVACY.md), sections 1 to 4. [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Closed parts.

## 7. What the stories have in common

- Everyone can start right away, and learn more at their own pace.
- Nobody pays with their personal data.
- Anyone who wants to look inside can.
- Anyone who wants to leave can, and takes what is theirs.
- Decisions are made in public, with reasons.

## 8. What the stories leave out

- We are just getting started. The founder leads for now, and decisions will be shared as the community grows. See [Governance](GOVERNANCE.md).
- We answer as soon as we can.
- Some questions are still open. See [Open questions](OPEN-QUESTIONS.md).
- If you see something these stories get wrong, please tell us at hello@ayni-cmns.org or open an issue.
