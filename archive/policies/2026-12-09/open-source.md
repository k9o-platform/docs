---
title: "Open Source"
description: "The Kilimanjaro Community Promise — Kilimanjaro Core is SSPL-licensed. Free for developers, startups, and enterprises to build on. Not free for resellers of managed services."
canonical: https://kilimanjaro.dev/open-source
---

The Kilimanjaro Community Promise

# Free for builders.  
Managed for enterprises.

Kilimanjaro Core is our open-source heart. Licensed under the **SSPL (Server Side Public License)**, it is free — and always will be — for developers, startups, and enterprises to build upon, modify, and run in production for their own applications.

Use it to build your dream. Just don’t sell the mountain.

## Where the free line ends

We want everyone to summit the mountain — but we protect the trail for the people who built it. SSPL preserves the four freedoms of open source (use, study, modify, distribute) while preventing what the industry calls _hyperscale extraction_: a large cloud vendor wrapping our engine in a managed service, reselling it, and never contributing a line of code back.

The rule in one sentence: **You are free to use, modify, and distribute Kilimanjaro Core unless you are offering its functionality as a managed service to third parties.** If you do, §13 of the license requires you to open-source your entire management stack alongside it.

Beyond the Core engine, features that ship under [Sovereign Control and Private Perimeter](https://kilimanjaro.dev/pricing) — the Agentic Workflow Engine, HSM integrations, multi-region policy governance — are proprietary extensions that require a commercial license. That’s what funds the 24/7 engineering support your high-altitude mission deserves.

## What you can and can’t do

The quick map. If your use case is on the left, build freely. If it’s on the right, you’ll want to talk to us about a commercial license first.

### Backend for your own application or SaaS

Permitted

Use Kilimanjaro Core as the engine behind your unique product (banking app, analytics tool, internal platform). Your application code stays proprietary.

### Internal company use

Permitted

Run it on your own infrastructure for your own engineering teams, without redistribution.

### Modification and redistribution of the source

Permitted

Fork it, patch it, ship derivatives — as long as modifications remain under SSPL and are not offered as a managed service.

### Self-hosted dev and staging environments

Permitted

Spin up as many instances as you need for engineering, QA, CI, and evaluation — no seat fees, no phone-home, no usage caps.

### Offering Kilimanjaro Core as a managed service

Requires commercial license

You cannot take Kilimanjaro Core and sell it as a hosted backend platform. Under SSPL §13, you'd be required to open-source your entire management stack (billing, orchestration, monitoring) under SSPL too.

### Rebranding as a competing BaaS

Requires commercial license

Repackaging Kilimanjaro Core as your own platform-as-a-service offering is the exact scenario SSPL was written to prevent.

Green Light

## For developers and users

The answers most builders need. You’re the reason the license exists.

### Can I use Kilimanjaro Core for my app or SaaS product?

Yes. SSPL §13 doesn't trigger when you use the platform as the backend for your own unique product. Banking apps, healthcare portals, internal tools, multi-tenant SaaS where Kilimanjaro is the engine and not the primary product — all fully permitted.

### Do I have to open-source my own application code?

No. Your application code stays proprietary as long as you're not offering Kilimanjaro's core functionality as a managed service to third parties. SSPL is a network-service license, not a copyleft on everything that touches the platform.

### Is SSPL OSI-approved?

No. The Open Source Initiative does not approve licenses that restrict commercial use cases like cloud hosting. SSPL is “source-available” by that formal definition, not “open source” — but the freedoms to use, modify, fork, and redistribute are identical to AGPL for every non-reseller case. The distinction matters for procurement paperwork; it does not affect how you build on the platform.

### What about the client SDKs and drivers?

The client libraries — Node, Python, Go, Rust, Swift, Kotlin, Flutter — are licensed under Apache 2.0. Connecting to Kilimanjaro from your application carries zero SSPL obligations. The license boundary sits at the server core, not the client.

Red Light · SSPL §13

## For would-be resellers

The line SSPL draws — and why it’s there. If your business model involves reselling Kilimanjaro as a managed service, read this section carefully.

### What is the "SaaS loophole" SSPL closes?

Under SSPL §13, if you make the functionality of Kilimanjaro available to third parties as a service, you must release the complete source code of your entire management stack — provisioning, billing, monitoring, orchestration, web UIs, management APIs, everything — under SSPL. In practice this makes it economically impossible to build a closed-source managed service on top of Kilimanjaro without contributing back.

### What counts as "offering the functionality as a service"?

Providing a managed Kilimanjaro instance to external customers, or a “Backend-as-a-Service” offering where the primary value the customer pays for is the Kilimanjaro engine itself. If the platform IS the product you’re selling, §13 applies.

### What does NOT count?

Running Kilimanjaro inside your SaaS as one component among many (e.g. the database behind a CRM, the key-store behind an auth product). Your product’s primary value is the CRM or the auth — not Kilimanjaro. §13 does not trigger.

Safe Route

## For enterprise legal and compliance

If SSPL isn’t a fit for your procurement process, the commercial tiers are.

### What if my legal team won’t approve SSPL?

Point them to our Sovereign Control or Private Perimeter tiers, which are governed by a traditional commercial license that bypasses SSPL entirely. Standard enterprise indemnification, warranty, and support terms. No copyleft boundary anywhere in the contract.

### Which features require a commercial license even if we self-host?

Enterprise-only extensions are not included in Kilimanjaro Core: the Agentic Workflow Engine, HSM integrations, multi-region policy governance, air-gapped deployment tooling, and the dedicated-hardware Private Perimeter build. These are proprietary modules that require a Sovereign Control or Private Perimeter license.

### How does migration from Community to commercial work?

Your Kilimanjaro Core deployment transitions cleanly to Sovereign Control without a data migration — the same engine runs under the commercial license, with the enterprise modules unlocked. Typical transition: 2–4 weeks, zero downtime. We handle the contract; you keep your data, your schemas, and your team’s muscle memory.

### What about contributions back to Kilimanjaro Core?

PRs are welcome and reviewed by the same engineering team that ships the commercial tiers. We sign a standard CLA so contributions can flow into both Core and the commercial products. The Core project’s roadmap is maintained in the open on GitHub.

### Start with Core

Clone the repo, run it on your hardware, and ship. The full source is on GitHub, the self-host guide is in the docs.

[View on GitHub](https://github.com/k9o-platform)[Self-host guide](https://docs.kilimanjaro.dev)

### Need a commercial license?

Sovereign Control and Private Perimeter ship under a standard commercial license, bypass §13 entirely, and unlock the enterprise modules. Talk to an engineer.

[Request a briefing](mailto:hello@kilimanjaro.dev?subject=Enterprise+%E2%80%94+License+Inquiry)[See pricing](https://kilimanjaro.dev/pricing)

This page summarises the Kilimanjaro Community Promise in plain English. The binding legal text is the [SSPL v1](https://kilimanjaro.dev/sspl.txt) for Kilimanjaro Core and the commercial license agreement for the paid tiers. Nothing on this page constitutes legal advice. If you’re interpreting the license for a specific commercial scenario, talk to your counsel — or to us.

---
[View this page on kilimanjaro.dev](https://kilimanjaro.dev/open-source)
