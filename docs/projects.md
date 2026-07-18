# Selected Projects (sanitized)

🇻🇳 [Tiếng Việt](projects.vi.md)

These are described at the level of **skills demonstrated and defensive value**,
without operational detail or specific targets. Each entry answers: *what did I
build, what did it teach me, and how does it translate to security work?*

---

## Custom CDP automation driver

- **What:** A browser automation layer built directly on the raw Chrome DevTools
  Protocol, rather than on top of Selenium/Playwright.
- **Skills:** Low-level browser control, protocol-level scripting, understanding
  exactly what a browser exposes and how automation differs from a human session.
- **Defensive translation:** Knowing how automation drives a browser at the
  protocol level is directly how you *detect* it.

## Mobile automation & traffic analysis (Android)

- **What:** ADB-driven Android automation combined with traffic inspection to
  understand mobile app ↔ server protocols.
- **Skills:** Device-level orchestration, mobile protocol analysis, request
  reconstruction.
- **Defensive translation:** Mobile is where a lot of abuse moves; understanding
  the mobile client is core to mobile abuse defense.

## Authenticated request forging

- **What:** Reproducing authenticated request flows outside a browser, including
  signed-request schemes (SRP / SigV4-style signing, header ordering, session
  handling).
- **Skills:** Cryptographic request signing, auth-flow reverse engineering,
  making a synthetic client behave correctly.
- **Defensive translation:** This is precisely the threat model fraud/abuse teams
  build against — I've lived it.

## Edge auth & multi-tenant gating (Cloudflare Workers + D1)

- **What:** Cloudflare Workers + D1 backends doing device gating, licensing, and
  multi-tenant management at the edge.
- **Skills:** Edge computing, auth/gating logic, rate-limiting, abuse-prevention
  primitives — the **defender's** toolkit.
- **Defensive translation:** This is already defensive engineering; it's where
  gating and abuse-prevention actually run.

## okalob.com (in progress)

- **What:** A full-stack travel marketplace (Next.js, Supabase, payments, maps,
  i18n) — see the [roadmap](roadmap.md#the-long-game).
- **Skills:** Product engineering, and increasingly **security-by-design**:
  anti-fraud and abuse-prevention from the ground up.
- **Defensive translation:** The whole point — building something I then have to
  defend.

---

> If a reviewer wants a live demonstration of any capability above, I'm happy to
> walk through it against a lab environment I control.
