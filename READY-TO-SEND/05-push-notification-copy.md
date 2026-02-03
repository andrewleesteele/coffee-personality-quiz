# Push Notification Copy

Use these for app push notifications. Keep them short - most devices truncate after ~50 characters for the title and ~100 for the body.

---

## Launch Day Push

**Title:** What's your coffee personality? ☕

**Body:** Take our new 90-second quiz and get 2X points on your match. Tap to find out →

**Deep link:** `basecamp://quiz`

---

## Reminder Push (Day 3 - for those who haven't taken it)

**Title:** Still wondering? 🤔

**Body:** 847 people found their coffee personality this week. Your turn?

**Deep link:** `basecamp://quiz`

---

## Social Proof Push (Day 5)

**Title:** Night Owls are winning ☕🦉

**Body:** Most popular result so far. What's yours? Take the quiz →

**Deep link:** `basecamp://quiz`

---

## Last Chance Push (Day 6 - offer expiring)

**Title:** 2X points ends tomorrow

**Body:** Take the quiz and claim your personality drink bonus before it's gone.

**Deep link:** `basecamp://quiz`

---

## Post-Quiz Push (for those who completed but haven't redeemed)

**Title:** Your [Personality] drink is waiting

**Body:** You've got 2X points on [Drink Name] - come claim it!

**Deep link:** `basecamp://rewards`

---

## Segment Targeting

| Push | Audience |
|------|----------|
| Launch Day | All app users with notifications enabled |
| Reminder (Day 3) | Users who haven't completed quiz |
| Social Proof (Day 5) | Users who haven't completed quiz |
| Last Chance (Day 6) | Users who haven't completed quiz |
| Post-Quiz | Users who completed but haven't redeemed offer |

---

## Push Schedule

| Day | Time | Push |
|-----|------|------|
| Launch (Day 1) | 10:00 AM local | Launch Day |
| Day 3 | 2:00 PM local | Reminder |
| Day 5 | 11:00 AM local | Social Proof |
| Day 6 | 10:00 AM local | Last Chance |
| Ongoing | 24hrs after quiz completion | Post-Quiz (if no redemption) |

---

## A/B Test Options

**Title variants for Launch:**
- A: "What's your coffee personality? ☕"
- B: "New: Find your perfect coffee match"
- C: "Quiz time ☕ (plus bonus points)"

**Body variants:**
- A: "Take our new 90-second quiz and get 2X points on your match."
- B: "Are you a Night Owl or a Zen Minimalist? Only one way to find out."
- C: "6 questions. 1 perfect drink. 2X points. Let's go."
