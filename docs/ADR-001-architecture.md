# ADR-001: Sticky Girl Math — Fork with shared math kernel

**Status:** Accepted (revised)
**Date:** 2026-05-24
**Deciders:** Erika (sole)
**Tags:** architecture, refactor, portfolio, widget-family
**Supersedes:** ADR-001 (original recommendation, Option C — Template extraction)

---

## Revision note

The original ADR-001 (drafted earlier today, same date) recommended **Option C — lightweight template extraction**: convert today's `index.html` into an `engine.html` with `{{PLACEHOLDERS}}`, with each widget authored as a config file consumed at build time.

That recommendation has been overturned after re-reading the *actual* objective:

> Minimise the need to converge into one codebase if there is ever a need to, and maintain easily across.

The original ADR optimised for the inverse — *eventually converging* into a shared engine, with template extraction as the on-ramp. That's the wrong on-ramp for a product whose explicit goal is market exploration through a series of independently-released calculators. Templates pre-commit you to an abstraction; forking preserves the right to let each widget diverge based on user signal.

This revision applies the AWS/Brooks framing properly. See [§ Decision rationale](#decision-rationale).

---

## Context

### Where we are (2026-05-24)

- v0 is shipped: a single self-contained `index.html` calculator deployed at <https://ketchupmayo9.github.io/sticky-girl-math/>
- The math, the canvas rendering, the drag interaction, the seeded girl-math copy, and the adaptive Y-axis are all proven on iPhone Safari
- The product spec describes a family of related calculators (Queue, Free-Shipping, Subscription-Cancel, Drive-for-a-Deal, Cost-Per-Wear)
- The deploy pattern (`gh repo create` + `gh api pages`) takes ~35 seconds end-to-end and has been validated

### What's changed since this morning

The stated objective has been clarified: **the goal is to release a series of calculators to test market resonance and gather feedback, with each calculator preserving the right to diverge based on what users respond to.** Convergence into a shared engine is optional, not destination.

This reframes the architecture question from "how do we DRY this up?" to "how do we maximise the optionality of each widget while keeping the family recognisable?"

---

## Decision

**Adopt Option B+ — Fork-and-edit with a documented shared math kernel.**

Concretely:

1. **One GitHub repo per widget.** No monorepo, no shared build step. Each widget is its own deployable artifact with its own repo, README, Pages URL, and (eventually) commit history.
2. **Each widget's `index.html` is a self-contained fork** of the previous widget. Copy, edit framing/copy/presets, redeploy.
3. **A clearly-fenced "math kernel" comment block** inside each widget marks the math invariants that must stay in sync across the family. Drift is acceptable on UI, copy, and interaction; drift on the kernel requires a deliberate, dated review.
4. **A tiny `sgm-manifest.json` in each repo** declares family membership, kernel version, and sibling links. This is the contract that holds the family together without holding the code together.
5. **Convergence is deferred until proven, not assumed.** When the same patch has been applied to three or more widgets in succession with no divergence, that's the evidence-based signal to extract an engine. Until then, fork.

---

## Decision rationale

### The objective shift changes the answer

The original ADR was right *for a different objective*. Template extraction is the correct move when you're confident the abstraction is real and you want to amortise authoring cost across many widgets. It is the wrong move when you are deliberately exploring which widget patterns work.

The user's actual objective — release widgets, see which resonate, let each evolve — calls for a different value function:

| Optimise for | Original ADR | Revised ADR |
|---|---|---|
| DRY authoring | High | Low |
| Per-widget divergence | Low (template fights it) | High (default state) |
| Independent deployability | Medium (single Pages source) | High (one repo each) |
| Optionality to converge later | Low (already committed to template) | High (diff the forks when patterns prove out) |
| Cost of bug fix across N widgets | O(1) | O(N) manual |
| Cost of UI experiment per widget | Medium (extend template) | Zero |

The bottom two rows are the trade-off. The original ADR sold the O(1) bug fix as a free win. The revised ADR notes that the O(N) cost is small (math kernel is ~10 lines) and is the *price you pay for the right above it* — zero-cost UI experimentation per widget.

### Brooks: "Plan to throw one away; you will, anyhow"

Today's v0 is the prototype. The question isn't "how do we generalise this into a reusable engine?" — it's "what should widget #2 look like, now that we have data about how widget #1 feels?" Fork-and-edit is the version of Brooks's principle applied at widget scale: the second build is allowed to be different from the first, not constrained by it.

### AWS / Bezos 2002 mandate: "Share contracts, not code"

The AWS architectural insight worth borrowing here is that loosely-coupled services with duplicated business logic are more resilient than tightly-coupled services with shared libraries. The cost is duplication. The benefit is autonomy.

Applied to Sticky Girl Math:

- Each widget is a service.
- The *contract* — what makes them feel like family — is the visual identity, the share-card format, and the math definition. These are declared in the manifest and the kernel comment block.
- The *code* is each widget's business. Forks are not a failure mode; they're the architecture.

### The cost of a wrong abstraction is higher than the cost of duplication at this scale

The math is ~10 lines. The "engine" code (canvas drawing, drag handling, decision rendering) is ~600 lines but tightly coupled to the visual design — and the visual design is exactly the thing we want to be free to mutate. Extracting an engine now means freezing the visual design now. We don't want to freeze it; we want to mutate it across widgets and see what works.

---

## Options Reconsidered

### Option A: Full SDK refactor now
Engine into `engine/*.js` files, build step, config-driven widgets. **Rejected** for the same reason as the original ADR: speculative abstraction with only one consumer. The objective shift makes this even less attractive — full SDK is the *maximum* commitment to convergence, the opposite of what's wanted.

### Option B: Fork-and-edit (no kernel discipline)
The naive version of forking — just copy and edit. **Insufficient.** With no fenced kernel, math will drift across widgets and you won't notice until a user complains. Adopting B without B+ is the version that earned forking its bad reputation.

### Option B+: Fork-and-edit with shared math kernel — **ADOPTED**
Forking preserved as the default authoring move, with discipline added at the one place where drift is genuinely dangerous (the math itself). See full pattern in [§ The math kernel pattern](#the-math-kernel-pattern).

### Option C: Template extraction
Original ADR's recommendation. **Superseded.** Right for a different objective; wrong for "release a series and see what resonates."

### Option D: Wait for organic signal before any further work
**Still rejected.** User has signalled intent to build the next widget. Holding for signal contradicts that intent.

---

## The math kernel pattern

Inside each widget's `index.html`, the math is fenced with a highly-visible comment block:

```js
// ═══════════════════════════════════════════════════════════════
// STICKY GIRL MATH — SHARED MATH KERNEL  v1.0.0
// Last reviewed against canonical: 2026-05-24
// Canonical source: github.com/KetchupMayo9/sticky-girl-math-queue
//
// IF YOU CHANGE THIS, change it in every SGM widget in the family
// and update both the version number and the "last reviewed" date.
// Everything below this fence is widget-specific and free to diverge.
// ═══════════════════════════════════════════════════════════════
function computeSavings(regular, deal) {
  return regular - deal;
}
function computeBreakevenMinutes(savings, hourlyRate) {
  return (savings / hourlyRate) * 60;
}
function netAt(savings, hourlyRate, minutes) {
  return savings - (minutes / 60) * hourlyRate;
}
// ═══════════════════════════════════════════════════════════════
// END SHARED KERNEL
// ═══════════════════════════════════════════════════════════════
```

### Why this works

- **The math is ~10 lines.** Re-pasting it is a 30-second operation, not a refactor.
- **The visual fence is greppable.** `grep -A 12 "STICKY GIRL MATH — SHARED MATH KERNEL" widgets/*/index.html` audits the whole family in one command.
- **Version number + review date catch drift.** If widget B's kernel version is `1.0.0` and widget A's is `1.1.0`, you have an explicit signal to sync.
- **The fence is a social contract.** It tells anyone reading the file: *this block is family, not personal. Below the fence is yours.*
- **No tooling required.** No linter, no CI check, no shared package. Just discipline and grep.

### When to bump the kernel version

- **Patch (1.0.0 → 1.0.1):** Renamed a variable, added a comment, changed nothing about behaviour.
- **Minor (1.0.0 → 1.1.0):** Added a function (e.g., a helper for variant widgets like Drive-for-a-Deal). Backwards compatible.
- **Major (1.0.0 → 2.0.0):** Changed an existing function's signature or behaviour. All sibling widgets must update.

When a major bump happens, you have an explicit decision: which siblings do you carry forward, and which do you let lag? Lagging is acceptable for widgets you're considering retiring; carrying forward is required for widgets still in active use.

---

## The manifest contract

Each widget repo contains a `sgm-manifest.json` at the root:

```json
{
  "family": "sticky-girl-math",
  "widget_id": "queue-calculator",
  "widget_name": "Queue Calculator",
  "version": "1.0.0",
  "kernel_version": "1.0.0",
  "kernel_reviewed_on": "2026-05-24",
  "share_format_version": "1.0.0",
  "siblings": [
    "https://ketchupmayo9.github.io/sticky-girl-math-queue/",
    "https://ketchupmayo9.github.io/sticky-girl-math-shipping/"
  ],
  "repo": "https://github.com/KetchupMayo9/sticky-girl-math-queue"
}
```

### Why a manifest at all

- **Audit tool.** A 5-line bash script can fetch all sibling manifests and report kernel version drift.
- **Cross-widget discovery without a landing page.** Each widget can render "see other calculators in this family" from its own manifest's `siblings` array.
- **Future-proofs the share-card format.** When you bump `share_format_version`, you know which widgets are compatible.
- **Lightweight contract.** It's a JSON file. No schema enforcement, no registry server, no service mesh. The cost is approximately zero.

---

## Repo and deployment strategy

### One repo per widget

| Widget | Repo | Deployed URL |
|---|---|---|
| Queue (current v0) | `KetchupMayo9/sticky-girl-math` *(or rename to -queue)* | <https://ketchupmayo9.github.io/sticky-girl-math/> |
| Free-Shipping | `KetchupMayo9/sticky-girl-math-shipping` | `…sticky-girl-math-shipping/` |
| Subscription-Cancel | `KetchupMayo9/sticky-girl-math-subscription` | `…sticky-girl-math-subscription/` |
| Drive-for-a-Deal | `KetchupMayo9/sticky-girl-math-drive` | `…sticky-girl-math-drive/` |

### Why not a monorepo

| Concern | Monorepo answer | Multi-repo answer |
|---|---|---|
| What if one widget gets traction and needs its own custom domain? | Extract that widget into its own repo first | Already isolated |
| What if one widget gets sponsored and needs different licensing? | Repo-level licensing impossible | Trivial |
| What if one widget needs to be archived or deleted? | Touchy — affects siblings' commit graph | Trivial |
| What if a sponsor wants to fork one widget? | Awkward subtree extraction | Standard fork |
| Cost of creating each repo | Lower (one-time setup) | Higher per widget (~30 seconds — proven today) |
| Cross-widget linking | Easier (relative URLs) | Done via manifest siblings array |
| Family branding consistency | Easier to enforce | Enforced by kernel + manifest, not by codebase |

The 30-second-per-repo overhead is genuinely cheap given the `gh repo create` + `gh api pages` pattern. The optionality benefits — sponsorship, custom domains, archival, forking — compound across the family.

### Naming convention

`sticky-girl-math-<widget-id>` for all widgets except the original, which can either be renamed to `sticky-girl-math-queue` for symmetry, or left as `sticky-girl-math` and treated as the canonical/default. The original ADR's footnote on "if you ever buy stickygirlmath.com" still applies — a custom domain can map any path to any repo's Pages URL via DNS/CNAME, so naming is reversible.

**Recommended:** leave today's repo as `sticky-girl-math` and treat it as the queue-calculator canonical until a second widget exists. Rename only if the symmetry becomes useful.

---

## Consequences

### What gets easier

- Authoring widget #2 is a 1-hour job: `gh repo create`, copy `index.html`, swap framing/copy/presets, `gh api pages`, done.
- Each widget can be a polished portfolio piece in its own right — own README, own screenshot, own narrative.
- UX experimentation per widget is free. You can put a slider in one and a curve in another and see what users prefer.
- Sponsorship, custom domains, and licensing are all per-widget decisions.
- "Killing" a widget is a `gh repo archive` away. No cleanup of shared code required.
- The repo at `KetchupMayo9/sticky-girl-math` becomes a *family*, visible across GitHub as a series of related portfolio pieces.

### What gets harder

- Math fixes are O(N) — but with N=4 widgets and ~10 lines of math, this is ~5 minutes of work, well-scaffolded by the kernel fence.
- UX polish that you *want* applied to all widgets has to be applied manually to each. Mitigation: when you find a UX pattern that should clearly be family-wide (e.g., the touch-action fix), apply it to all siblings in one focused session, and bump a `ux_baseline_version` in the manifests.
- No single place to "fix the family." Mitigation: a tiny audit script (under `tools/audit-family.sh` in a central repo, or just a gist) can fetch all sibling manifests and check kernel/UX version drift.
- README/screenshot maintenance per widget. Mitigation: a template README in the first widget, copied along with the HTML when forking.

### What we'll need to revisit

- **The "kill switch" for the math kernel.** If a math change is truly safety-critical (e.g., we discover a bug that changes the verdict's sign), the existing kernel pattern is too informal. If this happens, write a one-page "math hotfix runbook" that lists all sibling repos and the patch command. Don't pre-build this until it's needed.
- **Branding drift.** Without a shared CSS file, each widget could visually diverge over time. This may be desirable (different verticals, different audiences) or undesirable (looks unprofessional). Re-evaluate after widget #3 ships.
- **Convergence trigger.** When the same patch has been applied to 3+ widgets with no per-widget customisation in 3+ months, that's the signal that an engine extraction is overdue. See [§ Trigger for re-evaluation](#trigger-for-re-evaluation).

---

## Action items

Sequenced for the next 1–2 sessions.

### v0.1 (housekeeping on today's repo)
- [ ] Add `README.md` to `sticky-girl-math` repo (1-line description, screenshot, live link, "part of the Sticky Girl Math family")
- [ ] Add `sgm-manifest.json` to `sticky-girl-math` repo (siblings array empty until widget #2 exists)
- [ ] Insert the math kernel fence comment block into `index.html` around the existing math (`netAt`, `breakevenMin = (savings / h) * 60`). The math doesn't move; only the comment fence is added.
- [ ] Add URL-param deep linking (`?reg=13&deal=0.21&rate=30&name=Boba`) so share-card recipients land with the deal pre-filled.

### v0.5 — Author widget #2
- [ ] Decide which widget is #2 (recommend: see [§ Recommended widget #2](#recommended-widget-2))
- [ ] `gh repo create KetchupMayo9/sticky-girl-math-<id> --public --source=. --remote=origin --push --description="..."`
- [ ] Fork: `cp ../sticky-girl-math/index.html ./index.html`
- [ ] Edit: framing (title, subtitle, tagline), field labels and emojis, presets, copy pools per verdict, share-text template, OG meta tags. The math kernel block stays untouched.
- [ ] Update `sgm-manifest.json` (widget_id, siblings array now references both repos)
- [ ] Update the siblings array in widget #1's manifest too
- [ ] `gh api -X POST repos/.../pages -f source[branch]=main -f source[path]=/`
- [ ] Verify deploy
- [ ] Commit

### v1.0 trigger watch (passive)
- [ ] After widgets #3, #4, etc. ship — if the same patch has been applied to 3+ siblings, log it. After three such patches in a 90-day window, schedule an ADR-002 to consider engine extraction.

---

## Trigger for re-evaluation

This ADR should be revisited (potentially superseded by ADR-002) when **any** of the following are true:

1. **Repeated patches across siblings.** The same non-cosmetic change has been applied to 3+ widgets in succession, with no widget-specific customisation. This is evidence that the abstraction is real and worth extracting.
2. **A new widget needs the kernel to change in a non-backwards-compatible way.** Major kernel version bumps that propagate to all siblings start to feel like the wrong tool for the job past N=4.
3. **You hire or collaborate.** As soon as someone else touches the codebase, the "discipline-based" kernel sync stops being reliable. That's the moment to extract a real shared engine.
4. **A widget gets serious traffic and demands a CI/CD pipeline.** That widget's needs may pull it out of the family entirely, or pull the family up to its level.

Until then: fork.

---

## Recommended widget #2

Based on the spec's v1 launch set, ranked by what tests the most useful hypothesis:

| Candidate | Tests this hypothesis | Difficulty to fork |
|---|---|---|
| **Free-Shipping Calculator** | "Does the breakeven framing land on a *digital* decision (cart filler) as well as a *physical* one (queue)?" | Easy — same math, two inputs instead of three (set `regularPrice` = shipping fee, `dealPrice` = 0) |
| **Subscription-Cancel** | "Does the breakeven framing land on a *frustration* decision, not just an opportunity decision?" | Easy — same math (savings = one month's bill, time = navigating cancel flow) |
| **Drive-for-a-Deal** | "Does the family stretch to a fundamentally different domain (driving, fuel)?" | Medium — same kernel but new variables (distance, fuel cost). First widget that tests whether the kernel needs to grow. |

**Recommendation: Free-Shipping is the cleanest fork** for proving the pattern works. Same math, same UI shape, different framing and copy. If the fork pattern survives Free-Shipping with kernel intact, that's strong evidence the architecture is right. Drive-for-a-Deal becomes a useful stress test later — a widget that *intentionally* probes whether the kernel needs to grow.

---

## Appendix — Explicitly deferred

- **PWA manifest + service worker.** Per-widget concern. Add when a widget proves sticky enough to deserve offline support.
- **OG image generation.** Per-widget concern. Hold until a widget shows share-loop traction.
- **Custom domain (`stickygirlmath.com`).** Family-level concern. Buy when widget count >3 and traffic justifies the $12/yr.
- **Engine extraction into `engine/*.js`.** Deferred per the trigger conditions above. Not before widget #4 at the earliest.
- **Cross-widget analytics dashboard.** Out of v1.x. Each widget can ship a privacy-friendly counter (Plausible, Umami) independently if needed.
- **iOS-native wrapper (Capacitor / WKWebView).** Out of scope. The family is a web product. If one widget proves dominant and justifies a native wrap, do it for *that* widget only.
- **A landing page at `KetchupMayo9.github.io/sticky-girl-math`.** Manifest siblings array does this job until widget count >5.

---

## Appendix — Family-level tooling (when needed, not now)

When the family grows past 3 widgets, the following lightweight tools become useful:

- **`tools/audit-family.sh`** — fetches all sibling manifests, reports kernel and UX baseline version drift.
- **`tools/apply-family-patch.sh`** — given a unified diff, applies it to all sibling repos in turn. Manual review per repo, but eliminates the repetitive cloning/branching.
- **`docs/AUTHORING.md`** — one-page guide for "how to fork the next widget." Lives in the canonical widget's repo (or a separate `sticky-girl-math-meta` repo) and references the kernel pattern, manifest schema, and naming conventions.

None of these are blockers for widget #2. Add them when the manual cost actually becomes painful, not before.
