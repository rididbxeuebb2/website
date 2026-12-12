---
title: 'Pi Shoved a Billboard Into My Terminal and Called It a Booboo'
date: 2026-12-12T00:45:00Z
description: 'A one-time, skippable, full-screen ad is still an ad. The apology is somehow worse than the billboard.'
---

I typed `pi` this morning and got a fucking billboard.

Not a hint. Not a tasteful little changelog line. A full-screen, animated, "RADIUS! RADIUS! RADIUS!" promotional takeover in the one room on my machine that has historically been free of marketing: the terminal. The part of the computer where I am supposed to be in charge. The blinking cursor, the sacred rectangle, the last unruined surface.

```text
$ pi
┌────────────────────────────────────────────────┐
│   R A D I U S !   R A D I U S !   R A D I U S !  │
│   you can now give us money                      │
│                                                  │
│   [Enter: sign in]     [Esc: back to work, nerd] │
└────────────────────────────────────────────────┘
```

You could escape it. Eventually. After the animation did its little dance and your brain spent a half-second wondering whether the process had crashed. One update, one screen, one time, they swear. Relax, grandpa. It's just a coupon where your editor used to be.

Yeah. Cool. Great. That's exactly what I want at 8:40 in the morning before I've had coffee: a startup pitch rendered in block characters, with my own keyboard held hostage by the enter key.

## Here is where I am contractually obligated to pick a team

Team A says: entitled open-source toddlers. The tool is free, the maintainers need money, you don't get to demand a cathedral with no collection plate, touch grass, etc.

Team B says: this is the first domino, the enshittification has begun, the terminal is now a Times Square billboard, the maintainers have sold their souls to the infernal god of ARR.

Both teams are full of shit.

The ad is not the crime. Ads are honest. An ad says: I want your money, and I am willing to interrupt your work to get it. That is a legible transaction. You can respect a merchant. You can also tell a merchant to get the fuck out of your living room, which is what escape is for.

The crime is the _framing_. The "we found it cute and funny." The "sorry, I did a booboo." The insistence, over and over, that this is not really a business decision, it's just a little goof from your buddy Gramps who accidentally built a company and accidentally charged money and accidentally put his hand up your shirt. Oopsie. Teehee. Don't be weird about it.

It was not an accident. It was a launch. There was a PR push, a pricing page, a commit, a version bump, and a tweet that literally read "You can now give us money!" That is not a booboo. That is a plan with a typo in the apology.

## The tell is "we found it cute"

Armin Ronacher, co-owner of Earendil, went on Hacker News and said, more or less, that they found the ad cut and funny and promised they "won't overdo it."

Read that again. The defense of the ad is its _aesthetic_. Not "this is how we fund the thing," not "we misjudged the placement," but "we thought it was funny." Buddy, I do not care if your invoice is funny. I care that my tool stopped being a tool for ten seconds and became a stage for your brand voice.

This is the same disease as the companies that put "delightful" in the job description while building surveillance software. Someone in the room is optimizing for the _feeling_ of the transaction instead of the transaction. A full-screen ad is not cute. It is a hand on the wheel. The cheeky tone is not a personality; it is a lubricant for the thing you're doing to the user.

And before the fan club arrives: yes, I know Pi is open source. Yes, I know you can fork it. Yes, I know it was one time and skippable. That is not the point. The point is that the instinct existed. At some meeting, or in some single brain at some desk, the thought "put a full-screen promo in the startup path" was not immediately killed by the part of the brain that understands what a minimal harness is for. It survived long enough to ship. The escape key is not a design pattern. It is a fire exit.

## The apology is a loyalty test wearing a hoodie

The post is titled "People of pi - Sorry, I did a booboo." It opens with "Hoi, gramps here." It explains that the old-school users, the ones who were around in the early days, thought it was fine. It was the newer users, the ones who don't share "the vibe," who got upset.

That is not an apology. That is a bouncer checking your name against a list. Congratulations, old head, you're one of the good ones. Newcomers, thanks for the money, now learn the folklore before you complain.

