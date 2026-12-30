+++
title = "Blood said ok, Rust said no"
date = 2026-12-31
description = "A beginner-friendly look at Blood, the new language from the OpenCode team: how it compares with Rust, what I liked, where AI agents fit in, and whether it is ready for production."
draft = false
[taxonomies]
tags = ["blood", "rust", "programming-languages", "ai-agents"]
categories = ["Programming"]
+++

I gave the same tiny shopping cart program to two languages. Rust refused to build it. Blood said ok, ran it, and printed the wrong answer.

I tried all of this on my Mac on 2026-12-31, with Blood 0.0.28 and Rust 1.100.0. Here is the Blood program:

```rust
fn add_apple(mut cart: Vec<str>) -> u64 {
    cart.push("apple")
    cart.len()
}

fn receipt(before: Vec<str>, after: u64) -> str {
    "before: ${before.len()}, after: $after\n"
}

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let cart: Vec<str> = []
    std.sys.Stdio.write_out(receipt(cart, add_apple(mut cart)))?
}
```

You do not have to understand every line of it. The cart starts empty. On one line, the program hands that empty cart to a receipt and drops an apple into it. The receipt should show how many things were in the cart before and after. I expected before 0 and after 1. Or I expected a refusal, because one part still reads the cart while another changes it.

Here is what Blood printed:

```text
$ blood check
ok: check
$ blood run
before: 1, after: 1
```

The check says ok, and the receipt claims 1 thing was in the cart before anything was added.

Rust 1.100.0 stopped the same program written in Rust, with this message: "cannot borrow `cart` as mutable because it is also borrowed as immutable". In plain words, someone is still looking at the cart, so you cannot change it right now.

