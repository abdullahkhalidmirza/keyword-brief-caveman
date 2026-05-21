# 🪨 keyword-brief-caveman

> SEO keyword research skill for Claude. Generates tight, no-fluff content briefs.  
> Caveman mode baked in — cuts ~75% output tokens. Keeps full SEO accuracy.

![Claude](https://img.shields.io/badge/Claude-Skill-black?style=flat&logo=anthropic) ![Caveman Mode](https://img.shields.io/badge/Caveman_Mode-ON-orange?style=flat) ![Tokens Saved](https://img.shields.io/badge/Tokens_Saved-~75%25-green?style=flat) ![Recipe Niche](https://img.shields.io/badge/Recipe_Niche-Intelligence-red?style=flat) ![License](https://img.shields.io/badge/License-MIT-blue?style=flat)

Built on top of [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman).

---

## What It Does

Paste any keyword → get full SEO content brief in seconds. No filler. No essays.

```
Input:  funeral potatoes

Output:
🪨 BRIEF: funeral potatoes

INTENT:     informational
CLUSTER:    named casseroles / potluck recipes / comfort food / church recipes
DIFFICULTY: low  ← named dish signal
TIER:       T1 🔥 (est. 40K–60K US vol/mo)
WORD COUNT: 1800–2500
TYPE:       recipe / how-to

TITLE (H1):
→ Funeral Potatoes Recipe (The Real One, Like Grandma Made)

META DESC:
→ Classic funeral potatoes recipe — cheesy, crispy, crowd-pleasing. Perfect for potlucks and church dinners. Ready in 45 min. Get the recipe →

H2 STRUCTURE:
1. What Are Funeral Potatoes?
2. Ingredients You Need
3. How to Make Funeral Potatoes (Step by Step)
4. Variations: Tater Tot vs Hash Brown vs Sliced
5. Make Ahead + Freezer Instructions

LSI KEYWORDS:
→ hash brown casserole, cheesy potato casserole, potluck potato dish, LDS funeral potatoes, comfort food casserole

LONG-TAIL VARIATIONS:
→ funeral potatoes without cream of chicken soup
→ funeral potatoes with cornflakes topping
→ funeral potatoes recipe pioneer woman
→ funeral potatoes crockpot version

WITHOUT [INGREDIENT]:
→ funeral potatoes without sour cream
→ funeral potatoes without cream of mushroom

PAA:
? Why are they called funeral potatoes?
? What is difference between funeral potatoes and hash brown casserole?
? Can you make funeral potatoes ahead of time?
? What do you serve with funeral potatoes?

INTERNAL LINK OPPORTUNITIES:
→ tater tot casserole, crack chicken casserole, church potluck recipes hub

CTA:
→ Save recipe / Pin for next potluck

AVOID:
→ generic "cheesy potato casserole" angle — lean into funeral potatoes name and story
```

---

## Install

### Claude.ai
1. Go to **Settings → Custom Instructions** (or **Project Instructions**)
2. Paste contents of `SKILL.md`
3. Done. Trigger with `/brief [keyword]`

### Claude Code / API
```bash
# Add to your CLAUDE.md or system prompt
cat SKILL.md >> your-project/CLAUDE.md
```

### Cursor / Windsurf / Copilot
Add `SKILL.md` contents to your agent's system prompt or rules file.

---

## Trigger Phrases

| Say this | What happens |
|----------|-------------|
| `/brief [keyword]` | Single keyword brief |
| `/brief` + keyword list | Brief for every keyword |
| `cluster these: [keywords]` | Group by intent + funnel stage |
| `keyword research [niche]` | Full table + clusters + top 10 |
| `/brief ultra` | Max compressed output |
| `/brief lite` | Full sentences, no fragments |
| `stop caveman` | Normal mode |

---

## Caveman Intensity

| Level | Token savings | Use when |
|-------|-------------|----------|
| `lite` | ~30% | Sharing with clients |
| `full` | ~75% | Default — daily use |
| `ultra` | ~85% | Batch processing, lists |

---

## Recipe Niche Features

Tested patterns baked in for food/recipe sites:

- **Named dish priority** — funeral potatoes beats "potato casserole" every time
- **Low-comp signal words** — crack, cowboy, amish, mississippi, smothered, church
- **Dessert salad cluster** — ambrosia, frog eye, snickers, watergate, cookie salad
- **"Without [ingredient]"** — auto-suggests 2–3 per brief
- **Copycat + regional chain** — flags as priority targets
- **Vintage/nostalgic rule** — 1950s–1980s recipes = low comp + loyal audience
- **Volume tiers** — T1 (30K–60K), T2 (10K–30K), skip below 10K
- **Seasonal publish dates** — 8–10 weeks before holiday

---

## Files

```
keyword-brief-caveman/
├── SKILL.md        ← The skill. Paste this into Claude.
├── README.md       ← This file.
├── CHANGELOG.md    ← Version history.
└── examples/
    └── recipe-niche.md   ← Real brief examples for food sites.
```

---

## Credits

Caveman communication layer: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)  
SEO brief structure + recipe niche intelligence: original research

---

## License

MIT — use freely, modify, share.

---

## Author

Built by [Abdullah Khalid Mirza](https://abdullahkhalidmirza.com/)
