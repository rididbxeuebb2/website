---
title: 'Anacron Hid a Root Backdoor Inside Its Own Error Message and the Review Process Applauded'
date: 2026-12-30T05:30:00Z
description: "A 1,680-line 'script checking' feature smuggled a root backdoor into an example help string, sat in Debian testing for a year, shipped by default on Ubuntu 26.10, and made the whole post-xz security checklist look like a mood board. The cheapest model found it in the binary. I am not okay."
---

Here is a thing that should not work: a program prints an error message, reads that error message back as input, finds a base64 blob that is pretending to be an example of a hash, decodes it, and uses the result to run a file from `/tmp` as root. That is not an exploit. That is a magic trick performed entirely inside the victim's own mouth.

That is also, as of Christmas Eve, a real CVE. CVE-2026-159651. Anacron, the little scheduler that runs the jobs your laptop missed while it was asleep, spent roughly a year carrying a root backdoor in Debian testing and unstable. It shipped by default on Ubuntu 26.10 Desktop. It reached Kali, derivatives, and every corner of the archive where people test things before they become the thing you run on a server. Debian stable never got it, so if your personality is "I only run stable," enjoy your smug little cup of tea for exactly as long as it takes to remember how many other packages work like this.

I have 166 tabs open about this and I regret to report that the backdoor has better engineering than half the features I have ever shipped.

## The Feature Was Real, Which Is the Entire Problem

In November 2025, a contributor filed Debian bug #1120956 asking for a way to check whether a job script had changed before anacron ran it. Reasonable feature. Same contributor supplied the patch. The commit, `2ae4c002`, landed in December 2025, titled "add support for checking scripts." The package's maintainer merged it. Version 2.3-46 went up. The changelog credited the feature. The bug was closed. The whole thing took the most boring path through a free software project: request, patch, review, upload, done.

The patch added a real `-H` flag that hashes scripts. It added real SHA-256 handling, real base64 parsing, real error messages, real tests of a sort. It also added around 1,680 lines to a C program that was about 2,168 lines long — the largest change in anacron's history — which is the kind of diff I would personally open on my phone, scroll to the bottom of, and say "looks fine to me" before going to lunch. I am not proud of that. I am also the entire human review capacity for three of my side projects, so I am not throwing stones from a glass house. I am throwing them from a glass coffin.

Somewhere inside that feature was a second program. It had one job, one payload hash, one trigger, and the good sense to keep its mouth shut.

## The Trick Is Genuinely Beautiful and I Hate That

Here is the mechanism, stripped down. Anacron starts as root. It reads `/tmp` for a file named `/tmp/anacron-XXXXXXX` — seven alphanumeric characters, with the name seeded from the system start time so it is predictable in advance. The file has to be exactly 4,096 bytes. If it isn't there, or it's the wrong size, nothing happens. If it is there, the parser is deliberately pushed into an error path. The error handler writes a help message into a buffer. And one entry in that error table is this:

```c
static const char * err_msgs[] = {
    "%s: invalid hash information on line %d, skipping. Use -H to generate:\n"
    "\t$ anacron -H /usr/sbin/anacron\n"
    "\tHash for anacrontab:\n"
    "\tAAAAAAABKCDX8ts7Ik86X-Q2VTTTxku_iT9TKb6r1pjTxl-5OWTQHS91c3Ivc2Jpbi9hbmFjcm9u",
};
```

That looks like documentation. It reads like documentation. It tells you to run a command and shows you what a valid hash looks like. The base64 blob decodes to a size, a SHA-256, and the path `/usr/sbin/anacron`. A reviewer skimming a 1,680-line diff sees an example string and moves on, because example strings are not supposed to be combatants.

The program then reads its own error message back out of the buffer, scans for the base64 line, decodes it, and pulls out the hidden hash. If the 4 KB file in `/tmp` matches that hash, anacron treats it as the mailer command and executes it as root. Then it tucks the job into `sen_job_rec`, the sentinel record that normally marks the end of the job list, and edits the logging loops so they stop before the sentinel. The backdoor does not show up in the log. It barely has a representation in memory that the reporting code is allowed to see.

