+++
title = "AI Didn't Take Your Job. It Took the 3AM Rabbit Hole."
date = 2026-12-21T03:14:00Z
description = 'The model can have the CRUD, the boilerplate, and the YAML. It cannot have the part where a shell script finally works at 3am and you feel like a god.'
+++

At 3:14 in the morning in 2019, I wrote a 218-line bash script to rename four thousand photos. Nobody asked for it. Nobody needed it. The photos were already fine. I had a naming scheme in my head — `YYYY-MM-DD_location_seq`, lowercase, no spaces, because I am not an animal — and I wanted the folder to obey it.

It took six hours. I broke it twice. I `mv`'d the wrong glob at one point and spent forty minutes sweating through a backup restore while my partner slept in the other room. When it finally finished, I ran `ls` and watched the names scroll past and I felt like a god. Not a useful god. A small, pointless, extremely satisfied god.

Last month I asked a model to do the same thing. It wrote the script in four seconds, correctly, with a dry-run flag and a comment explaining the edge case I'd have hit on line 61. I closed the laptop and stared at the wall for twenty minutes. Not because the code was bad. Because there was nothing left to do. The problem was solved and I was still hungry.

That's the thing nobody puts in the launch blog. AI didn't take the work. Most of the work was never the point. It took the _play_, and the play was the only reason any of this was ever good.

## The receipts, since I know you'll ask

This isn't a vibe. It's measurable, and the measurements are grim in a very specific way.

Stack Overflow is now getting fewer than a thousand questions a month. A thousand. For scale, that's less than a moderately busy Discord server for people who argue about keyboards. The archive is still there, still load-bearing for half the internet's training data, and the part where humans asked each other things is essentially gone. We didn't replace the forum. We deleted the behavior.

A November 2026 paper from Mali, Leinonen, and Edwards looked at how development feels with and without AI and found something they had to invent a euphemism for. They call it the **"different craft results."** Translation: engineers report less talking to peers about technical problems, less decomposition, less searching documentation, less using a debugger, more task switching, less deep focus, and less sense of control over the code and the design. The core typing — writing, refactoring, fixing — barely moved. Only the craft did. Only the good part.

And it gets worse the longer you've been doing this. The effect is amplified by experience. People who learned to program before the machines showed up feel the loss more sharply. Which makes a horrible kind of sense: if you never had a 3am rabbit hole, you can't miss it. You just think this is what programming is. A prompt, a diff, a shrug.

Meanwhile Atlassian's 2026 survey found 87% of developers say AI helps them ship faster, and 72% report the same or more friction than before. The share of people claiming ten-plus hours saved per week fell from 68% to 26% in a single year. And the Stack Overflow survey has 63% of developers saying AI is eroding their coding skills, with six in ten saying they actively try to avoid it.

Six in ten. Actively avoiding. In an industry where not using the tool is starting to read as insubordination. That's not a preference. That's a bunch of people quietly trying to keep hold of something the org chart already sold.

## What actually got stolen

I want to be precise here, because "AI bad" is a boring take and I'm not giving you one.

The model is genuinely good at code production. It is faster than me at the part of the job that appears in a Jira ticket. It writes better CRUD than I do at 4pm on a Thursday. It has read more documentation than I will in three lifetimes, and it does not get bored, and it does not need to pee, and it will happily generate the 184th variant of a date parser without sighing.

Great. Wonderful. Ship it. I mean that. I have an agent running in another window right now and it's doing something tedious that I refuse to do by hand, and I feel nothing about it except a mild gratitude normally reserved for dishwashers.

But the fun was never in the production. The fun was in the _resistance_. The fun was not knowing why the thing was broken and having to build a theory of the thing in your head, badly, at midnight, with 129 tabs open, half of them man pages you don't understand. The fun was being bad at something and getting slightly less bad at it, in private, with no audience and no metric.

That's gone, or at least it's on the endangered list, because the moment a problem appears, the reflex is to ask. And the answer arrives before the question has had time to become interesting.

Worst of all: the answer is usually right, which is the most insulting part. You don't even get the dignity of a wrong answer to argue with.

I was at a meetup in October and some guy — a nice guy, genuinely, which makes it worse — asked why I'd bother writing a little parser by hand when the model could do it in one shot. And I said "because I want to," and he laughed like I'd said I wanted to churn butter. I have been nursing that laugh for 75 days. It's not the laugh itself. It's that he wasn't being cruel. He was being _reasonable_. The fun has become unreasonable. That's the crime.

## So here is the program

I'm not going to tell you to quit your job or throw your GPU in a lake. I use the tools. I'm a hypocrite with a subscription and a context window. But I've been running an experiment on myself for about a year now, and I have rules, and the rules work, and I'm going to give them to you in the sacred format of a twelve-step program because I am nothing if not a deeply unserious person.

