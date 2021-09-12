# Sunday Sep 12, 2021
First [Zig][zig] stream! Hello all.

Today I'm working on a snapshot testing library for Zig. Based on my good experience with the [`insta`][insta] Rust crate.

Mostly non-verbal today. I'm reading chat though, and will do my best to respond :)

Snapshot testing is just an ergonomic setup for saving output from your functions as regression tests. Rather than writing test input and then a series of assertions, you can just write the input and see if the output looks right. It's a bit sloppier if you rely on it heavily, but for me personally it's a lot lower friction.


[zig]: https://ziglang.org
[insta]: https://insta.rs