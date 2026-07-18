# Security & Automation Engineering — Portfolio

> Self-taught engineer from Vietnam. I got here the practical way: by building
> automation systems that had to survive real-world anti-bot defenses. That work
> gave me a hands-on understanding of how bot-detection, traffic analysis, and
> fingerprinting actually work — and it's pushing me toward the field I want to
> grow into: **bot / anti-bot security engineering**.

🇻🇳 Tiếng Việt: **[README.vi.md](README.vi.md)**

---

## At a glance

| | |
|---|---|
| **Focus** | Web & mobile automation → bot / anti-bot security |
| **Strongest in** | Reverse-engineering web/mobile traffic, request forging, anti-bot analysis |
| **Currently learning** | HTTPS interception (MITM) on Android apps, web/app response tampering |
| **Long-term goal** | Security engineer → founder of a security-first travel platform |
| **Learning style** | Fully self-taught, project-first, ship-then-understand |

---

## About

I don't come from a CS degree or a bootcamp. I learned by building things that
had to *work against systems designed to stop them* — which turns out to be a
fast, unforgiving way to learn how the modern web really defends itself.

Along the way I kept running into the same wall: Akamai, reCAPTCHA, TLS
fingerprinting, device fingerprinting, rate limits, behavioral signals. To get
past that wall repeatedly, I had to understand it deeply. That understanding —
*how detection works, why it works, and where it's brittle* — is exactly what a
defender needs. My goal now is to move from the attacker's side of that wall to
the defender's side, and eventually to build products that are secure by design.

> **A note on framing:** this portfolio focuses on **transferable security
> skills and understanding**, not on operational details or specific targets. I
> describe *capabilities and how they map to defense*, not playbooks.

---

## What I've built (capability areas)

Rather than list every project, here are the **capability areas** I've developed
through real systems — and why each one matters for security work.

- **Traffic reverse-engineering** — reading and reconstructing the request flow
  of web and mobile apps (auth handshakes, tokens, signed requests). → *Core to
  understanding an API's real attack surface.*
- **Anti-bot systems, hands-on** — practical familiarity with how reCAPTCHA,
  behavioral scoring, TLS/JA3 fingerprinting, and device/network fingerprinting
  behave in the wild. → *You can't defend against bots you don't understand.*
- **Request forging & replay** — reproducing authenticated flows outside a
  browser (SRP/SigV4-style signing, header ordering, cookie/session handling).
  → *This is exactly what fraud/bot-defense teams model against.*
- **Browser & device automation** — Chrome DevTools Protocol (raw CDP),
  ADB-driven Android, headless orchestration. → *Understanding automation is
  half of detecting it.*
- **HTTPS interception (MITM)** — intercepting and inspecting app ↔ server
  traffic to understand protocols and data flow (currently deepening this). →
  *The foundational skill for both offense analysis and defensive monitoring.*
- **Cloud & infra** — Cloudflare Workers, D1, edge auth/gating, multi-tenant
  device management. → *Where rate-limiting, gating, and abuse-prevention live.*

See **[docs/skills.md](docs/skills.md)** for the detailed skills matrix, and
**[docs/projects.md](docs/projects.md)** for sanitized project write-ups.

---

## The story: past → present → future

I think of my path in three phases. The full version is in
**[docs/journey.md](docs/journey.md)**.

1. **Past — the automation phase.** Learned to build, at scale, against systems
   that fight back. This is where the raw skills came from.
2. **Present — the pivot.** Turning "how do I get past this detection?" into
   "how would I *build* this detection?" Deepening MITM, protocol analysis, and
   the theory behind anti-bot systems.
3. **Future — the security engineer.** Specializing in bot / anti-bot defense
   (Akamai-class systems), contributing responsibly, and applying it all to
   building secure products.

---

## What I'm learning right now

- **HTTPS interception on Android apps** — mitmproxy, cert pinning, response
  tampering, understanding mobile protocols end to end.
- **The theory under the tools** — TLS fingerprinting internals, why behavioral
  signals work, how anti-bot vendors model trust.
- **Fundamentals I skipped by going project-first** — networking, cryptography
  basics, secure system design.

Full roadmap: **[docs/roadmap.md](docs/roadmap.md)**.

---

## The long game

Near-term I want to become a **security engineer specializing in bot / anti-bot
defense** — the systems that protect large platforms from automated abuse.

Long-term, I'm building toward **[okalob.com](docs/roadmap.md#the-long-game)**,
a travel marketplace for the Vietnamese community in Japan. It's a real product
vision — and it's *why* security matters to me personally: any platform handling
users, payments, and trust has to defend itself against fraud and automation
from day one. My attacker-side experience is what lets me design that defense
seriously.

---

## Contact

- **Name:** vurossie
- **GitHub:** [@vurossie297](https://github.com/vurossie297)
- **Email:** v.t.phong0001@gmail.com

> _This is a living portfolio — I keep updating it as I learn and grow._
