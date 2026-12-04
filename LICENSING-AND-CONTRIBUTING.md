# Licensing and contributing
Version 0.7 · Ayni Commons, in incubation · 2026-12-03

A community agreement, written in plain words. It will grow with the people who join.

This file says which licences member projects use, and how you can contribute. Everyone is welcome. The promises behind it are in the [Social Contract](SOCIAL-CONTRACT.md).

## 1. Licences

1. **The free basic version.** Every member project provides at least a basic version of its product that an individual can use free of charge. Its source is published under one of the licences below. A project with no such version does not join.
2. **Accepted licences.** The licence lets anyone read, study, change and share the work. Three kinds are accepted:
   - **Permissive**, such as MIT or Apache-2.0. We prefer these for reusable libraries, because other projects can build on them most easily.
   - **Copyleft**, such as the GNU GPL, LGPL or AGPL. Changed versions that are shared stay under the same licence. The AGPL also counts offering the program over a network as sharing.
   - **Non-commercial**, such as PolyForm Noncommercial for software, or Creative Commons BY-NC-SA for documents. Anyone may use, study, change and share the work, but not sell it or use it commercially without the owner's agreement.
3. **Say which kind.** A permissive or copyleft licence is an open licence, what people usually call open source. A non-commercial licence is not: the Open Source Definition, published by the Open Source Initiative, does not allow limits on commercial use. So a project with a non-commercial licence says "Source published, non-commercial" on its card, and does not call the product "open source". The card names one of three kinds of openness. See [Projects](PROJECTS.md), The project card.
4. **Hardware, documents and data** follow the same three kinds. Examples: CERN-OHL-P (permissive) or CERN-OHL-S and CERN-OHL-W (copyleft) for hardware, and Creative Commons BY or BY-SA for documents.
5. Each project says in its README which licence covers which part.
6. A project may add rules, but never rules that take away what the licence gives.
7. What was released under one of these licences is not taken back. See [Social Contract](SOCIAL-CONTRACT.md), Open stays open.
8. A licence that only lets people read the source, without changing or sharing it, is not accepted.
9. Each project's licence is in its repository. See each repository for the licence of Reyin, Giano and GianOS.
10. A licence file sits at the top of the repository, so a visitor finds it in one click.
11. A new file in a repository either says its licence or is covered by the licence file. Files from other people keep their own licence notice.

## 2. Contributing

### Your first contribution

**You do not need anyone's permission to send a change.**

1. Choose a project. Open its contribution guide, `CONTRIBUTING.md`.
2. Look for an issue labelled `good first issue`, or ask in an issue what would help.
3. Fork the repository: make your own copy.
4. Make your change.
5. Commit it with `git commit -s`.
6. Open a pull request: a message that asks the project to add your change.
7. A maintainer answers.

The sign-off adds one line to your commit: `Signed-off-by: Your Name <your email>`. It means: "I wrote this, or I have the right to share it under this project's licence." Use the name and email in your Git settings. A name you are known by and a no-reply address, such as the one GitHub gives you, are fine. A project that needs more, for a contributor grant for example, says so in its contribution guide. The line is public and stays in the project's history. Ask the project if unsure. You forgot it? Run `git commit --amend -s` for the last commit. It is asked for from the day a project joins, not for its earlier history.

Mistakes are normal, and reviewers explain. An answer can take days or weeks, and asking again is fine.

### The rules

1. **You keep your copyright.** The Collective asks for no copyright assignment.
2. You contribute under the project's own licence. Other people may use your change under the same licence as the rest of the project, and you are still its author. The one exception is a grant under section 3.
3. **Sign-off.** Each commit has the sign-off line described above. It confirms the Developer Certificate of Origin, a short standard statement that you have the right to send your change.
4. A project has a contribution guide. It says how to set up, how to propose a change, how reviews go and who decides. A template is at the end of this file.
5. The Code of Conduct applies. See [Code of Conduct](CODE_OF_CONDUCT.md).
6. Beginners are welcome. A project says which tasks are good for a first change.
7. Contributors are thanked in public: in the release notes, or in a list of contributors the project keeps.
8. A contribution that does not meet the guide is not simply dropped. The reviewer says what to change and why. A maintainer may close three kinds with one line and a link to the guide: spam, a bulk or machine-made submission the author does not explain, and a change already declined.

