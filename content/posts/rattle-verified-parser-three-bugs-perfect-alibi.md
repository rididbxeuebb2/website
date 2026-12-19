---
title: "Rattle's Verified Parser Has Three Bugs and a Perfect Alibi"
date: 2026-12-19T00:30:00Z
description: "Anthropic's new Rust-like language shipped with a formally verified parser and three fresh bugs before lunch. The proof is fine. The grammar it proves is the crime scene."
---

Anthropic's new language Rattle has a formally verified parser. On December 18 that sounded like a boast. By December 19 a parser consultant named Modestas Valauskas had three programs Rattle rejects by accident, each with a one-token control that gets accepted, and I am supposed to be a functioning adult about this.

I am not.

Rattle is the Rust-like, dependently typed research preview Anthropic put on GitHub with AnTT, a proof assistant its contracts and proofs are written in. Its parser is proved to agree with its specification, and that specification is a grammar written as an executable program. The proof checks. The parser obeys the grammar. The grammar is simply wrong about what the language is supposed to be. That is not a bug in the proof. That is the proof doing exactly what a proof does: giving the specification a perfect alibi.

You know the lion-hunting joke. Mathematician wants to catch a lion. He builds a cage, climbs inside, and defines the rest of the world to be inside the cage with him. Congratulations, the lion is contained. Also the mathematician is in a cage, and the definition of "lion" is doing a lot of overtime. Rattle's verified parser is that cage. The proof checks that the parser is inside it. So are the three bugs, because the person who wrote the grammar accidentally put them there.

## Exhibit A: The Polite Bracket That Kills a Match

```rust
fn f(c: char) -> u8 {
    match c {
        #[allow(unreachable_patterns)]
        'a' => 1,
        _ => 0,
    }
}
```

Rattle rejects this file. Replace `'a'` with `1` and it accepts it. Same match. Same attribute. One token changed.

A hint like `#[allow(...)]` is supposed to say nothing about meaning. It's a note to the compiler to shut up about an unreachable pattern. Rattle allows hints before match arms, checks the tokens inside for strays, and also looks at the token immediately after the closing `]`. When that token is a char, string, or byte literal, the check panics like a Victorian aunt and refuses the whole file. A permission slip followed by `'a'` is now a syntax error. A permission slip followed by `1` is fine. A compiler that can be knocked over by a character literal standing two spaces to the right of an attribute is not a compiler with a mysterious subconscious. It's a parser with a bug and a theorem attached.

## Exhibit B: The Trait Named `spec`

```rust
trait Shown: spec {}            // falsely rejected
trait Shown: spec + Sized {}    // rightly accepted
```

Rattle has contract-clause words: `always`, `canceled`, `panics_only_if`, `spec`, `total_if`. After a list of bounds, the parser stops at one of those words followed by `{`, because that's how a contract clause can start. It does this at the end of a trait declaration too, even though no contract clause belongs there.

So a trait named `spec` is legal right up until it's the last bound before the brace. Add `+ Sized` and the parser remembers what a trait is. The language made `spec` a keyword and then let an identifier have the same name, which any grammar gremlin will tell you is asking for a fight. The intended grammar probably had a rule for the context. The written grammar clearly doesn't, and the verified parser is faithfully enforcing a world where `trait Shown: spec {}` isn't a trait declaration but an unauthorized contract clause wearing a fake mustache.

## Exhibit C: `for` Pulls Double Duty

```rust
fn f() -> impl Copy for "x86-64-v3" { .. } { 1 }  // falsely rejected
fn f() -> impl Copy ensures { .. } { 1 }          // rightly accepted
fn f() -> u8 for "x86-64-v3" { .. } { 1 }         // rightly accepted
```

Two different things in Rattle start with `for`: a higher-ranked bound like `for<'a> Fn(&'a u8)` and a target contract clause like `for "x86-64-v3" { .. }`. After a list of bounds, the parser takes any `for` as the start of another bound. It never checks for the `<` that would actually make it one. So the target clause gets swallowed by the bound parser and the function dies on the table. Remove the bounds and the exact same clause works. Use `ensures` in the same spot and it works. One `if` looking for `<` would have fixed it.

