# Sunday, Oct 3
Working on [[HaveDB]] today - Auto-bridging code & db types. Some fun comptime type-reflection stuff going on today

TODO:
- [ ] Fully bridge a very simple type (plain enums)
  - [x] to_full
  - [x] from_full
  - [ ] create TypeGroups
  - [ ] create dependencies list
  - [ ] specifying uniq
  - [ ] hash locking
  - [ ] suggesting uniq, hash lock
  - [ ] field order locking???
- [ ] Bridge unions
  - [ ] validate groupings
  - [ ] handle all recursive stuff
- [ ] Bridge structs
- [ ] Bridge more complex types
  - [ ] signed ints
  - [ ] floats
  - [ ] arrays
  - [ ] single-item pointers
  - [ ] slices
  - [ ] optionals
  - [ ] structs
  - [ ] unions
- [ ] detect value cycles?



# Saturday Sep 25, 2021
Working on [[HaveDB]] today - typechecking and type check error reporting

TODO:
- [x] Make type structs
- [ ] Make type checker interface
- [ ] Add a couple simple type checking branches
- [ ] Typecheck sums and products
- [ ] Happy with failure reporting?



# Wednesday Sep 22, 2021
Trying out a Zig office hours stream, where I'm happy to help debug other people's stuff.
Until someone has something though, I'll work on [[HaveDB]] :)

TODO:
- [ ] Make type structs, and type check values



# Sunday Sep 12, 2021
First [Zig][zig] stream! Hello all.

Today I'm working on a snapshot testing library for Zig. Based on my good experience with the [`insta`][insta] Rust crate.

Mostly non-verbal today. I'm reading chat though, and will do my best to respond :)

Snapshot testing is just an ergonomic setup for saving output from your functions as regression tests. Rather than writing test input and then a series of assertions, you can just write the input and see if the output looks right. It's a bit sloppier if you rely on it heavily, but for me personally it's a lot lower friction.

TODO:
- [x] Init the library
- [ ] Write/read files from a directory
- [ ] Find/create a directory based on the current project
- [ ] serialize a data structure and store snapshot
- [ ] compare to existing snapshot
- [ ] text/binary serializations?
- [ ] configurable diffing?
- [ ] auto structure diffing?



[zig]: https://ziglang.org
[insta]: https://insta.rs