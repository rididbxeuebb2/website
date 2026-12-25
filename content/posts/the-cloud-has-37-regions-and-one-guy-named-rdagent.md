---
title: 'The Cloud Has 37 Regions and One Guy Named RDAgent'
date: 2026-12-25T01:20:00Z
description: "An internal security scan poked a dormant memory-corruption bug in RDAgent, Azure Storage fell over on six continents, 269 IndiGo flights died, and Microsoft's permanent fix is scheduled for April 2027. Geo-redundancy was always a bedtime story."
---

At 17:20 UTC on Sunday, December 13, one of Microsoft's own authorized security scans wrapped up and went home.

It had done its job. It had scanned. It had been authorized. And then, about an hour later, RDAgent — the Host Agent that manages the health of the servers behind Azure Storage — began terminating unexpectedly in 37 regions across six continents. Not a cyberattack. Not a breach. Not even, according to Microsoft, a deployment. A scan. The thing you run to make sure the cloud is safe ran, and the cloud fell down the stairs.

I have been on the other side of this exact phone call. In 2023 I was on call for a company whose vendor's "read-only" security appliance did something creative to a load balancer at 2am. The incident channel kept insisting no changes had been made, and technically they were right. The change calendar was empty. The deployment log was empty. The thing that took us out didn't file a change ticket, it just scanned. By the time someone typed "wait, where does the scanner run from?" we had been dark for over an hour. Since then I twitch every time a vendor says "read-only." Read-only means "I only destroy your availability, not your data." Very reassuring. Thanks, lads.

So when Microsoft's preliminary incident review says the scan "was treated as an operational security assessment, not a software deployment," I don't hear a technical footnote. I hear a confession with a legal review. The change that vaporized storage on six continents didn't go through the deployment gates, the canary rings, the staged rollout, the health checks, the change advisory board, or any of the other rituals we invented because we know our software is a coiled spring. It went through the side door marked SECURITY, where the adults who are allowed to run nmap at lunch apparently don't need to file paperwork.

```yaml
change_record: none
classification: 'operational security assessment'
deployment: false
blast_radius: 37 regions
duration: 11h
permanent_fix: 2027-04
```

That's the entire incident in five lines. The cloud got taken down by the one department nobody audits for being reckless, and the paperwork says it doesn't count as a change because a scanner isn't a deploy. Beautiful. This is what happens when your threat model has a blind spot shaped exactly like your own security team.

## RDAgent Has a Headache

Here's what the agent actually did. RDAgent monitors and manages the servers that run Azure Storage. The security scan interacted with it in a way nobody predicted, left the host management service in an unstable state, and the report later found signs of memory corruption inside the agent. Servers started dying. Azure's automation then did exactly what it was built to do: it pulled the affected storage servers offline to protect customer data.

That's the part that makes me want to chew my own keyboard. The safety mechanism worked. The safety mechanism is what removed the storage. The system protected your data from itself and in the process knocked out the machines that needed to read it, write it, boot it, authenticate to it, or schedule a flight with it.

Microsoft's line is that customer data durability was not at risk. Cool! Your data was safe. You just couldn't access it, and neither could your VM, your database, your Key Vault, your Service Bus, your Event Hubs, your Databricks cluster, your Web Apps, or a couple hundred thousand people trying to check in for a flight. "Durability was not at risk" is the storage-engineer equivalent of "the brakes were fine, the car just wouldn't start, and it was on the runway."

And it didn't stay in storage. The outage leaked into over two dozen Azure services, and into the SaaS companies sitting on top of them like birds on a transmission line. MongoDB Atlas clusters in the affected regions went unreachable and started reboot-looping. Snowflake hit query delays and failures. Elastic deployments wobbled. ServiceTitan's phones, SMS, login, and scheduling went sideways. Key Vault stalling is especially cute, because if your app can't fetch its keys, it can't decrypt its data or restart cleanly even if the underlying servers come back. The dependency graph is not a graph, it's a food web, and Azure Storage is the fungus at the bottom.

Then there's IndiGo. India's largest airline cancelled 269 flights, roughly 12% of its daily operations, with more than 2,200 flights a day normally on the board. Refunds, free reschedules, thousands of people discovering that their holiday travel plans are a tenant of a cloud region whose Host Agent has a memory bug. I keep seeing airline IT described as if it's some ancient arcane mainframe wizardry and not just another SaaS customer with an Azure dependency. It's the same JSON. It's always the same JSON.