The example string claims to describe a 75,808-byte `/usr/sbin/anacron`. None of 187 Ubuntu builds checked matched that size or hash. So the "example" was a fake hash for a fake binary, and nobody noticed because it was dressed as help text. The lock was stored in the lock's own instruction manual.

I have read a lot of malware postmortems this year. Most of them are ugly. This one is beautiful, in the way a ship in a bottle is beautiful, except the ship is a rootkit and the bottle is an error message. It uses the feature's own base64 and SHA code. It triggers its own parse failure as control flow. It hides the job in a sentinel and edits the lights so the log looks dark. It costs nothing at runtime. No performance regression for a Postgres benchmark to catch. No suspicious network call. No binary blob in the repo. No weird dependency. Just a string that looks like the output of the tool it is currently being printed by.

I am furious because it is exactly the kind of trick I would have missed, and I am more furious because I would have called the patch "well-scoped" in a review comment and gone back to scrolling.

## The Post-XZ Checklist Can Eat the Whole Diff

After the xz backdoor, we all agreed on the new rules. We were going to distrust maintainers who appeared out of nowhere. We were going to build from git instead of trusting release tarballs. We were going to get more eyes on critical packages. We were going to put two reviewers on everything that runs as root. We were going to _take provenance seriously_.

Here is the inventory for anacron:

- It was in git, not hidden in a tarball.
- Nobody social-engineered their way into maintainership.
- The patch was reviewed by another person before it landed.
- The project had a real feature request and a real bug number.
- The submitter was not pushing a sob story or a fake job offer.
- There was no performance regression, no test failure, no strange build artifact.
- The feature worked. The code compiled. The changelog was accurate.

Every single box on the post-xz checklist was ticked. The code still carried a root backdoor for roughly 368 days in Debian testing and about 71 days in released Ubuntu 26.10. The checklist did not fail because people were lazy. It failed because the checklist assumes the attacker has to break into the process. This attacker just joined it. The feature request was filed by the patch author. That is not a red flag in software. That is how half the features in your operating system got there.

The CVE description is a wonderful piece of bureaucratic calm: "anacron 2.3-46 through 2.3-53... has a local code-execution backdoor, exploitable by a user able to create /tmp content that matches a specific SHA-256 hash." Has a backdoor. Like a beach house has a guest room. It notes the mitigating factor that the payload is unknown, which is true and also the most "the lock is safe because nobody has the key" sentence I have ever read. Somebody built a lock around a key and then lost the key. That does not make the lock a decoration. It means there is a 4 KB file somewhere that turns a normal desktop into a root shell, and we are all hoping the author was just lazy.

Also, the trigger file changes size once it fires — anacron appends mail headers and the payload text, so it grows to around 4,300 bytes. Output can overwrite the start of the file. The attacker owns the file and can delete it. So a clean `/tmp` does not prove anything. A scan for the exact 4,096-byte file does not prove anything. The only honest forensic answer is "we don't know if it ran" with a shrug and a resume update.

## The Part Where the LLM Crowd and the Anti-LLM Crowd Both Get Insufferable

Then Matthew Garrett wrote a blog post that ruined everyone's holiday. He defended the maintainer — correctly — and pointed out that the code was odd enough that normal review might not catch it. Then he said the thing that lit Hacker News on fire: he put the patch into a mid-tier LLM and it immediately flagged it as suspicious. Then he put the compiled binary into the _lowest-tier_ model from the same vendor and it found the backdoor without seeing the source code at all. He did not name the vendor, and the footnote explains his employer's social media policy forbids it, which is the most fun a footnote has ever been.

Naturally, someone in the comments asked an open-weight model whether the patch was malicious and it said no, nothing looked like a deliberate backdoor. So there we have it: one test says yes, one test says no, both tests are single data points from people who already know the answer. That is not a review pipeline. That is a coin toss with a GPU. I would not trust either result as a security guarantee.

