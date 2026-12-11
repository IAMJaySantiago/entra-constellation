# Entra Constellation

An interactive concept map of Microsoft Entra ID, built as a study aid for the SC-300 (Microsoft Identity and Access Administrator) exam. Select a concept, watch its relationships surface.

**[Open the live map](https://iamjaysantiago.github.io/entra-constellation/)**

![Conditional Access selected, its forty-six relationships raised in amber](docs/screenshots/03-conditional-access.png)

## Why I built it

I took a practice assessment and scored 36 percent.

The score was not the interesting part. The interesting part was going through the results question by question and realizing the misses were not random. I had been studying Entra ID the way the portal presents it, as a list of blades you click through, and I could operate most of those blades from muscle memory. What I could not do was explain how any of them related to each other. Which is precisely what the scenario questions ask.

So I stopped memorizing settings and started asking a different question. Every feature in Entra ID exists to answer one of three things:

| | Question | Covers |
| --- | --- | --- |
| Blue | **Who is this?** | Users, groups, administrative units, roles, devices, tenant and domain configuration, hybrid identity, app registrations, service principals, managed identities |
| Amber | **Do I trust it right now, and for what?** | Authentication methods, certificate-based auth, Windows Hello, Conditional Access, authentication strength, continuous access evaluation, Identity Protection, Global Secure Access, API permissions and consent |
| Violet | **Is that trust still deserved?** | PIM, entitlement management, catalogs, access reviews, lifecycle workflows, audit logs, Log Analytics, workbooks |

That reframe held up better than anything else I tried, so I built the map to make it visible. It turns out the shape of the graph teaches something on its own. Conditional Access has forty-six direct connections and sits dead center, which is exactly why it shows up in so many exam scenarios and in so many real incidents. Managed Identity has five, off in its own quiet corner, which is exactly why it is easy to skip and easy to get wrong.

## How it works

The map opens with a single marker on the left: **User**. Everything else in the platform eventually traces back to one.

![The opening state, a single User marker](docs/screenshots/01-start.png)

Click it and its forty-five direct connections unfold to the right. Every concept sits in a fixed column set by its distance from the root, so a given idea always appears in the same place no matter which path you took to reach it. The faint line left behind is the path you opened.

![The map after opening User](docs/screenshots/02-expanded.png)

**Relationships stay hidden until you ask for them.** This is the central idea. There are 456 of them, and drawing all 456 at once produces a hairball that tells you nothing. So the canvas holds only the path you opened, and selecting a concept summons that concept's relationships in its own colour. Pointing at a marker previews the same thing without committing.

![Conditional Access selected, with Enterprise App previewed on hover](docs/screenshots/03-conditional-access.png)

The `+n` after a name counts connections not yet opened, so you always know where there is more to find. Dashed lines are cross-links, where a concept reaches back to its own column or further left. Identity is not a tidy tree and the map does not pretend otherwise.

**Reveal all** drops every concept onto the canvas at once if you would rather see the scale first and explore second.

![The complete map with every concept revealed](docs/screenshots/04-full-map.png)

There is no physics simulation. Positions are computed from graph depth and a barycenter pass that orders each column to keep edges short, then everything eases into place. Force-directed layouts look impressive in a demo and are miserable to actually read, because the thing you were looking at keeps drifting.

## Running it locally

One self-contained HTML file. No build step, no package manager, no dependencies to install.

```bash
git clone https://github.com/IAMJaySantiago/entra-constellation.git
cd entra-constellation
```

Open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
```

To host your own copy on GitHub Pages: **Settings > Pages > Source: Deploy from a branch > main / (root)**.

## Built with

[D3.js v7](https://d3js.org/) for selections, transitions, and zoom, loaded from CDN. Notably not `d3-force`: the layout is computed rather than simulated, for the reason described above. Type is [Oxanium](https://fonts.google.com/specimen/Oxanium) and [Rajdhani](https://fonts.google.com/specimen/Rajdhani). Everything else is plain HTML, CSS, Canvas, and JavaScript.

## The look

The map commits to a single dark treatment rather than following the viewer's system theme. A concept graph is a console, and consoles are dark.

**Markers, not bubbles.** An earlier version sized a filled circle by how connected each concept was. It encoded something true and it was far too loud: seventy-seven saturated discs at seven different sizes, all competing. Concepts are now small uniform markers with a soft glow, and the weight sits in the type and in the readout card instead. Connection count did not disappear, it moved to where you can actually read it.

**An ambient star mesh.** A canvas behind the graph holds around a hundred slow-drifting points that draw a faint line to any neighbour they pass near. Pure decoration, dim enough never to be mistaken for a real edge, but without it the field reads as a flat void. A survey grid sits under it, masked to fade at the corners.

**Lines are summoned, not permanent.** Only the path you opened stays drawn. Selecting a concept raises its relationships in its own colour and drops them again when you move on, which is what keeps 456 edges from becoming wallpaper.

**A HUD readout anchored to the marker.** Area, link count, and how many connections are still hidden, with the hidden count flagged amber when there is more to find. It renders in screen space rather than graph space, so it stays a fixed legible size at any zoom, and it flips to the other side of the marker near the edge of the canvas. At most two are ever on screen: what you selected, and what you are pointing at.

**One flourish per selection.** A ring expands out of the marker once, and a pulse travels outward along every summoned line, once. Then it stops. Nothing loops, nothing breathes, nothing competes with reading. `prefers-reduced-motion` removes all of it and freezes the star mesh on a single frame.

## What is in scope

77 concepts and 456 relationships, covering every functional area of the Microsoft Entra admin center: Entra ID, ID Protection, ID Governance, Verified ID, and Global Secure Access.

That means the map goes wider than the SC-300 exam outline. Agent ID, Verified ID, Domain Services, Delegated admin partners, Backup and Recovery, and Mobility are all real parts of the portal that the current outline does not test, and they are here anyway, because the goal is to understand the platform rather than only the exam.

Going the other way, several things that matter but are buried inside a blade get their own markers: continuous access evaluation, protected actions, authentication strengths, registration campaigns, app roles, catalogs, Entra Kerberos, and the individual pieces of Global Secure Access (client, traffic forwarding profiles, remote networks, security profiles, private network connector).

Excluded on purpose: Home, Favorites, What's new, Diagnose and solve problems, and New support request. Those are portal navigation and support utilities, not identity concepts, and adding them as markers would say nothing about how anything connects.

## On accuracy

Every concept and every relationship in this map was verified against [Microsoft Learn](https://learn.microsoft.com/entra/). No third-party summaries, no exam dumps.

The relationships got a dedicated verification pass. Rather than drawing edges from memory, I worked through all 77 concepts against the documentation and asked, for each one, which other concepts the docs actually say it configures, contains, enforces, requires, authenticates, scopes, or is assigned to. Portal-menu adjacency did not count. Two features living in the same product area did not count.

That pass confirmed 170 of the 189 edges the map already had, added 286 that were missing, and refuted 14. The refuted ones are worth naming, because they are the kind of thing that feels right and is wrong:

- **Authentication Methods to Windows Hello for Business.** WHfB is not enabled or scoped in the Entra authentication methods policy at all. It is deployed through Intune or Group Policy.
- **Agent Blueprint to App Registration.** The documentation is explicit that agent identities should not be equated with app registrations, enterprise apps, or managed identities.
- **External Identity Providers to Cross-tenant Access.** These are separate mechanisms. Direct SAML federation between two Entra tenants is not supported; Entra always uses native B2B.
- **Identity Protection to Registration Campaign.** The registration campaign lives in the authentication methods policy, not in Identity Protection.
- **Company Branding to Tenant Settings**, **Custom Domains to Tenant Settings**, and **Consent Settings to Defender for Cloud Apps**, all of which were portal adjacency rather than real relationships.

The same pass corrected several concept descriptions. Break-glass account guidance has moved to phishing-resistant passwordless credentials rather than "a different MFA method." The registration campaign now targets passkeys, not just Authenticator. Cross-tenant synchronization creates external members by default, not guests. Domain Services requires Entra Connect Sync specifically, because Cloud Sync is not supported with it. Fraud alert and block/unblock were retired from the legacy MFA blade in March 2025.

Some concepts still connect to only three or four others. That is deliberate. A graph that makes everything look equally interconnected teaches the wrong shape.

Two things worth flagging for anyone using this to study. First, Entra ID changes fast, and a map is a snapshot. Second, this is a learning aid built by someone in the middle of learning, not a reference authority. Verify anything you are about to act on against Microsoft Learn. If you spot something that has drifted, open an issue and I will fix it.

## License

MIT
