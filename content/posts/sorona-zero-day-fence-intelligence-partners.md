---
title: "Sorona Sold Your Zero-Day to an 'Intelligence Partner' and All I Got Was This Lousy Shutdown Notice"
date: 2027-01-01T09:17:00Z
description: "A bug bounty platform listed 475 open source projects without asking anyone, claimed perpetual rights to every report, and wrote 'intelligence partners' in the terms with a straight face. Then it paused. That's not an apology."
---

On December 8th, the OpenJS Foundation had to publish a blog post explaining that a website called sorona.xyz was not authorized to accept vulnerabilities for Node.js or Electron. On December 9th, Gitea published the same warning. The Eclipse Foundation did it for Jetty, Mosquitto, and ThreadX. The libexpat maintainer wrote his own. On December 15th, Kubernetes and etcd issued a joint statement with the exhausted grammar of people who had just found their names on a bounty site they'd never heard of. MediaWiki filed a ticket.

The pattern was identical every time: Sorona had built a bug bounty platform covering roughly 475 open source projects by opening a spreadsheet, typing down every project that sounded important, and hitting save. Nobody asked. Nobody agreed. The "partnerships" existed exclusively inside Sorona's database and whatever hallucinated business plan got it funded. That is not a platform. That is a guy with a domain name and a list.

Then you read the terms and the domain name stops being the worst part.

## Read Clause 3 Until Your Eyes Water

Here's what submitting a "Live Submission" to Sorona actually means. You grant Sorona and its partners:

> a worldwide, irrevocable, perpetual, non-exclusive, transferable, sublicensable, royalty-free license to use, reproduce, modify, create derivative works of, display, disclose, distribute, sublicense, and sell the Submission and any derivatives, for any purpose and without attribution or further compensation beyond any bounty actually paid. Submissions are not confidential to you, and we may share and sell them to third parties, including affected vendors, customers, and intelligence partners.

That is eleven adjectives in a trench coat, and every one of them is there to make sure the researcher owns nothing and Sorona owns everything. You also agree "not to publicly disclose a Submission except as we permit." So the person who found the bug gives up the report, the exploit, the proof of concept, the timing, and the right to tell anyone what happened. In exchange they might get paid. Might. If Sorona validates it. If their identity verification clears. If the bounty isn't canceled for a material breach, which is doing a lot of work in a sentence written by the side with the lawyers.

In plain English, the deal is:

```text
You found a bug in a project that never asked for this.
You hand us the bug and every file attached to it.
We own it forever.
We can sell it to anyone.
You cannot talk about it.
If we say no, we still own it.
If we pause the website, we still own it.
```

This is what people mean when they say the security industry has turned disclosure into a content licensing deal. Except normal content licensing doesn't put a live unpatched exploit on a balance sheet under "intelligence partners."

## "Intelligence Partner" Is a Hell of a Euphemism

What does "intelligence partner" mean? According to Sorona's own FAQ, it means vendors, customers, and people who buy vulnerability data. In other words: whoever has the wire transfer ready. The Kubernetes statement said the quiet part: by Sorona's own terms, a report may be packaged up and sold to anyone, bad actors included, before the maintainers ever see it. The contact list isn't "security teams of the affected projects." It's "everyone on the commercial distribution list."

The whole point of coordinated disclosure is that the person who found the bug, the maintainer, and the people exposed to the vulnerability roughly agree when the information goes public. It's a social contract powered by good faith and unpaid anxiety. Sorona didn't improve that process. It shoved a toll booth in the middle and gave the toll booth ownership of everything that passes through. Then it called itself a fix for AI slop.

Speaking of which: their mission statement said they wanted to "reduce the workload created by invalid AI-generated bugs." They ended up with 1,100 accounts and more than 4,500 reports in three months. That is not a filtering layer. That is a second pile of slop with a billing agreement. A triage queue isn't a product just because it has a logo. If 4,500 reports go into a magic blender and the output is still a pile of 4,500 reports that a human has to read, you have not solved the workload problem. You've built a grain silo for unpaid homework and started selling the flour.

## Rejected Still Means They Own It

Here's the bit that should get people banned from saying "bounty" near a microphone. Security researchers on Reddit alleged that they submitted around ten findings they believed were valid, repeatedly got asked for more videos, scripts, and evidence, and then had the submissions closed as duplicates or informational after a week or two. Sorona advertised a $5 upfront bonus for a video proof of concept. It offered Claude Max subscriptions instead of a $100 payout. It started rewards at $1,500 for critical findings, then quietly removed a 25% supplement from its homepage around December 9th while its advertised project count dropped from about 475 to 269. It had a historical submission form that asked researchers to sell old vulnerabilities outright — including working exploits and proof of acceptance from the security team — and then made them sign over all right, title, and interest so Sorona could "exploit it without restriction."

And if Sorona decides your submission is worthless? From the terms: "Closing a ticket does not revoke rights already granted to Sorona under these terms." Read that again. The license survives the rejection. The company can look at your report, decide it's a duplicate, pay you nothing, and still keep the right to sell it. That is not a bounty. That is a pawn shop where the clerk takes your guitar, tells you it's worth nothing, and then keeps the guitar because you signed a piece of paper that said "all sales final" in a font you couldn't read.

I have 3,401,221,582 unread emails and every single one of them would be a more honest vulnerability disclosure channel than that clause.

## It Paused. So What.

On December 11th, Sorona posted a community update: the project grew faster than expected, people were frustrated, so they were pausing new submissions and registrations. Researchers could retrieve their inboxes for 14 days. They could "reach out" if they wanted to withdraw submissions, and Sorona would "hold off on triaging and submitting to maintainers." Notice what is not in that sentence: deleting the grant. Releasing the license. Promise not to sell. The pause is just a hand brake on the funnel. Everything already poured in stays in the tank.

Also notice the framing: "Many researchers were paid out," "We continue to believe there is a tremendous opportunity," "reach out to community@sorona.xyz." A company that listed 475 projects without permission and wrote "intelligence partners" into a contract doesn't get to pivot into a listening tour. You don't get to run a vulnerability data brokerage for three months and then send a community update like you accidentally double-parked. Delaware, the state where the terms say disputes get settled, is where companies go to be born and accountability goes to die.

The foundations' response was the correct one and also the depressing one. Put the security policy in a file. Name one official channel. Say no third party is authorized to run a bounty for you. Tell anyone who already submitted to the middleman to send it to the project directly so it can actually get fixed. That's all you can do when someone sets up a competing mailbox next to yours and calls it a partnership.

The takeaway is not that open source security needs another marketplace. It needs fewer people showing up to the marketplace with a stack of other people's vulnerabilities and a EULA. If your platform requires consent from 475 projects and you didn't bother to collect it from one of them, you are not the layer that fixes open source. You're the reason everyone's going to have to spend the next year writing "we do not have a bug bounty — especially not with these clowns" in their SECURITY.md.

Pausing the store after the shelves are already empty is not a fix. It's the part where the guy with the clipboard asks if you'd like to leave a review.