## Geo-Redundancy Is a Church, Not an Engineering Plan

Microsoft's update during the outage warned customers with geo-redundant storage that secondary regions were affected too. Then it reminded everyone that an unplanned failover can cause data loss, because replication between regions is asynchronous.

Read that again. The disaster recovery product was hurt by the disaster. The backup region had the same agent. The failover carried a warning label. Multi-region, availability zones, paired regions, the entire PowerPoint architecture — it was designed for a fiber cut, a flood, a power substation fire, a backhoe with a grudge. It was not designed for one shared host-level component with one memory-corruption bug being deployed identically to every region on Earth.

An analyst from Gartner said the quiet part without swearing: availability zones and geo-redundancy offer "little protection when a common host-level software component fails across regions at once." Another one from Greyhound Research put it better: distance protects nothing when the same agent runs everywhere, so the real defense is time — holding a change in one place long enough for the damage to show. Except this wasn't treated as a change, so there was no hold. It was a scan. Scans don't have canaries. Scans just happen until the region turns blue.

Microsoft eventually paused deployment activity to stop new servers from falling over. That was the correct move. It's also the funniest possible sentence: the cloud was stabilized by turning off the thing that changes the cloud, after the thing that changes the cloud had already changed everything while wearing a different hat.

## It's a Trilogy. It Might Be a Habit.

This wasn't a one-off, either. In November, a Microsoft 365 outage cut off Outlook, Teams, calendars, SharePoint, and Copilot for businesses and governments for the better part of a day. Microsoft said servers were failing automated health checks and dropping out of service, which overloaded the ones left; the final report eventually listed 13 fixes and admitted testing gaps and safeguards that backfired. In February, a misconfiguration in Microsoft-managed storage accounts knocked out Azure VMs and managed identities for over ten hours. In October 2025, a configuration change in Azure Front Door took down global Azure and Microsoft 365 routing.

And now December 13–14: 37 regions, six continents, 11 hours to restore more than 99.9% of impacted access, roughly 18.5 hours until all customer impact was gone. The permanent software fix is expected in April 2027. April. Four months from the incident. "Future iterations of the problematic scan" will be rolled out in stages, which I guess means the next scan gets to ruin the world slower, like a poison administered by teaspoon.

Say "post-incident review" out loud enough times and it starts sounding like a spell you cast to make a company's downtime go away. Microsoft publishes a PIR, promises fixes, gestures at staged rollout, and the world moves on. Meanwhile the underlying doctrine — centralize everything, trust one vendor's automation, call it redundancy because there are multiple datacenters — remains untouched. Every big cloud is one Host Agent away from being a very expensive way to stare at a 503. The difference is how many people find out at once.

## Your Disaster Plan Is a Coupon

There are practical things the analysts will tell you, and they're right: put break-glass credentials outside the platform, cache the secrets running systems need for a defined window, document the impact, keep a copy somewhere that isn't wearing the same uniform. But notice how small the advice is compared to the scale of the failure. It amounts to: keep a spare key under a rock in case everyone at the castle forgets how to use the door.

And when the dust settles, what does the enterprise get? Service credits. Microsoft's terms reportedly make credits the sole remedy, and only if you actually file a claim. A coupon for the apocalypse. The airline doesn't get its 269 flights back because someone opened a support ticket. The shop doesn't get its Saturday back because a chatbot promised an account credit. The person who didn't get to the funeral absolutely gets nothing, not even a coupon.

So no, I do not want to hear "the cloud is just someone else's computer" anymore. That was cute in 2014. The cloud is everyone's computer, sharing one nervous system, one deployment pipeline, one identity provider, and one guy named RDAgent who requires a nap and a helmet. When it works it's a miracle of abstraction. When it doesn't, it turns out the abstraction was a shared binary and the redundancy was an act of faith.

Keep your backups. Keep your break-glass accounts. Keep your escape hatches. And next time a vendor tells you the thing that just gave your production a lobotomy was "not a deployment," ask them which region the security scanner is in, and then ask who's allowed to stop it.

See you in April, when the improved scan rolls out in stages. I'm sure it'll be fine. The scan said the cloud was secure.
