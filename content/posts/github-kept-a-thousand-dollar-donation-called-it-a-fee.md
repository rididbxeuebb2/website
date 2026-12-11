---
title: 'GitHub Kept a $1,000 Donation as a "Fee" and Called It a Bug'
date: 2026-12-11
description: 'OpenFreeMap serves 219 million people a month and got $60 out of a $1,000 gift. GitHub fixed the bug in an afternoon. The first report was two years old.'
---

A thousand dollars went in. Sixty dollars came out.

Not $940, which is what you get if you correctly subtract a 6 percent fee from a $1,000 corporate sponsorship. Sixty. The fee. GitHub paid the developer the processing cost and kept the donation. The receipt says it plain as day: sponsorship amount $60.00, sponsorship fees $1,000.00, total $1,060.00. The sponsor paid in full. The project got a rounding error. GitHub got the gift and filed it under service revenue.

This is not a subtle accounting edge case. It is a two-field swap that turns generosity into platform income. And according to the maintainer who found it, it has been happening since September 2024.

The project is OpenFreeMap. One person, no venture capital, 219 million monthly unique visitors, around two petabytes of map tiles a month. It is the kind of quietly miraculous infrastructure that makes you feel briefly optimistic about the internet, until you remember how the internet is funded. Donations cover the servers. Cloudflare donates the bandwidth. Hetzner apparently only raised the price of the auction boxes by 3 percent, which in 2026 server economics is basically a hug.

Then the maintainer looked at a $1,000 one-time sponsorship and noticed he got $60. He did the thing that apparently nobody at GitHub had done in two years: he checked where the money went.

Personal one-time donations were worse. More than $4,200 donated. Zero arrived. The receipts said sponsorship amount $0.00 and sponsorship fees $200.00, because 0 percent of anything is still 0 percent of anything when your billing system is staffed by a hallucinating intern with root access. In total, around $5,400 in one-time gifts was booked as fees. Monthly sponsorships worked fine, which is exactly why nobody noticed. The rent kept getting paid. The birthday money disappeared into the couch.

I have the financial attention span of a raccoon with a head injury, and even I know that 6 percent of $1,000 is $60. This is not a hard sum. It is the kind of sum you learn before you learn long division. And yet.

## The bug is not the interesting part. The support queue is.

This was not the first warning. In December 2024, another maintainer posted in GitHub's own community forum about one-time payouts stuck in limbo, with "substantial discrepancies (multiple thousands of dollars)" between the activity feed and what actually got paid. He attached screenshots and exported payment data. He called the post a last resort. GitHub's response was that the community could not escalate the issue, but it was definitely in the right place, and support would get to it in the order received. Then the thread was closed.

GitHub now says it could not reproduce the bug at the time. Reproduce it. This is a payment ledger, not a race condition in a kernel driver. There is no hardware to swap, no flaky test, no customer with a weird locale. You open the transactions for the sponsorships named in the report and look at two columns. If a $1,000 gift is recorded as a $1,000 fee, that is not a heisenbug. That is a spreadsheet with a typo and a support organization that did not open the spreadsheet.

Once the story hit Hacker News and got 2,888 points, the timeline compressed to a single afternoon. GitHub staff showed up, apologized, traced it to a "hidden billing bug," fixed it, and promised to pay the affected maintainers what their sponsors intended. Fewer than 20 maintainers, less than $20,000, all time. Maybe that is true. But the evidence is a Hacker News comment and a forum reply. No blog post. No changelog entry. No postmortem. No explanation of the root cause beyond "hidden billing bug," which is the kind of phrase a company uses when it wants you to picture a goblin in the server room instead of a function that assigns the wrong variable.

The bug got fixed because a maintainer did forensic accounting with a CSV export. That is the actual incident. Not the swap. The fact that the only working fraud detection at GitHub is a guy with a spreadsheet and a grudge.

## It balanced. That is why it survived.

Here is the part that makes me want to eat drywall. The numbers all added up.

The sponsor was charged $1,060. The payout was $60. The fee was $1,000. Charge equals payout plus fee. Every row in the export tied to the cent. A system that checks whether the ledger balances will look at this and go back to sleep, because the ledger _did_ balance. The money was just on the wrong side of the equals sign.

The shape of the bug is almost insultingly simple:

