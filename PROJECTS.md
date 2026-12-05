# Projects
Version 0.9 · Ayni Commons, in incubation · 2026-12-04

A community agreement, written in plain words. It will grow with the people who join.

**Joining is a public promise, not a badge. Please read this before you propose.** Users will read your card and rely on it. Anyone can check it, and a project that stops keeping it is taken off the list of member projects.

| You can | You cannot |
|---|---|
| Sell paid editions with functions only organisations need, and hosting and support | Sell as paid-only anything an individual needs, or move a free function to a paid edition |
| Keep closed, with a label: third-party pieces with no open replacement, organisation-only functions of a paid edition, and the private code of a hosted paid service | Keep closed anything the free version needs |
| Ask for an account in an optional hosted service | Ask for a sign-up, an email or a form before downloads, updates or documentation |
| Collect data with consent asked first | Turn analytics on by default, or pass data to an advertising or analytics company |
| Use a permissive, copyleft or non-commercial licence, and say which | Use a licence that only lets people read the source |
| Sell a paid edition or service next to the free one | Join with no free basic version for individuals |
| Change the project's owner, or sell it, if you announce it in public first | Let users' personal data move to a new owner without their consent |
| Say you are a member project while you are on the list of member projects | Say "approved", "certified" or "tested by", or say you are a member project when you are not on the list |

**What you get:** a home in the organisation, or a link from the list, and a line in the list of member projects. When you join, the website's Updates page says so. You get templates for the card and the other documents, and the founder reads your card with you before it is listed. You also join a young community that you can help shape. Not sure your project fits? Open an issue titled "Question: does my project fit?" first. Asking costs nothing, and we are glad to help.

