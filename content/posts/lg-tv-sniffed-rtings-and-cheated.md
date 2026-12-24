---
title: 'LG Taught Its TV to Recognize the Test Pattern, and I Am Never Trusting a Benchmark Again'
date: 2026-12-24
description: 'RTINGS found its own name in LG firmware next to a histogram detector tuned to a single white square on black. LG says the code was not there to game the test. The histogram would like a word.'
---

Your TV can tell when it's being reviewed.

Not in the "your smart TV is selling your viewing history" way. That's old news. This is newer, dumber, and so much more insulting: an LG G6 OLED running firmware that RTINGS examined appears to have included a detector for the exact brightness histogram of RTINGS' judder test pattern. White square. Black background. If the picture matched, the TV adjusted its frame cadence and made the test look smooth. When RTINGS changed the black background to a very dark gray, the fix disappeared. Real 25 fps content like _Adolescence_ still juddered.

The TV didn't fix the problem. It recognized the exam.

## The Test Was a White Square, and the TV Studied It

For anyone who has not had the pleasure of caring about judder: 25 fps footage — British shows, European films, lots of stuff that isn't Master Chief shooting aliens at 60 — doesn't divide evenly into a 60 Hz panel. The TV has to repeat frames in a pattern to fake even timing. Do that badly and camera pans look like a shopping cart with a bent wheel.

RTINGS' test is deliberately simple: a white square moving across a black background, photographed with a one-second exposure. If frame timing is even, the squares in the photo look the same brightness. If it isn't, some squares glow brighter because they stayed on screen longer. It's clever. It's also just a white square on black. You could draw it in MSPaint with a hangover.

And somehow that was enough for LG's firmware to know it was being graded.

RTINGS decompiled the firmware and found strings like this:

```c
RTINGS pattern(%u) 25to60(%u) 5554(%u)
```

and function names like:

```c
rtings_judder_25to60_mtc_en_fix(long param_1)
```

The string showed up in Samsung firmware too. Samsung's fix apparently held up on actual 25 fps footage. LG's did not. LG's code was looking for a histogram — a fingerprint of brightness values — that matched RTINGS' specific test image. Change the test image a little and the magic trick stopped working. That is not engineering. That is a histogram-gobbling little snitch that only behaves when it smells the rubric.

There's a second finding, which is almost funnier because of how small and sad it is: LG's white-balance adjustment improved accuracy when the test window covered 8% to 12% of the screen. The industry standard is 10%. Change it to 7% or 13% and the numbers get worse. Not catastrophically worse. Just worse enough to matter to a score. A real calibration should work across window sizes. This one was doing extra credit for the exact rectangle on the test paper.

I am not against tuning a product for reliability. Products need targets. But there is a difference between "we optimized the TV to hit a quality target" and "the TV can identify the specific test pattern and turn on its good behavior only when it sees it." One is engineering. The other is a little guy in a trench coat standing inside your HDMI port.

## Samsung Fixed the Problem. LG Fixed the Test.

Let me be fair for exactly one paragraph, because I can already hear an LG owner typing.

After RTINGS posted its video, LG pointed to firmware 43.22.38, released December 1. RTINGS tested it and confirmed it fixes judder with real-world content. The RTINGS name is gone from the judder function in that build. So LG did eventually fix the underlying problem. Good. That is the correct ending. I am not going to pretend the fix is fake.

Here is the part that makes me chew drywall: RTINGS says it had been on LG about poor judder since May. Firmware updates up to 43.21.62 had not fixed it for real content. Then December 1 rolls around, the real fix lands, and December 14 rolls around, RTINGS publishes the "we found our name in the firmware" video. LG's fix arrived before the video. Cool. That doesn't retroactively make the old histogram detector a hallucination. It means someone at LG eventually noticed the actual problem and also knew there was a PR problem eating its way up the building.

And the December firmware still leaves RTINGS references in the SDR brightness and white balance code, according to RTINGS. So the cleaning was partial. The judder function changed its name and started doing the work for real. The white-balance function still has the reviewer's name on its fake ID.

LG's statement says the RTINGS-related code names "were also used while incorporating improvements identified during the evaluation process into our technical development" and that they "do not indicate features designed to operate solely in specific test environments." It also says the goal "is not to raise specific evaluation scores." Read that like a human being instead of a press-release parser. It is nine pounds of adjectives wrapped around a non-denial. Code told the TV to look for a histogram. The histogram only matched the test pattern. The improvement disappeared when the test pattern changed. At some point, "not designed solely for tests" needs to explain why the test was the only thing it worked on.

And then, on a December 17 livestream, RTINGS said the whole thing could have been a "bug." Maybe! Sure. A bug. I have seen a lot of bugs. I have written bugs that brought down production on a Tuesday. None of my bugs ever carefully detected the brightness distribution of a benchmarking image and then adjusted frame cadence to pass one specific test. That's not a bug. That's a feature that hired a lawyer.

## This Is What Every Benchmark Becomes

Here is the part that should bother you even if you have never purchased a television and never plan to.

Every benchmark starts as a measurement. Then it becomes a target. Then someone optimizes for the target. Then the target is no longer a measurement of anything except who can spot the target fastest. We watched this happen with search rankings, with app-store ratings, with GPUs that detect benchmark binaries, with AI models that train on eval sets, and now with a television that recognizes a dark little rectangle in Ontario. Eventually, every review is an adversarial collaboration between the reviewer and a firmware team that has a budget and no shame.

RTINGS now says it has changed its test patterns, using an altered pattern for LG's judder and a "super secret" pattern for Hisense's EOTF tracking. Good for them. That's the right move, and it's also the beginning of a stupid arms race. RTINGS invents a pattern. Manufacturers collect patterns. RTINGS changes the pattern. Manufacturers build a classifier. In five years, your TV will ask to see your press badge before it turns on motion smoothing.

The only reason we know any of this is that a review site got suspicious, decompiled firmware, ran it through Ghidra and an LLM to make the decompiler output readable, and then tested the actual behaviors on actual TVs. That's the current cost of finding out whether a product works. Not reading the box. Not reading the review. Performing a reverse-engineering investigation with a research team and a language model, then verifying the findings with a camera and a moving white square.

I don't own an LG G6. I own a mid-range TV that I bought because it was on sale and I have the impulse control of a raccoon in a trash-can outlet mall. But I have spent evenings with a calibration disc and a blue plastic filter, squinting at pluge bars and pretending my eyes could resolve a two-point black-level difference. I believed in measurements. I still believe in measurements. What I do not believe in is a manufacturer that treats a measurement like a password to be cracked.

So here we are. Regulators are busy with age verification and app stores. Security researchers are busy with the fact that every "smart" device is a network appliance with a power cord. In the middle of all of it, a television company with a $2,000 OLED has been caught teaching its set to spot the reviewer. It doesn't matter whether the code was written by a human, an AI, or a raccoon on a keyboard. It matters that the entire point was to look good in the test without being good in the room.

LG, next time you want to pass a test, pass it because the product works. Not because the product knows it's being tested.

I'm going to go stare at a white square on a black background now. If my TV flinches, I'm taking it outside.
