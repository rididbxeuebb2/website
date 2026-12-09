---
title: 'Neovim 0.13 Is Done and the Only Thing Between Me and It Is a Newsletter'
date: 2026-12-09
description: 'The release PR is open. The code is merged. The builds are green. Somewhere, a maintainer is writing release notes, and I am refreshing a two-line diff like a raccoon with a gambling problem.'
---

There is a pull request open on the Neovim repository right now. Number 43149. Title: `NVIM v0.13.0`. Diff: **+11 −2 across four files.** It was opened today at 16:23 UTC. It is, as far as I can tell, a tag with delusions of grandeur and a couple of YAML lines.

Everything else is already done. Merged. In nightly. Shipped to the `dev` channel for months. The multicursor PR landed in September. The release checklist has been open since August. The milestone was due **November 11th** and it is now December 9th and the thing that is standing between you and the biggest Neovim release in years is a man who has to write a newsletter.

I am not making this up. Asked what the status was, the maintainer replied — and I am paraphrasing but barely — that the newsletter takes a lot of time, that's it, and that anyone who is impatient can just use the nightly, because that is what will be released anyway.

So the software is finished. The software has been finished. The release is a formality. A formality that requires prose. A human, presumably hunched over a keyboard, trying to make `vim.ui.img` sound exciting in a blog post while a feral little man in a dark room refreshes a +11/−2 diff for the **32,468th time**.

## The Nightly Is a Taunt, Not a Solution

Everyone keeps saying the same thing. "Just use the nightly, it's the same code." And they're right, technically. Cold last-built nightly: `NVIM v0.13.0-dev-2264+g4003f6c8d3`, built this morning, LuaJIT and all the trimmings.

But I don't want the nightly. I want the _number_. I want the tarball with `0.13.0` stamped on it and no `-dev-2264` clinging to the end like a hospital wristband. I want the changelog sorted into "Features" and not "every commit since the last time I checked." I want semver as a love language, not a suggestion.

A nightly is a stranger who looks exactly like your partner. A tag is a marriage certificate. I don't make the rules, I just feel them in my teeth.

And yes, I did install the nightly. Twice. Both times I deleted it before opening anything because it felt like cheating. I have refreshed the release PR, the release checklist, and the website's news PR like a raccoon with a gambling problem. I have read the `news.txt` diff. I have an opinion about the ordering of the bullets. I need help.

## What I Am Waiting For, So I Can Immediately Complain About It

Let's be clear: 0.13 is not a small release, which makes the wait worse. It's the "we finally did the things you've been screaming about on Reddit for a decade" release.

Multiple cursors are in core. Nine years after Sublime Text made it look easy and seven years after every Neovim user opened the same "when multicursor" issue, it's finally there. Persistent sessions via `:detach!` and `:connect`, so your editor survives an SSH connection dying — which is genuinely the best feature here and nobody is talking about it. Filesystem-watcher `autoread`, which is going to feel like magic until it fights with whatever AI agent is rewriting your files every four seconds. `vim.async` for structured concurrency in Lua. `vim.ui.img`. Treesitter highlighting that's allegedly 50–100% faster on injection-heavy files, which means my Markdown files with embedded code blocks will no longer sound like a jet engine ingesting a bag of forks.

And a WebAssembly build. Neovim, in a browser. Built with Zig. So you can now edit text inside a text editor that is inside a browser that is inside an operating system that is _also_ slowly becoming a browser. It's turtles all the way down and all of them run Lua.

I want all of it. I want `:bcd`. I want `:restart` to actually preserve my session instead of being a fancy suicide note. I want undo to put my cursor back where I left it like a functioning adult.

But most of all I want the thing I am most afraid of.

## They Took Q

Buried in the migration notes, in the exact tone of a doctor saying "we found something," is this: **`Q` now creates a multiple cursor.**

Excuse me?

For thirty years — _thirty_ — `Q` has been the weird cousin of `q` used to replay the last recorded register. Almost nobody uses it. I use it. I use it constantly, because my fingers learned Vim in 2011 and muscle memory is not renegotiable. And now, because a feature request from 2017 finally got merged, my `Q` key is being conscripted into multiple-cursor duty like it got drafted.

The escape hatch is documented, and it is the most "technically correct, emotionally devastating" snippet I have ever seen:

```lua
vim.keymap.set('n', 'Q', function()
  local reg = vim.fn.reg_recorded()
  return reg == '' and '' or ('@' .. reg)
end, { expr = true })
```

There it is. My entire personality, condensed into a four-line cope block that I will paste into my config at 2 AM, screw up the `expr` flag, debug it for ninety minutes, and then blame the maintainers.

And `gQ` changed too. And interactive Ex mode moved. And `BufModifiedSet` was deleted, which will silently break exactly one plugin that I depend on and which has not been updated since 2021. And `vim.opt` operator chaining is gone, so my `wildignore` line is now a table and I have to pretend I'm fine with that.

This is the beautiful, stupid contradiction of Neovim in one release: they give you the feature you demanded, they give it to you in core, and they take a sacred key hostage to pay for it. It's the most Vim-adjacent thing imaginable. Of course the multiple-cursor implementation is great and of course it broke my config. That's the deal. That's always been the deal.

## Fine. I'll Write the Newsletter.

Justin. My guy. My brother in `justinmk`. Put the newsletter down.

I will write it. I am offering. I have 32,468 refreshes' worth of motivation and zero shame. I have already drafted the opening line:

> Neovim 0.13 is here! It has multiple cursors now, which you can use to fix the same typo in sixteen places instead of fixing it once and then fixing it fifteen more times manually. Also `vim.ui.img`, so you can render an image of a cat inside the editor you use to avoid looking at cats.

That's not good, but it's _done_. Do you know how many of the blocking items are actually done? All of them. The only open checkbox on the release checklist is the post-release tag push, which is a literal consequence of the release existing. We are waiting on vibes. We are waiting on a newsletter that no one reads until someone on r/neovim posts the link with the title "0.13 is out."

Ship the tag. Let the newsletter be a bulleted list. Let it be three sentences. Let it be "here is 0.13, vim.pack got better, Q is different now, sorry." Nobody is going to run `:help news` and grade you on the prose. We are too busy trying to figure out which of our 47 plugins is going to explode on `vim.opt` chaining.

## The Part Where I Admit What This Is Really About

I did this for 0.12. I waited, I refreshed, I wrote a whole post about it like a lunatic, and then 0.12 came out and it was great and I was happy for approximately four days before I found something new to be insufferable about.

I know this is a disease. I know the nightly would work. I know that the difference between `0.13.0-dev-2264` and `0.13.0` is a git tag and a newsletter and absolutely nothing about how the editor behaves. I know that.

But the tag is a timestamp. It's the moment a pile of commits becomes a _release_, the moment a community agrees that this thing is real and ready and belongs to everyone instead of just the people brave enough to build from `master`. It's a birthday. You can argue the person existed before the birthday, and you'd be right, but you'd be an asshole at the party.

So I'm going to keep refreshing. The PR is at 16:23. It's +11/−2. It's green. It's right there. I can see the merge commit hash. I am going to stare at it until the newsletter is done or until I am, whichever comes first.

Any minute now.

Any minute.

Now if you'll excuse me, I have to go re-read the `news.txt` diff for the 29,113th time and have a small cry about `gQ`.