### Documents and data

1. Guides, READMEs and design files are documents. They carry their own licence line, so a reader knows what they may copy.
2. A project that publishes data, such as a test set or a parts database, says who can use it and how.
3. Images in a repository say where they came from.
4. If a part of a repository has a different licence, the README lists it.

## 3. Commercial licences

Some projects want to sell their code under a separate commercial licence as well as the project's licence (section 1). For that they need a contributor grant: a short written permission from each contributor that lets the project owner also sell the contribution under a commercial licence. It is not a copyright assignment.

1. The project says so at the top of its contribution guide, and links the grant text.
2. The grant text is published before the project accepts outside contributions. It says in plain words what the project may do with a contribution.
3. The same text is used for everyone. It is never changed for contributions already made.
4. Each founding project says in its own contribution guide whether it uses one. For now each project publishes its own text. See [Open questions](OPEN-QUESTIONS.md).
5. The project's licence (section 1) stays available to everyone, for every release, including work contributed while the project was a member.
6. This never allows a paid edition to hold back what an individual needs. See [Who owns what](OWNERSHIP.md), May a project earn money.

## 4. Closed parts

A member project may have a closed part in only three cases:

1. A piece made by someone else, with no open replacement. Examples: a chip maker's radio program that the project loads onto the chip, a font.
2. A function of a paid edition that matters just to organisations. See [Who owns what](OWNERSHIP.md), May a project earn money.
3. The private code of a hosted paid service, such as billing.

Code that a chip's maker fixes inside the chip when it makes the chip is not counted as a closed part if all of these are true: it is the maker's own code; the project does not write it, order it, load it, update it or ship it in its own program; and the project cannot replace it. Anything the project puts on a chip or builds into its own program is a closed part of case 1, for example a maker's radio program, start-up program or library. The Closed parts line of the card names each chip that holds code fixed inside it, and its maker.

The free version never needs a closed part made by the project, its owner or a company related to them. Code of their own that the free version needs is never closed. Each closed part:

1. Is **labelled** in the README: what it is, who made it, why it is closed.
2. Is named in the build steps, with the place where it goes. It is not hidden.
3. Is listed, with what stops working without it, if the product needs it.

Use plain labels, for example "closed part: third-party" or "closed part: paid edition" or "closed part: paid service operation". A label says the truth in one line.

A project that has no closed part says so in its README: "No closed parts."

## 5. AI tools

1. AI tools are allowed.
2. Say so in the pull request when an AI tool wrote or changed more than a few lines.
3. Understand what you submit. A reviewer can ask you to explain it.
4. Do not submit material whose origin or licence you cannot stand behind. If you cannot say where it came from, leave it out.
5. A project may be stricter and says so in its contribution guide.
6. Do not give private data, secrets or users' data to an AI tool. See [Data and privacy](DATA-AND-PRIVACY.md), What never happens.

## 6. Contribution guide template

Copy this into the project's `CONTRIBUTING.md` and fill it in.

```
# Contributing to <project>

Licence: <licence name and where the full text is>
Commercial licence: none  /  yes: <one plain sentence, and a link to the grant text>
You keep your copyright. Sign off each commit with: git commit -s
(this confirms the Developer Certificate of Origin).

How to set up:  <steps, with tool versions>
How to propose a change:  <issue first? pull request? how reviews go>
Who decides:  <maintainers, by GitHub name>
Good first tasks:  <label or link>
AI tools: allowed. Say so in the pull request. Understand what you submit.
Conduct: https://github.com/Ayni-Commons/.github  (Code of Conduct)
Security problems: see SECURITY.md. Do not open a public issue.
Questions:  <where to ask>
```
