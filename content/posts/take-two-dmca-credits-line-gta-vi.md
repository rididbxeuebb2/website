---
title: "GTA VI Isn't on PC, So Take-Two Is DMCA'ing the Concept of One"
date: 2026-12-13T00:30:00Z
description: 'A leaked console build, a swarm of AI-assisted ports, and a publisher nuking 14,000 repos because a credits file said the wrong name. The only people winning are the malware guys.'
---

There is no PC version of Grand Theft Auto VI. Not a delayed one. Not a "we hear you, PC gamers" one. Nothing. The biggest entertainment product on the planet shipped on two plastic boxes, and the third box — the one with the keyboard, the ultrawide, and the Steam library full of shame — can go fuck itself.

So a pile of anonymous weirdos, teenagers, and Claude Code wrappers spent late November trying to drag it onto PC anyway. And Take-Two responded by DMCA'ing approximately every GitHub repository that has ever contained the word "Xbox."

I don't even want to play GTA VI. I want to play a game I already bought, on hardware I already own, without asking a corporation for permission like a Victorian child begging for gruel. Apparently that is now a radical political position.

## The timeline, for people who touch grass

On November 20, leaked Xbox Series and PS5 builds of GTA VI started floating around. A leaker named Cyberleek was involved. Within days, the recomp scene — static recompilation, the art of turning console executables into native PC programs — went from "maybe someday" to "we have a Discord and a build that boots." Projects called Leonida, VIctory, VIctory-NVIDIA, ScarlettPort, XCL, and a dozen other names that sound like rejected Pokémon appeared, forked, and multiplied.

A lot of this was AI-assisted. Of course it was. The GTA VI decompilation repo literally has an "AI Disclosure" section that reads, and I am paraphrasing, "what did you expect, nobody is decompiling this by hand." Which is honest, at least. The scene went from months of tedious reverse engineering to a weekend of vibes and a Claude subscription, and the results were buggy, half-broken, 8-to-16-fps builds that people nonetheless treated like the second coming.

Take-Two did not find it charming.

Since November 18, the publisher has filed something like 26 DMCA notices against GitHub, and the fork networks dragged the total into the neighborhood of 14,000 repositories. Not 14,000 projects. A handful of real projects, plus every fork some guy made at 3 a.m. because he thought the logo was cool. GitHub applied the notices to whole fork networks, so one notice could take out 3,000 repos at once.

The biggest casualty was Leonida, run by a 15-year-old, who quit after Rockstar got his Discord server taken down. Fifteen. I was eating glue and losing at StarCraft at fifteen. This kid was reverse-engineering a console build of the most anticipated game in history and getting corporate legal threats for it. The future is terrifying and also extremely online.

## The crime was a credits line

Here is the part that makes me want to bite through a drywall screw.

XCL was an Xbox compatibility layer. Not a recompiler. It didn't ship game files, keys, or console SDK code, at least according to its developers. It reimplemented the Xbox environment on Windows so the game's own code could run without being translated into a native build first. It got to the main menu. It was, by the standards of this deranged little scene, a real technical achievement.

Take-Two took it down because line 13 of a third-party sources file credited VIctory.

That is it. A credits line. A GPL attribution. The thing every open-source project does because the license requires it, and because it's the decent thing to do. Somebody wrote "this project builds on VIctory," and a publisher's IP enforcement team used that sentence as the evidentiary thread to pull the entire 1,200-repo fork network into the sun.

The same wave hit Xbox2Windows, a general-purpose static recompilation research project, over a single line in `console_mode.h` that mentioned VIctory. It hit TuxBox, a project for running Xbox games on Linux, because its documentation had a page about Project Scarlett. It hit OpenScarlett. It hit a macOS fork. It hit Copperframe, the AMD fork. And it hit a fan remake of Street Trash III Dezombifier, an arcade game that exists inside GTA VI, which means Take-Two DMCA'd a fictional arcade cabinet inside a game that isn't even for sale on the platform people were trying to play it on.

I want that sentence carved into the wall of every copyright office on Earth. "We took down the repo because it contained a reference to a game that contains a reference to a game."

```text
Dear GitHub,

We are the IP Enforcement Team for Take-Two Interactive Software, Inc.
The repository at the following URL contains the word "VIctory" in a
credits file. As you know, crediting a project is a form of association.
Association is a form of distribution. Distribution is a form of theft.
Please delete the repository, its forks, the forks' forks, and any
repository that has ever been in the same ZIP code as a fork.

We have taken fair use into consideration. We considered it for roughly
the duration of a sneeze.

Sincerely,
The IP Enforcement Team
```

This is not copyright enforcement. This is a haunted Roomba bumping into every piece of furniture in the house and calling it a security incident. The legal theory is "this code is designed to work with our thing, and also we don't like it," which is a sentence that should get you laughed out of a courtroom but instead gets you a 451 error and a fork network deleted before lunch.

## GitHub's split decision is the tell

Here's the detail that should make you angry, and not in the fun way.

GitHub looked at Take-Two's notices and said, on nine of the eleven December 1 notices and all ten of the December 3 notices, that it did not find sufficient information to support the anti-circumvention claim. Translation: the "you broke a digital lock" argument was weak. GitHub did not buy it.

