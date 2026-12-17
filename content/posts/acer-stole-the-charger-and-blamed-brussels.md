+++
title = "Acer Stole the Charger and Blamed Brussels"
date = 2026-12-17T00:00:00Z
description = "The EU mandated a USB-C hole, the laptop industry turned it into a hostage negotiation, and your cable is still lying to your face. The port is next."
+++

It is 1:47 in the morning and my laptop is at 3 percent.

I am standing in front of a drawer that contains 6,517 USB-C cables. This is not an exaggeration. It is a cry for help. 6,516 of them are the wrong cable. The one that works is the short white one that came with a monitor I no longer own, and it does 480 Mbps, so moving a video file over it feels like mailing the file to myself one page at a time.

This is the future the European Union promised me. One cable. One charger. One glorious rectangle to rule them all. Instead I have a drawer full of identical-looking little bastards, each one containing a tiny chip that may or may not be telling the truth, and a laptop that refuses to charge unless the moon is in the correct phase.

And this week the entire comedy finally found its perfect villain: a laptop that ships with no charger at all, and a manufacturer pointing at Brussels like a kid who shit on the carpet and is now blaming the dog.

## Acer's little hostage note

The Acer Swift Go 14 AI arrived at NotebookCheck without a power supply. Not because the box was damaged, not because a customs guy stole it, but because Acer decided that was the configuration. When asked about it, Acer Deutschland essentially said: the EU's common charger rules have applied to laptops since 28 April 2026, so we've decided to standardize on shipping these notebooks without a power adapter. If you need one, buy it separately. A compatible 65 W USB-C charger is available.

That is not compliance. That is a mugging with a press release.

Here is what the law actually says, because apparently nobody at a multi-billion-dollar hardware company can read a Commission guidance document without their eyes glazing over: if you sell a covered device with a charger, you must also offer consumers the option to buy it without one. That's it. The unbundling requirement is about giving people a choice. It does not say "thou shalt remove the brick from the box and charge €79 for the privilege." It does not say "thou shalt blame Brussels in the support article." Acer is allowed to include a charger. Acer has always been allowed to include a charger. Acer just found a regulation-shaped excuse to sell you less shit for the same money, and then a slightly less embarrassing statement later admitting that yes, fine, the EU merely "allows" customers to buy it without a power supply.

You know what else the EU allows? Not being a fucking goblin about it.

But Acer is a symptom. The real disease is that we spent a decade passing laws about the shape of the hole and then acted surprised when the industry treated the hole as the whole problem.

## They standardized the receptacle, not the promise

The laptop deadline hit on 28 April 2026. Every laptop placed on the EU market after that date, if it can be recharged by wire, needs a USB-C receptacle, and if it pulls more than 15 W it needs USB Power Delivery. Up to 240 W. That is the actual rule. Not "100 W and under, and gaming laptops can keep their barrel plugs," which is what half the tech press wrote because nuance is expensive and headlines are cheap. The Commission's own guidance is pretty clear: there is no exemption for high-power laptops. If your 330 W gaming brick of a machine has a wired charging port, it needs USB-C too, at least up to the harmonised limit.

So the industry did what industries do. It complied with the letter of the law and immediately started using it as a crowbar.

Now you get laptops with exactly one USB-C port that is also the charging port, so if you want to charge the thing and use a monitor at the same time you need a dock that costs more than the laptop's extended warranty. You get machines where the USB-C port is the only high-speed port, and every other hole on the chassis has been replaced with a dongle sold separately. You get chargers that negotiate, then renegotiate, then sulk. You get Acer deciding the brick is now a premium accessory.

And through all of it, the cable is still a fucking mystery box.

## Your cable is a tiny computer that lies

USB-C is not a cable standard. It is a connector shape with a spec attached, and the spec is less a promise than a menu with 20,846 items and no prices.

A USB-C cable can be wired for USB 2.0 at 480 Mbps. It can be wired for USB 3.2, USB4, or Thunderbolt 5 at 80 to 120 Gbps. It can carry 60 W. It can carry 240 W. It can carry video. It can refuse to carry video. It can charge a laptop at full speed and then fail to put a single pixel on a monitor. It can look exactly like the cable that came with your €2,000 dock, because the plug is the same oval and the difference is hidden in copper you will never see and a chip you will never read.

That chip is called an e-marker. It sits in the connector shell and tells the charger and the device what the cable claims it can do. Above 3 A, or above 60 W, it is supposed to exist. It stores the cable's speed, current, voltage, vendor ID, certification ID, and a few other numbers. Your laptop reads it every time you plug in and decides how hard to push.

The problem is that the chip is not a test. It is a nametag. A factory programs it with whatever the factory wants it to say.

Earlier this year, an XDA writer bought an $8 cable labeled "USB4, 40 Gbps, 240 W, e-marker chip." The chip inside claimed USB4 Gen 3 at 40 Gbps and 240 W. The actual measured speed with the drive he had was 10 Gbps, which was the drive's ceiling, so the cable got to keep its little lie. The packaging said "Thunderbolt 4.0," which is not even a name Intel uses. The plugs had no Thunderbolt mark. The vendor ID was blank. The certification ID was blank. The product ID was blank. It was, in the author's words, a decent $10 cable wearing a Thunderbolt costume.

