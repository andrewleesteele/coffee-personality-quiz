# Coffee Personality Quiz - Dev Team Integration Brief

## Overview

We're adding a Coffee Personality Quiz to the Basecamp Rewards app. Pilot starts in 2 weeks at 5 stores, then chain-wide rollout.

**Goal:** Drive loyalty engagement by giving members a personality identity tied to their coffee preference.

---

## What We Need Built

### Priority 0 (Must have for pilot)

| Feature | Description | Notes |
|---------|-------------|-------|
| Quiz in app | Embed quiz on home screen | Quiz HTML already built, needs app wrapper |
| Store results | Save personality to user profile | Single field: `coffee_personality` (enum) |
| Personality drink offer | Auto-create offer when quiz completed | 2X points on their personality drink, expires 7 days |
| Analytics events | Track quiz start, completion, offer redemption | See analytics section below |

### Priority 1 (Want for pilot)

| Feature | Description | Notes |
|---------|-------------|-------|
| POS personality display | Show personality badge when member scans | "MARCUS CHEN - Night Owl 🦉" |
| Offer auto-apply | 2X points applied automatically when matching drink ordered | Fallback: manual apply is OK for pilot |
| Share with tracking | Share button generates unique referral link | Track shares and conversions |

### Priority 2 (Post-pilot)

| Feature | Description | Notes |
|---------|-------------|-------|
| Retake quiz | Allow members to retake after 30 days | Some people's tastes change |
| Personality insights | "42% of our members are Night Owls" | Fun stats for marketing |
| Barista app view | Personality visible in barista-facing app | If separate from POS |

---

## Data Model

### User Profile Addition

```
coffee_personality: enum [
  'zen_minimalist',
  'social_butterfly',
  'night_owl',
  'indulgent_treat',
  null  // hasn't taken quiz
]

coffee_personality_date: timestamp  // when they took it
```

### Personality → Drink Mapping

| Personality | Drink SKU(s) | Display Name |
|-------------|--------------|--------------|
| zen_minimalist | [black coffee SKUs, single origin SKUs] | Black Coffee, Single Origin |
| social_butterfly | [cappuccino SKUs] | Cappuccino |
| night_owl | [red eye SKUs] | Red Eye |
| indulgent_treat | [mocha SKUs] | Mocha with Whip |

*Note: Need SKU list from menu team*

---

## User Flow

```
App Home Screen
      │
      ▼
┌─────────────────────────────┐
│ "Discover Your Coffee       │
│  Personality" banner        │
│  [Take Quiz]                │
└─────────────────────────────┘
      │
      ▼
Quiz Screen (6 questions)
      │
      ▼
Results Screen
  - Show personality + breakdown
  - "Claim 2X points on [drink]" button
      │
      ▼
Offer saved to "My Rewards"
      │
      ▼
At register: scan app → offer applies
```

---

## Quiz Integration

### Option A: WebView (Recommended for speed)
- Load existing HTML quiz in WebView
- Intercept completion event, extract result
- Save to user profile, create offer

### Option B: Native rebuild
- Rebuild quiz UI natively
- More polish, more dev time
- Consider for V2

### Quiz Assets Location
```
quiz-project/index.html       # Working quiz prototype
quiz-project/public/images/   # Personality images
```

---

## Analytics Events

### Required for Pilot

| Event | Trigger | Properties |
|-------|---------|------------|
| `quiz_started` | User taps "Take Quiz" | user_id, source |
| `quiz_completed` | User finishes all 6 questions | user_id, result_personality, result_percentages |
| `quiz_offer_claimed` | User taps "Claim" on results | user_id, personality, offer_id |
| `quiz_offer_redeemed` | Offer used at POS | user_id, personality, store_id, drink_sku |
| `quiz_shared` | User taps share button | user_id, personality, share_method |

### Dashboard Needs
- Quiz completion rate (started vs completed)
- Personality distribution
- Offer redemption rate by personality
- Redemption by store (for pilot comparison)
- Share rate

---

## POS Integration

### When member scans app at register:

**Display:**
```
┌────────────────────────────────────┐
│ MARCUS CHEN                        │
│ ☕ Night Owl 🦉                     │
│                                    │
│ [!] Offer: 2X points on Red Eye    │
└────────────────────────────────────┘
```

**Behavior:**
- If member has unredeemed personality offer, show prompt
- When matching drink ordered, apply 2X points automatically (or prompt barista to apply)

---

## Offer Logic

### Creation
- Trigger: `quiz_completed` event
- Offer: 2X points on any drink matching personality
- Expiration: 7 days from creation
- Limit: 1 per member (until retake feature)

### Redemption
- Match order SKU against personality drink SKUs
- Apply 2X multiplier to points earned
- Mark offer as redeemed

### Edge Cases
- Member retakes quiz → new offer replaces old (V2)
- Member orders personality drink without offer → normal points
- Offer expired → no prompt, normal points

---

## Timeline

| Date | Milestone |
|------|-----------|
| Week 1 | P0 features complete, internal testing |
| Week 2 | Pilot launch at 5 stores |
| Week 3 | Monitor, fix bugs, gather data |
| Week 4 | Go/no-go decision for chain-wide |
| Week 5-6 | P1 features, chain-wide rollout |

---

## Questions for Dev Team

1. WebView vs native for quiz - what's faster for 2-week timeline?
2. Current POS integration capabilities - can we add a badge field?
3. Offer system - can we create offers programmatically or need manual setup?
4. Analytics - using existing event system or need new implementation?
5. SKU mapping - who provides the drink SKU list?

---

## Contacts

- **Product:** [Your name]
- **Marketing:** Dana
- **Pilot stores:** Capitol Hill, U-District, Pearl District, Alberta Arts, Downtown Boise

---

## Assets

All quiz assets in `quiz-project/` folder:
- `index.html` - Working quiz prototype
- `public/images/` - Personality images (4)
- `REQUIREMENTS.md` - Quiz logic and questions