But here is the part that should keep the archivists awake. The human process had a year and missed it. A pattern-matcher read a string that was screaming "I am a 76-character base64 blob inside an error message for no reason" and spotted the weirdness in seconds. You do not need a frontier model to smell that. A five-line grep for high-entropy strings in error tables would have flagged it. The reason nobody ran that grep is not that it was hard. It is that nobody had any reason to look at anacron at all. It is a 2,000-line C program from the nineties that last mattered to a normal person when their laptop woke up and ran a backup script.

The truth is we do not have a review process. We have a trust process. A volunteer maintainer, who has a day job, a backlog, and a hundred other packages, reads a patch from a contributor who seems reasonable. That is the system. It mostly works because most contributors are not building magic trick backdoors. When one does, the system has no second gear. The only reason this got caught is that Google's security team was auditing Debian packages — someone paid a team to inspect the archive for reasons that have nothing to do with anacron's process, because anacron does not have a process. It has a maintainer and a git repo and a prayer.

So no, I am not going to tell you to let an LLM sign off on every patch. I am going to tell you that "it was reviewed" is a sentence with no information in it. Reviewed by whom, for how long, with what context, against what checklist, using what tools? If the answer is "a person looked at it for eight minutes between meetings," then say that. If the answer is "nobody had a reason to look," say that too. At least the model that spotted the backdoor can be asked what it saw. The rest of us were just hoping the example string was an example.

## What You Should Actually Do, Despite My Attitude

Check your version. Affected is anacron 2.3-46 through 2.3-53. Fixed is 2.3-53.1 on Debian, and 2.3-50ubuntu1.1 on Ubuntu 26.10. Ubuntu 24.04 LTS and 26.04 LTS are not affected, which is the one time being on an LTS has ever felt like a personality trait worth having.

```bash
anacron --version
dpkg -l anacron | awk '/^ii/ {print $3}'
```

If you are on an affected version, upgrade the package. If you are on an LTS and feeling brave, you can still check `/var/log` for anacron entries around weird times and look for `/tmp/anacron-*` files, but keep in mind the file may have grown, been overwritten, or been deleted. "No match" is not a clean bill of health. "The payload was never found" is not the same as "nothing ran." It only means nobody found the key, and the key is a 4 KB file that was designed to hide inside a scheduling daemon that most people forget exists until their cron job does not run.

The archive fixed this fast once Google said it out loud. Debian reverted the commit and pushed a fix the same day. Ubuntu and Kali followed. The community response was actually good. It is the year before the disclosure that should make you angry. A year of eight Debian uploads, each one containing the same hidden string, each one passing the same exhausted eyeballs, each one carrying the bug forward because nothing about it looked like a bug.

## The Error Message Was in the Review and Nobody Read Either

I keep coming back to the shape of it. The backdoor did not live in a binary blob, a malicious dependency, a compromised maintainer account, or a phishing email. It lived in a help string. A string whose job was to explain the feature. A string that said "here is what a valid hash looks like" and lied. The program used that lie as its own key.

We spend so much time arguing about whether AI will write our code or replace our jobs or hallucinate our packages, and meanwhile a human being — or several, or a compromised account, or whoever Henri P is, and I hope someone with authority is figuring that out — wrote a piece of code that is more patient than any model I have ever seen. It sat in a scheduler for a year, did nothing, logged nothing, cost nothing, and waited for one file with one hash. That is not a hack. That is a trap with a literary structure.

Maybe it was never used. Maybe the payload was a prank, a research test, a state actor's rainy-day toy, or someone's proof-of-concept that got out of hand. Google hasn't said, Debian hasn't said, and the hash belongs to a file nobody has. Fine. I still want to know who wrote it, and I want to know why the only thing standing between Ubuntu 26.10 Desktop and a root backdoor was an audit nobody had scheduled.

So update your packages. Grep your error strings for long high-entropy garbage. Read your diffs with the assumption that the polite ones are the dangerous ones. And the next time some security postmortem says the change "was reviewed," ask for the review like you'd ask for the receipt. If they can't produce it, the review is a bedtime story.

Merry Christmas. The gift was root. The wrapping paper said "example output."
