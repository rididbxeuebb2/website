+++
title = 'Elixir v1.20 Finally Added Types Without Ruining Elixir'
date = 2026-06-15T09:00:00Z
description = 'The rare compiler upgrade that makes the language stricter without turning it into a syntax landfill.'
+++

Elixir just did the thing that usually ends with a language community standing in a circle, screaming about purity, and filing nine competing RFCs nobody will read.

It added a real gradual type system, to a live language, without bolting on a new annotation zoo or turning every file into a shrine to `:any`. v1.20 infers types across ordinary code, narrows through guards and clauses, and reports verified bugs — the kind that are actually guaranteed to fail at runtime — while leaving the language surface basically alone. No grand ceremony. No syntax apocalypse. Just a compiler getting less stupid.

That should be normal. It is not normal. Most “we added types” stories end with a language becoming either heavier, louder, or smugger. Elixir took the annoying route and made the compiler smarter instead. The release even passes 12 of 13 categories in the If T benchmark for type narrowing, which is the kind of sentence that makes certain people immediately start building a religion around it and other people start drafting excuses. Both groups can sit down.

The important bit is `dynamic()`. Elixir didn’t do the lazy thing and slap an `any()` sticker on reality. `dynamic()` is still information. It behaves like a range that can be narrowed as the program is analyzed, which is why the compiler can yell only when the possible runtime values are actually disjoint from what a function accepts. That’s the whole trick. Not magic. Not vibes. Just refusing to throw away useful facts and calling that progress.

```elixir
def render(user) do
  case user do
    %{name: name} when is_binary(name) ->
      String.upcase(name)

    %{name: name} when is_integer(name) ->
      Integer.to_string(name)

    _ ->
      :missing
  end
end
```

This is the sort of code that makes the type system look obvious after the fact. Which is, naturally, the point. Elixir’s type inference narrows through patterns, guards, and clauses, so the compiler can tell the difference between “this branch is dead” and “this branch is your future incident report.” That is much more useful than a blanket warning machine that screams at everything with the emotional maturity of a smoke alarm in a microwave.

The internet’s first reflex was to ask whether this changes asymptotics or slows programs down, because of course it did. We have trained people to treat every static analysis pass like a tax audit. Elixir’s answer is the good one: no new runtime casts at the static/dynamic boundary, no semantic funny business, and a compiler that gets better at understanding your code without making the bytecode into a hostage. That is what “sound” should mean when grown-ups use the word.

And because the universe enjoys balance, the release also improves compilation time on big machines. Which is the rarest sort of mercy: if you’re going to show up with a type system, at least don’t arrive dragging a suitcase full of latency and regret. The `:module_definition` switch for interpreted module evaluation is exactly the kind of boring escape hatch that makes a feature feel trustworthy instead of performative.

What I like most is that Elixir didn’t make types into a culture war reenactment. It didn’t pretend runtime guarantees are fake, and it didn’t pretend static analysis is witchcraft. It just said: we can catch more bugs earlier, with low false positives, without turning the language into a bureaucratic landfill. That is a grown-up move. Annoyingly rare. Borderline offensive, given how many ecosystems still act like “better tooling” has to mean “worse life.”

So yeah, good job, Elixir. You added types like a sane person: quietly, usefully, and without asking the rest of us to participate in a ceremonial grindset ritual.

If only everyone else would stop doing it the stupid way.
