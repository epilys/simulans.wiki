## TODOs

- Write a test that calls subroutines and uses the `RET` instruction.
- Write a test that calls simple arithmetic instructions and validates their results.
- Many of the most interesting arithmetic instructions depend on `NZCV` condition flags of `PSTATE` and we lack utility methods to set them / read them


## Dependencies - Ecosystem crates

We should use existing libraries/crates if possible to avoid re-duplicating work.

- use [`smccc` crate](https://docs.rs/smccc/0.1.1/smccc/psci/index.html) for Arm Power State Coordination Interface types, though we are probably only interested in <https://docs.rs/smccc/0.1.1/smccc/psci/constant.PSCI_SYSTEM_OFF.html> at the moment.
- use [`aarch64_paging` crate](https://docs.rs/aarch64-paging/0.8.0/aarch64_paging/) types for paging?

## Design questions


- Problem: ~~Handling different addressing modes in load/stores ([offset/post-indexing/pre-indexing](https://developer.arm.com/documentation/102374/0102/Loads-and-stores---addressing)) during instruction building~~ See `FunctionTranslator::translate_operand()` method
- Question: ~~Exposing register read/writes to JIT during instruction building
  Cranelift's JIT instruction builder can use "variables" as `Value`s.~~
  * ~~We can perhaps model registers as global variables which will allow setting
    initial values, retrieving values when trapping back to the emulator?~~
    Store CPU state (register values) in a struct (See `CpuState` struct), load register values as JIT variables before starting translation (see `CpuState::load_cpu_state()` method), then read all the register values back into the struct when JIT execution finishes (see `CpuState::save_cpu_state()` method).
- Problem: Designing interrupt and trap handling.
- Question(s): Exposing system memory
  1. Problem: MMU/Virtual memory/TLB. lol
  2. Problem: protecting emulator's memory from emulated CPU
    * Idea: use
      [`madvise(MADV_DONTNEED)`](https://man7.org/linux/man-pages/man2/madvise.2.html)
      for emulator memory before exec'ing JIT'ed code and monitor page faults with
      [`userfaultfd(2)`](https://man7.org/linux/man-pages/man2/userfaultfd.2.html)
      to detect unauthorized accesses.
- Problem: ~~Some basic introspection as a starting build block.~~
  ~~The JIT should be able to print state of CPU registers.~~ Can print `CpuState`.
  ~~The JIT should be able to dump contents of memory regions.~~ Can print `Stack` contents.
- Question: Recovering from badly translated guest behavior, e.g. invalid memory references
  * Catch `SIGSEGV`/`SIGILL` and display dissassembly of current translation block?
- Question: modelling architectural limits such as [stack pointer 16-byte alignment checks](https://community.arm.com/arm-community-blogs/b/architectures-and-processors-blog/posts/using-the-stack-in-aarch64-implementing-push-and-pop).