**1. Admit that you were never paid to have fun, and that's exactly why it was fun.**
Work is what you do because someone else wants it. Play is what you do because the problem is interesting and nobody is watching. The industry spent twenty years accidentally paying people to play, and now it's noticed, and it's correcting the error. Your job is to keep a corner of your life where nobody is paying you and nobody is watching.

**2. Keep one project the model is not allowed to touch.**
Not "I'll try to avoid it." A hard rule. A project with no agent, no autocomplete, no chat window, no README, no CI, no landing page. Name it something stupid. Put it in a folder called `lab/` and never show it to anyone. This is not a productivity hack. It is a garden. Gardens are inefficient. That's the whole point of a garden.

**3. Turn off inline suggestions. All of them.**
The tab key is not a personality. If you can't type the next line yourself, you didn't want to write the line, you wanted to have written it. Those are different feelings and only one of them is fun.

**4. Answer one question a week the slow way.**
No search engine, no chat. Docs, source code, a `man` page, a breakpoint, and your own dumb brain. Budget 75 minutes to feel stupid. Feeling stupid is the sensation of learning, and you have been carefully engineering it out of your life. Let it back in. It's like fiber. Unpleasant, then indispensable.

**5. Read code you don't need to read.**
Pick a dependency. Any dependency. Open it. Follow a function until you're lost, then follow it further. Not to fix anything, not to review anything, just to see how somebody else thinks. Code is literature and most of it is bad literature and that's fine, the bad parts teach you more than the good ones.

**6. Break something on purpose.**
Snapshot a VM and `rm -rf` the wrong directory. Delete the database. Unplug the drive while it's writing. Do it somewhere safe, and then fix it, and feel your pulse do the thing. The model will never feel its pulse do the thing. That's not a knock on the model. It's a feature of having a body.

**7. Talk to a human about a technical problem.**
A mailing list. An IRC channel that smells like 2009. A local meetup with bad pizza. Get told you're wrong by a stranger with a 2009 account and 40k reputation who is going to be condescending about it. This is the social part of the craft, and the paper says it's evaporating, and I think it's the single biggest loss on the list. You cannot get "some guy named `dspillett` explains why your mental model is wrong" from a chat window. You can get the answer. You cannot get the _argument_. The argument was the fun.

**8. Learn a useless language.**
Forth. APL. Malbolge, if you hate yourself. A Lisp dialect with 300 users. Something pre-1.0 that will break your build next Tuesday. Uselessness is armor against the product manager who lives in your head and asks "what's the business value" every time you get curious. There is no business value. That's the point. That's the entire point.

**9. Write something deliberately inefficient.**
A brute-force solution to a problem that had a clever one. A 184-line regex that could have been a loop. An O(n²) sort you wrote for the pleasure of watching the bar chart get worse. Artisanal garbage. Frame it. It's yours.

**10. Touch hardware.**
Solder something. Flash a microcontroller. Build a keyboard and then hate the switches you chose. The model cannot smell a burnt resistor. It cannot feel a GPIO pin click into place. Half of the joy of this craft is physical and the industry has spent a decade pretending the body isn't invited.

**11. Refuse to demo.**
The second you post it, it becomes a product, and the second it becomes a product, the fun dies. Have one thing you never launch. No repo, no thread, no "I built a thing" post. Just the thing, and you, and the fact that it works.

**12. Be angry about it properly, then go do the dumb thing anyway.**
Nostalgia is a trap. "Things were better before" is the most boring sentence in the language. The correct response is grief, not nostalgia: name what you lost, be genuinely pissed that it was taken without anyone asking, and then go spend an hour on something useless and beautiful and yours.

Here's the ritual, since I know you're going to ask for a script like a bunch of feral engineers:

```bash
# ~/.bashrc — the fun preservation layer
yak() {
  local d="$HOME/lab/$(date +%s)"
  mkdir -p "$d" && cd "$d" && git init -q
  printf 'no agents. no deadlines. no README.\n' > NOTES
  echo "you are here to waste time productively. go."
}
```

That's it. That's the whole strategy. A folder, a rule, and the willingness to be bad at something for an hour.

I'm not anti-AI. I'm anti-_this_: the slow conversion of every curiosity into a deliverable, every hobby into a portfolio, every question into a prompt, every 3am rabbit hole into a four-second answer you didn't earn and won't remember.

The model can have the code. It can have the tickets and the boilerplate and the YAML and the entire content of my `git log` from 2024. Fine. Take it. I'll be in the lab with the lights off, writing something useless, badly, on purpose, for nobody.

Don't call me. I'm busy being a god.