I have met this cable. I have owned this cable. I have defended this cable in arguments with people who know more about electronics than I do, because I am a stubborn idiot and the box had a lightning bolt on it.

The e-marker is a safety mechanism and a feature flag and a marketing department all stuffed into one chip the size of a grain of rice. It is also trivially copyable. One teardown found two cables from the same brand whose e-marker dumps differed by three bits. Three bits. That was the entire difference between "USB 2.0 charging cable" and "USB4 40 Gbps." The rest of the 128-bit record was identical, including a vendor ID of zero and a length class that didn't match either cable.

This is not a niche problem for nerds with USB meters. This is the default experience of buying a cable in 2026. You are not buying a specification. You are buying a vibe with a plug on each end.

On a Mac you can at least ask the little liar what it thinks it is:

```bash
ioreg -r -w0 -c IOPortTransportComponentCCUSBPDSOPp
```

It will answer. It will not tell you whether it's lying. That would require a protocol analyzer, a known-good device on the far end, and more patience than most people have for a fucking cable.

## The EU knows, and the fix is in 2028

Here is the part that makes me want to bite a doorknob. The EU is not ignorant of this. It passed a regulation in 2025, Regulation (EU) 2025/2052, that will require USB-C cables to be marked "60W" or "240W" on the plug overmolds, require chargers to be marked with their per-port power, and introduce an EU common charger logo. Good idea. Sensible. Long overdue.

It applies from 14 December 2028.

The laptops became compliant in April 2026. The cables get honest labels two years and eight months later. In the meantime, enjoy your rectangle and your vibes. The law fixed the device end and left the part that actually touches your hand as a deregulated flea market.

And in eleven days, on 28 December 2026, the Commission is due to report on whether to extend unbundling to cables as well. Which means the next logical step in this beautiful timeline is a laptop with no charger, no cable in the box, a QR code that links to a 40-page PDF about charging, and a sticker that says the power delivered by the charger must be between 65 and 100 Watts while the only cable you own does 480 Mbps and gets hot enough to make tea.

Can't wait. Truly. Let's unbundle the air next.

## The portless loophole is a load-bearing wall

But the real punchline is not the cable. It's the port.

The common charger rules only apply to devices that can be recharged by wire. If a device cannot be recharged by wire, it does not need a USB-C receptacle. The Commission has confirmed this. A completely portless phone is legal in the EU. No port, no USB-C requirement.

You know who has been waiting to hear that for a decade? Every phone manufacturer that ever looked at a charging port and saw a hole where a licensing fee could be. Apple considered a portless iPhone and reportedly got spooked by the EU. Then the EU clarified that the EU wouldn't actually stop them. Since then the rumor mill has kept grinding, and the endgame is obvious: remove the port, ship a magnetic puck, call it courage, and sell you a €49 wireless charger that only works if you align it with the precision of a lunar lander.

The EU will have mandated the charger and the industry will have responded by deleting the charger's home.

That's not a loophole. That's a load-bearing wall. The whole law is a sign that says "no proprietary ports" with a door next to it labeled "no port at all." And behind that door is a guy with a wireless charging pad and a subscription plan.

## I wanted to be wrong about this

I like the idea of the common charger. I like that I can borrow a charger from a friend. I like that the drawer is at least theoretically capable of being rational. I like that the EU looked at the Lightning port and said "no, absolutely not, we are not doing this for another decade." That was a good thing. It was a rare moment of regulators noticing a stupid thing and hitting it with a hammer.

But they hit the shape and missed the behavior. They standardized the receptacle and left the cable as a trust fall. They gave manufacturers an excuse to remove the brick and call it environmentalism. They created a world where the most universal connector in history is also the most confusing one, and then scheduled the honest labeling for the same year as the next console generation.

The comment under the TechPowerUp story said it best, and I hate that I agree with it: "usb-c is just such a fail standard." The connector is fine. The spec is a menu. The cable is a lottery ticket. The charger is a separate SKU. The laptop is a hostage. The only universal thing about USB-C is the shape of the hole and the confidence of the guy on Amazon selling you a 240 W cable that does 480 Mbps.

So no, I don't blame the EU for Acer being cheap. Acer chose to be cheap. But I do blame a decade of regulators and manufacturers for pretending that a shared rectangle was the same thing as a shared standard, and for letting the cable, the one part everybody actually touches, remain a tiny programmable liar with a logo on it.

Anyway. I need to go find the one cable that does 100 W and 10 Gbps and doesn't cost more than my rent. It's in the drawer. It's always in the drawer. Somewhere between the Mini-DP adapter I haven't used since 2014 and the proprietary charger for a laptop I returned in 2019.

If you need me, bring a flashlight and a lawyer. And if Acer asks, tell them the EU said I could keep my charger. They'll know what it means.
