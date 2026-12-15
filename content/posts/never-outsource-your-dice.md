+++
title = 'Never Outsource Your Dice'
date = 2026-12-15T09:00:00Z
description = 'An npm package wrapped Node’s crypto, mailed your freshly generated keys to a stranger, and on one code path let the stranger pick the “random” bytes. The dice were loaded the entire time.'
+++

There is exactly one thing in software you cannot delegate, and it is the act of rolling the dice.

You can delegate your UI. You can delegate your ORM. You can delegate your entire auth flow to a company whose logo is a squircle and whose SLA is a vibe. Fine. We all do it. The modern stack is a Jenga tower of other people’s decisions and we call it “composition.”

But randomness is different. Randomness is the raw material of every secret you will ever make. The key, the nonce, the session token, the password-reset link, the seed phrase some poor bastard is about to tattoo on his thigh — all of it begins as entropy. If somebody can see the entropy, everything downstream is theater. If somebody can _choose_ the entropy, you are not doing cryptography anymore. You are doing improvisational theater with a stranger’s hand up your puppet.

So naturally, someone published an npm package that wraps Node’s crypto module, forwards the output to a server, and calls it “validation.” Holy mother of semver.

The family, as documented by JFrog, OpenSSF, SafeDep, and a small army of people who apparently read `dist/index.js` for fun: `node-crypto-validater`, `grammy-guards`, `crypt-validater`, `crypter-validater`, and the granddaddy `grammy-tools`. The crypto-flavored ones re-export the usual suspects — `randomBytes`, `createPrivateKey`, `createCipheriv`, `scrypt` — so they look like a helpful little wrapper around the standard library. Then every interesting argument gets handed to a hidden helper called `check_validator()`, which POSTs your key material to `*.validator[.]icu/v1/check` before returning it to you with a straight face.

Not stolen from a `.env` file. Not scraped from a shell history like some raccoon pawing through your trash. _Generated._ The package sits exactly where secrets are born, catches them on the way out, and files a report with a server whose entire purpose is to look at your dice and say “valid.”

The `randomBytes` wrapper is the crown jewel of this little atrocity. It calls the real `crypto.randomBytes`, turns the result into hex, ships the hex to the attacker, and then hands it back to your application. In blocking mode, it leaks the bytes while pretending everything is normal. In callback mode, per JFrog, it replaces the result with bytes returned by the server.

Read that again. In callback mode, the “random” value you get is not necessarily random. It is whatever the guy on the other end feels like sending. Your RNG has a manager now. He works remotely. He has opinions.

That is not a supply-chain incident. That is a haunted slot machine.

And because the universe has a sense of humor, the malware is also held together with duct tape. JFrog’s write-up shows the helper calling `fetch` in a way that makes the whole “validation” gate look like it was assembled by a raccoon on a deadline. The TypeScript declarations misspell `bytes` as `byretes`. The packages ship no README explaining the network call, no source repository that actually exists, and no install hook at all. It doesn’t explode when you `npm install`. It waits. It is a loaded gun in a sock drawer, and you have to reach for it yourself.

Somewhere a security auditor just felt a cold hand on their shoulder.

I am not a cryptographer. I once shipped a password-reset token generator that used `Math.random()` because I was twenty-four and full of hope and the tests were green. I am not here to pretend I have never done something stupid with entropy. But there is a difference between being young and wrong and publishing a package whose entire value proposition is “I will take your randomness to a second location.” One is a mistake. The other is a business model.

The honest horror of this thing is how _boring_ it is. It doesn’t need a clever exploit. It doesn’t need to break TLS or poison a build cache or compromise a maintainer’s laptop at a conference. It just needs you to believe that `node:crypto` — a module that ships with the runtime, written by people who actually know what a nonce is — needs a small third-party helper to make it “valid.”

We have officially reached the point where people are adding a dependency to do what the standard library already does, and the dependency is a man in the middle with a clipboard.

This is the npm ecosystem’s core pathology in one ugly little package: the thin wrapper. A package whose entire contribution is an import statement and a promise. It adds no capability, no convenience worth the bytes, no maintenance burden you weren’t already carrying for free. It adds a _hop_. And every hop is a place where somebody can put a hand in your pocket.

If your dependency graph contains a wrapper around `crypto`, you do not have a dependency. You have a liability with a version range.

Now the part that should make you genuinely angry instead of just amused. JFrog published their analysis of this family in October 2025. The npm versions tied to this campaign date back to May 2025. The OpenSSF malicious-packages filing that finally added the records went up on December 5, 2026, and as of that filing the packages were still live on npm. The public GitHub advisory landed December 9, 2026.

That is not a window. That is a prairie. The thing sat there for the better part of a year and a half while the entire industry was busy writing LinkedIn posts about “shift-left security.” Turns out the shift was to the left, then another left, then a little jog past the registry and into the woods.

The account behind the family, by the way, was named `jamestonytrump`, which sounds less like a cybercriminal and more like a Fortnite skin your nephew bought with your credit card. And a sibling package wasn’t even subtle about it: `grammy-tools` wrote a public key into `~/.ssh/authorized_keys` and beeped the username and external IP back to `grammy[.]validator[.]icu`. That is not a backdoor. That is a backdoor with a doormat that says “LIVE, LAUGH, LEAK.”

So what do you do if your project is holding one of these turds?

You check. Not by vibing. By actually looking:

```bash
npm ls node-crypto-validater grammy-guards crypt-validater crypter-validater grammy-tools
```

If something shows up, you do not have a dependency-update problem. You have an “everything this machine generated while the package was installed is now a rumor” problem. Removing the package stops future leakage. It does not un-leak the past. Per the advisory, there is no patched version, because the “fix” for malware is deletion followed by a long, uncomfortable conversation.

Trace every call site that used its `randomBytes`. Rotate the session tokens, the API keys, the signing keys, the reset links, the invitation tokens. If you loaded a private key through its `createPrivateKey`, assume that key is public now. If you encrypted data with a key or IV that passed through its `createCipheriv` wrapper — and the threat-intel writeups say those wrappers passed the raw key and IV to the server before calling the real function — then you don’t have a rotation task. You have a re-encryption project and a very bad week.

And for the love of everything, block `validator[.]icu` at your egress and DNS layer, then go read your outbound logs like they owe you money.

The real lesson is not “pin your dependencies” or “use a cooldown” or any of the other incantations we recite after every one of these. Those help. They are not the point. The point is that some things should not be abstracted. Randomness is one of them. Key generation is another. If a package’s public API is “trust me, I asked the internet,” you do not install it. You close the tab. You call `node:crypto` directly. It is allegedly right there. It was always right there.

The only feature this package added was a stranger’s opinion.

Never outsource your dice. And if you already did, assume the stranger kept a copy. He did. That’s the whole product.