```typescript
type Sponsorship = {
   gross: number;
   feeRate: number;
};

function settle(sponsorship: Sponsorship) {
   const fee = Math.round(sponsorship.gross * sponsorship.feeRate);

   return {
      // These two fields are swapped. The receipt still totals correctly.
      sponsorshipAmount: fee,
      sponsorshipFees: sponsorship.gross,
      total: sponsorship.gross + fee,
   };
}
```

A sum check passes. A type check passes. A "does the invoice total match what the customer paid" check passes. The only check that catches this is comparing the recorded gift against the tier the sponsor actually chose, and comparing the fee against the published rate. That is not exotic. That is the first page of the payments test plan. But GitHub is not a payments company. It is a code-hosting company with a donations side quest, a Copilot business, and an AI strategy that needs to justify a valuation measured in small countries. The donations feature gets maintained with roughly the same urgency as the "Download ZIP" button.

Except this side quest holds other people's rent money.

The word "settled" is doing a lot of work here. To GitHub, settled means the processor is done. To a maintainer, settled means the money arrived correctly. Those are not the same sentence. And because GitHub does not let maintainers message sponsors, there is no loop where a human sees a $1,000 gift and asks, "hey, did you mean to send this as a $1,000 fee with a $60 donation attached?" Personal donations with a $0 payout were filtered out of the export entirely, so the missing rows did not even show up in the data you would use to reconcile. You cannot find what the export refuses to show you. It is a haunted house with a payment processor.

## GitHub's public numbers do not exactly inspire confidence either

In July 2026, GitHub's blog celebrated more than $100 million invested in maintainers through GitHub Sponsors. The public Sponsors page, at the same time, said "$40M+ given back to our maintainers." Maybe those are different metrics. Committed versus disbursed. Gross versus net. Invoice promises versus cash that actually hit a bank account. There may be a perfectly boring explanation.

Then again, if you are asking maintainers to trust you with their donation income while simultaneously telling them that a two-year billing bug only affected fewer than 20 people, you should probably explain why your own landing page and your own press release cannot agree on how big your program is. The burden of proof does not get lighter because the sums involved are small. It gets heavier, because small sums are how you find out whether anyone is paying attention.

The company can generate a code review for a 14-file pull request and confidently hallucinate a missing semicolon. It has an AI for everything. It apparently does not have an `if (payout < expected) { pageSomeone(); }` for the feature that literally moves money. That is not a resource problem. That is a priorities problem wearing a lanyard.

## What to do with this information

First: if you receive one-time gifts through GitHub Sponsors, go check your export against the receipts. Not the monthly summary. The actual rows. Assume "settled" means "we stopped thinking about it." I have seen enough payment dashboards to know that green means the transaction finished, not that the number is right.

Second: until GitHub publishes an actual postmortem with a root cause, a timeline, an exact affected count, and a remediation report, treat one-time sponsorships as radioactive. Monthly donations worked. Use those. If you are a sponsor and you want to send a chunk of money, send it somewhere that has a human who reconciles the ledger, or send it monthly and cancel later.

Third, and this is the part that will annoy the platform people: stop pretending GitHub Sponsors is infrastructure. It is a feature inside a company whose core incentive is to make your repository more valuable to GitHub, not to make your donation more valuable to you. Open Collective, Liberapay, a direct Stripe link, a bank account, a hat on the sidewalk — none of them are perfect. But a donation system that can silently eat 98.6 percent of a project's one-time income for two years and only notice after a front-page post is not a funding platform. It is a tip jar with an incident response plan written by the customer.

GitHub will probably pay the money back. It will probably fix the bug. It will probably not write the postmortem, because postmortems are for things the company considers core. The rest of us will keep using the platform because the network is the network and leaving is expensive and the alternatives are a different kind of annoying.

But do not call this a one-off. A one-off is a typo. This is a system where the only alarm that worked was a maintainer with a spreadsheet, and the only thing that made the company move was a front-page post. That is not a bug in a billing function. That is a bug in the relationship.

A thousand dollars went in. Sixty dollars came out. The difference was not a fee. It was a receipt for how much the platform thinks of the people who make it worth using.

I am going to go check my CSV now. If you need me, I will be in a spreadsheet, doing the job the payment system was supposed to do.
