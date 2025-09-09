# Arm7(TDMI(-S)) Crates
> An CPU support crate for Arm7 based CPUs, based on [`cortex-m`] but for Arm7

This repository contains various crates useful for writing Rust programs on Arm7 microcontrollers (not to be confused with `armv7` the instruction set):

* `arm7`: CPU peripheral access and intrinsics
* `arm7-rt`: Startup code and interrupt handling

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the
work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any
additional terms or conditions.

### License
This repo is based on the [`cortex-m`] repository of [`rust-embedded`](https://github.com/rust-embedded).
A lot of code is basically copied, so most of the credits should go to them.

[`cortex-m`]: https://github.com/rust-embedded/cortex-m
