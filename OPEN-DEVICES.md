# Open devices
Version 0.9 · Ayni Commons, in incubation · 2026-12-04

A community agreement, written in plain words. It will grow with the people who join.

This file is for member projects that make a device, and for the software that runs on it. It also tells you what to expect from such a device. The promise behind it is in the [Social Contract](SOCIAL-CONTRACT.md). Terms are explained in the [Glossary](GLOSSARY.md).

## 1. The idea

1. Everyone is free to understand how the devices they use every day work, at the depth they choose.
2. Understanding is always open to you. A person can read every layer that is written, with no account, no payment and nothing to agree to.
3. A device is clear from day one. A person can set up, use, get help with and leave the device by reading only the first layer in section 2, and the user guide it links. Every deeper layer is an invitation to learn more, at the reader's own pace.
4. This is a duty of the project, and anyone can check it. If a feature needs the reader to study the design files or the source, the project has not kept it.
5. Where layer 2 or 3 is not written yet, the project says so and gives a date. It does not leave a silent gap. Layer 2 is there by the first day the device is sold or shipped, and layer 4 has no "not yet" (section 2).

## 2. Layers of documentation

The layers go from short to deep. A person reads as far as they want, and stops.

A device has four layers. Each is linked from the project's README.

| Layer | Name | What it holds |
|---|---|---|
| 1 | What this device does | One page, in plain words |
| 2 | User guide | Set up, daily use, update, reset, recover |
| 3 | Build and repair guide | How it works, how to open it, repair it and rebuild it |
| 4 | Design files and source | Schematics, board layout, mechanical files, bill of materials, source code, build steps |

**Layer 1 is a file named `WHAT-IT-DOES.md`.** It fits on one page. It says:

1. What the device does.
2. What it never does. For example: it never needs an account, it never sends data without your choice, it cannot be switched off from a distance.
3. What it needs from a network, and what stops working offline.
4. Which parts are closed, using the labels in [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Closed parts.
5. How to stop using it and take your data with you.
6. Until when the project supports it (section 4).
7. Whether you can install your own build on the device you have, and how. If not, why not.

**The product is fully usable with only layer 1 and the user guide.** Layers 3 and 4 are for people who want depth.

Rules for all layers:

- Layers are free to read. None sits behind a login, a payment or a form.
- Each layer says which version of the device and firmware it describes. A document that no longer matches is marked.
- Layer 4 is published by the day the device is sold or shipped. For a device, "not yet" never applies to it.
- Layer 2 is published by the first day the device is sold or shipped. Before that day it may be marked "planned", with a date.
- Layer 3 may be marked "planned", with a list of what is missing and a date.
- A picture or diagram has a text description.
- The README has a small table: one row for each layer, "present", "partial" or "planned".

## 3. What a device never does

A member project's device keeps these rules.

1. **Works offline.** Its main job works with no network and no account. The main job is everything that layer 1, the README or the sales pages say the device does, except what by its nature needs someone else's server. If something needs a network, layer 1 says exactly what for. The device still starts, and its offline functions keep working, when that service is gone.
2. **No account required.** An account may exist for an optional paid service. It is never needed to set up or use the main job.
3. **No remote switch-off.** The project does not build a way to switch off, lock or slow, from a distance, a device it sold, gave, lent or rented. It does not use one either.
4. **No stop when a service ends.** If a server, a service or a subscription ends, the device keeps working.
5. **Updates are yours.** An update is never installed without an action by the owner. The device keeps working if you say no. The project says how to install an update and how to recover from a failed one.
6. **No silent removal.** A feature of such a device is not removed without a note in the changelog and a way to keep the earlier version. A security fix that removes an unsafe feature is allowed, with an explanation.
7. **Your board is yours.** On a development board, the owner can install their own keys or turn checks off. The project explains how. It never asks the owner to burn a one-time or lock setting. For any other device, layer 1 says plainly whether the owner can install their own build, and if not, why not.
8. **Data.** What data leaves the device, and why, is in the data note. See [Data and privacy](DATA-AND-PRIVACY.md), The data note.

## 4. Repair and end of support

A device that cannot be repaired or understood is a device its owner does not fully own. These rules keep it yours.

1. The project publishes a parts list, schematics and notes on how to open the device.
2. It says where each replaceable part can be bought.
3. It does not block repair by design or software, unless safety or security needs it. In that case it explains why in layer 3.
4. Opening or repairing the device does not by itself end any help the project offers.
5. The project can rebuild from source: it publishes the build steps, with tool versions, so a person can follow them on a clean machine. Parts that cannot be rebuilt, such as a chip maker's closed firmware, are labelled.
6. Each release has a list of parts, and of software components, that a person can read.
7. **End of support.** The project announces, in the repository, in layer 1 and where the device is sold, the date until which it gives security fixes. When that date passes, the design files, source and guides stay open, so others can carry on.
8. If the project stops, it says so in public and points to the repository.
9. Security fixes and notices stay free of charge for as long as support lasts. See [Security](SECURITY.md).

## 5. Self-check

A project that makes a device ticks these in its README. A tick needs a link, or a short plain sentence.

- [ ] Layer 1, `WHAT-IT-DOES.md`, exists and fits one page.
- [ ] A person can set up and use the device with layer 1 and the user guide only.
- [ ] Layer 4 is published and under an accepted licence. See [Licensing and contributing](LICENSING-AND-CONTRIBUTING.md), Licences.
- [ ] The README table shows the state of each layer, and dates for planned ones.
- [ ] The main job works with no network and no account.
- [ ] Anything that needs a network is named in layer 1.
- [ ] No remote switch-off, lock or slow-down exists.
- [ ] Layer 1 says whether the owner can install their own build, and if not, why.
- [ ] Updates are optional, and the way to recover is written.
- [ ] Build steps work on a clean machine.
- [ ] Parts list, schematics, opening notes and places to buy parts are published.
- [ ] The end-of-support date is announced.

The rest of the checklist (licence, closed parts, data note) is in [Projects](PROJECTS.md), The checklist. A tick that is not true is a problem. See [Projects](PROJECTS.md), When there is a problem. For layer 3, and for layer 2 until the device is sold or shipped, an honest "not yet" with a date is not a problem. It is never allowed for layer 4, nor for layer 2 once the device is sold or shipped.
