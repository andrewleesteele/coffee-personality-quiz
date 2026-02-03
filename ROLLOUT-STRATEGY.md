# Coffee Personality Quiz - Rollout Strategy

## Executive Summary

2-week pilot at 5 stores, then chain-wide rollout if we hit targets. Goal: prove the quiz drives measurable engagement before asking for full commitment.

---

## 1. Pilot Store Selection

### Recommended 5 Stores

| Store | City | Why |
|-------|------|-----|
| **Capitol Hill** | Seattle | High foot traffic, younger demographic, social media active |
| **Pearl District** | Portland | Trend-forward customers, strong loyalty program adoption |
| **Downtown Boise** | Boise | Tests smaller market, engaged community feel |
| **University District** | Seattle | Students love quizzes, high share potential |
| **Alberta Arts** | Portland | Community-focused neighborhood, matches brand values |

### Selection Criteria
- Geographic spread (all 3 markets represented)
- Mix of high-volume and community-focused locations
- Store managers who are engaged and will champion the pilot
- Existing loyalty program participation above average

---

## 2. Timeline

### Phase 1: Pilot (Weeks 1-2)

| Day | Activity |
|-----|----------|
| Day 1 | Store manager briefing (30 min video call) |
| Day 2-3 | Barista training at pilot stores |
| Day 4 | Soft launch - quiz live in app for pilot stores only |
| Day 7 | Week 1 check-in: review early metrics |
| Day 14 | Pilot complete - analyze results |

### Phase 2: Decision Point (Week 3)

- Compile pilot data
- Present to Dana and leadership
- Go/no-go decision for chain-wide

### Phase 3: Full Rollout (Weeks 4-6)

| Week | Activity |
|------|----------|
| Week 4 | All-store manager briefing, training materials distributed |
| Week 5 | Chain-wide launch (all 45 locations) |
| Week 6 | Monitor, optimize, gather feedback |

---

## 3. Success Metrics

### Pilot Targets (2 weeks, 5 stores)

| Metric | Target | How We Measure |
|--------|--------|----------------|
| Quiz completions | 500+ | App analytics |
| Offer redemptions | 30%+ of completers | POS data |
| Share rate | 15%+ click share button | App analytics |
| Repeat visits | 20%+ of redeemers return within 7 days | Loyalty data |

### Chain-Wide Targets (3 months)

| Metric | Current | Target | Quiz Contribution |
|--------|---------|--------|-------------------|
| Monthly active users | 2,100 | 8,000 | +3,000 from quiz viral loop |
| Avg visits/month | 2.3 | 4.0 | Personality drink creates habit |
| Redemption rate | 18% | 40% | Personalized offer = higher intent |
| 30-day retention | 31% | 60% | Identity attachment increases stickiness |

### Kill Criteria
If pilot shows <15% offer redemption or <10% share rate, pause and reassess before chain-wide rollout.

---

## 4. Barista Training

### Training Format
- 15-minute video (store managers show at team meeting)
- 1-page quick reference card at register
- Slack channel for questions during pilot

### Key Talking Points

**When a customer asks about the loyalty program:**
> "Have you taken our Coffee Personality Quiz? It's pretty fun - tells you which drink matches your vibe. Plus you get bonus points on your personality drink this week."

**When you see someone's personality in the app:**
> "Hey, I see you're a Night Owl! Going with your Red Eye today or trying something different?"

**When someone mentions their result:**
> "Oh nice, a Social Butterfly! That tracks - you're always here with friends. Cappuccino's calling your name."

### What Baristas Need to Know

| Personality | Drink | Quick Description |
|-------------|-------|-------------------|
| Zen Minimalist | Black Coffee, Single Origin | "The 'I know what I want' person" |
| Social Butterfly | Cappuccino | "Here for the vibes and the company" |
| Night Owl | Red Eye | "Needs the extra shot, no judgment" |
| Indulgent Treat | Mocha with Whip | "Coffee is dessert, and that's valid" |

### Do's and Don'ts

