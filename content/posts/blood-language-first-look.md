+++
title = "Blood infers your borrows, and your callers can feel it"
date = 2026-12-31
description = "Notes on Blood 0.0.28: borrow checking without lifetimes, effects in the signature, an open miscompile, and what I think all this means for coding agents."
draft = false
[taxonomies]
tags = ["blood", "programming-languages", "compilers", "ai-agents"]
categories = ["Programming"]
+++

[Blood](https://blood-lang.org) is a general-purpose language from the team behind OpenCode, the open source coding agent. It went public just before Christmas and compiles to native code and WebAssembly.

The homepage calls it "a stupidly fast language for building anything". I have not tested that. Two ideas interest me more. First, the compiler checks ownership at compile time, working out what each function borrows and changes, so nobody writes lifetimes. Second, signatures must name the outside services a function uses, like the file system or the clock.

The first idea is easiest to see when it surprises you. I added one line to the body of a function, left its signature alone, and a caller stopped compiling. The program is a tiny game. I ran it on my Mac with Blood 0.0.28.

```rust
namespace body

pub struct Game { name: str, score: u64 }

pub fn advance(mut g: Game) {
    g.score += 1
    if g.score > 99 { g.name = "champion" }
}

test "keep a view across the call" {
    let g = Game { name: "ada", score: 1 }
    let who: view str = g.name
    advance(mut g)
    assert who == "ada"
}
```

`advance` takes `mut g: Game` and bumps the score. My added line renames the player once the score passes 99. The test holds a view of `g.name` across the call. Without my line, the test passes. With it, the compiler refuses. The refusal, named `live_view`, points at the caller, not the line I added:

```text
$ blood check
[access] rejected live_view: cannot mutate or move `g` while view `who` borrows it (borrowed at expr 5) — finish using `who` first or `.clone()` it (body:body.keep a view across the call) at main.blood:13:5 (expr 8)
  --> main.blood:13:5
   |
13 |     advance(mut g)
 at main.blood:12:25 (expr 5): `who` borrows `g` here
  --> main.blood:12:25
   |
12 |     let who: view str = g.name
error: 1 definition(s) refused
```

This is by design. The [ownership spec](https://github.com/anomalyco/blood/blob/v0.0.28/docs/features/ownership-spec.md) says "an edit to a body can make a caller fail, and the caller is rechecked in the same run". That sounds fragile until you watch the compiler reduce each body to what it borrows and what it changes, then check callers against that summary.

## Borrow checking without lifetimes

The rule is one writer or many readers, with no lifetime syntax. Per function, the checker computes a summary: which places the result can point into, and which places the body can change. Callers are checked against that summary, not just the signature.

A `mut` call conflicts only with the places the callee really changes. Before my edit, holding `g.name` across `advance` was fine: only `g.score` changed. Here is a second example.

```rust
pub fn first_or_insert(mut names: Vec<str>) -> view str {
    if names.len() > 0 { return names[0] }
    names.push("default")
    names[0]
}
```

It returns a view from one branch and pushes to the same vector in the other. The same shape in Rust 1.100.0 is refused with E0502.

The function body becomes part of the contract. A library author can break callers with a patch that touches no signature.

A returned view can name its sources with `from { a }`, and I checked that a body returning something else is refused. I found no equivalent in the docs for pinning what a `mut` parameter may change.

Inside one repository I like this trade. Across package boundaries, less so.

## Effects live in the signature

Functions declare host access with `needs` and typed failures with `fails`, per the [effects guide](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/effects.md). Leave out a `needs` row and the call is refused. The provider is chosen at the root, in `main` or a test, so tests swap it without a mocking library.

Here is a retry loop with an hour of backoff between attempts, plus the test.

```rust
pub struct Down { attempts: u64 }

/// Fails twice, then answers.
fn fetch(attempt: u64) -> str fails { Down } {
    if attempt < 2 { fail Down { attempts: attempt + 1 } }
    "ok"
}

pub fn fetch_with_retry() -> str needs { std.tasks.Tasks } fails { Down, std.tasks.Cancelled } {
    for attempt in 0..3u64 {
        let got = fetch(attempt) ?? ""
        if got.len() > 0 { return got }
        std.tasks.sleep(std.time.seconds(3600))?
    }
    fail Down { attempts: 3 }
}

test "two hours of backoff" {
    provide { std.tasks.Tasks.Deterministic, std.tasks.SimClock } {
        let start = std.sys.Clock.now()
        let got = fetch_with_retry()?
        assert got.len() == 2
        assert std.sys.Clock.now() - start == 7200000000000
    }
}
```

The test provides a deterministic scheduler and a simulated clock, asserting that exactly two hours passed. The run looks like this.

```text
$ time blood test --engine vm
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
blood test --engine vm  0.07s user 0.03s system 85% cpu 0.118 total
```

It took about a tenth of a second of real time.

The same mechanism gives an in-memory file system, `std.sys.MemFs`: my test wrote and read a file and nothing reached the disk. Not everything runs on that engine: an earlier version of this test was refused with "host effects require native execution", so I reshaped the assertion. I did not dig into why.

Handles are linear. Forget to close a file descriptor and the compiler says the value "must be consumed before scope exit".

It reaches dependencies too: a fetched package gets no host access unless you grant it by name, and transitive ones need their own grant, per the [packages guide](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/packages.md). Native code is the exception: once you allow FFI for a package, it runs with all of your program's privileges.

Effect systems and capability passing are not new ideas. Having them in the standard library from the first release is rarer.

## Where the checker is wrong

Here is a small program that should not pass.

```rust
fn add(mut v: Vec<u64>) -> u64 {
    v.push(7)
    v.len()
}

fn count(v: Vec<u64>, _added: u64) -> u64 { v.len() }

test "arguments run left to right" {
    let v: Vec<u64> = []
    assert count(v, add(mut v)) == 0
}
```

`count` reads a vector, and a later argument in the same call pushes to it. Arguments run left to right, so I expect 0 or a refusal. Neither happens. `blood check` accepts it, and the test fails with `1 != 0`: `count` saw the later argument's change. Change the parameter from a vector to a slice and the checker refuses it with `live_view`, as it should in both cases.

This is not my discovery. [Issue 917](https://github.com/anomalyco/blood/issues/917) was reported a day after the release and is still open. It is labelled P0 and miscompile. Kit Langton from the team called it "a serious aliasing and argument-evaluation bug". There is a draft fix, not merged. The [security page](https://github.com/anomalyco/blood/blob/v0.0.28/.github/SECURITY.md) admits the ownership checker "still accepts some unsafe programs".

It matters more here: when the language asks you to trust inference and write no annotations, a reviewer has nothing in the source to check the inference against.

## What coding agents get from this

An agent loops over write, check, read the error, try again. Blood is built for it: refusals have stable names such as `live_view`, most errors carry a suggested fix, `blood --json check` gives machine readable output, and a new project comes with an `AGENTS.md`.

Rechecks on my toy projects took 0.01 to 0.13 seconds. The project claims about 0.2 seconds for a one line change in its 3.6 million lines, which I have not verified.

Building is not fast yet: in the project's [provisional benchmark](https://github.com/anomalyco/blood-benchmarks/blob/510e46f8465c8fdc10e6c19ef990510a5fadd637/README.md), a small edit in about a million lines took 9.5 seconds to rebuild, on an older version.

The `needs` row is what I want when reviewing agent code. If a parser suddenly needs the network, it shows in the signature, in the diff. My guess: if agents write more of the code, review shifts from reading bodies to reading what a function is allowed to touch.

Borrow inference pulls the other way. A diff can look local and still change what callers may do. The agent sees the fallout at once; callers are rechecked. A human reading the diff does not.

Unproven: [a Hacker News reader asked](https://news.ycombinator.com/item?id=51018193) how models can write a language with almost no training data. I found no solid evaluation of agents writing Blood against other languages.

## A 30 second film, for fun

I wanted Blood to do something other than tests, so I made a film called Cipherfall. Numbers drift down the screen and slow almost to a stop. They decode into "I know Kung Fu." Then the letters drop and the numbers fall again. The line is a nod to The Matrix, but the look is the film's own.

<video controls playsinline preload="none" width="1280" height="720" poster="/images/cipherfall-poster.jpg" style="width: 100%; height: auto;" aria-label="Cipherfall, a 30 second film: red numerals fall, freeze, and decode into the line I know Kung Fu.">
  <source src="/videos/cipherfall.mp4" type="video/mp4">
  <a href="https://github.com/nooscraft/cipherfall">Watch Cipherfall on GitHub</a>
</video>

The film runs on [Bloodshot](https://github.com/anomalyco/bloodshot), where a film is a pure function from time to a frame. The falling symbols are [Cistercian numerals](https://en.wikipedia.org/wiki/Cistercian_numerals), drawn by one Metal shader. There are 1,800 frames, and the sound is synthesized in the same file. I handed the idea to Claude Code, and it wrote all of the Blood, about 300 lines.

The useful part was what went wrong. An early build compiled without complaint, but an opaque background panel sat over the numbers and made them almost invisible. Only looking at still frames caught that. Bloodshot's frame checker flagged a different mistake, listing 2,908 findings, nearly all because the glowing text was drawn twice. It lists zero now.

Bloodshot pins its own compiler, 0.0.23, which is not the version used in the rest of this post. The [source and build steps](https://github.com/nooscraft/cipherfall) are on GitHub.

## Would I run it in production?

No, and [the README](https://github.com/anomalyco/blood/blob/v0.0.28/README.md) agrees: "Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0."

Cryptography and TLS are unaudited. The project suggests terminating TLS in front of Blood, with nginx or Caddy.

Ten releases came out in a little over a week. [The notes for 0.0.27](https://github.com/anomalyco/blood/blob/v0.0.28/releases/v0.0.27.md) list 41 removed and 297 changed public items.

Where I would use it now: internal tools I can throw away, and effect system experiments. Pin the exact version and expect to rewrite.

## What I am watching

Will issue 917 be fixed by refusing the call or by changing evaluation? That says how the team thinks about inference. Will signatures get a way to pin what a `mut` parameter may change, before a package ecosystem depends on not having it?

My guess: even if Blood does not last, effects in the signature is an idea other languages could borrow.

I kept the failing test in a folder and will run it on the next release. Let's see how it goes.
