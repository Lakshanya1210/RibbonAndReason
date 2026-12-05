# 🎀 Ribbon & Reason

**Find the gift that makes them say "how did you know?"**
Answer a few quick questions and get 10+ personalised gift ideas, each with a reason it fits.

---

## What it is

Ribbon & Reason is a personalised gift-finder quiz. It doesn't just sort gifts by price or category. It starts with **who the person is to you** and **how close you are**, then matches gifts to their personality, interests, your budget and the reaction you want to see.

Every suggestion comes with its *reason*: tags that show why it was picked, plus a personalisation tip and a shopping link.

**Use it to:**
- Find a gift for anyone in your personal or work life
- Get past "I have no idea what to get them"
- Pick something that matches the relationship, so you don't end up with something too personal for a coworker or too generic for a best friend
- Get a card message, a wrapping idea and gift etiquette tips along with the gift

---

## Who it's for

### Primary users
| User group | Typical situation |
|---|---|
| **College and grad students** | Secret Santa, roommates, lab mates, professors, friends on a student budget |
| **Young professionals** | Gifts for managers, teammates, direct reports, clients and mentors, where etiquette matters |
| **Partners and couples** | Anniversaries, holidays and "I want this one to be special" moments |
| **Family gift-givers** | Parents, siblings, grandparents and cousins with very different tastes |
| **Last-minute and "bad at gifts" shoppers** | Anyone who needs good ideas fast without browsing endless lists |

### Who the gifts suit
- **Personal relationships:** partner or spouse, someone you're dating, best friend, friend, parent, sibling, grandparent, cousin or relative, roommate
- **Professional relationships:** manager or boss, teammate or colleague, someone on your team, client, mentor or professor, classmate or lab mate, office Secret Santa
- **Closeness:** from "we barely talk" (0) to "ride or die" (100)
- **Budgets:** under $15 up to $200+ (USD)
- **Interests:** 22 categories, from fashion, jewellery and skincare to science, gaming, pets, travel and cooking
- **Personalities:** 8 types, including glam, cozy homebody, adventurous, practical, quirky, big softie, classy minimalist and curious nerd

> Gift ideas are written for adults and teens. Prices are rough US estimates.

---

## How to use

### Run it
1. Download `ribbon-and-reason.html`.
2. Double-click it to open it in any modern browser (Chrome, Safari, Edge or Firefox).
3. That's it. There's nothing to install and no server or account needed.

> An internet connection is needed only for the fonts and the "Find it" shopping links. Everything else works offline.

### Take the quiz
| Step | Question | Notes |
|---|---|---|
| 1 | Who are we shopping for? | Optional name. It's used in every question that follows |
| 2 | Personal or professional? | Decides which question set you get |
| 3 | What are they to you? | The list changes for personal and work |
| 4 | How close are you? | 0–100 slider in four ranges. **Each range gets different questions** |
| 5 | What kind of gift? | Personal, generic, prank, or (for close ranges) an experience |
| 6 | Budget | Under $15 to $200+ |
| 7 | How should they feel? | Laugh, happy tears, wow, feel seen, cozy, useful, surprised |
| 8 | Their personality | Pick the one that sounds most like them |
| 9 | Their interests | Pick up to 3 |
| + | Extra questions | Depend on your answers (see below) |

**Extra questions by closeness:**
| Closeness | Personal | Professional |
|---|---|---|
| 0–25 | "How much do you know about their taste?" | Same, plus "Shareable with the team?" |
| 26–50 | No extra question | "Shareable with the team?" |
| 51–75 | Experience gifts unlocked, plus an inside-joke or nickname question | Running-joke question |
| 76–100 | Same as 51–75, with bolder options ("Epic prank", "A memory together") | Same, plus "Do something together" |

