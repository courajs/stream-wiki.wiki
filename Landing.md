# Saturday, Oct 9
Working on [[HaveDB]] today - Auto-bridging code & db types. Some fun comptime type-reflection stuff going on today

TODO:
- [ ] Fully bridge a very simple type (plain enums)
  - [x] to_full
  - [x] from_full
  - [x] create TypeGroups
  - [x] create dependencies list
  - [x] specifying uniq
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
