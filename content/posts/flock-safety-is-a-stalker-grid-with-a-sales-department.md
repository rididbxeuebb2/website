+++
title = 'Flock Safety Is a Stalker Grid With a Sales Department'
date = 2026-12-20T00:31:00Z
description = "A company that swears nobody is watching your kids got caught demoing its product on a children's gymnastics room. The cameras run Android 8.1, the cops type \"BECAUSE I SAID SO\" into the audit box, and the API key is named after a blue liqueur. This is the dumbest panopticon ever built."
+++

Somewhere in Dunwoody, Georgia, a Flock Safety employee pulled up a live feed from a children's gymnastics room and showed it to a room full of cops.

Not a hacker. Not a disgruntled admin. A salesperson. Doing a demo. Because the town had signed a "demo partner agreement," and the camera network the city bought happened to include a Jewish Community Center, a playground, a school, a pool, and several fitness studios. A resident named Jason Hunyar got the access logs through a public records request and wrote a piece literally titled "Why Are Flock Employees Watching Our Children?" The city renewed the contract anyway.

That's the whole company in one sentence: the product demo is a live feed of somebody's kid doing a cartwheel, and the renewal vote is a formality.

## "Nobody Is Spying on Children"

Flock's response was a masterpiece of corporate throat-clearing. A spokesperson told 404 Media that "no one is spying on children in parks," which is technically true in the same way that a guy with binoculars outside a school is technically "birdwatching." Then the company published a blog post explaining that it would train employees to "only conduct demos in more public locations, like retail parking lots."

Read that clause again. _Like retail parking lots._ They didn't say "we will stop demoing on private cameras." They said they'd move the showroom to a place with better foot traffic. The panopticon has been relocated to a strip mall near you, for your convenience.

And here's the part that should make you spit: Flock's own FAQ says "Flock customers own their data" and "nobody from Flock Safety is accessing or monitoring your footage." Those two sentences were sitting on the website while Flock employees were accessing footage. "You own your data" is the new "you own your music" — a sentence designed to make you feel like a landlord when you're actually a tenant with a camera pointed at your driveway.

I sat through a city council meeting last year where a Flock rep said the word "crime" fourteen times in six minutes and the word "warrant" zero times. I counted. I have no life. But I know a sales pitch when I hear one, and this one is dressed up as civic duty.

## The Safeguard Is a Text Box

Now the part that actually got a cop charged.

A Newport Beach police officer named Erik Geoffroy, 43, has been charged with six felony counts of computer access and fraud. Prosecutors allege he used his department's Flock account more than 1,000 times between June 2024 and June 2026 to search four license plates tied to his estranged wife and their teenage daughter while the divorce was happening. To satisfy the system's requirement that every search have a reason, he allegedly typed in unrelated police report numbers. He also allegedly used the state's law enforcement telecom system to verify the plates.

If convicted on all counts, he faces up to six years and four months. Which is a real consequence, eventually, maybe, after the union and the lawyers and the arbitration. Meanwhile the woman he was allegedly tracking had to live inside a database query for two years.

