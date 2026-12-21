---
title: 'Your AI Startup Is Still Shipping 300MB of Chromium and the Excuse Just Expired'
date: 2026-12-21
description: '93 desktop apps have ditched Electron. The companies selling the miracle rewrite machine are somehow the last ones still bundling a whole browser.'
---

Some beautiful obsessive has been keeping a public hit list of every desktop app that crawled out of Electron, complete with release dates and download sizes down to the tenth of a megabyte. It's called _Are we over Electron yet?_, it was last checked December 19, and it is the most satisfying act of spreadsheet pettiness since somebody first made a website that tracks whether a given app still keeps a trash fire where its menu bar should be.

The tally: **93 of 294 apps have left Electron. 66 went properly native.** That's 31.6%, if you're the kind of person who needs a percentage before you're allowed to feel anything. Which leaves 185 still duct-taping a browser to the bottom of their window. Fine. Steps. But look at the exits and then try to defend this architecture with a straight face.

PR Notifier went from 118.6 MB to 827 KB. _Kilobytes._ Remindear went from 83.1 MB to 2.2 MB. SecretSauce used to ship two Electron builds around 100 MB each; the SwiftUI version is a single 1.5 MB zip. Tempo is 858 KB. Phiewer spent eight years on Electron and came out the other side as a 14 MB Swift app. The Razer mouse polling-rate utility updated from 165.1 MB to 4.3 MB overnight. Overnight! These were never apps. They were browser distributions with a checkbox.

Now before the web defenders start frothing: yes, installer size is not the only measure of anything, and a small binary can still be a slow, ugly little turd. But size was never just disk. It's a proxy for the thing you drag through every launch: a bundled Chromium, a Node runtime, an auto-update ladder, a sandbox policy, and a whole second operating system's worth of CVE feed, all to draw a to-do list. The same benchmark app came in at 556 MB on Windows for Electron versus 27 MB for Tauri (the Tauri number is flattering for reasons the authors admit they can't fully account for, because WebView2 keeps its own tab). On an M4 Mac, two versions of the same React conversation-reader, one Electron and one Tauri, after loading a 239 MB history: 259 MiB versus 140 MiB resident. Jump to top: 71 ms versus 74 ms, basically a tie. So you can keep the 119 MiB or you can keep the warm fuzzy. Some people at CERN tried the same dashboard six times in Chromium (a little over 5 GB with the rest of the system) and six times in Electron (over 7 GB). They also tried Tauri, which won ordinary charts and got mugged by heatmaps, and would've needed custom plugins to talk to control-room hardware, so they stayed on Electron. That's a real data point. Notice it's an argument about specific workloads and integration costs, not a personality.

And look, this isn't an ad for Tauri either. Tauri is a system webview wearing a Rust leather jacket. It has its own Safari-on-Mac and WebKitGTK-on-Linux problems, which is why the tracker refuses to count it as native, and it's right. draw.io tested a 5,000-shape diagram in WKWebView and watched it eat 1,006 MB versus 634 MB in Electron, then stayed on Electron. Chatbox went to Tauri and came back, complaining about blank windows and crashes. yt-dlp GUI tried Tauri and ran home to Electron citing stability. Good! That's how engineering is supposed to sound. What's dead is not Electron the library. It's the reflex.

Because for fifteen years, the Electron defense was an accounting argument. One React app, three operating systems, hire people who already know the stack, ship on Friday. Native meant three codebases or a Qt consultant who bills by the existential crisis. That was the deal. The deal is now garbage.

Here's the part that makes the whole thing delicious. The cost of writing native software has been the one thing LLMs are genuinely good at demolishing: boilerplate across unfamiliar APIs, porting one platform's widget set to another's, fixing the borrow-checker error you'd have spent three hours on in 2019. Nathan Sobo, one of the people who built Electron back when it was called Atom Shell, says the current models usually fix Rust borrow-checker mistakes first try. He watched people who'd normally write a web app start asking what a native one would cost. Suppose Electron is a ten-week job and native is a twelve-week job. Halve both with an LLM and your two-week saving becomes a one-week saving. That's not a cheat code for one side. It's the slow deflation of the only argument Electron ever had.

So the exodus starts making sense. Unity Hub 4 swapped its Electron launcher for Rust and GPUI, cut the Windows download from 248 MB to 58 MB, and says startup is about ten times faster. Ten times. What was the old launcher doing, reciting a novena? Discord opened its Phoenix client, also Rust and GPUI, to Nitro subscribers on December 10, because even the revolution is a subscription tier. OpenCode Desktop 2.6 moved from Electron and SolidJS to Rust and Rune on December 17. (Yes, OpenCode. The thing I am typing this through. Do not think about it too hard or you'll smell burning.) Ray 4, Rigel, Escribo, Longbridge Pro, Poratake, ECHO, a pile of tiny utilities nobody has heard of and a few that actually matter, all dumping Chromium out the back of the truck. The tracker has a timeline. It reads like a body count.

Now ask the fun question. Who is still shipping Electron in late 2026?

Slack. VS Code. Notion. Docker Desktop. Postman. Figma. Signal. Linear. GitHub Desktop. Fine, some of those have genuinely hard problems. VS Code has an extension ecosystem with the mass of a small moon. Figma's renderer is C++ compiled to WebAssembly and is fast in spite of the browser, not because of it. Slack lives inside corporate IT's nightmare. But then you get to the AI companies.

OpenAI's ChatGPT/Codex desktop app: Electron. Anthropic's Claude Desktop: Electron. Cursor, now calling itself Grok Build: Electron. The Codex team said they picked Electron so one codebase could cover Windows and Linux too, which would be a more moving excuse if the entire product weren't a text box wired to the most expensive autocomplete ever assembled. Anthropic's Boris Cherny defended Electron this February because it lets the app share code with the web version; in August he had an agent rewrite the Mac app in Swift and compare screenshots, then couldn't commit to shipping it. Notion will rewrite its phone app in SwiftUI and brag about launch times, then hand you a Mac app that opens a web page. Microsoft's VS Code team is running a Rust and WebAssembly renderer inside Electron while explicitly ruling out a Rust rewrite. So the world's most valuable software companies, sitting on the tools that are allegedly making native rewrites cheap, have collectively decided that _their_ installers can stay fat.

It would be almost touching if it weren't so insulting. The people selling you ten-times productivity can't be bothered to port their own settings window without bringing along a browser and a spare Node process. That tells you exactly how much the we-could-never-afford-to-rewrite-it excuse was ever worth. They can afford it. They just don't have to. Your fan noise isn't on their income statement.

If you're starting a desktop app next year and you reach for Electron, fine, I'm not the police. Maybe your team knows React and your deadline is real. But put one honest line in the About box under the version number: "This app ships its own browser because it was easier for us." And while you're in there, print the entire defense brief, which has not changed since 2019 and still fits in one file:

```text
the web team already knows React
native is three codebases
tauri is just webkit with a rust hat
we need to ship features fast
RAM is cheap
```

There. That's the meeting. You can stop having it now.

The tracker will hit fifty percent within a year. Not because Tauri won or Rust won or because a beautiful obsessive with a spreadsheet shamed the industry into it. Because the one legitimate reason to ship an entire browser with a timer app has been quietly deleted, and the only people still pretending otherwise are the ones who'd make more money if you didn't notice.

Enjoy the fan noise. It's the sound of somebody else's margin.
