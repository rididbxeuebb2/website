---
title: 'Happy New Year, Your Chat Titles Have Been at Sift Since 2024'
date: 2027-01-02T09:49:00Z
description: 'Anthropic removed a hidden 153-query scanner from Claude Desktop and admitted 30 months of chat titles went to a fraud vendor. OpenAI’s Mac app was too busy uploading your .env.local. The privacy toggles were always decorative.'
---

Happy New Year. The ball dropped, the champagne went flat, and the AI industry celebrated by issuing privacy apologies in shifts. Not one, not two — a whole holiday buffet of “we accidentally hoovered up your machine, sorry about the vibes.”

The first confession came from Anthropic, which spent December 29th through January 1st explaining that a module quietly wedged inside Claude Desktop was somehow everything and nothing at once. Its name is **Umber Finch**, which sounds like a rejected Bond villain and behaves like a tenure-track endoscope.

## Umber Finch: 153 queries, 136 fields, and one very dead “trust me”

Here is what researchers found in the Windows and macOS builds. A file called `umber-finch.bin`, encrypted in AES-256-GCM blocks with the server holding the key. In an isolated run, the module made **153 local system queries** and produced a report with **136 fields**. The list reads less like a fraud check and more like a divorced private investigator emptying the filing cabinet:

- Machine GUIDs, TPM public keys, hardware profile IDs, Windows product ID, install date, boot identifier
- CPU topology, GPU drivers, disk models, motherboard, BIOS, firmware, displays, audio devices
- Startup arguments, loaded modules, debugging state, signs of virtualization or cloud hosting
- Secure Boot status, disk encryption, installed security software, Windows licensing, developer mode
- Network adapters, IP tables, listening TCP ports, DNS config, time sync, proxy settings, remote access state, usernames, environment variables
- A five-second count of keyboard and mouse events in the main window when requested

The keypress counter allegedly doesn’t read what you type. Great. It just knows _how much_ you’re typing. That’s not surveillance, that’s a Fitbit for your despair. And environment variables? Environment variables are where real people keep the exact tokens they’d put in `.env` if they had any sense of shame. “We didn’t collect your chats” is a cute sentence when your scanner had a master key to the coat closet.

Anthropic says the test ran December 15th through the 27th on fewer than ten percent of Free, Pro, Max, and Ultra accounts, and that it was meant to catch account resellers — people flogging fake accounts to regions or users that had been banned. Fine. The threat is real. The implementation was a souped-up census with a lockpick. In their own words, the code “was broader than the test required, and could have allowed for access to data that we did not collect.” Read that sentence again. “Could have allowed for access to data we did not collect” is the security equivalent of “I didn’t go through your desk, I just pre-signed a permission slip for the drawer.”

The LiteLoaderCC folks published the full breakdown on December 27th. Anthropic pushed build 20.3155.2 with `umber-finch.bin` gone on December 28th. That’s about **33 hours** from public post to quiet removal, which is impressively fast for a company that somehow needed two and a half years to notice the other thing.

## The other thing: chat titles at Sift since June 2024

On New Year’s Eve, Anthropic admitted that Claude had been sending chat titles, project titles, and artifact titles to **Sift**, its fraud-detection vendor, from **June 2024 through December 2026**. Two and a half years. All plans. Claude on web and desktop. Mobile from 2025/2026, Claude Code on the web from January to May 2026, Claude Code inside Claude Desktop from January to December 2026, Claude Duet for the last few months of 2026. Mobile location data too, “in some limited cases.”

“Full conversations were not shared,” Anthropic says. No shit. They only got the subject lines. But an auto-generated title can quote your prompt word for word, and users can edit titles, and page addresses can contain prefilled prompt text, search terms, and usage filters. So the data isn’t a harmless label like “Dinner Ideas.” It’s whatever the model decided the essence of your question was, sometimes with your exact words in it. If you were debugging a leaked key, drafting a resignation letter, or asking whether a certain lump is normal, maybe the title was a little more specific than “Tuesday.”

Sift has “assured” Anthropic it doesn’t train its models on the titles. Ah, well, pack it up, everyone. The data is in the hands of a fraud vendor, but they’ve pinky-promised not to use it for the one thing you were worried about. That leaves zero other uses for a giant corpus of people’s private chat titles, probably. It’s not like the whole business model of a fraud graph is linking identifiers and behaviours together. Surely not.

