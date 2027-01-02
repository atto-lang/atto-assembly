# Experimental v7 tenant modules

The [validator](https://github.com/atto-lang/atto-assembly-validator.rs), the [Cranelift backend](https://github.com/atto-lang/atto-assembly-aot.cranelift) and the [LLVM backend](https://github.com/atto-lang/atto-assembly-aot.llvm) implement it, and the [conformance tests](https://github.com/atto-lang/atto-assembly-conformance) run it in the real tenant VM.

v7 is [v6](v6-calls.md) plus what an ordinary Atto actor needs: 64-bit integers that trap on overflow, messages and replies of eight bytes, and state that a restart keeps. Like v6 it runs only inside a tenant VM, in the one Atto OS process that all tenants share. It is provisional, and AttoAssembly is not yet an approved format for untrusted code.

## Why

An Atto `int` has 64 bits, and an overflow fails the turn. Up to v6 every value is an i32 that wraps. Building 64-bit checks out of those would cost many steps for each operation, and a turn has at most 4,096.

An Atto actor also keeps its state when it restarts, and a turn that fails leaves no trace in it. Up to v6 a restart clears the memory, and a trap leaves the stores made before it.

## Wire format

Everything not mentioned here is as in v6. Opcodes are hexadecimal. The header is ASCII ATAB, version byte 07, the memory size byte, the turn mode byte, a message byte, two bytes K for the kept state, then the function count.

| Message byte | Meaning |
| --- | --- |
| 01 | Messages are an i32 |
| 02 | Messages are an i64 |

A message of any other length fails the turn with status 4, as before. The result tag of the entry gives the size of the reply.

## Types

Tag 02 is i64, for parameters, locals and results. The validator now keeps the type of each stack value, and refuses an operand of the wrong type. There is no implicit conversion. An i32 is also what conditions use.

| Opcode | Effect |
| --- | --- |
| 60 | Push a signed i64, eight little-endian bytes |
| 61, 62, 63 | Add, subtract, multiply. Trap with status 2 if the result does not fit |
| 64 | Divide, truncating toward zero. Trap with status 1 for a zero divisor and 2 for MIN / -1 |
| 65 | Remainder, with the sign of the dividend. Trap with status 1 for a zero divisor. MIN rem -1 is 0 |
| 66, 67, 68 | Bitwise and, or, xor |
| 69, 6a, 6b | Shift left, shift right signed, shift right unsigned. The count is an i64. Trap with status 8 unless it is 0 to 63 |
| 6c to 71 | Equal, not equal, less, less or equal, greater, greater or equal, all signed. Push an i32, 0 or 1 |
| 72 | Sign-extend an i32 to an i64 |
| 73 | Turn an i64 into an i32. Trap with status 2 if it does not fit |
| 74 | Pop an offset. Push the eight bytes there |
| 75 | Pop an i64, then an offset. Store its eight bytes |
| 7f | End the turn with status 8. What follows in the same block is still validated |

74 and 75 trap with status 3 if the offset is above the memory size minus 8. The mask is the same as for four bytes, and the padding after a region must have room for eight.

43 pushes a value of the message type. The entry may return an i32 or an i64. 41 sends an i32 or an i64, whichever is on the stack. The host copies the bytes, and a receiver of the other type fails that turn with status 4.

## Failures

A turn fails as in v6, but what happens then is different:

- A message of the wrong length, and a reply that does not fit, still end the turn with status 4 and 5. The actor goes on, because its program has not run.
- Every other trap makes the host end the turn and restart the actor, as it does when a turn takes too long. An actor that fails too often in a short time is ended for good, and its tenant goes on. The status numbers in this document name the cause. A caller only learns that the actor restarted.

Up to v6 a trap came back as an error and the actor never restarted, so nothing ended one that always fails.

## Kept state

K is a multiple of 8, at most the memory size and at most 4,096. The first K bytes of the memory, and the 16 actor slots, are the actor's state.

Every v7 turn commits, also with K of 0:

- A turn that returns normally commits its state, together with the messages it sent and the actors it started and stopped.
- A turn that traps or is ended by the host commits nothing. Its messages are not delivered, the actors it started end, and those it stopped go on. The next turn sees the state as it was after the last commit.
- Before the first commit the state is zero, and every slot is empty.
- The rest of the memory is zero at the start of every turn.

K greater than 0 needs turn mode 01, serial. In mode 00 turns overlap and share the memory and the actor slots, as in v6. Those are not kept, and a turn that fails leaves the changes it made there. What it sent, started and stopped is still undone.

### How a backend commits

A kill can land between any two instructions, so the state must never be half written. The stored bytes of a serial actor lie outside the guest's memory and hold

- a 32-bit version, zero at first, and 4 bytes of padding,
- two copies of the state, each K bytes and then the slots if the program uses any.

1. Before anything else, check the length of the message and that the reply fits. A turn must not find out after its commit that it cannot reply.
2. Read the version V. The state is copy V mod 2. Before the first commit that is copy 0, which nothing has written yet, so it is zero. Load it in every turn. The rest of the memory has to be cleared in every turn too.
3. Run the turn.
4. Let N be V + 1, or 2 if that is 0. N mod 2 is always the other copy, and V never becomes 0 again. Write the state to copy N mod 2.
5. Call the host's `commit` with the place of the version and N. It stores N and releases the turn's messages in one step, as seen by a kill.
6. Write the reply and return.

A guest chooses neither K nor the place of a copy. Both are constants in the compiled code.

## Not in v7

Strings, records and references in messages, recursion, suspending turns, and replies to an actor that sent a message. A compiler from Atto must refuse a program that needs them, and say which part it refuses. [v8](v8-words.md) adds messages with several words and references in them, a start step and starting an actor with arguments.
