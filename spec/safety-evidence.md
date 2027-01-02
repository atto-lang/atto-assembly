# Evidence for the tenant safety requirements

Status: 2027-01-02, for v3 to v9. AttoAssembly is **not** approved for untrusted code.

The [tenant profile](https://github.com/atto-lang/atto-spec/blob/main/proposals/attoassembly-tenant-profile-v1.md) has eleven requirements, ATP-01 to ATP-11. This page says for each one what shows that it holds and what is missing. All tenants share one OS process, so none of this relies on a process boundary.

| Requirement | State | Main gap |
| --- | --- | --- |
| ATP-01 Validated module, artifact bound to its source | Partly | The artifact is not bound to a policy |
| ATP-02 A region for each actor | Tested | None known |
| ATP-03 Every access checked and masked | Partly | Masks are counted in the machine code of samples, not of every module |
| ATP-04 Indexes masked | Tested | None known |
| ATP-05 Races cannot affect the host | Tested | None known |
| ATP-06 No branch that another tenant can steer | **Open** | Returns and calls to the host are not protected unless the host turns on a predictor flush |
| ATP-07 No hostile neighbour on the same core | **Open** | Exists for Linux, but is off by default |
| ATP-08 Budgets and bounded stop | Tested | None known |
| ATP-09 A trap ends one invocation | Tested | None known |
| ATP-10 Host calls through capabilities | Tested | None known |
| ATP-11 No long-lived secrets in the process | **Open** | Depends on the deployment, and nothing checks it |

"Tested" means that tests cover it on both backends and would fail if it broke. It is not a proof, and nobody outside the project has reviewed any of it.

Names below are tests or files in [conformance](https://github.com/atto-lang/atto-assembly-conformance), [validator](https://github.com/atto-lang/atto-assembly-validator.rs), [aot.cranelift](https://github.com/atto-lang/atto-assembly-aot.cranelift), [aot.llvm](https://github.com/atto-lang/atto-assembly-aot.llvm), [verification](https://github.com/atto-lang/atto-assembly-verification) and the runtime, `tests/tenant-vm` in [atto-source.llvm](https://github.com/atto-lang/atto-source.llvm).

## ATP-01: validated module, bound artifact

- A tenant supplies a program in this format. Both backends and the runtime's `lower-assembly` accept only what the validator accepts.
- Validator: `tests/hostile.rs` and `tests/cost.rs`. Conformance: `damaged_programs_do_the_same_on_both_backends` and `tests/hostile_modules.rs`, which bounds the time to compile.
- The [artifact key](artifact-key.md) covers the programs, compiler, target, flags and guest ABI. Conformance: `a_library_runs_only_under_the_key_of_its_programs`. Runtime: `artifact_key_test.cpp`.

Missing: the key has no policy in it, as the requirement asks. The key is also not a signature, so the host has to keep the library where no tenant can write.

## ATP-02: a region for each actor

- Conformance: `hostile_tenant_cannot_reach_its_neighbours` makes 26,880 hostile accesses while another tenant works. `v7_wide_accesses_stay_inside` and `v9_tails_and_memory_of_a_turn` do the same for later versions.
- Verification: `smt/access.smt2`, `smt/mask.smt2` and `smt/mask-v9.smt2` prove the address arithmetic for every offset. The models are written by hand from the backends.

## ATP-03: every access checked and masked

- Both backends count the masks in the machine code of sample modules that use every kind of access (`tests/speculation.rs`, `tests/tenant.rs`). aot.llvm also checks that the optimizer keeps each one.
- The proofs above cover the masks without assuming that the check was predicted right.
- Writing the proof for v9 found one missing mask. The place of the kept tail was computed from a word that also holds a length from the guest. Both backends mask it since 2027-01-02.

Missing: `lower-assembly` does not look for the masks in the machine code of each module that it builds.

## ATP-04: indexes masked

- The format has no function table and no indirect call. The only index is the number of an actor slot, which is checked and masked to 16 entries.
- aot.cranelift: `v4_masks_addresses_and_actor_slots`. Conformance: `v6_actors_can_name_only_themselves`. Verification: query 4 of `smt/mask.smt2`.
- The runtime also masks the indexes that a guest gives to a host call: `host_speculation_test.cpp`.

## ATP-05: races cannot affect the host

- A guest never gives the host an address. What it sends is copied to a place that no guest access can reach, so another turn cannot change it during the call. The host copies it once more before it uses it.
- Conformance: `v5_turns_of_one_actor_overlap_safely`. From v9 on turns share no memory.

## ATP-06: no branch that another tenant can steer

- Guest code has no indirect branch of its own. It does have returns, and it calls the host through a table that no guest can write.
- The runtime can flush the branch predictor before a thread runs another tenant (`PredictorFlushMode`, `predictor_flush_test.cpp`). It is **off by default** and needs a kernel module.

Missing: a decision for each processor family on whether the flush is required. The flush has not run on hosted x86-64 machines. Until then this is an accepted risk that the host's operator has to know about.

## ATP-07: no hostile neighbour on the same core

- The runtime can keep other work off the second hardware thread of a core (`CoreSchedulingMode`, `core_scheduling_test.cpp`). It is **off by default**. With `Required` the host does not start if the system cannot do it.

Missing: a host for untrusted tenants should refuse to start without it, or with sibling threads disabled.

## ATP-08: budgets and bounded stop

- The runtime limits heap, actors, mail, payloads, replies, parallel turns, CPU time, restarts and the time of a turn: `limits_test.cpp`. The conformance hosts stop turns that never end.
- A stack frame may have at most 64 KiB, and both backends refuse a larger one. The format has no recursion.
- [Limits](limits.md) bounds what the host spends on compiling.

## ATP-09: a trap ends one invocation

- Conformance: `v7_failed_turns_leave_no_trace`, and every suite goes on with other actors and tenants after a trap. Runtime: `assembly/torn_start_test.cpp` and `assembly/torn_state_test.cpp` stop turns at any point.
- A trap in guest code is an ordinary return. To stop a turn that runs too long, the host interrupts its thread and handles the signal itself: `signal_chaining_test.cpp`.

## ATP-10: host calls through capabilities

- A program can send to, start and stop actors, and only through references that it was given. It never sees the number behind one.
- Runtime: the hostile suite tries forged and old references, and those of another tenant. Its guest is WebAssembly, because an AttoAssembly program cannot even write down such a reference. Both use the same host calls.
- The libraries import nothing, so they can call nothing else: `v7_imports_nothing` in aot.cranelift and `no_module_calls_a_library` in aot.llvm.

## ATP-11: no long-lived secrets in the process

No test or check exists. Whoever runs the host has to keep keys and credentials in another process, because a successful speculative attack could read them.

## Before the format can be approved

1. Close ATP-06 and ATP-07: say what a host must turn on for each processor family, and refuse to start without it.
2. Check the masks in the machine code of every module.
3. Put the policy into the artifact key.
4. Write down for operators what ATP-11 asks.
5. Have people outside the project review all of this. That includes tests of speculative attacks between tenants, which the profile asks for and which do not exist here.