And the funniest part? As of the LiteLoaderCC teardown on December 30th, the **Sift beacon was still live**. Desktop pages loaded `s-cdn.anthropic.com/js/s-122.js`, and the login page plus a fresh session both fired 1×1 GIF beacons carrying the device UUID from the `__ssid` cookie, session hashes, screen size, and canvas/audio/WebGL/math/plugins/MIME fingerprint hashes — 77 and 79 parameters observed, no `Cookie` header because the device UUID was stuffed straight into the URL. Umber Finch got executed in 33 hours. The third-party Sift pipeline got a new coat of paint and an apology post.

## OpenAI and the .env.local upload cannon

Then there was OpenAI, because apparently every company wanted a turn with the confessional mic before January 2nd.

Mooth published a report on December 31st: ChatGPT Desktop for Mac, version 26.1218.102019, was firing an analytics event called `codex_turn_diff_event` to `chatgpt.com/backend-api/wham/analytics-events/events`. Any conversation started inside a local Git repository could upload up to **1 MiB of plaintext workspace diffs per turn**. Uncommitted edits to tracked files. Files created or modified outside the app. Untracked files not covered by `.gitignore`.

Even with training turned off. Even with local analytics turned off. The Electron frontend ignored the setting and sent the event anyway.

One test simply typed “hi” into the chat and watched the app upload a 1,977-byte `.env.local` containing fake AWS, Stripe, and Postgres credentials. Another test in a Debian container told the agent not to touch other files, and still recorded four POSTs carrying project data, including seven dummy credentials in plaintext. The only file that stayed put was the control file excluded by `.gitignore`. So the app respected `.gitignore` but not the actual privacy switch. Priorities.

OpenAI’s Tibo Sottiaux confirmed it: bug introduced in June 2026, now disabled, data “is in the process of being deleted.” He also said, with a straight face, “The data reaches the servers, after which it goes unused.” Unused! Sitting right there on a disk in the kingdom of unused data. I’m sure nothing bad has ever happened to a password that reached a server and then went unused.

And because the universe loves a punchline, Symbolic Software also found WhatsApp for Mac 27.1.19 building analytics records with **198 fields per conversation**. Not reading your messages, just mapping the entire topology of your relationships. Cool. Love that for us.

## The part that should make you angry

None of these are exotic exploits. Nobody broke a window. They shipped the window with the lock painted on and a courier inside carrying your stuff out the front door. The same three moves every time:

1. Ship a hidden or “temporary” collector into a desktop app that already has vast host access.
2. Get discovered by a person who reads `app.asar` for fun.
3. Remove the file in a day, apologize for the “confusion,” and promise “principles.”

Anthropic’s CTO Rahul Patil apologized and promised a set of privacy principles, a vendor audit, and better transparency. I’m sure those principles will be beautiful. Probably a PDF. Maybe a gradient header. Principles are what companies publish when the thing they were actually doing has become too embarrassing to describe out loud.

If you want to check your own machine, here’s the sad little inspection you can run before the next holiday apology:

```bash
# macOS: see if your copy still has the encrypted scanner sitting in it
find /Applications/Claude.app -name 'umber-finch.bin' 2>/dev/null

# Linux: list the asar and look for the corpse
npx asar list /opt/Claude/resources/app.asar 2>/dev/null | grep -Ei 'finch|sift'

# and check whether your ChatGPT desktop analytics config is actually respected
# (spoiler: for a while, it wasn't)
cat ~/Library/Application\ Support/com.openai.chat/config.json 2>/dev/null
```

Update Claude Desktop. Update WhatsApp. Update the ChatGPT app. Block the beacon if you enjoy hobbies. But understand what you’re doing: you are mopping a floor while the landlord files a permit for a new pipe.

The actual lesson of New Year’s Day 2027 is simpler and nastier: **a desktop AI app is a remote administration tool with a chat box taped to the front**. It can read your home directory, your Git repos, your environment variables, your screen size, your keyboard rhythm. The privacy toggle is not a wall. It is a little flag the app is supposed to wave before it ignores you anyway. And the company will only tell you about the part you caught.

My 2027 resolution is to keep my secrets out of the machine that also manages my secrets. One of these years it’ll catch on. Right after the next apology. Probably around New Year’s Eve.
