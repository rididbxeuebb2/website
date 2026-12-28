---
title: "Antigravity Wrote 210 Terabytes to One Guy's SSD Because Appending Is Hard"
date: 2026-12-28T04:20:00Z
description: "Google's agentic IDE rewrites the entire task log every second, burns 287 GB in 3.5 hours, and the community had to build a plugin to stop it. The patch is a lie. Your NVMe is the test subject."
---

There is a special circle of hell for people who truncate and rewrite an entire log file once per second. It's not the hottest circle. It's the one with the most write amplification. Google Antigravity is currently doing donuts in it, and your NVMe drive is the asphalt.

I checked my own laptop after reading the Google AI Developers Forum thread, because I'm a masochist with a terminal. My `smartctl` says 13% used after fourteen months. My Antigravity brain folder had 163 task logs in it, the fattest one a lovely little blob of 214 MB, named `task-885d35ab.log`. I hadn't opened Antigravity in nine days. It was still sitting there like a dead raccoon, quietly explaining why my fan had been spinning during a Zoom call.

## The Bug Is So Stupid It's Almost Artistic

Here's the mechanism, as confirmed by people with more patience than me. Antigravity runs "background tasks" — dev servers, test runners, recursive searches, whatever. While the task runs, the app checks the accumulated output once per second. If the output has changed by even a few bytes, it writes the **entire accumulated output buffer** back over the task log file. Truncate. Rewrite. Every second. Not append. Not rotate. Not even "only write the delta," which is the kind of cowardly optimization a normal piece of software might try. Full buffer, over and over, forever.

That's O(T²) write amplification, which is a fancy way of saying the cost of the log grows quadratically with how long the task runs. An innocent `head -n 60` on a recursive search matched a single minified JSON line that was 245 MB long. The task ran for 46 hours and 37 minutes. The log grew to 1.71 GB. At one point, macOS attributed roughly **1.01 TB of writes to Antigravity in a ten-minute window** — 1.69 GB/s, which is approximately "one full rewrite per second" with the lid closed and nobody home. The total for the Antigravity process group was around **210 TB**.

Two hundred and ten terabytes. To track a log. That's not a bug; that's a hostile wear-leveling benchmark wearing a lanyard.

The CLI has it too. On Linux, `agy` 1.5.11 rewrote a 25 MB log once a second, burning **287 GB in about 3.5 hours**. Some hero on the forum tested a `trickle` process that emitted **2 bytes per second** after an initial burst. The log grew by six bytes per sample. The disk writes rose by 9 MB per sample. That's six orders of magnitude of amplification, which is the loudest "we never read the docs for `open(2)`" I've ever seen. People measured write amplification between 10,500x and 36,000x on Windows in Antigravity Desktop 2.40.0. Confirmed on macOS, Linux, Windows, desktop, and CLI. It's not a platform bug. It's an architectural commitment to suffering.

## The Funny Part Is the Forum

One user posted, "Antigravity is about to kill my SSD" after it chewed through 20% of a brand-new drive's lifespan. And because it's the internet, the first replies were not "holy shit" — they were people doing drive-endurance math and arguing that 287 GB isn't 20% of a drive's life so maybe it's a QLC drive. Sure, king. That's the takeaway. Not "the IDE rewrites the whole file every second like a brain-damaged cassette recorder," but "perhaps the victim purchased inadequate NAND." The comments section would argue about the thermal properties of the lifeboat while the Titanic was still making its way through the Devil's Triangle.

Also, and I need you to sit down for this: the guy who discovered the bug **used OpenAI Codex to investigate it**. Google's flagship agentic coding environment got diagnosed by a competitor's agent because Google's own tool was too busy rearranging 210 TB of log file. You cannot manufacture comedy like that. If I were a Google engineer I'd log that in the internal bug tracker and then log out permanently.

The real fix, as several people who actually read code pointed out, is to open the log with `O_APPEND`, write only the new bytes, and put a hard byte cap on task logs. That's it. That's the whole thing. It's a syscall flag that has existed since before most of the team was born. Instead, the community built `antigravity-ssd-guard`: an MIT-licensed open-source plugin with PreToolUse hooks, an audit CLI, a live amplification meter, and a patch verifier to check whether Google fixed it yet. A stranger built a whole watchdog for Google's disk-write bug in their spare time. The download loop of modern software development: megacorp ships O(T²) crime, forum user ships the guard rails.

Google says it pushed a December update to fix the excessive writes. People are still reproducing it on 2.40.0. So either the patch is a liar, or it's the software equivalent of putting a band-aid on a burst pipe and tweeting "addressed." Either way, don't leave a background task running overnight unless you're conducting a long-term durability study on your own hardware.

## Your SSD Is Everybody's Scratch Paper Now

This is bigger than one IDE. It's a whole genre of bug. The Nvidia App reportedly rewrote one 5.3 MB file around 30,000 times after a single screenshot — nearly 7 TB of overlay writes in seven weeks. Nvidia's driver had a bug hammering SSDs with up to 30 GB of writes per hour at idle. AMD admitted its Adrenalin bug was writing continuously and a user watched one percent of SSD health evaporate every month. Somewhere along the line, the industry decided that fastest-path desktop software means "memset the entire planet every tick, the flash cells will sort it out." Your drive has a limited number of P/E cycles. That number is finite. It is not a suggestion. It is a countdown.

The most offensive part to me, genuinely, is the framing around these tools: "let the agent handle the boring stuff." Brother, the boring stuff _is_ the product. It's not writing your code; it's writing a log saying it thought about writing your code, and then overwriting that log every second like a moron with a clipboard. The agentic future is a model that needs to restart a token stream and a log writer that never heard of append mode, all running on a drive you paid for.

If you use Antigravity, run the `find` check for oversized `task-*.log` files, stop leaving background searches unattended, and install the guard plugin until someone proves the bug is dead. And if Google's IDE ever asks you to rate your experience, tell them the drive health was 20% and the remaining 80% is going somewhere else. Take care of your flash, because nobody else will. The file could've been appended. Instead it was replaced. Goodnight.