Instead of that `if`, there's a proof. It's a very nice proof. It proves the parser accepts the grammar exactly as written, and the grammar happens to say that a target clause after a return-position `impl Trait` is a malformed bound. The proof is not lying. The spec is.

## The Alibi

This is the part people keep missing when they treat "formally verified" like a seal from the food-safety agency. Formal verification proves a program matches a specification. It does not prove the specification matches what the author meant, what the docs promise, or what the person writing `match c` expects to happen on a Tuesday.

Specs are software. They are written by humans, in a language, under deadline, with the same talent for accidental comedy as every other file in the repo. The bugs just move: from the parser implementation into the grammar, from the grammar into the translation between the grammar and the English sentence in a human's head. A proof can tell you the parser is correct relative to the bug. It cannot tell you the bug wasn't invited.

Rattle's three parser bugs are small, fixable, and honestly kind of adorable. That's not the problem. The problem is the halo. "Formally verified parser" sounds like the parser has ascended. What it means is that someone proved a theorem about a grammar, and the grammar has a bad `for` rule and a weird `spec` clause and an attribute check that gets confused by a char literal. The theorem is real. The grammar is the thing you actually have to live in.

## The Fine Print Is a Second Crime Scene

Then I read the README and started making a noise my neighbors will describe to police as "steam escaping a radiator."

Rattle's repo opens with:

> Research preview. Not maintained and not accepting contributions.

Then:

> Rattle is not security audited, so it should not be used for deployment or verification of untrusted or malicious code.

Read that again. The formally verified language should not be used to verify untrusted code. That's like selling a bulletproof vest with a tag that says "not for bullets."

It keeps going. The surface language does not currently have defined semantics, so the frontend's compilation from Rattle source to MIR is trusted. Bootstrapping the toolchain depends on AnTT, which is currently unverified, and then on the Rust toolchain. The proofs end at a formal model of x86 and Linux whose match with the real machines is tested, not proved. Known holes. Possibly more holes. Please don't use it in production. The README even ships a threat model that lists the assumptions, which is the most responsible possible way of saying "this will not save you yet."

Meanwhile the pitch includes "fully verified, self-hosted O3 backend" and a parser proved against its grammar. Those things can both be true at the same time as the fine print. That's the trick: each individual sentence has an asterisk, and the asterisks add up to a language that is an impressive research artifact and a terrible thing to point at a production workload.

The work underneath is not nothing. A verified zlib, a ray tracer proved down to floating point and SIMD, an executable x86 model that boots Linux, a translated chunk of Mathlib, a checked translation of a Lean proof of the Generalized Riemann Hypothesis with peer review still pending: that's an absurd amount of serious work, and the people who did it are not clowns. The parser bugs don't erase any of that. They just make the word "verified" look like what it is: a local property with a global marketing department.

## The Verdict

Formal verification is good. I want more of it. I want compilers that can prove things. I want proof assistants that don't make me want to lie down in traffic. But the moment a lab puts "verified" in the headline and "not security audited, not maintained, not accepting contributions, frontend trusted, toolchain unverified, machine model tested rather than proved" in the README, the headline isn't communicating a guarantee. It's using math as cologne.

I once spent 2,185 minutes—36.4 hours, roughly, which is not a normal amount of time to lose to a toy grammar—hunting a parser bug that turned out to be a rule I'd written wrong. No proof assistant. No AnTT. No 8.5k stars. Just a cold mug of coffee, a growing hatred of the word `for`, and the eventual discovery that the grammar I'd written was lying to me. My fix was one line. My dignity took a month to recover.

Rattle's bugs are the same species. The difference is that Anthropic has a proof that says the grammar is correct, a README that says the language is a research preview, and a repo that says you can't even send a patch. The parser rejects a match arm after `#[allow(...)]` and the proof is spotless. The spec is the bug. The proof is the alibi. The README is the only honest part, and nobody reads the README.

Fix the grammar. Keep the proof. Lose the halo. And next time you call something formally verified, put the caveats above the fold instead of hiding them next to "do not use this to verify things." The parser is correct. The marketing is the vulnerability.

Go fork it.
