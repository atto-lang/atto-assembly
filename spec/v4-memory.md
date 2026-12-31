# Proposed v4 tenant memory profile

Status: PROPOSED. Nothing here is implemented. v0–v3 are unchanged. The tenant security contract is the [AttoAssembly tenant profile](https://github.com/atto-lang/atto-spec/blob/main/proposals/attoassembly-tenant-profile-v1.md) in atto-spec. This document covers memory layout, access lowering and traps.

## Why v3 is not enough

v3 memory is 256 bytes in the caller's stack frame, discarded on return. An actor needs a heap that outlives one invocation, sits away from host data, and can be used by several of its invocations at once.

## Regions

Each actor incarnation owns one region.

| Property | Rule |
| --- | --- |
| Size | A power of two from 64 KiB to 4 GiB, fixed when the actor is admitted |
| Reservation | Size plus a 64 KiB inaccessible guard, as address space only |
| Commit | Starts at the module minimum and grows in 64 KiB steps under the actor and tenant quotas |
| Base | Never moves while the incarnation is live |
| Contents | Zero on first commit. Scrubbed, or unmapped, before reuse |

Size is chosen per actor because address space is finite. A 47-bit user address space holds fewer than 32,768 regions of 4 GiB. One thousand tenants with 100 actors each at 16 MiB need about 1.6 TiB of address space.

## Invocation context

The host passes each invocation a context holding the region base, mask, pointer to the committed limit, budget and capability table. The guest has no instruction that reads or writes it. Base and mask do not change while any invocation of that incarnation is live.

Concurrent invocations of one actor have separate contexts and stacks. Their contexts point to the same region.

## Access lowering

An access has a dynamic `u32` offset `o`, a static displacement `c` below 4,096, and a width `w` of 1, 2, 4, 8 or 16 bytes.

```text
end      = zext64(o) + c + w
if end > committed_limit: trap 3
address  = base + (zext64(o) & (size - 1)) + c
```

1. The check gives the defined trap. The mask gives confinement when the check is mispredicted. Neither replaces the other.
2. The mask must appear in machine code for every access. A backend must stop its optimizer from using the check to remove the mask. LLVM does remove it unless the offset is made opaque after the branch.
3. The masked value stays in a register from mask to access. It is not spilled and reloaded.
4. At 4 GiB the zero extension is the mask.
5. A backend may use guard faults instead of the explicit check only where it can prove the same trap and the same confinement.

[`mask.smt2`](https://github.com/atto-lang/atto-assembly-verification/blob/main/smt/mask.smt2) checks the arithmetic: a masked access stays inside the region plus guard for every offset, and masking never changes an address that passes the check.

## Parallel access

An ordinary actor runs turns in parallel with itself, so two carriers may access one region at once. The Atto compiler prevents conflicting access with `critical-read` and `critical-write`. The validator cannot assume that, because a hostile module need not come from the Atto compiler. Races must therefore be harmless to the host:

- A racing load returns some mix of bytes stored in that region. It is never undefined behavior.
- Each guest load executes once and its value is then fixed. A backend must not reload an offset between check and access. LLVM lowering cannot use plain non-atomic loads and stores for this memory, because a race on them yields an undefined value.
- Host calls copy arguments out of guest memory once, then validate the copy.
- Growth publishes a larger limit after the pages are committed. A turn that sees the old limit traps or retries. It never reaches uncommitted memory.
- Atomic operations require natural alignment and trap otherwise. Their orderings follow the Atto memory model.

Regions are never shared between actors. Messages between actors are copied by the host.

## Tables and handles

Function tables and capability handles use the same rule: power-of-two size, checked index, then masked index. Every unused slot holds an entry that traps. There is one table per signature, so a mispredicted index still reaches a function of the right type.

## Traps

Existing status values keep their meaning. Proposed additions:

| Status | Meaning |
| --- | --- |
| 4 | Execution budget exhausted |
| 5 | Invocation cancelled |
| 6 | Misaligned atomic access |
| 7 | Invalid table index or capability handle |

Budget and cancellation are polled at every loop back edge and function entry. v3 is bounded by its step limit and does not need this. v4 must have it before it admits general loops.

## Before this can be implemented

- Wire encoding for regions, displacements, wider types and general loops.
- The atomic instruction set.
- Measured cost of the mask against guard-fault checking on x86-64 and ARM64.
