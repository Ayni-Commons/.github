# Data and privacy
Version 0.9 · Ayni Commons, in incubation · 2026-12-04

A community agreement, written in plain words. It will grow with the people who join.

This file is for every member project and every service of the Collective. It tells you what happens to your data, and what a project must do. The promises behind it are in the [Social Contract](SOCIAL-CONTRACT.md). Terms are explained in the [Glossary](GLOSSARY.md).

## 1. Essential services

1. Everyone can use essential services free of charge. They ask for no account and no personal details.
2. Essential means what a person needs to use, understand, repair, secure or leave a product:
   - source and documentation;
   - downloads;
   - updates and security notices;
   - export of your own data.
3. An essential service is never paid, never behind a login, and never tied to consent for anything else.
4. A project may keep technical connection data, as section 2 says, and nothing more.
5. A test: if a person could not use, understand, repair, secure or leave the product without it, it is essential.
6. A hosted service that the project runs, and that is not essential, may ask for an account. The product itself, run from the open repository, never needs one.

## 2. What never happens

In any service, free or paid, a member project never does the following.

1. Sell personal data.
2. Share personal data.
3. Build advertising or profiling on users' data.
4. Train models on users' data without a separate opt-in.
5. Make consent a condition of an essential service.

Data made from users' data, such as a profile, a score, a list or a trained model, follows the same rules.

### Four words

- **Personal data**: any information about a person or their device that could be tied to them. This includes account names, contact details, device identifiers, network addresses and usage records.
- **Sharing**: letting anyone outside the project owner have or use personal data, for money, for a favour or for nothing. A parent, sister or buyer company is outside.
- **Helper**: a provider that works on data only on the project's instructions, for the project. It may not use the data for anything of its own. A hosting provider, or a service that sends email for the project, can be one if it works under a contract and on the project's instructions. Giving data to a helper is not sharing. The data note names every helper (section 7). A company related to the project owner is never a helper. A tool that uses the data for its own purposes is not a helper, whatever it is called. An analytics, advertising or crash-report tool can be such a tool. The same test applies to a payment provider: it is a helper only if it uses the data for nothing of its own, and then the data note names it. This covers a project's website too.
- **Telemetry**: any data a product sends about its use or its device without the person asking for that at that moment.

**Connection data.** The address a request comes from, and similar technical data, is kept for 30 days or less, unless the data note gives a longer time and the reason.

## 3. Consent

A service that is not essential may collect personal data only with consent. Consent is:

1. **Asked before**, not after.
2. **For one purpose.** Each purpose has its own question.
3. **In plain words.** It says what data, why, for how long, and who helps process it.
4. **Off by default.** Nothing is pre-ticked.
5. **Easy to withdraw.** Withdrawing is as easy as giving. It takes no more steps.
6. **Asked once.** A refusal is respected. The same question is not asked again at every start.

Refusing consent never blocks an essential service. A person who refuses can still use, understand, repair, secure and leave the product.

## 4. Telemetry

1. Telemetry is off unless the user turns it on.
2. The project says in the data note what telemetry sends, in plain words, and how long it is kept.
3. A project does not turn telemetry on in an update.
4. A device or program works the same with telemetry off.

## 5. Your data: export and deletion

1. On request, a project gives you your own data in an open, readable format. It does this within 30 days.
2. On request, a project deletes your data. It does this within 30 days. If it must keep something, it says what and why.
3. The request needs proof that the data is yours, and no more. A project may refuse a request whose proof is too weak, and says why.
4. Export and deletion are free of charge.
5. When a project leaves the Collective or ends a service, users get 90 days of notice and a way to export and delete. See [Projects](PROJECTS.md), Leaving.
6. Promises already made about data a project holds stay with that data.
7. A buyer is an outside party. If the project, or the company that holds the data, changes hands, the data does not move to the new owner unless the consent rules in section 3 are met. The change is announced in public before it happens, and always before any personal data moves. Users are told before, and can export and delete first.

## 6. Before a data-collecting service starts

A service that collects personal data is a data-collecting service. Before it starts:

1. Its data note (section 7) is published.
2. It stays open for public comment for 14 days.
3. The project owner answers comments in public.
4. If the service is the founder's own, the founder says so in the notice. See [Governance](GOVERNANCE.md), Interests.

A service that already runs when its project joins does the same, and the project is not listed until the service has done so. Data collected earlier under other terms is named in the data note, and any sharing stops before the project is listed. A big change (new kind of data, new purpose, new helper) repeats this section.

## 7. The data note

Every member project publishes a data note. It is short, and it sits in the project's repository or website, linked from the README. If the project collects nothing, the note says: "This project collects nothing."

Otherwise it is a small table.

| What data | Why | How long | Who helps process it | How to delete it |
|---|---|---|---|---|
| (for example: email address) | (the one purpose) | (a time, not "as long as needed") | (the helper's name, or "nobody") | (the steps, or the address to write to) |

Also in the note, in one line each:

- whether telemetry exists, and that it is off by default;
- how long technical connection data is kept;
- where to ask for export or deletion.

The Collective publishes its own data note, for its contact, conduct and security addresses and its list of gifts.

### Template

```
# Data note: <project name>
Last changed: <date>

This project collects nothing.
```

or

```
# Data note: <project name>
Last changed: <date>

| What data | Why | How long | Who helps process it | How to delete it |
|---|---|---|---|---|
|  |  |  |  |  |

Telemetry: none / off by default, sends: ...
Connection data kept for: ...
Export and deletion: write to ...
We never sell or share this data.
```