Then GitHub deleted the repositories anyway, because the notices "contained other valid copyright claim(s)."

So the DMCA's anti-circumvention clause — the scary one, the one that's supposed to be about breaking DRM — was rejected. But the vague, sprawling "this facilitates infringement" claim was enough. The repositories went down. The forks went down. The credit lines went down. And the people who actually wrote the code are left filing counter-notices that require their real names, real addresses, and consent to be sued in a US federal court, which is a lovely little trap for a bunch of pseudonymous hobbyists and one teenager.

If you're keeping score: the platform says the specific legal claim is unsupported, then acts as if the general legal claim is obviously true. That's not a justice system. That's a shrug with a terms-of-service page.

And before someone in the replies says "well, they pirated the game, what did they expect" — yes. Correct. The leaked build is stolen. The people distributing it are not freedom fighters. But the XCL repository didn't contain the game. It contained a compatibility layer and a credit line. The punishment is supposed to fit the conduct, not the vibe of the Discord server it came from.

## "Bring your own files" is a lie the law made

Every one of these projects has the same disclaimer: you must bring your own legally obtained copy of the game. No files included. No keys. No decryption. Just a toolchain and a dream.

Take-Two's response is brutal and, legally speaking, pretty effective: the only people who could bring their own files are people with a leaked console build, because there is no PC version to buy. Ordinary console owners can't legally dump decrypted files off a PS5 or Xbox Series. So the disclaimer is a fiction. The "general-purpose tool" is a general-purpose tool for exactly one thing, and everyone knows it.

That's the part that makes me want to lie down on the floor. Not because Take-Two is wrong about the fiction. Because the fiction exists at all.

The law says reverse engineering for interoperability is fine. The law also says you can't circumvent technical protection measures, even for lawful purposes. The law says you bought a license, not a copy. The law says the console you own is a locked box, and the game you bought is rented, and the hardware you want to play it on is a business decision that hasn't been made yet. So the only legal way to play GTA VI on PC is to wait for Rockstar to announce a PC version. And the only illegal way is to do it yourself, badly, with a leaked build and an AI assistant, and get your repo deleted by a company that won't even confirm the PC version exists.

The EFF wrote about this on December 10 and made the obvious point: publishers are using anti-circumvention law not just to stop piracy, but to control what paying customers do with copies they already bought. That's the ballgame. That's the whole rotten circus. The piracy is the pretext; the control is the product.

## The vibecoders are not heroes either

I need to be fair to my own cynicism here. The recomp scene is not a noble preservation project. It's a speedrun. A lot of these builds are held together with duct tape, vibes, and generated C. People are posting "playable at 12 fps" clips like they've cured a disease. There are fake benchmarks, fake claims, and probably more than a little malware riding the hype. The tracker sites have progress bars, for Christ's sake. It's a marketing funnel with a GitHub logo.

But the sloppiness of the scene doesn't justify the size of the response. If your legal strategy can't distinguish between a stolen build, a compatibility layer, and a documentation page, your legal strategy is a blunt instrument being swung in a room full of people who mostly can't afford lawyers.

Also, and I cannot stress this enough, the AI angle is doing a lot of work here. A publisher can argue that a human spending a year reverse-engineering a game is a legitimate tinkerer, while a hundred people spending a weekend with Claude is an industrial-scale infringement machine. That distinction is nonsense, but it's going to be the distinction that gets made in court. The tool changed the speed, and the speed changed the crime from "quaint hobby" to "existential threat." The law has always been more comfortable with suffering than with efficiency.

## What I actually want

I want to buy a game and play it on the machine I choose. That's it. That's the whole ideology. I don't want a leaked console build. I don't want a Discord server full of people roleplaying as freedom fighters. I don't want a fork network with more repositories than the Linux kernel. I want a legal copy that runs on the box under my desk, and I want the company that sold it to me to stop pretending that "PC" is a four-letter word.

I once spent six hours trying to get an old game running on a laptop with 8 GB of RAM, a cat sitting on the power brick, and no internet. The build failed. The cat did not. I learned nothing, except that there is a specific kind of fury that only comes from watching a linker error scroll past while a pet ignores you. That fury is the engine of the entire modding scene. It's also the engine of piracy. You can't have one without the other, and you can't legislate the difference.

Take-Two is within its rights to go after leaked builds. It is not within its rights to use a credits file as a proxy for thoughtcrime. And it is definitely not doing itself any favors by making the legal version of GTA VI on PC look like a hostage negotiation.

The funniest part? Take-Two's own notices keep saying the ports are being made "prior to Take-Two's commercial release." Which implies there will be a commercial release. Which means the entire legal campaign is, at least in part, protecting a product they haven't announced. Congratulations, I guess. You've successfully confirmed the PC version exists by trying to delete all evidence that it doesn't.

I'll wait. I'm good at waiting. I waited twelve years for Duke Nukem Forever once, and I learned a valuable lesson: sometimes the thing you wait for is worse than the buggy fan port.

At least the fan port had a credits file.
