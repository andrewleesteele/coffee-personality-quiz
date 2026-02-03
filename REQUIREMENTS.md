# Coffee Personality Quiz - Requirements

## Personality → Coffee Pairings

| Personality | Coffee | Tagline |
|-------------|--------|---------|
| Zen Minimalist | Black Coffee, Single Origin | "Simple. Clean. Perfect." |
| Social Butterfly | Cappuccino | "Coffee is better with company" |
| Night Owl | Red Eye (coffee + espresso shot) | "Sleep is optional" |
| Indulgent Treat | Mocha with Whip | "Coffee is dessert" |

## Result Display

**Show all percentages** - Users see their full breakdown (e.g., "50% Night Owl, 30% Social Butterfly, 20% Zen Minimalist") with all coffee recommendations displayed.

## Visual Style

**Cash App Inspired**
- Black background (#000)
- Bold green accent (#00D632)
- Clean, punchy typography (Inter font)
- Dark cards (#1a1a1a) with rounded corners (24px)
- Buttons turn green on hover
- Modern, bold, slightly playful

## Images

Yes - one image per result:
- `public/images/zen-minimalist.jpg` - Clean black coffee
- `public/images/social-butterfly.jpg` - Cappuccino with latte art
- `public/images/night-owl.jpg` - Espresso shot
- `public/images/indulgent-treat.jpg` - Rich mocha

## Icons

Yes - emoji icons on each answer option for visual polish.

## Quiz Questions

### Q1: What's your ideal Saturday morning?
- 🌙 Sleeping in until noon → Night Owl
- 👯 Brunch with friends → Social Butterfly
- 🧘 Quiet meditation & reading → Zen Minimalist
- 🍫 Treating myself to something sweet → Indulgent Treat

### Q2: Pick a superpower:
- 🦉 Night vision → Night Owl
- 🗣️ Mind reading (to know what people really think) → Social Butterfly
- 🧘 Perfect inner peace, always → Zen Minimalist
- ✨ Instant dessert summoning → Indulgent Treat

### Q3: What's your Netflix vibe?
- 🌙 Binge-watching until 3am → Night Owl
- 📺 Watch parties with friends → Social Butterfly
- 🎬 One thoughtfully chosen film → Zen Minimalist
- 🍿 Comfort rewatches with snacks → Indulgent Treat

### Q4: Pick a travel style:
- 🌃 Nightlife and late dinners → Night Owl
- 🎉 Group tours and meeting locals → Social Butterfly
- 🏔️ Solo retreat in nature → Zen Minimalist
- 🏨 Luxury hotel with room service → Indulgent Treat

### Q5: Your desk at work looks like:
- ☕ Multiple coffee cups from all-nighters → Night Owl
- 📸 Photos of friends everywhere → Social Butterfly
- 🪴 One plant, nothing else → Zen Minimalist
- 🍬 A secret snack drawer → Indulgent Treat

### Q6: Pick a Harry Potter house vibe:
- 🐍 Slytherin (ambitious, up late plotting) → Night Owl
- 🦡 Hufflepuff (loyal, loves community) → Social Butterfly
- 🦅 Ravenclaw (thoughtful, wise) → Zen Minimalist
- 🦁 Gryffindor (bold, lives large) → Indulgent Treat

## Logic

1. User answers 6 questions
2. Each answer adds 1 point to its mapped personality
3. At the end, calculate percentages for each personality
4. Display all results sorted by percentage (highest first)
5. Show coffee recommendation and image for each personality
