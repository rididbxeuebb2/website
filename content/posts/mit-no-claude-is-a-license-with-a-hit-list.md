---
title: 'MIT + NO CLAUDE Is a License With a Hit List and I Can''t Stop Laughing'
date: 2026-12-22T03:47:00Z
description: 'The internet responded to Anthropic gatekeeping pretraining research by inventing a license that bans one company by name. Congratulations, you reinvented the thing you were mad about, in SPDX form.'
---

Anthropic announced on December 18th that its next Opus model would refuse to help public users do pretraining research — data, tokenizers, architectures, optimizers, scaling — while Anthropic's own internal models keep the full menu. A week later, the open-source community has responded with the most gloriously self-defeating tantrum I have seen since the last time somebody forked a repo to prove a point and then deleted it.

The response is called MITNC-1.0. "MIT + NO CLAUDE." It is MIT, with one named company carved out of the permission grant. It hit something like four thousand stars in a weekend. It's been slapped onto eight hundred-plus repos. Someone opened a pull request applying it to Anthropic's own `rattle` repository. And the issue thread on the license proposal arguing that Claude users might actually be allowed to use the work anyway? It was drafted with Claude Code.

I want to frame that last sentence and hang it in the Louvre. You are so mad at Claude that you used Claude to write the legal argument on the license meant to ban Claude. This is the intellectual equivalent of calling the police on your own weed dealer and then asking him to drive you to the station.

## You Became the Thing You Swore to Destroy

Let me get this straight. The complaint against Anthropic is: _a license/terms-of-service should not be weaponized to discriminate against a specific group of users_. Anthropic took a general-purpose tool and decided which category of person is allowed to use it for which category of thought. That's the villain move. That's the walled garden. That's the "who gets to build AI" fight.

The response: a license that discriminates against a specific group of users. By name. Including employees, contractors, crawlers, and "any successor or internal research model," which is the legal drafting equivalent of yelling "AND YOUR LITTLE DOG TOO" and hoping the judge finds it charming.

The MITNC README is refreshingly honest that this isn't open source. The Open Source Definition says no discrimination against persons or groups. The authors call it "source-available." GitHub files it under "Other." Some Python packaging wants `LicenseRef-MITNC-1.0`, which is the SPDX way of saying "I don't know what this is, but it's definitely not MIT."

So the final scoreboard of the "open source community" protest: they traded a license that says _anyone can use this_ for a license that says _one specific company can't_, and then wondered why the grownups at Hacker News weren't applauding. Half the comments were lawyers saying "not enforceable." The other half were technologists saying "also your agent can just read the repo and rewrite it, clean room is dead, congrats on spending your weekend on a sticker."

Both camps are correct, and both camps are missing the funniest part: **it doesn't work even if it's enforceable.**

ClaudeBot doesn't read your LICENSE file. According to Anthropic's own docs, its crawlers respect `robots.txt` and, since October 30, 2026, the IETF AI-training signal — not LICENSE. And GitHub's `robots.txt` allows ClaudeBot, and you can't change it from your repo settings. You can write a beautiful 88-line legal masterpiece into your project root and Claude's crawler will walk right past it like it's a wet floor sign. Meanwhile the `llm.asm` people put "NO CLAUDE" in their LICENSE, which is a great use of a 9,000-star project's time, assuming the threat model is "Anthropic reads our LICENSE and feels sad."

Anthropic, if you're listening — and you're not, because you have lawyers and a compliance department and a blog post that says "some legitimate research will be blocked, and sometimes unrelated work, too" like that's a bittersweet indie film plot — here's a tip: the next time someone publicly announces a policy that locks people out of research, maybe don't phrase it like an airline announcing a fee. "We deeply regret that our safety strategy requires blocking some unrelated work" is not a defense. It's a confession with a press release.

## The License Is the Least of Your Problems

Here's the thing that makes me want to bite my laptop. The adopters are mostly tiny projects, hobby libraries, one-person repos whose maintainers think a viral license is a personality. What does MITNC actually cost them?

- Debian and Fedora won't touch it because it's not OSI-approved.
- Corporate legal teams will block it or spend two weeks arguing about it.
- Companies that only allow MIT/Apache/BSD in their dependency scanners will see `Other` and silently decline.
- Every downstream user now has to track a bespoke license, which means the _one_ thing that actually makes small projects legible to big infrastructure — a boring, universally understood permission slip — is gone.
- And Anthropic, the actual target, loses nothing except maybe the ability to pip-install a repo it wasn't going to install anyway.

You didn't punish Anthropic. You punished the 800 repos that adopted your sticker, the distro packagers who now have to read a license that no lawyer has tested, and the contributor who opened a PR to change an upstream LGPL project to MITNC because they "vibed" the license fields. (That last one actually happened in the threads. Someone adapted someone else's work and casually swapped the license. That's not a protest. That's just a supply-chain crime with a cause.)

## What You Should Have Done, You Glorious Idiots

If you want to stop AI companies from slurping your code, there are two moves.

One: use a real, OSI-approved copyleft license, or a standardized AI-prohibition rider like the ones with actual academic legal backing. Something with a behavior rule — "no training" — instead of a vanity block list. A behavior rule applies to everyone, survives a rename, and doesn't turn "open source" into a fan club with an enemies list. The critique in the HN thread was right: the moment each project has its own no-Anthropic/no-OpenAI/no-Google fork, you get twenty incompatible licenses and everyone goes back to MIT because at least MIT ships.

Two: admit it's a boycott and call it a boycott. "I won't use Claude" is a coherent political position. "I won't let Claude look at my text file" is a magic spell. You're allowed to have a magic spell, just don't file it under EULA and expect a Croatian web agency's 88-line LICENSE to outfox a company that just decided it owns the concept of who gets to study scaling laws.

And if the real goal was to make Anthropic look like a bunch of gatekeeping hypocrites who trained on everyone's code and now shut the door — mission accomplished, I guess? They did that to themselves in one policy post. You didn't need the license. You needed a megaphone and a screenshot. Instead you wrote a license that only exists to exclude one employee badge, and you named it after the company. The best protest slogan in tech history was just sitting there — **"open means open"** — and you chose "no Claudeallowed."

I'm not saying MITNC is the worst license ever written. I've seen a license that was a poem, a license that required you to pray, and whatever the hell the "JSON License" is doing ("The Software shall be used for Good, not Evil," enforced by a handshake and vibes). I'm saying MITNC is the exact kind of protest that makes the protestor feel amazing and the target feel nothing, and I'm petty enough to enjoy every second of watching a thousand developers discover that a license is not a brick.

## Final Word

Anthropic wants to tell you what you may do with its model. A bunch of developers want to tell Anthropic what it may do with their code. Both sides have decided that "license" is a word for "list of people I don't like." Neither side has figured out that once you start writing names into the permission slip, you're no longer building a commons — you're building a bouncer with a clipboard.

Put the clipboard down and ship something. Or don't, and keep polishing your 88 lines. I hear the stars are very satisfying and completely worthless.

Jebem ti licencu.