**Do:**
- Mention the quiz naturally, don't force it
- Ask about their result if they bring it up
- Have fun with the personality names

**Don't:**
- Quiz every customer in line (read the room)
- Make anyone feel judged for their result
- Forget that some people just want their coffee and go

---

## 5. App Integration Plan

### What Dev Team Needs to Build

| Feature | Priority | Effort |
|---------|----------|--------|
| Quiz embedded in app home screen | P0 | Medium |
| Store personality result in user profile | P0 | Low |
| Display personality badge at POS when member scans | P1 | Medium |
| Personality drink offer (2X points) auto-applied | P0 | Medium |
| Share functionality with tracking/referral link | P1 | Medium |
| Analytics dashboard (completions, redemptions, shares) | P0 | Medium |

### User Flow in App

```
Home Screen
    ↓
"Discover Your Coffee Personality" banner
    ↓
Quiz (6 questions)
    ↓
Results + Offer ("Claim 2X points on your [drink]")
    ↓
Offer saved to "My Rewards"
    ↓
At register: scan app → barista sees personality → offer auto-applies
```

### POS Integration

When member scans their app:
- Display personality badge next to name: "Marcus - Night Owl 🦉"
- If unredeemed offer exists, prompt: "Personality drink offer available"
- Auto-apply 2X points when matching drink ordered

### Analytics Dashboard

Track daily:
- Quiz starts vs completions (drop-off rate)
- Results distribution (are personalities balanced?)
- Offer redemption rate by personality
- Share clicks and referral conversions
- Redemption by store (pilot comparison)

---

## 6. Marketing Support

### In-Store
- Table tents: "What's your coffee personality? Scan to find out"
- Counter cards with QR code to quiz
- Barista pins/buttons with personality badges (optional, low cost)

### Digital
- Push notification to existing members: "New: Discover your coffee personality"
- Instagram story template for sharing results
- Email to inactive members: "We've got something new..."

### Earned/Organic
- Encourage customers to share results (built into quiz)
- Track hashtag #BasecampPersonality
- Celebrate milestone: "1,000 Night Owls and counting"

---

## 7. Risk Mitigation

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Low quiz completion | Medium | Keep it short (6 questions), clear value prop |
| Low offer redemption | Medium | Make offer compelling (2X points), time-limited |
| Baristas don't engage | Low | Good training, keep it optional not mandatory |
| Technical issues at launch | Medium | Soft launch at pilot stores first |
| Customers find it gimmicky | Low | Brand voice is warm not corporate, quiz has substance |

---

## 8. Budget

| Item | Cost | Notes |
|------|------|-------|
| Dev work | $0 | Internal team has bandwidth |
| Bonus points (2X offer) | ~$500/month | Marginal cost, offset by increased visits |
| Table tents / counter cards | ~$200 | Print for pilot stores only initially |
| Barista pins (optional) | ~$150 | Fun but not essential |
| **Total pilot cost** | **~$350** | Within "no additional budget" constraint |

---

## 9. Go/No-Go Checklist

Before pilot launch:
- [ ] Quiz tested on iOS and Android app
- [ ] Offer logic working (2X points on personality drink)
- [ ] POS displays personality when member scans
- [ ] Analytics dashboard live
- [ ] 5 pilot store managers briefed
- [ ] Barista training video ready
- [ ] Table tents printed and shipped

---

## 10. Presenting to Leadership

### Dana (Marketing Director)
**Lead with:** "This gives our program personality - something customers actually talk about."
**Show:** Quiz demo, sample share text, barista talking points

### CFO
**Lead with:** "Pilot costs under $500. We'll have redemption data in 2 weeks."
**Show:** Success metrics table, kill criteria, projected ROI

### CEO
**Lead with:** "This is the innovation play - makes us the coffee chain with personality."
**Show:** Competitive differentiation, social sharing potential, customer quotes from feedback

---

## Next Steps

1. Get Dana's approval on pilot stores and timeline
2. Brief dev team on app integration requirements
3. Create barista training video
4. Schedule pilot store manager calls
5. Set launch date

---

*Last updated: Ready for review*
