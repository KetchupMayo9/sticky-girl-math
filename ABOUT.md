# I Earned This 💅 — About

> The second widget in the **Sticky Girl Math** suite. A receipt builder that tallies
> your week's smart money choices and hands you a *specific, named reward* you've
> earned the guilt-free right to buy. Not a savings tracker — an **earnings** tracker.

---

## The elevator version

You tap your wins from the week — kopi instead of a $7 latte, cooked instead of
GrabFood, MRT instead of Grab — and they print onto a receipt that totals up what
you *earned*. The total unlocks a reward tier ("🧋 an ube matcha with bread —
guilt-free"), and each new win climbs you toward the next one. When you're done, you
export the receipt as a 9:16 story and post it. The whole thing takes under 60 seconds.

---

## The cultural insight it's built on

The app sits deliberately on a tension that's very real for Gen Z Singapore right
now — caught between two opposing online money moods.

**Mood 1 — "treat culture" / micro-luxuries.** Gen Zs and millennials in Singapore
are spending **up to $1,000/month on "micro luxuries"** — bubble tea, matcha lattes,
Pop Mart/Labubu, Sonny Angel, facials, manicures. The reasoning is explicitly
emotional: *"I deserve a little reward after working so hard"* and *"I buy what I like
and it makes me happy."* ([Her World Singapore](https://www.herworld.com/independence/money/bubble-tea-pop-mart-toys-and-matcha-lattes-gen-zs-and-millennials-spend-1000-month-micro-luxuries))
Boba is near-universal — **94% of 20–29-year-olds bought bubble tea in the last 3
months** — and matcha is the top tea choice in Singapore (~67%). ([YouGov](https://yougov.com/articles/52626-more-than-a-sip-tea-habits-in-southeast-asia-hint-at-bigger-consumer-shifts))

**Mood 2 — the guilt counter-trend.** Against that, the 2024–25 feeds are full of
**"loud budgeting"** (publicly, proudly saying "no, I'm saving for X") and
**"underconsumption core"** (use what you have, shop your closet, anti-overconsumption).
([CNBC](https://www.cnbc.com/select/social-media-money-trends-2024/), [U.S. News](https://money.usnews.com/money/personal-finance/spending/articles/will-underconsumption-cure-gen-zs-money-woes))

**The synthesis the app sells.** The original viral frame is **"girl math"** — TikTok
logic that justifies spending ("anything under $5 is basically free"), revealing a
Gen-Z sense that *money isn't real*. ([Fortune](https://fortune.com/2023/08/19/girl-math-tiktok-money-trend-gen-z-millennial-financial-stress-women-consumer-spending/))
**"I Earned This" is girl math pointed the other way.** Instead of justifying the
splurge after the fact, it *funds* the splurge by reframing each cheaper choice as an
active earning. You get the treat (Mood 1) *and* the moral high of budgeting (Mood 2):
the cheaper choice becomes the thing that buys the reward, guilt-free. The same forces
drive the **Labubu/Pop Mart** craze, which analysts call **"emotional" or "new
consumption"** — young people spending on small pleasures over big-ticket items.
([Fortune](https://fortune.com/article/labubu-china-gen-z-new-consumption-brands-viral-toy-social-media/))

> **Honest flag:** Moods 1 & 2 and girl-math are all directly sourced. The "synthesis"
> — that *this app* resolves the tension — is the product's framing/thesis, not a
> quoted trend. It's defensible positioning, not a measured fact.

---

## What it does — the core loop

1. **Land** → header, scrollable quick-tap chips, and an empty receipt at $0.00.
2. **Tap a win** (or add a custom one) → it slides onto the receipt, the running total
   count-animates upward, and the reward preview updates live.
3. **Repeat** → the receipt grows, the total climbs, the reward tier escalates. Tap the
   same chip multiple times = "kopi over latte × 5 days."
4. **Feel done** → see your final reward card, share the receipt as a story, or reset.

---

## Feature-by-feature

- **Quick chips** — pre-filled Singapore tradeoffs (kopi over latte $4, cooked over
  GrabFood $15, MRT over taxi $12, walked over Grab $8, cancelled unused sub $14.99,
  resisted impulse buy $20…). Horizontally scrollable, tappable repeatedly, with a
  tap-pulse for feedback.
- **Custom entry** — a one-row form: a cycling emoji button, "Describe your win", a
  `$` amount, and **+**. Enter-to-submit; invalid input flashes.
- **The receipt** — Space Mono, dot-matrix energy, paper-edge gradient. Each line is
  `emoji · label · +$amount` with dotted separators and a × to remove. New items
  slide+fade in (200ms).
- **Running total** — large, peach→pink→purple brand gradient, count-animated via
  `requestAnimationFrame` (~400ms easeOutCubic).
- **Reward card** — shows the reward your total currently unlocks, plus the next tier
  and exactly how much more you need ("🍷 Friday night out — $6.10 away"). That gap is
  the mini-game: *one more win gets me there.* Crossing a threshold pulses the card and
  bounces the emoji.
- **Reward ladder** — 🫧 keep going → ☕ fancy coffee ($3) → 🧋 ube matcha with bread
  ($8) → 🍜 that pho place ($15) → 🍷 Friday night out ($25) → 💅 nail appointment
  ($40) → 👟 sneakers in your cart ($60) → 👜 you know the one ($100).
- **Share as a 9:16 story image** *(planned — current build shares text + clipboard)* —
  will render the receipt to a 1080×1920 PNG so it posts to Instagram Stories / WhatsApp
  Status (which reject plain text), with desktop fallback to download + copied caption.
- **Reset** — two-tap confirm ("You sure?").

---

## Why these specific items (grounded mapping)

| In-app element | Grounded in |
|---|---|
| Rewards: fancy coffee, ube matcha, boba-adjacent treats | Matcha = SG's top tea trend (~67%); boba near-universal among 20-somethings ([YouGov](https://yougov.com/articles/52626-more-than-a-sip-tea-habits-in-southeast-asia-hint-at-bigger-consumer-shifts)) |
| Reward: 💅 nail appointment, treat tiers | Facials & manicures named as core SG micro-luxuries ([Her World](https://www.herworld.com/independence/money/bubble-tea-pop-mart-toys-and-matcha-lattes-gen-zs-and-millennials-spend-1000-month-micro-luxuries)) |
| Chips: kopi over latte, MRT over taxi, cooked over GrabFood | Real SG trade-off behaviour — "eating at home 4 days/week to afford indulgences"; the $7-coffee habit ($150/mo) is in the source ([Her World](https://www.herworld.com/independence/money/bubble-tea-pop-mart-toys-and-matcha-lattes-gen-zs-and-millennials-spend-1000-month-micro-luxuries)) |
| "Cancelled unused sub" chip | Underconsumption core's "subscription creep" target ([CNBC](https://www.cnbc.com/select/social-media-money-trends-2024/)) |
| The share-and-post mechanic | Loud budgeting = *publicly* declaring money choices; trends spread as "shareable moments" ([Discover](https://www.discover.com/online-banking/banking-topics/what-is-loud-budgeting/)) |
| Top reward "👜 you know the one" | Aspirational big-ticket as the ladder's summit |

> One small over-reach to watch: "**ube** matcha with bread" — matcha is firmly
> verified; *ube* specifically is a flavour-of-the-moment styling choice, not a cited
> statistic.

---

## Voice & emotional frame

Every word uses **earning** language, never **saving**. "You earned $4," not "you
saved $4." "What you earned this week," not "total savings." The thesis: *your cheaper
choice was an active decision that generated a reward — not a passive sacrifice.* This
is what differentiates it from every guilt-driven budgeting app and aligns it with the
"I deserve this" psychology the sources document.

## Who it's for

Singapore Gen Z / young millennials (~18–30) fluent in girl math and treat culture but
feeling the loud-budgeting / underconsumption pull — people who want permission to
enjoy the little treat *and* a way to feel (and publicly show) that they earned it.

---

## Blurbs (copy-paste ready)

**One-liner**
> Girl math, pointed the other way: tally your smart choices, earn the treat.

**Instagram bio (~130 chars)**
> 💅 girl math, but it funds the treat. tally your smart choices → earn the matcha,
> guilt-free. part of the sticky girl math suite.

**App-store / store-listing**
> *I Earned This* turns your week's smart money choices into a receipt — and a reward
> you've earned the guilt-free right to buy. Kopi over latte, cooked over GrabFood, MRT
> over taxi: each win prints to your receipt, climbs your total, and unlocks the next
> treat tier (an ube matcha, a nail appointment, those sneakers in your cart). Share
> your receipt as a story in one tap. It's girl math, pointed the other way — have the
> treat *and* feel you earned it. Built for the girlies who actually do the math.

---

## Sources

- [Fortune – girl math](https://fortune.com/2023/08/19/girl-math-tiktok-money-trend-gen-z-millennial-financial-stress-women-consumer-spending/)
- [Her World SG – micro luxuries](https://www.herworld.com/independence/money/bubble-tea-pop-mart-toys-and-matcha-lattes-gen-zs-and-millennials-spend-1000-month-micro-luxuries)
- [YouGov – SEA tea habits](https://yougov.com/articles/52626-more-than-a-sip-tea-habits-in-southeast-asia-hint-at-bigger-consumer-shifts)
- [CNBC – 2024 money trends](https://www.cnbc.com/select/social-media-money-trends-2024/)
- [U.S. News – underconsumption](https://money.usnews.com/money/personal-finance/spending/articles/will-underconsumption-cure-gen-zs-money-woes)
- [Discover – loud budgeting](https://www.discover.com/online-banking/banking-topics/what-is-loud-budgeting/)
- [Fortune – Labubu / new consumption](https://fortune.com/article/labubu-china-gen-z-new-consumption-brands-viral-toy-social-media/)
- [TheSmartLocal – Mini Labubu SG pricing](https://thesmartlocal.com/read/mini-labubu-singapore/)