To send a change to a project you need none of this. See [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Contributing. This file is for people who propose or run a project. The rules behind the table are in [Who owns what](OWNERSHIP.md), May a project earn money; [Data and privacy](DATA-AND-PRIVACY.md); and [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Licences and Closed parts. Words are in the [Glossary](GLOSSARY.md). The promises are in the [Social Contract](SOCIAL-CONTRACT.md).

## 1. Joining

1. Anyone can propose a project, or suggest that one join. The proposal names the project owner: the person or group of maintainers that leads the project. A project does not join without its owner's agreement. The first projects are Reyin, Giano and GianOS; see each repository for its licence and plans.
2. Open an issue in the organisation's `.github` repository, using the template in section 6.
3. The proposal stays open for public comment for 14 days. If the project runs a service that collects personal data, put its data note in the proposal. See [Data and privacy](DATA-AND-PRIVACY.md), Before a data-collecting service starts.
4. The founder then decides, in public, with reasons, within 14 days after comments close. If the founder misses that limit, the founder posts the reason and a new date in the same issue. That date may move once, with a reason. See [Governance](GOVERNANCE.md), How decisions are made. Before listing, the founder reads each checklist item and its link; this is not a test or an audit of the product. A refusal names the checklist item or promise concerned. A project that keeps the checklist is admitted, except during the wait in section 5. Visibility alone is not a reason to admit a project; keeping the checklist is.
5. The founder's own projects are founding projects. They are member projects like any other: same checklist, same practical test, same notices. The list states the founder's interest. See [Governance](GOVERNANCE.md), Interests.
6. Competing with a project of the founder, or with its paid edition or service, is never a reason to refuse, warn or remove a project. Where a project does compete, the founder says so in the decision.
7. A project may join without moving its repository. It stays in its owner's account and the Collective lists it by link. A project that wants no dependence on the founder joins this way. If a project moves into the organisation, its project owner keeps administrator access to it.
8. The rules may grow stricter over time. A new duty reaches your project 90 days after it is decided, and you may leave at any time (section 5).

## 2. The checklist

A member project keeps to all of these. **Items 1, 3, 4, 5, 7, 8 and 9 are true on the day the project joins.** "Not yet, by this date" is allowed only for the depth of documentation and guides. That means items 2 and 6, layer 3 in [Open devices](OPEN-DEVICES.md), and layer 2 until the device is sold or shipped.

1. **A free basic version for individuals, with its source published** under a permissive, copyleft or non-commercial licence. A licence that only lets people read the source does not count. See [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Licences.
2. **A README** that says what the product does and what it never does.
3. **A data note, and nothing on the never-list.** No selling or sharing of personal data. Analytics and telemetry are off by default. See [Data and privacy](DATA-AND-PRIVACY.md), What never happens and The data note.
4. **Essential services need no account**, no email and no form. See [Data and privacy](DATA-AND-PRIVACY.md), Essential services.
5. **Complete for individuals.** The free version does everything an individual needs; only functions that matter just to organisations are paid-only, and the free version never shrinks. See [Who owns what](OWNERSHIP.md), May a project earn money.
6. **A contribution guide.** See [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Contributing.
7. **The Code of Conduct.** See [Code of Conduct](CODE_OF_CONDUCT.md).
8. **A way to report security problems.** See [Security](SECURITY.md).
9. **Honest labels, and closed parts of three kinds only:** third-party pieces with no open replacement, organisation-only functions of a paid edition, and the private code of a hosted paid service. None is needed by the free version. See [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Closed parts.

### The project card

Every member project has a card: a short statement that a person who is not technical can read. The full card is in a file named `AYNI-COMMONS.md` at the top of the repository. Under it come the nine checklist items, each with a link, as the evidence behind the card. The README has a section named "Ayni Commons" with the card in brief, in a few lines that link to the full card. For a "not yet" the item says what is missing and by when. Moving that date, in public, is not a breach by itself, but a date may move at most twice; a third move is a problem in the sense of section 4. A gap with no date and no plan is a problem in the sense of section 4.

```
**Ayni Commons card: <project name>.** <What it is, in one sentence.> Member since <month and year>.

- **Owner:** <who owns this project>
- **State:** <In development / Test version / Released>. <One sentence.>
- **Openness:** <Open source / Open core / Source published, non-commercial>. <One sentence.>
- **Licence:** <kind · identifier>. <Which part each licence covers.>
- **Free version:** <what it holds>
- **Paid parts:** <None / None today / Only, then the parts>. <What it is, by name.> <Planned: the parts (a name).>
- **Only in the paid version:** <each function by name, or "Nothing.">
- **Closed parts:** <None / None today / Only, then the parts>. <What it is.> <Planned: the parts (a name).> <Who made each part and why it is closed; for another maker's piece that a paid part or an optional extra needs, what stops working without it.> <Not counted: code that the maker fixed inside each chip, with the chip and its maker.>
- **Collects your data:** <Nothing / Nothing today / Only connection data / Only, then the parts>. <What is kept and what for, with a link to the data note.> <Planned: the parts (a name).>
- **Device or software:** <A device / Software>. <For a device, a link to what it does and what it never does.>
- **How to contribute:** <How to send a change; any agreement; any commercial licence.>
- **Report a problem:** <Where; and where for security problems.>

Every member project promises a free version that is complete for individuals, with its source published. This card shows what differs between projects.

This card is the project's own public promise. It is not a certificate: Ayni Commons does not test or audit projects. A project is a member only while it is on the list of member projects. [Check the list of member projects](<link>).
```

The paragraph in the README:

```
**Member project of Ayni Commons.** State: <state>. Owner: <owner>.
Openness: <kind>. The other two kinds: <the other two>. Licence: <kind · identifier>.

- Paid parts: <head> (<what it is>). <Planned: the parts (a name).>
- Closed parts: <head> (<what it is>). <Planned: the parts (a name).>
- Collects your data: <head> (<what it is>). <Planned: the parts (a name).>

[Read the full card](AYNI-COMMONS.md). The project's own public promise, not a certificate.
```

**Openness.** The project picks its kind of openness, and its answers, by the rules below. A wrong kind or answer makes the card wrong, which is a problem in the sense of section 4. There are three kinds. Take the first that is true:

1. The source of the free version (the program, or a device's design files) is under a non-commercial licence, in whole or in part: **Source published, non-commercial**, or in short "Non-commercial use only". The source is published. Anyone may use, study, change and share it, but not sell it or use it commercially without the owner's agreement. This is not open source.
2. The project has, or has announced, a closed part of its own, or a paid function that only organisations need: **Open core**. The version for individuals is open source and complete. Some parts of the project's own are, or will be, paid or closed, within the limits in [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Closed parts. If all of these are only announced, the card says "Open core · parts for organisations planned".
3. Otherwise: **Open source**. Everything the project makes is published under open licences: open source for the software, open hardware for a device. Nothing of its own is closed.

A closed part made by someone else (not the project owner or a company related to it), a paid service that only runs the free version, and a commercial licence sold beside the project's licence do not change the kind. The lines of the card show them. The three kinds are not grades: each says in which way a project is open.

**Answers.** Paid parts, Closed parts and Collects your data each answer in three short lines at most, plus the "Not counted:" note when it applies (the full card may add who made a part and why, and what stops working without it):

1. **The head**, in bold, from the fixed list below: the word for none, or "Only" and the parts that are true, in the order of the table, joined by "and" (for data, by "or").
2. **What it is**, in the project's own words, in 60 characters or fewer. For data: what is kept, and what for. It may be left out when the head needs no name, such as "None".
3. **Planned:** when something is announced and does not exist yet, the announced parts and a short name in brackets. Beside something that exists today, it starts "Planned too:".

| Line | None, and nothing announced | None today, something announced | Parts, after "Only" |
|---|---|---|---|
| Paid parts | None | None today | the device itself; optional extras; a commercial licence; parts for organisations |
| Closed parts | None | None today | another maker's piece; code in paid parts |
| Collects your data | Nothing | Nothing today | if you turn it on; with an account; when you buy. Or, alone: "Only connection data" |

The cases named below are those of [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Closed parts.

- **The device itself**: the project sells the device, ready-made or as a kit. The design files stay free.
- **Optional extras**: something a person may want and never needs, such as the project running, hosting or supporting the free version for a fee.
- **A commercial licence**: the code is also sold under a commercial licence, and the licence line names it.
- **Parts for organisations**: a paid edition, function, tool or service that only organisations need.
- **Another maker's piece**: a closed part of case 1, made by someone else, that the project ships or loads. If a paid part or an optional extra needs it, the full card says what stops working without it.
- **Code in paid parts**: closed code of the project's own, of case 2 or 3.
- **Connection data**: the one thing kept is technical connection data. See [Data and privacy](DATA-AND-PRIVACY.md), What never happens.
- **If you turn it on**: an optional function, or telemetry, sends data. It is off until the person turns it on, and it asks first.
- **With an account**: an optional hosted service keeps data about the people who sign up.
- **When you buy**: the record of a sale.

The head and what it is speak of today. One is enough to rule out "None" or "Nothing": a single thing on sale or on offer; a single part without published source that the project ships or loads, someone else's included, except code inside a chip (below); or anything kept about a person in any part of the project. What is announced is never left out: a head with "today" always has its "Planned" line, and an announced part is never "None". "None" under Closed parts stands alone only when no chip of the product holds code fixed inside it by its maker; otherwise "Not counted:" names each such chip and its maker. "Nothing" means the data note says "This project collects nothing." "Only" is true because the rules of membership allow nothing else; a project that cannot truthfully say "only" has a problem in the sense of section 4. In a sentence the head is in lower case and what it is stands in brackets: "Closed parts: only another maker's piece (the radio program, by the chip's maker)."

**Under construction.** A project whose state is not Released may write "Under construction" for an answer, or for part of one, that it does not know yet. A project that knows an answer gives it. What is announced still has its Planned line. Before its state becomes Released, the project replaces it with the answer.

**Licence.** One line: the kind of licence in one word, then the licence's name with its version. Examples: "Permissive · MIT or Apache-2.0", "Copyleft · AGPL-3.0-or-later and CERN-OHL-S-2.0". A commercial licence sold beside it is named at the end: "; also a commercial licence".

**Code inside a chip.** Code that a chip's maker fixes inside the chip is not counted as a closed part when all the conditions in [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Closed parts, are true. The card then names each such chip and its maker, after "Not counted:".

**Shorter forms.** A shorter form of the card, such as the paragraph in the README, keeps the owner, the kind of openness with the other two kinds, the licence line, the three answers (the head, what it is and any Planned line) and the line about the public promise. It links to the full card, and never says anything the full card does not.

An invented example of the paragraph, for Vereda, a walking app:

```
**Member project of Ayni Commons.** State: released. Owner: Vereda, a company of five people.
Openness: source published, non-commercial. The other two kinds: open source, open core. Licence: Non-commercial · PolyForm-Noncommercial-1.0.0; also a commercial licence.

- Paid parts: only a commercial licence and parts for organisations (Vereda Clubs: routes and member lists for walking clubs).
- Closed parts: only code in paid parts (the code of Vereda Clubs and its payment code).
- Collects your data: only with an account or when you buy (your email and walks, for the free backup; orders).

[Read the full card](AYNI-COMMONS.md). The project's own public promise, not a certificate.
```

A card says only what is true today. A card that is wrong is a problem in the sense of section 4. A member project may show the Ayni Commons logo beside its card, with a link to its line in [Official places](OFFICIAL.md), Member projects. The logo says only that the project is on that list, and it comes down within 30 days of the project leaving the list. Only member projects may use the card, as set out in the [brand-use permission](BRAND-USE.md).

Membership is a public commitment that can be checked and ended. It is not a certificate. The Collective tests and audits nothing.

A project that makes a device also fills in the self-check in [Open devices](OPEN-DEVICES.md), Self-check.

## 3. What a project gets

- A home in the organisation on GitHub, or a listing that links to its own repository (section 1).
- A line in the public list of member projects. See [Official places](OFFICIAL.md), Member projects. It repeats the main facts of the project's card.
- A post on the Updates page of the website when the project joins.
- Templates for the card, the data note, the security policy and the contribution guide. The founder reads the card with the project before it is listed.
- Shared documents, and a community that is just starting and that you can help shape.

The project keeps its code, its own name, its income and its decisions. The Collective takes no share. See [Who owns what](OWNERSHIP.md), Who owns what.

## 4. When there is a problem

Anyone can point out that a project does not keep the checklist. Anyone may also run the practical test on a member project and publish the result. See [Who owns what](OWNERSHIP.md), The practical test. The steps are these.

1. **Talk first.** Raise it in public in the project's repository, or write to hello@ayni-cmns.org. The project owner and the person who raised it try to settle it. This lasts at most 14 days.
2. **Public written notice.** If talking has not settled it, the founder reads the complaint. If a rule is not kept, the founder posts a notice in public. It names the checklist item or promise concerned, and says why. It states any interest the founder has, such as competing with the founder's own projects. The project has 30 days to fix it. It stays listed, and the list links to the notice. The project may answer in public, and the founder replies before deciding whether it is fixed. If no rule is broken, the founder closes the complaint in public, with reasons. A complaint that repeats a decided one is closed with a link.
3. **Leaving.** If the problem is still there after 30 days, the project leaves the Collective (section 5).

**Urgent harm to users.** The founder may take the project off the list of member projects at once, and explain why in public. Examples: personal data being sold or leaked, an update that locks users out, a product sold as a member project that is not the project that joined. The founder names the harm and who is at risk. The removal lasts at most 30 days. By then the founder posts the ordinary notice or puts the project back on the list. It never touches the repository, its access or its contents.

**Change of owner.** A change of project owner, including a sale of the company that owns the project, is announced in public before it happens, and always before any personal data moves. The new owner confirms the checklist in public within 30 days. Until then the list marks the project "owner changing". For data, the buyer is an outside party. See [Data and privacy](DATA-AND-PRIVACY.md), Your data: export and deletion.

The checks on the founder's power are: the notice is public, the reasons are public, and the project can leave with its code and name. See [Governance](GOVERNANCE.md), The founder as steward. How a decision can be appealed is still open. If the problem is in the founder's own project, the notice says so and the founder asks for public comment before acting. A failed practical test stands until it is fixed. [Open questions](OPEN-QUESTIONS.md) lists what is still open.

## 5. Leaving

**By choice.** A project can leave at any time.

1. The project owner takes the repository out of the organisation. A project that never moved in is simply delisted. On request, the founder transfers the repository to the owner's own account. The founder never deletes it, keeps it or holds it back.
2. The list records that the project left, with the date, and links the reasons. A project that has left no longer says it is a member project. The list is what readers should trust.
3. Users of any service get 90 days of notice, and a way to export and delete their data. See [Data and privacy](DATA-AND-PRIVACY.md), Your data: export and deletion.
4. Promises already made about data the project holds stay with that data. If the data note said "never sold", it stays so after the project leaves.

**By notice, or when asked to leave.** A project that did not fix a problem (section 4) leaves in the same way. It keeps its code, its name and its income. It only leaves the list. A project that left after a notice, or while a notice was open, may propose again six months after the day it left the list, and the new proposal links the notice. The founder does not take a project's repository, its name or its income, and does not remove a project in secret.

What was released under an accepted licence stays under that licence. It is not taken back. See [Social Contract](SOCIAL-CONTRACT.md), Open stays open.

If a project leaves, the list says so, with the date. The record of the decision stays public.

## 6. Proposal template

Copy this into a new issue. Short answers are fine.

```
Project name:
What it does (3 lines):
What it never does:
The card (section 2), filled in as a draft: what it is, owner, state,
openness, licence, free version, paid parts, only in the paid version,
closed parts, collects your data, device or software, how to contribute,
where to report a problem.
Repository link. Will it stay where it is, or move into the organisation?
Any personal interest the founder or others should know about:
Checklist (section 2): tick each item, or say what is missing and by when.

Six questions. A "yes" to 1, 3, 4, 5 or 6 is not allowed: fix it first (see the table).
1. Does a paid edition or service hold a function that an individual needs, or one that used to be free?
2. Is any part closed? If yes: who wrote it, what it does, why it is closed, and what stops working without it.
3. Do downloads, updates or documentation need an account, an email or a form?
4. Are analytics, telemetry or crash reports on before the user says yes?
5. Does any outside company get users' data and use it for its own purposes?
6. Is there no free basic version for individuals, or does the licence only let people read the source?
```
