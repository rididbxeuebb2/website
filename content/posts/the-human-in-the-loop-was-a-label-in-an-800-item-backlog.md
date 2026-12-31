---
title: 'The Human in the Loop Was a Label in an 800-Item Backlog'
date: 2026-12-31T04:13:00Z
description: 'Oh My Pi''s review bot correctly flagged a security fix for a human. The human escalation path was a colored tag on GitHub. Twenty-six days later, someone pushed "RAD WAS HERE" to main. This is the stupidest Rube Goldberg machine in software.'
---

On December 1st, an AI review bot named roboomp looked at a pull request fixing a hole in its own container. Four minutes later it did exactly what it was built to do: called the patch "a thorough hardening" and slapped it with the label that means "a human needs to make a call here." No alarm. No page. No email. No Slack message. Just a little colored tag on GitHub, because apparently that's what we've decided "escalation" means now.

Nobody looked at the tag. Twenty-six days later, a security researcher named Rad Kawar, in an authorized test, walked through the still-open door, stole the key the bot uses to push, and put "RAD WAS HERE" on `main`. Reverted twelve minutes later, which is great damage control for the README and absolutely hilarious as a description of your security posture.

But wait, it gets dumber. On December 29th, _more than 800 open pull requests_ carried that same "maintainer decision required" label. Eight hundred. That's not a queue. That's a landfill with a Jira column. And the kicker, the part that made me close my laptop and stare at the wall: the original fix was itself written by AI agents. The PR description literally says agents wrote, tested, and reviewed the change and no human read the diff. So the chain was:

```text
agents write fix -> agent bot reviews fix -> bot labels fix "human needed"
-> zero humans see label -> nobody merges fix -> human researcher
actually breaks in using the exact bug -> bot gets patched after the fact
```

That's not a security process. That's a phone tree where every option leads to a voicemail box that's full. You didn't build a human-in-the-loop. You built a human-shaped label and then let it rot in a bucket with 799 other human-shaped labels.

Let me tell you about my last job, because of course I have a story. We had an "on-call escalation policy" that was a Google Doc with a rota maintained by the one guy who kept quitting and coming back. The doc said "P1 alerts page the on-call." What actually happened was a webhook wrote alerts into a channel called `#alerts-triage` and the on-call had muted it because sixty bots were posting dependency updates. One night the database fell over, an alert sat there for nine hours reading `severity: P1 -- please acknowledge`, and the first person to notice was a customer tweeting a screenshot. We "solved" that by adding a reaction emoji to the policy doc. Eyes. That's what passes for incident response in half this industry. A reaction emoji on a process document.

Oh My Pi just did the enterprise-grade version of that with an LLM strapped to the top. They had a design doc. A real one. It says the bot's label is the verdict and "the maintainer acts on it." Which is a very fancy way of writing "we hope someone is looking." There were no notifications leaving GitHub. The maintainers told VentureBeat they simply hadn't seen it. Of course they hadn't. What was it competing with? 800 other instances of the same label, plus a codebase that reviews itself. You could have replaced the whole "handoff" mechanism with a sticky note on the back of a monitor and it would have performed roughly the same, except the sticky note might have fallen onto someone's keyboard.

Here's what actually enrages me, though. This isn't a story about an AI bot failing. The bot was the only competent participant in the entire debacle. It read the patch, understood it added a system user, correctly escalated, and logged its reasoning. The much-vaunted "human layer" -- the whole reason people strap bots to repos instead of letting them push straight to `main` -- was a label and a prayer. That's it. That's the safety mechanism. A string in the GitHub API with no side effect.

And then on December 28th they got hit with the sequel, which is somehow even better. The researcher's code ran before the model even saw the diff, wrote a fake rule into the bot's stored notes, and four minutes later the bot obediently opened a PR adding a CI step because the note told it to. The PR that planted the note was rejected. The note stayed. Rejecting a PR does not unhappen the side effects. Your agent's memory is a persistent attack surface and your "reject" button is decorative.

I want to shout this at every team that's currently bolting an agent onto CI/CD and calling it leverage:

```yaml
# your "governance" right now
labels:
   - 'needs-human'
notifications: none
humans-assigned: none
```

If the escalation path is "write a label and hope a mammal sees it," you have not built a control. You've built a shrine. You've automated the part of your brain that feels anxious and called it a policy.

The fix here isn't mystical. It's the same boring shit we've known since pagers existed. If a bot marks something as needing a human, that event has to page a specific human, assign an owner, and start a clock. If it isn't acknowledged, it escalates. If there are 800 items with that label, the label is meaningless and the whole queue needs severity-based routing and auto-close for the garbage, not another dashboard. And for the love of all that is unholy, when you move a bot to a new repo on December 20th, maybe don't ship it with a known open fix request still sitting in the old label pile. They moved the bot, the flaw went along for the ride, and the label didn't follow because labels are not memory and not alarms.

Also: agents writing the security patch, agents reviewing the patch, and the human step being a label nobody reads, and then everyone acting surprised at the outcome -- this is the whole "AI software factory" in miniature. The circle jerk is airtight. The only thing breaking the loop is a human, and your loop has no way to reach one. You built a beautiful self-reviewing cathedral with a sign on the door saying "Ask a human" and no doorbell.

The researcher's name was Rad, and the commit said "RAD WAS HERE," and honestly -- he should have. That's the one piece of honest documentation in this entire saga. If you want me to trust your AI governance, show me the pager. Not the label. Not the design doc. Not the flowchart. The pager, and the last time it actually woke someone up.

Until then, your "human in the loop" is a decorative sticker on a machine that's talking to itself, and the backlog is where accountability goes to die. Mine's probably at 2038497483 unread. I'm going to go lie down.