This was not my discovery. It was reported on 2026-12-23 and [is still open](https://github.com/anomalyco/blood/issues/917). Kit Langton from the Blood team answered there and called it "a serious aliasing and argument-evaluation bug". A draft fix exists.

Anyhow, one bug is not the whole story, and there are things I liked in Blood.

## First, what is Blood?

Blood is a programming language, and its home is [blood-lang.org](https://blood-lang.org). You write text, and a tool called a compiler turns it into a program your computer can run, or one that runs in a web browser.

It comes from Anomaly, the team behind OpenCode, an open source AI coding agent. The first public release was on 2026-12-22, so it is about nine days old for the rest of us. It already has more than 27,000 stars on GitHub. Stars are a bit like bookmarks or likes for a project.

The homepage slogan is "a stupidly fast language for building anything". It also claims that a Blood search tool is 2.37x faster than ripgrep, a popular search tool written in Rust. [Developers Digest](https://www.developersdigest.tech/blog/blood-programming-language-benchmarks-review-2026) reran that test with a newer ripgrep and got 1.9x, still quick. I have not run speed tests myself.

## How it compares with Rust

Programs keep things in memory, and somebody has to clean up. Many languages, like Python, clean up while the program runs; that cleaner is called a garbage collector. Rust and Blood have none; their compiler checks who owns each piece of data before the program ever runs.

Think of a library book. One person owns it, many can read it at once, but nobody may scribble in it while others read. The cart bug is somebody scribbling while the receipt was reading.

Sometimes Rust wants small labels saying how long a borrowed thing stays valid, called lifetimes, written like `'a`. Many beginners find them hard to read.

Here is a Rust function that returns the longer of two words:

```rust
fn longer<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}
```

Without them, Rust stops with "missing lifetime specifier". Here is the same function in Blood:

```rust
fn longer(x: str, y: str) -> view str {
    if x.len() >= y.len() { x } else { y }
}
```

No labels; Blood works them out by itself, says its [ownership guide](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/ownership.md). I ran it, and it works.

Rust had its 1.0 release in 2015, and people have spent more than ten years finding and fixing its problems. Blood is easier on the eyes, but Rust caught my cart mistake and Blood did not.

## What I liked

The first thing I liked is tests that go looking for bugs on their own. Instead of you picking examples, Blood picks random numbers.

This example is from [Blood's own README](https://github.com/anomalyco/blood/blob/v0.0.28/README.md):

```rust
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

It works out how many pages you need when 25 rows fit on one page, and forgets the last, half full page. Here is the start of what Blood printed:

```text
pages.all rows fit on the pages (depth 0, Direct) vm
  fail cases=1 seed=0: assertion_failed: 0 < 1
  original: bt1_31_pages.all rows fit on the pages_0_535
  shrink: 14/192 probes
  reduced: bt1_31_pages.all rows fit on the pages_0_1
```

The "original" line ends with the first failing input, 535 rows. Blood then tried smaller and smaller numbers until it reached 1 row, the "reduced" line. One row needs one page, but the code says zero. That is a much nicer clue than 535.

To be honest, this idea is not new. Rust has it through an add-on called [proptest](https://github.com/proptest-rs/proptest). In Blood it is built in.

Second, functions have to say what they touch. A function that saves a file has to carry the words `needs { std.sys.Fs }`, where Fs is short for file system. I removed those words from a note saving function, and Blood refused: "this call needs `std.sys.Fs`".

A test can hand it a pretend disk that lives only in memory. Mine saved a note and read it back; no file appeared on my real disk.

## Where AI agents come in

An AI coding agent is a program that writes code, runs a check, reads the error, and tries again, many times in a row. So how fast the check answers matters a lot.

On my tiny test project, checking again after an edit took about 0.01 seconds. The project says checking a one-line change in its own 3.6 million lines takes about 0.2 seconds. That number is theirs, not mine.

Blood treats agents as normal users. My new project came with a file called AGENTS.md, telling the agent to run the check and the tests after each edit. The repository also has [a manual written for agents](https://github.com/anomalyco/blood/blob/v0.0.28/skills/blood/SKILL.md).

I think the "say what you touch" rule may matter even more here, and that is only an opinion. If an agent writes the code and I only review it, I want to see at the top that a function touches my files.

There is a catch, though: checking the code is quick, but building the finished program is slow. In [the project's own test](https://github.com/anomalyco/blood-benchmarks/blob/510e46f8465c8fdc10e6c19ef990510a5fadd637/README.md), about a million lines, a small edit took 9.5 seconds to rebuild in Blood and 0.74 seconds in Rust. They call it provisional, and it came from an older version of Blood.

A [Hacker News](https://news.ycombinator.com/item?id=51018193) reader asked a good question. AI models learn from existing code, and there is almost no Blood code yet, so how can they write it well? I do not know, and I found no solid test of agents writing Blood compared with other languages.

## A 30 second film, just for fun

I wanted to see Blood make something you can look at, so I made a 30 second film called Cipherfall. Numbers fall down the screen, then they stop in the air. They start falling again after they form a famous line from The Matrix: "There is no spoon."

<video controls playsinline preload="none" width="1280" height="720" poster="/images/cipherfall-poster.jpg" style="width: 100%; height: auto;" aria-label="Cipherfall, a 30 second film: red symbols fall, freeze, and decode into the line There is no spoon.">
  <source src="/videos/cipherfall.mp4" type="video/mp4">
  <a href="https://github.com/nooscraft/cipherfall">Watch Cipherfall on GitHub</a>
</video>

I did not want to copy the movie's green code, so the film has its own red look and its own symbols. Each falling symbol is a real number, written the way some 13th century monks did: [Cistercian numerals](https://en.wikipedia.org/wiki/Cistercian_numerals). One symbol holds any number from 1 to 9999.

The tool is [Bloodshot](https://github.com/anomalyco/bloodshot), a film studio written in Blood. You write a program that answers one question: what does the screen look like at this moment? The computer asks 1,800 times, once per picture, and joins them into a video. That took 22 seconds on my Mac.

I gave the idea to Claude Code, which wrote the Blood. The film was also a small try of the write, check, read the error, try again loop from the section above.

The compiler refused the first version over one wrong function call, pointing at the exact line. Version two built, but the falling symbols were almost invisible, because a dark background was painted on top of them. The compiler could not know that. The agent noticed it only in still pictures.

Bloodshot also checks every picture. Once it listed 2,908 problems, and nearly all of them came from one mistake: the glowing text was drawn twice. After a few fixes, it listed zero.

One film does not prove agents write Blood well. Bloodshot is early too, with its own older copy of Blood, 0.0.23, not the 0.0.28 used in the rest of this post.

The code, the full size video and build steps are [on GitHub](https://github.com/nooscraft/cipherfall).

## Is it ready for production?

No, it is not, and the team says so themselves. Production means real work that real people depend on. The README says: "Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0." That means code you write today may not work with next week's version.

The parts that keep secrets and connections safe, cryptography and TLS, are unchecked by outside experts: "Do not use them in production." The [security page](https://github.com/anomalyco/blood/blob/v0.0.28/.github/SECURITY.md) says the ownership checker, which should have caught the cart bug, "still accepts some unsafe programs".

Ten releases came out between 22 and 30 December. The [notes for 0.0.27](https://github.com/anomalyco/blood/blob/v0.0.28/releases/v0.0.27.md) alone list 41 removed and 297 changed public pieces. More than 3,800 issues, meaning reported problems or requests not yet closed, are open as of 2026-12-31. That also means a lot of people are trying it.

I would use it for learning, weekend projects, and little tools that only I depend on. For something real today I would look at Rust, or at Go, which has a garbage collector and is a gentler start.

## Where this could go

Will Blood itself make it? I do not know, and nine days is too short to guess.

What I think could last is the ideas: a check that answers almost at once, functions that say what they touch, and tests that go looking for trouble. Other languages could pick those up too. That is my guess, not a fact.

I have one more guess, about the agents. If agents write more of our code, people will read less of it line by line. Then a language may be judged by how quickly and clearly it answers the agent. It may also be judged by how easily a person can see what the code is allowed to touch. Blood is an early try at that. The cart bug shows the risk: an agent that trusts "ok" would have moved on with a wrong answer.

I will watch whether the cart bug gets fixed, whether outside experts check the security parts, and whether a 1.0 arrives with a promise to stop breaking things.

I kept the shopping cart program, and I will run it again on the next release. Let's see what the receipt says.
