# Sticky Girl Math

> Is this deal actually worth your time?

**Live:** https://ketchupmayo9.github.io/sticky-girl-math/

Sticky Girl Math reframes everyday discounts as opportunity-cost decisions. Punch in a deal — regular price, sale price, your hourly rate — and an interactive curve shows the exact minute the deal flips from win to loss.

The math is real. The voice is "girl math": your smartest friend, who happens to do spreadsheets.

## Widgets in the suite

- **Queue Calculator** (`index.html`) — the original break-even calculator: is this deal worth your time?
- **I Earned This** (`i-earned-this.html`) — a receipt builder that tallies your week's smart choices into an "earned" reward. It's girl math, pointed the other way. Full write-up: [ABOUT.md](ABOUT.md).

## Try it

On the live site, tap a preset (Boba, Serum Sale, Free Ship, Warehouse Sale) and drag the dot along the curve. The dot glows green when you're winning, amber at break-even, red once the queue has eaten your savings.

Or share a deal pre-filled via URL:

```
https://ketchupmayo9.github.io/sticky-girl-math/?reg=13&deal=0.21&rate=30&name=Boba
```

That's the share loop: whoever taps your link lands on the calculator with your deal already entered, ready to drag.

## How it works

Three inputs, one curve.

```
savings        = regular − sale
breakeven_min  = (savings / hourly_rate) × 60
net_at(t_min)  = savings − (t_min / 60) × hourly_rate
```

Below the break-even minute, the discount is winning. Above it, the time you spent waiting cost more than the discount saved. The dot is you. Drag it to see how long you're willing to wait.

## Architecture

This widget is the first in a planned family of breakeven calculators — Queue, Free-Shipping, Subscription-Cancel, Drive-for-a-Deal. Each future widget will live in its own repo and fork from this one, with the math kept in sync via a fenced "math kernel" comment block rather than a shared library.

The reasoning — why "fork with shared math kernel" rather than a templated SDK, and when that decision would be revisited — lives in [`docs/ADR-001-architecture.md`](docs/ADR-001-architecture.md).

The family-level contract is declared in [`sgm-manifest.json`](sgm-manifest.json).

## Status

- **v0.1** — Single widget. Deployed. URL-param deep linking working. Math kernel fence in place.
- **v0.5 (next)** — Widget #2 (likely Free-Shipping) authored as a fork.
- **v1.5 (passive trigger)** — If the same patch hits 3+ sibling widgets in succession, an ADR-002 will reconsider engine extraction.

Known limitations of v0.1:
- No PWA / offline support yet — needs network on first load.
- Share text doesn't yet embed the recipient's verdict; only the deal.
- No screenshot in this README. The live link is the demo for now.

## Stack

Single-file HTML + CSS + vanilla JavaScript. Canvas API for the curve. Google Fonts (Space Mono, DM Sans) for type. No build step, no framework, no backend. Deploys via GitHub Pages.

## How it was built

Co-built in [Claude Code](https://docs.anthropic.com/en/docs/claude-code) with Anthropic's Claude — pair-programmed at a senior-developer-friend tempo, with architecture decisions documented as ADRs in `docs/`. Commit history shows the trail. The math, the canvas drawing, and the design system were authored together over a single session.

## License

[MIT](LICENSE) — take it, fork it, build your own widget in the family. If you do, drop a manifest at the root and link siblings.