### Read your results
- **Our top pick:** the best match overall
- **11 more ideas,** each showing:
  - an approximate price (flagged if slightly over budget)
  - *why it fits* tags, such as "Coffee lover · Quirky & funny · Gets a laugh"
  - a personalisation tip, which uses your inside joke if you gave one
  - a **Find it** link that opens a shopping search
- **Card message idea,** **wrapping idea** and a **good to know** etiquette tip
- Buttons: **Show 12 more ideas**, **Copy list**, **Change answers**, **Shop for someone else**

---

## How it helps

| Common problem | How Ribbon & Reason helps |
|---|---|
| "I don't know what they like" | The "barely know them" path recommends universally liked, low-risk gifts |
| Gifts that feel generic | Matches on personality, interests *and* the reaction you want |
| Getting the tone wrong at work | Hides overly personal gifts for coworkers and boosts office-safe ones |
| Blowing the budget | Ranks gifts by your budget and flags anything slightly over it |
| Not knowing what to write | Suggests a card message that fits the relationship |
| Endless scrolling | 12 ranked ideas in about a minute, with more on request |
| Unsure about etiquette | Tips such as "gifting up to a manager: keep it modest or go in on a group gift" |

### Example
> **Best friend · closeness 88/100 · prank · $15–30 · wants them to laugh · quirky · into coffee and science**
>
> Top results: **Custom mug with an inside joke**, **Periodic table coasters**, **Giant microbe plush**, **Over-the-top chef apron**, **Socks printed with your face**, **Emotional support pickle plush**…
> Card message: *"Merry Christmas, Priya. Before you say anything: yes, there is a real gift. Probably."*

---

## How it works

1. **Gift database:** 179 gifts, each tagged with interests, personality types, likely reactions, gift type, price, suitable relationships and the minimum closeness it makes sense for.
2. **Dynamic questions:** the next question is built from your earlier answers. Two branches × four closeness ranges = eight question sets.
3. **Weighted scoring:** each gift gains points for matches (gift type, interests, personality, reaction, budget, relationship) and loses points for poor fits (too personal for the closeness level, over budget, not office-safe).
4. **Diversity rule:** no single category can take over the top results.
5. **Tested:** all 258,600 possible answer combinations were run, and every one returns well over 10 ideas.

---

## Privacy

- No accounts, no tracking, no server. Your answers never leave your browser.
- Your last answers are saved only in your own browser (local storage) so you can pick up where you left off.
- "Find it" links open a regular Google Shopping search in a new tab.

---

## Files

```
ribbon-and-reason.html   The whole app: HTML, CSS, JavaScript and gift data in one file
README.md                This file
```

### Adding or editing gifts
Gifts are in the `RAW` list inside the `<script id="logic">` section. Each row looks like this:

```js
["Gift name", price, "types", "interests", "personalities", "reactions", "who", minCloseness, maxCloseness, "Short description", "flags"]
```

| Field | Values |
|---|---|
| types | `p` personal · `g` generic · `x` prank · `e` experience (combine, e.g. `"gp"`) |
| interests | space-separated, e.g. `"coffee books"`, or `all` |
| personalities | `glam cozy adventurous practical quirky sentimental classy nerdy` |
| reactions | `laugh tears wow seen cozy useful surprise` |
| who | `b` anyone · `p` personal only · `r` partner or dating only |
| closeness | `0` = 0–25, `1` = 26–50, `2` = 51–75, `3` = 76–100 |
| flags | `u` universal · `s` shareable · `w` office-friendly · `f` family favourite · `z` can be personalised |

---

## Limitations

- Prices are approximate US estimates and not linked to live stores.
- Gift ideas are aimed at teens and adults, not young children.
- Recommendations are rule-based. They don't learn from past choices.

## What's next

- Occasion picker: birthday, anniversary, Diwali, graduation, farewell
- Age-range question
- "Already has it" button that swaps in a new idea
- Shareable wishlist link
- Real product links

---

**Created by:** Sanjana
**Built with:** HTML, CSS and JavaScript, with help from Claude (AI assistant) for coding and testing.
