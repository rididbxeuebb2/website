---
title: 'GZDoom Told Everyone to Fork Off. The Fork Won a Cacoward.'
date: 2026-12-16T03:17:00Z
description: 'Twenty years of Doom modding, one ChatGPT dark-mode check, a force-push, and a silent archive button. The community left a year ago; this week the repo finally admitted it.'
---

The GZDoom repository is archived. Read-only. Frozen. A museum exhibit with a commit history and nobody left to visit.

UZDoom announced it on Bluesky with a screenshot and "R.I.P GZDoom 🙏", which is the exact amount of respect you show at the funeral of a man who spent the last year of his life telling everyone he didn't need them. Technically GitHub doesn't publicly confirm who clicked the archive button, and archives can be reversed. Congratulations to the lawyers, I guess. Everyone else with a pulse knows what this is.

The community didn't mourn. The community had already moved out, changed the locks, and won an award.

## Born 2005. Died of a force-push.

Let's do the timeline, because it's funnier and sadder when you lay it out chronologically.

GZDoom was the big Doom source port. The one every mod depended on. The one that made Selaco possible, that carried Hedon: Bloodrite and Supplice onto Steam, that turned a 1993 shooter and a 1997 source code dump into an engine that people still build entire commercial games on. Its creator, Christoph Oelckers (Graf Zahl), started it in 2005. ZDoom itself goes back to 1998. There are people with driver's licenses younger than this lineage.

Then in October 2025, after a long absence, Graf Zahl came back and pushed a change straight to master. The commit message said the Linux dark mode detection "was provided by ChatGPT and needs to be reviewed before being deployed." And then, always a good sign, the code itself carried this little love note:

```cpp
// This is what ChatGPT told me for detecting dark mode on Linux.
```

Pushing unreviewed code to master is the kind of thing that gets you a stern PR comment in any project with more than one human in it. Calling it out in the commit message as _needs review_ while committing it to master anyway is a special kind of unilateral. Saying "the machine wrote it" in the comment is the part that made everyone's eye twitch. The heuristic was reportedly so bad it checked whether the theme name contained the word "dark," which is the programming equivalent of detecting rain by listening for someone to say the word "rain."

The contributors objected. They objected about the AI, they objected about the GPL and "stolen scraped code that we have no way of verifying is compatible with the GPL," and they objected about the pattern of one guy pushing changes over everyone else's work. The response from Graf Zahl, boiled down to its essential molecule, was: _feel free to fork the project_.

Famous last words of every benevolent dictator whose benevolence has run out of budget.

So they forked it. Same day, October 14, 2025. UZDoom went up, announced as "a direct continuation of GZDoom" with "a more stable development structure with healthy collaboration and less power given to individual 'project leads'." No single boss. Every change peer reviewed. Nobody commits directly to master. It is the most boring possible governance model, which is why it worked.

The next part is allegedly the petty bit: Graf Zahl removed the offending code and then force-pushed the repository to erase the commits and the discussion around them. I want to be fair here, because "allegedly" is doing some work, and GitHub doesn't hand out receipts like a court of law. But when the headline behavior is _rewriting public history so nobody can see the argument about your unreviewed AI commit_, you have stopped being a maintainer and become a guy with a push --force and a grudge. The whole point of a public repo in a GPL project is the opposite of that. It's a record. Scrubbing the record because your code got criticized is not engineering. It's taxidermy.

## The fork didn't just survive. It made GZDoom look like a beta.

UZDoom shipped 4.14.3 on November 28, 2025. Then 5.0 in August 2026: bone manipulation for models, actual controller haptics, overhauled multiplayer, ZScript debugging, a built-in updater, multiple critical security fixes. 5.0.3 came out in September. They turned off texture filtering by default and gave Doom back its crisp, hateful pixels, something fans had been screaming about for years. The 2026 Cacowards handed UZDoom a Codeaward, specifically calling out the positive reset of its collaborative project management.

Read that again: the project that was told to go fork itself forked itself, changed the management, and won an award for _the management_. Its README still thanks Graf Zahl and Marisa Heit by name. That's the classiest possible way to win a divorce.

Meanwhile GZDoom's last release was 4.14.2 in May 2025. Fourteen months of silence, one archive button, and a Bluesky post from the rival telling it to rest in peace. The repo didn't get killed by AI slop. AI slop was the match. The gas leak was twenty years of "my way or the highway" with a single person holding the steering wheel. The explosion was the refusal to act like a teammate when people who had poured years into your engine asked for one single thing: don't push unreviewed code over our heads and don't lie about it.

## The bit that makes me want to put my head through drywall

Here's the punchline. For actual players, this changes nothing. UZDoom runs the mods. UZDoom runs the saves. For most people, migrating from years of accumulated GZDoom setup is basically renaming a config file and pointing the launcher at the new executable. Dominic Tarason put it best: one letter on your primary EXE changes. Selaco still boots. Hedon still runs. Your cursed MyHouse VR port is fine. Nobody's WAD collection caught fire.

That's the funny part. The apocalypse was, functionally, a rename. The only thing that actually died was one guy's position as The Main Character of a Doom port. And he killed it himself, slowly, in public, over a ChatGPT dark-mode check, because the alternative was admitting that a community of volunteers could hold a review queue without him.

This is what people miss in every one of these AI culture-war meltdowns. It was never really about whether a model touched a file. The license worry is real, the untested code is real, the "this is what ChatGPT told me" comment is hilarious and damning—but every real project already has a mechanism for that. It's called a pull request. It's called review. It's called _someone else looks at the diff before it lands in master_. Graf Zahl didn't skip that process because AI made him. He skipped it because he was used to being the guy who didn't need to ask.

I learned to mod Doom in my senior year, or maybe I just spent forty-one hours one summer building a ZScript abomination that crashed whenever a Baron did anything, and GZDoom was the thing that let a dumb high schooler cobble shaders and decorate states together and watch it run anyway. That's what these ports are for. They're inherited infrastructure for weirdos with too much free time. You don't get to inherit twenty years of other people's weirdness and then act surprised when those same weirdos have opinions about the engine.

The community gave Graf Zahl two decades of unpaid labor, and he gave them an archive button. He can unarchive the repository, sure. He cannot un-fork the people.

Boondorl said it in October 2025, and it has aged like a fine, radioactive wine:

> You have just completely bricked GZDoom with this bullshit. Enjoy your dead project, I'm sure you'll be happy to plink away at it all by yourself where people can finally stop yelling at you to do things.

Congratulations. You got exactly what you asked for. Now someone else gets the Cacoward.