Here's the thing nobody wants to say out loud: the "safeguard" in this system is a free-text field. That's it. That's the Fourth Amendment's technical implementation. A box where a cop types a number, and if the number looks like a police report number, the search goes through. The audit is a spreadsheet. The oversight is a PDF you have to FOIA. And the company is now [deleting the records that show what cops search for](https://www.404media.co/flock-to-delete-records-that-show-what-cops-use-flock-for/), because state law says so, which means the paper trail is evaporating while everyone debates whether the camera is racist.

404 Media also found cops explaining their searches with justifications like "BECAUSE I SAID SO." Not a hypothetical. Not a leak from a training slide. A real reason field, filled in by a real officer, in the most advanced surveillance dragnet ever sold to a suburb.

If you build a system where the only thing standing between a cop and his ex-wife's location history is a text input, don't act surprised when the text input says "BECAUSE I SAID SO." You didn't build a safeguard. You built a suggestion box and put a gun next to it.

## The Security Model Is a Cocktail Napkin

While all that was happening, a hacker collective called stegan0gram got their hands on a Flock camera, pulled the firmware, and published it. Micah Lee went through the dump so the rest of us could feel our sphincters tighten in real time.

The camera was running Android 8.1. Android 8.1 came out in 2017 and stopped getting security support in 2021. The security patch level was June 5, 2018. The Linux kernel was 3.18.71, from 2017, and about sixty-nine releases behind even the end-of-life for that branch. This thing is a 2018 prepaid phone that someone zip-tied to a light pole and taught to read your license plate. It has missed roughly eight years of Android security updates and is probably vulnerable to a pile of CVEs that have had public exploits since the Obama administration.

Then Micah decompiled the apps and found this:

```java
public final String getHpnotiqApiKey() {
    return "HaJ3FgupAm8RrDJW3MHgT9X7Ft27eVaD";
}
```

That's a hard-coded API key, sitting in a shared library bundled into nineteen of the twenty Flock apps on the device. It authenticates to `hpnotiq.flocksafety.com`, which hands out credentials for cameras based on MAC address. Presumably any camera. Presumably still live. The Auth0 client ID and secret are stored in plaintext on an unencrypted partition that's explicitly designed to survive a factory reset. The logs are in an encrypted container whose key is stored on the same partition, which is like locking your diary and taping the key to the cover.

And the naming. Oh, the naming. The backend is `hpnotiq`. The logs are `ciroc.2026-*.log`. The apps are `flock-sambuca`, `flock-collins`, and friends. Hpnotiq is a blue liqueur. Ciroc is vodka. Sambuca is anise-flavored jet fuel. The company that built a nationwide surveillance apparatus named its infrastructure after the cocktail menu at a mid-tier airport bar. Somewhere a threat model was written on a napkin that still had a ring of condensation on it.

Flock's statement to reporters was that it "takes security seriously" and that the researchers should submit their findings through the official vulnerability disclosure process. Micah's response was, and I quote, "lol." Correct. The VDP is a suggestion box bolted to the side of a building that is currently on fire.

## The Business Model Is a Human Centipede

Texas lawmakers added one dollar to car insurance policies to pay for Flock cameras. Let that circulate for a second. You pay a dollar so the state can buy cameras that read your plate, and the insurance industry — which profits from knowing where and how you drive — gets to sit adjacent to the data. It's a human centipede of revenue: the city pays the subscription, the state pays the grant, the insurer pays the lobbyist, and you pay the dollar, and everybody gets to pretend the camera is for stolen cars.

The actual customer was never the city. The city is the procurement department. The customer is the cop with a grudge and a login. The product is a searchable history of where every car in town has been, indexed by plate, retained for however long the contract says, queryable by anyone with a badge and a plausible-sounding reason. The sales team demos it on gymnastics rooms because that's what the product is: access. Access to places you thought were private, packaged as a public safety subscription.

And when the public gets mad, the company deletes the logs, the city renews the contract, and the CEO tells a private police conference that the backlash isn't real. That last part is from leaked audio. Garrett Langley, Flock's CEO, told cops the controversy was overblown and mentioned that his wife advised him never to apologize. I don't know what's more damning: the strategy or the fact that it's working.

## The Backlash Is the Only Thing Working

It's not all grim. Everett, Washington shut down its Flock network after a judge ruled the footage was a public record. Which is delicious: the moment the surveillance becomes _actually_ public, the city decides it doesn't want it anymore. Funny how that works.

Santa Ana suspended its Flock license in November. Fullerton turned its system off for six months. An Ohio man was charged with destroying a Flock camera, and a grand jury declined to indict him. I'm not telling you to go saw one down. I'm telling you that twelve of your peers looked at the case and said "fair enough." That's not a legal strategy, but it is a mood.

A YouTuber built a Flock-style camera to track cops, and the cops visited him. That's the asymmetry in one anecdote: they can watch you from a pole, but the second you point a lens back, it's a welfare check. The whole system is built on the assumption that watching is a one-way street.

I'm not a civil liberties lawyer. I'm a guy who once wrote a 900-word email to a city about a parking ticket, so calibrate accordingly. But even I can see the shape of this thing. It's not a safety product. It's a subscription stalker grid with a compliance department made of one text field, a PR person who says "we take security seriously," and a camera that runs Android 8.1 and stores its secrets in a file named after a blue liqueur.

Go to your next city council meeting. Ask what the retention policy is. Ask who can query the data. Ask whether the sales team has ever demoed on a camera inside a building. Watch the Flock rep's face do the thing.

Then go home and look at the pole at the end of your street. It's still there. It's still watching. It's still running software from 2018.

And to the Flock sales team: I hope every demo you ever give buffers at 144p.
