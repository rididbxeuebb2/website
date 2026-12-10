---
title: 'Synaptics Is Charging a Hobbyist $25,000 a Week for Making Their Dock Work'
date: 2026-12-10
description: 'A Rust driver that fixes DisplayLink''s garbage Linux support is being legally waterboarded by a patent on "sending compressed pixels over USB." The patent office already said no. Then somebody added the word "network."'
---

Twenty-five thousand dollars. That is the number Synaptics attached to a hobbyist's GitHub repository. Not a licensing fee, because they refuse to license it. Not a settlement, because there is no case. A penalty. Twenty-five grand, rising by another twenty-five grand every week, for the unspeakable crime of publishing a driver that makes a piece of hardware people already bought actually function on Linux.

The driver is called Vino. It is a Rust DRM driver for DisplayLink USB docks, written by Mike Lothian. He reverse-engineered the protocol from captured USB traffic, used Claude Code as an assistant, and disclosed that in every patch he sent. The result talks to DL3 docks directly, in the kernel, without DisplayLink's out-of-tree EVDI module or the closed-source userspace daemon that has been the official Linux "support" for years.

Then Synaptics, which owns DisplayLink, sent the letters.

First a cease-and-desist in August. Then claim charts in October, mapping two UK patents, GB2484736 and GB2485613, onto specific files in the repo. Then a letter from a UK IP firm that reads like a hostage note written by someone billing in six-minute increments: cease all development, remove every fork and mirror, identify everyone you sent the code to, preserve all documents, and pay $25,000 per week until you comply. Injunctions. Damages. "Delivery up or destruction," which is the legal term for "we take your thing and smash it."

The patents expire in 2030. Vino is a few years of work. That is the leverage. Not the merit of the claim. Just the fact that a corporation can outlast a person.

## The Patent Is a Mad Lib

Here is the part that should make you angry enough to spill coffee on your keyboard.

GB2484736 covers delivering compressed display data over a general-purpose transport like USB to an external display. GB2485613 covers a display controller that receives compressed display data, stores it in a frame buffer, and decompresses it. In plain English: sending pictures to a screen over a cable.

During prosecution, the UK IPO's own examiner cited prior art against essentially every claim as filed. Category X. That is not "this is close," that is "here are seven documents that already describe this, please try again." The applications were only granted after the claims were amended to add delivery over a "general-purpose data network." According to Lothian's response to the lawyers, the patents' own description admits that hooking a display to a computer over USB was already common practice.

And it wasn't just common. The RFB/VNC spec from 1998 was shipping position-tagged rectangles over "any reliable transport." There is prior art from the mid-1990s on compressed frame buffers and Haar-coded tiles. Lothian says he has receipts. This is not a patent on a novel invention. It is a patent on a Tuesday.

The whole thing is a Mad Lib with a filing fee. "A method for [extremely normal thing] over [extremely old protocol], comprising [the exact behavior of the hardware you sold the customer]." The examiner says no. The lawyer adds the words "general-purpose data network." The examiner shrugs. The patent issues. Ten years later a guy with a USB analyzer and a bad attitude gets a letter threatening to take his house.

If you want to know why software patents are a tax on competence, this is the whole thesis in one PDF. It is not protecting a secret sauce. It is protecting the concept of pixels on a wire from the person who finally made the wire stop dropping frames.

## I Have Met the Enemy and It Freezes During Demos

I have owned a DisplayLink dock. I know what these things do. Mine turned a perfectly good ThinkPad into a space heater and then froze for 249 seconds during a product demo to a room full of people who already suspected that using Linux was a personality disorder. The official driver is a closed-source daemon plus an out-of-tree kernel module that rebuilds itself against every kernel update like a raccoon trying to reattach a limb. When it breaks, it breaks in the specific way where your external monitor stops existing and your laptop fan starts screaming in a language you don't speak.

Mike's origin story is somehow even pettier than mine. He wanted to play World of Warcraft without his system freezing. That's it. A man wanted to raid without his screen locking up. That is the seed of the thing a multinational is now treating like a nuclear launch code.

The usual chorus will say it doesn't count because an AI helped. He disclosed it. The patches say so. Every single one. That is more honesty than Synaptics showed when it spent two months escalating from "please stop" to "give us twenty-five grand a week" while pretending this was about protecting innovation and not about a dock that already shipped.

## "Supplying the Means" Is Legal Fanfic

The claim charts point at the video encoder and the code that decides which parts of the screen to redraw. The lawyers argue that by publishing the driver, Lothian is supplying the means for someone else to put the invention into effect.

Read that again slowly. The method is performed by the dock. The dock is Synaptics' own hardware. The user bought it. The patent covers a computer and a dock working together, and the company is suing the author of the software that lets the computer talk to the thing it already owns.

This is like selling someone a toaster and then suing the guy who prints the manual. It is like patenting "putting gasoline in a car" and then going after the person who wrote the pump instructions. If publishing code that could be used to infringe a patent is itself infringement, then the entire concept of a general-purpose computer is a liability with a fan.

And the worst part isn't even the legal theory. It's the tone. The October letter from J A Kemp explains that it is irrelevant whether the code is commercial, irrelevant whether it's open source, irrelevant whether the inventions are "easy," and irrelevant that the patents might not be valid. It is the voice of a machine that has already decided the outcome and is just walking you through the paperwork. There is no argument to be had. There is only a bill.

## December 18

Lothian has already put most of Vino back on GitHub. He held back two pieces: the block transform in the video encoder and the code that picks which parts of the screen to resend. Without the first one, the public version can't actually encode a picture, so it can't drive a desktop on its own. He did that not because he thinks he's wrong, but because he can't fight a company on an even footing. The v3 patches he posted to the kernel mailing lists in August are still out there, and those work.

He gave Synaptics until Friday, December 18 to reconsider. If they don't, he'll ask the UK Intellectual Property Office for an opinion on whether both patents are valid. It costs £250 a patent. He can afford that. He cannot afford a court case. The Open Invention Network looked at it and concluded that codecs fall outside their Linux System Definition, which is a very polite way of saying the safety net has a hole exactly the shape of this problem. Onsemi is acquiring Synaptics, so maybe the new owners would like to start their relationship with the Linux community by not being the villain in a patent shakedown.

If the IPO finds the patents invalid, the office can start revocation proceedings. If it doesn't, Mike is out five hundred quid and a lot of sleep, and the rest of us are still stuck with a vendor driver that freezes during demos.

## What You Can Do

If you own a DL3 dock from the Ella, Ridge, or Navarro families, test Vino and report what works. If you know about anything published before 2010 that sends compressed screen updates over USB or a network, tell him. He is specifically asking for prior art. This is the rare situation where being a nerd with a search engine is materially useful and not just a way to avoid talking to your family.

If you have money, throw a few quid at his Buy Me a Coffee. If you have a platform, use it. If you are Synaptics, congratulations on becoming the December villain of a blog post written by a guy who hasn't showered and is running low on coffee.

The patents die in 2030 either way. The only question is whether a hobbyist has to bleed out first to get a working display driver for hardware he already paid for. I would like to think the answer is no, but I have seen how these letters work. The house always wins until somebody makes the house explain itself in public.

So explain yourself, Synaptics. Or get out of the way. I have a dock to plug in and a demo to not freeze this time.