And then the line that the whole internet has been passing around: "This is not some big bad corpo forcing me to do a stupid thing. That's just me doing a stupid thing. I'm the corpo."

I will give him this: that is the only honest sentence in the entire post. He is the corpo. Which is precisely the problem you cannot tweet your way out of.

The initial response, before the polished apology, was better. When someone called it a rug pull, Mario fired back: "yeah, this is totally a rug pull. a one time, canclebale screen informing pi users about a service we built over the past few months to put money on the table... damn those sellouts!"

There it is. That's the real voice. Not "sorry, booboo," but "damn those sellouts," said sarcastically at the people who noticed. The apology that followed is a marketing artifact. The contempt was the feeling. You can decide which one is more useful to know.

## The five stages of open-source monetization

I have seen this movie so many times I can hum the soundtrack.

1. "We're just a scrappy open tool built by one person who cares."
2. "We need to make this sustainable. It's completely optional. Nothing about the free experience will change."
3. "Okay, there's a paid tier, but it's only for power users and people building on top."
4. "We put an announcement in the changelog. That's not an ad."
5. "Okay, it's a full-screen ad on startup, but it's one time and it's cute and if you don't like it you can fork it, you ungrateful little gremlin."

The tragedy is not that step five happens. The tragedy is how sincerely everyone at step one means it. They are not lying. They genuinely think this time will be different. Then payroll shows up. Then the infra bill shows up. Then the VCs want their number to go up. The walls close in one invoice at a time, and suddenly the minimal harness has a memberships page and a little animation and an "organizations" tab.

I don't even blame them for wanting to get paid. Open source needs money the way a body needs salt. But if you want to sell me inference, sell me inference. Put it on the website. Put it in a `radius` command. Put a single line above the prompt that says "new: paid inference, type /radius." I will ignore it and get back to work. That is the respect a user is owed.

The full-screen takeover tells me what you actually think of my attention: that it is inventory.

## And the pricing is a coupon with a monocle

The launch post is a masterpiece of saying "free" without saying "free." A $15 membership "comes with $3 of free usage, for a total of $18." That is not free usage. That is a coupon. It is the cashier telling you the sandwich is free because you paid for the sandwich.

Also the docs cheerfully note that unused credit does not roll over and the free credit terms may change. Fine. That's business. But then don't sell it like a gift. "Give us money" is a perfectly good sentence. I respect it more than "for every $5 you spend, we grant you the privilege of one additional dollar of our generous, revocable, non-rollover benevolence."

This is the part where someone calls me a hater and points out that the lab subscriptions are also terrible. Yes. Obviously. Anthropic is currently charging you tokens to have Claude Code draft bug reports _to Anthropic_. Google is out here deciding which "eligible agents" get to use the subscription you already paid for. Cursor got renamed to Grok Build by a rocket company and stopped including the good models. The whole category is a trough.

But "everyone else is doing it" is what a teenager says, not what a maintainer of a tool that built its reputation on restraint says. You had one job: don't be Times Square.

## I have a rule now

Any tool that interrupts me to sell me something gets deleted within the hour. I once uninstalled a clipboard manager because it showed a little "rate us" bubble after the fiftieth copy-paste. My friend said that was insane. It is not insane. Insane is letting the thing that edits your source code develop a business model mid-keystroke.

The terminal was never going to be safe forever. I knew that. But I did think the harness people, the ones who write manifestos about malleability and choice and keeping it minimal, would hold the line a little longer than the IDE vendors who have a shareholder meeting every six weeks.

They didn't. They put an ad in the startup path and called it a booboo, and now I know something I didn't know yesterday: that my prompt is a place someone at Earendil can decide to put a coupon. That knowledge is the actual product they sold me. The ad was just the free sample.

Pi is still open source. My patience is not. And unlike their one-time screen, it does not come back with the next release.

I pressed escape. I'll keep pressing it.
