# Skills Matrix

🇻🇳 [Tiếng Việt](skills.vi.md)

Honest self-assessment. Levels: **Working** (used in real projects), **Solid**
(comfortable, could teach it), **Learning** (actively studying now).

---

## Security & anti-bot understanding

| Skill | Level | How I built it |
|---|---|---|
| Anti-bot detection concepts (behavioral, fingerprint, rate-based) | Solid | Repeatedly reasoning about live detection |
| TLS / JA3 fingerprinting | Working | Client-side impact, now studying internals |
| Device & network fingerprinting | Working | Practical, on real mobile/web clients |
| reCAPTCHA / challenge systems (behavioral model) | Working | Empirical, in the wild |
| HTTPS interception / MITM (mobile) | Learning | mitmproxy, cert pinning, response tampering |
| Responsible disclosure / defensive mindset | Learning | Deliberately building this now |

## Reverse engineering & protocol analysis

| Skill | Level | How I built it |
|---|---|---|
| Web traffic reverse-engineering | Solid | Reconstructing auth flows, tokens, signed requests |
| Mobile app traffic analysis | Working | ADB + interception on Android |
| Request forging & replay (SRP, SigV4-style signing) | Working | Reproducing authenticated flows outside browsers |
| Header/cookie/session semantics | Solid | Making forged requests indistinguishable |

## Automation & tooling

| Skill | Level | How I built it |
|---|---|---|
| Chrome DevTools Protocol (raw CDP) | Solid | Custom drivers, not just Selenium/Playwright wrappers |
| Android automation (ADB) | Working | Device-level orchestration |
| Python | Solid | Primary language for all tooling |
| Headless orchestration / multi-device | Working | Managing fleets of clients |

## Cloud, infra & product

| Skill | Level | How I built it |
|---|---|---|
| Cloudflare Workers + D1 | Working | Edge auth, gating, multi-tenant device mgmt |
| Edge rate-limiting / gating / abuse-prevention | Working | Built the defender's side here too |
| Full-stack product (Next.js, Supabase, payments) | Working | Building okalob.com |
| JavaScript / TypeScript | Working | Web + Workers |

---

## What I'm honest about *not* knowing yet

- Formal networking & cryptography fundamentals (studying now).
- Large-scale detection engineering / ML-based abuse detection.
- Enterprise SOC / blue-team tooling and process.
- Formal secure-code-review and threat-modeling methodology.

Naming the gaps is part of the point — I know exactly where I need to grow, and
[the roadmap](roadmap.md) is how I'm closing them.
