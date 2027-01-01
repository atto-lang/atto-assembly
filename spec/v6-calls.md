# Experimental v6 tenant modules

v6 is [v5](v5-tenant.md) with function calls inside expressions and a way for an actor to name itself. Like v5 it runs only inside a tenant VM, in the one Atto OS process that all tenants share. It is provisional, and AttoAssembly is not yet an approved format for untrusted code.

The [validator](https://github.com/atto-lang/atto-assembly-validator.rs), the [Cranelift backend](https://github.com/atto-lang/atto-assembly-aot.cranelift) and the [LLVM backend](https://github.com/atto-lang/atto-assembly-aot.llvm) implement it.

## Wire format

Everything not mentioned here is as in v5. Opcodes are hexadecimal. The version byte is 06.

| Opcode | Effect |
| --- | --- |
| 22 f | Call an earlier function. Take its arguments from the top of the stack, last argument on top, and push its result. Values below the arguments stay for the caller |
| 44 | Pop a slot. Keep this actor's own reference in that slot. Needs the actor effect |

## Calls

Up to v5 the arguments had to be the whole stack, so `a + f(b)` needed a local for `a`. In v6 it does not.

- A callee cannot read or remove what its caller keeps. The validator checks each function as if its stack started with nothing below it.
- Every call gets its own locals, and the extra ones start at zero.
- There is still no recursion and no forward call.
- The limit of 256 stack values now covers the whole call chain: the values each caller keeps, plus the most that the called function ever holds.

Calls are still expanded when the program is compiled, so guest code contains no call between its own functions and no function pointer. Each call costs as many steps as its callee, within the same limit of 4,096 steps.

## Native stack

A compiler must refuse a turn whose native stack frame would be larger than 64 KiB. The tenant VM has a 1 MiB guard below each stack, so no allowed frame can reach past it. This applies to every tenant version.

## An actor's own reference

After 44, opcodes 41 and 42 on that slot send to this actor and stop it. This is no new authority: it names only the actor that runs the instruction, and the guest still cannot read the reference.

- A message to itself waits in its mailbox like any other, under the same limits, and may be refused.
- An actor that stops itself finishes the current turn and its queued messages first.
