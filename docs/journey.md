# My Journey: Past → Present → Future

🇻🇳 [Tiếng Việt](journey.vi.md)

I'm a self-taught engineer. I didn't learn security from a curriculum — I learned
it by hitting real defenses over and over until I understood them. This is the
honest arc of how I got here and where I'm going.

---

## Phase 1 — The automation phase (past)

I started by building automation: browser-driven and request-driven systems that
interacted with real web and mobile services at scale.

What made this phase valuable wasn't the automation itself — it was that the
targets **fought back**. To keep systems working, I had to repeatedly understand
and reason about:

- how authentication handshakes and signed requests are constructed,
- how anti-bot systems (reCAPTCHA, behavioral scoring, fingerprinting) decide
  what looks automated,
- how TLS and device fingerprints betray a client,
- how rate limits, gating, and trust signals are enforced at the edge.

**What I take from this phase:** a practical, ground-truth model of how the
modern web detects and resists automation. Most people learn anti-bot theory
from blog posts; I learned it by being on the receiving end of it.

---

## Phase 2 — The pivot (present)

At some point the interesting question flipped. It stopped being *"how do I get
past this detection?"* and became *"how would I build this detection — and how
would I build it better?"*

That reframe is the whole pivot. The same knowledge that lets you evade a system
is what lets you design one. Right now I'm:

- deepening **HTTPS interception / MITM** on mobile apps to understand protocols
  end to end,
- studying the **theory** under the tools I used empirically (TLS fingerprinting
  internals, behavioral models, trust scoring),
- filling in **fundamentals** I skipped by going project-first: networking,
  cryptography basics, secure system design.

I'm doing this in the open, responsibly — the goal is to become someone who
strengthens systems, not someone who quietly breaks them.

---

## Phase 3 — The security engineer (future)

Where I'm headed:

- **Near-term:** a role as a **bot / anti-bot security engineer** — the people
  who defend large platforms against automated abuse (Akamai-class systems,
  fraud/abuse defense, detection engineering).
- **Mid-term:** contribute responsibly to the field — write-ups, CTFs,
  responsible disclosure, building a public track record of defensive work.
- **Long-term:** apply everything to building **secure-by-design products** of
  my own, starting with [okalob.com](roadmap.md#the-long-game).

The thread connecting all three phases is the same: I understand how these
systems fail, so I can help make them not fail.

---

## Why this arc is a strength, not a liability

Plenty of security engineers have only ever seen the defender's side. My edge is
that I've spent real time on the other side of production anti-bot systems — not
in theory, but against live defenses that were actively trying to stop me. That's
the exact adversarial intuition a bot-defense team needs, and I'm choosing to
point it at building defenses.
