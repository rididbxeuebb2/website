---
title: "1Password's Autofill Menu Is Snitching Your Email to Every Website"
date: 2026-12-18
description: "A closed shadow root was supposed to hide the menu. A web page just measures how tall it is, plays twenty questions, and walks off with your name, card digits, and email. 1Password's fix for the email part is a toggle that ships on by default."
---

Every website you visit while your vault is unlocked can play twenty questions with 1Password's autofill menu. It doesn't need you to click the dropdown. It doesn't need to see inside it. It just needs to know how tall the bastard is.

That's the little turd Terra Security pulled out of the punch bowl on December 17. 1Password's inline autofill menu lives inside a closed shadow root, which is supposed to mean the page's JavaScript cannot peek at the entries. Fine. Correct, even. But a closed shadow root is an isolation mechanism, not a force field. It does not stop the page from measuring where the menu ends on screen.

So the page focuses an input it owns, types guesses into it, and asks the browser which element sits at points below the field. 1Password filters the menu as you type. No matching entries means the menu shrinks or vanishes. A matching entry means the menu stays. One bit of information per guess, repeated one character at a time.

```js
// artist's rendition, not exploit code
input.value = guess;
const menuStillOpen = elementBelow(input) !== pageElement;
// menu still there? something you saved matches `guess`
// add another character and go again
```

Congratulations. You have an oracle, and it's wearing a little dropdown hat. Terra says it recovered the first and last four digits of three saved cards in about fifteen seconds, then a full email address in less than thirty more. Names came out the same way. The whole thing ran with the input and menu completely hidden, using a DOM-based extension clickjacking trick from Marek Tóth. No click. No autofill. No confirmation prompt. No interaction at all.

Terra reported it in October against extension 8.12.41.1. 1Password confirmed that a page could infer saved information through the inline suggestions without filling anything. The public demo only runs in Chromium, which is cold comfort given that Chromium is most of the desktop internet and the engine inside every Electron app your employer insists is a productivity suite. The report's core finding is about the autofill menu, not one browser's weird mood.

Now, the part that makes me want to bite through a laptop hinge. Back in August 2025, 1Password published a clickjacking advisory saying: "no webpage can directly access your information without interaction with the browser extension's autofill element." Terra's page did it with no interaction whatsoever.

Technically, sure, the page doesn't _directly_ read the menu. It asks the menu's own filtering logic yes-or-no questions and watches it flinch. That's like saying nobody can read your diary if they're only allowed to ask it whether the word "password" appears on a page, nine thousand times. It is not a security boundary. It's a Socratic method with a stalker's patience.

The fixes are a masterpiece of watching a company argue itself into doing the bare minimum.

On December 1, version 8.12.48.25 stopped card numbers from being in the menu's search. Card suggestions now match on the item's title. Good. That kills the card leak.

For names and email addresses, 1Password told Terra that field matching helps people find the right entry, so "we've decided to retain field matching and accept the residual exposure for those fields."

"Accept the residual exposure." Read that again. That is not an engineering decision. That is an insurance adjuster's euphemism for a smell in the walls. They were talking about your email address and the name attached to your identity, and the sentence they chose was _residual exposure_. If your bank said "we've decided to retain the wire transfer and accept the residual exposure to your life savings," you would set the branch on fire and dance around it.

On December 8, 1Password changed its mind about names and said it would add a setting for email and username suggestions. On December 15, version 8.12.50.20 shipped. Names no longer leak. Email addresses still do, because the setting — "Show emails and usernames in autofill suggestions" — is on by default.

So the official fix for the email half of the leak is a toggle that ships enabled, tucked under Settings → Autofill & save → Suggestions. Updating the extension changes nothing until you go find that switch and turn it off yourself. They fixed the card numbers, fixed the names, and gave your email address a settings-page alibi.

Yes, email isn't a password. Spare me. Email is the name tag on every account you own. It's the first half of every phishing script, the lookup key for every leaked database, and the thing that turns "random spam" into "hello, we noticed your Netflix payment failed." A random page knowing your email is how targeted scams get their foot in the door. Any third-party script on a site you actually trust can run this while you read an article. The password manager is the one thing you installed because you didn't trust the page. Its autofill menu is the trust fall. It's supposed to know your secret, not tell the page you have one.

Some of this is the browser's fault, and I'll give 1Password that crumb. Browser extensions that draw UI into a page have no proper overlay API; they're playing in the same layout circus as the site, and a former browser developer in the Hacker News thread said they regretted never exposing a real overlay API for extensions. Fine. The platform is janky. But "the browser didn't give us a safe canvas" does not mean the correct product response is "ship an email oracle and call the leftover leak acceptable." Don't let a page drive the menu through synthetic input and graduated suggestions. Don't change the menu's height in a way a script can measure. Or at minimum, dump the field from the search index and don't make millions of people hunt for a toggle after the fact.

And yes, this is the same week 1Password published a thirty-minute technical postmortem of its November security incident — a fake recruiter, a malicious coding challenge, a stolen GitHub token, and production code dumping customer records through the company's own CDN. That one was a breach. This one is a product decision. One is a terrible month. The other is a terrible default. They're both sitting in the same company's lap.

I used to be the guy in the group chat saying "just install the extension, it only fills on the exact domain, it's how you beat phishing." That advice is still mostly right, which is why this pisses me off. I set up a family plan for my parents; every time I tell them to update their browser extension, I now also have to walk two retired people through a settings menu that didn't exist last week. I am not billing 1Password for that.

Update the extension. Go into Settings → Autofill & save → Suggestions and turn off "Show emails and usernames in autofill suggestions." Lock your vault when you're not using it, if you have the patience. And next time 1Password feels like accepting a little residual exposure, it can accept some inconvenience instead. Turn the default off yourselves, you magnificent cloud-shaped bastards. Your users already paid for the vault. Stop leaving the peephole unplugged.
