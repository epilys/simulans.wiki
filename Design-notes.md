## TODOs

- Write a test that calls subroutines and uses the `RET` instruction.
- Write a test that calls simple arithmetic instructions and validates their results.
- Many of the most interesting arithmetic instructions depend on `NZCV` condition flags of `PSTATE` and we lack utility methods to set them / read them


## Dependencies - Ecosystem crates

We should use existing libraries/crates if possible to avoid re-duplicating work.

- use [`smccc` crate](https://docs.rs/smccc/0.1.1/smccc/psci/index.html) for Arm Power State Coordination Interface types, though we are probably only interested in <https://docs.rs/smccc/0.1.1/smccc/psci/constant.PSCI_SYSTEM_OFF.html> at the moment.
- use [`aarch64_paging` crate](https://docs.rs/aarch64-paging/0.8.0/aarch64_paging/) types for paging?