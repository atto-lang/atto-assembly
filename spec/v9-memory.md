# v9 tenant modules: memory of a turn, strings and arrays

Status: DRAFT. Nothing implements it yet. v9 is [v8](v8-words.md) plus values whose size the module does not know: text, bytes and arrays, in messages, replies and state. Like v8 it runs only inside a tenant VM, in the one Atto OS process that all tenants share, and AttoAssembly is not yet an approved format for untrusted code.

## Why

Up to v8 every value is a fixed number of words. An Atto program needs `string` and arrays, and their size is known only when it runs. So a program needs memory that it can ask for, and a limit that ends the turn and not the process.

The guest needs no allocator of the host for this. Atto values have one owner, so a compiler can place them in one block of memory and give back the newest ones first. That keeps the host's part small: one block for each turn, checked and masked as before.

## Memory of a turn

In v9 the memory belongs to the turn. It is no longer shared by turns that overlap, and nothing in it is kept.

- The header gives its size S, a power of two from 4 KiB to 1 MiB.
- A mark M says how much of it is in use. It starts behind the tail of the message, see below.
- Every access must end at or below M, or it traps with status 3. It is also masked to S, as before, so a mispredicted check stays inside.
- Memory between the old and the new mark is zero when a program gets it. A turn never sees what another turn left.

| Opcode | Effect |
| --- | --- |
| 48 | Pop a size, an i64. Push M, then raise M by the size, rounded up to a multiple of 8. Trap with status 9 if the size is negative or M would be above S |
| 49 | Push M, an i64 |
| 4a | Pop an i64 and set M to it. Trap with status 3 if it is negative, above M or not a multiple of 8 |
| 76 | Pop an offset. Push the byte there, 0 to 255, as an i64 |
| 77 | Pop an i64, then an offset. Store its low byte |
| 78 | Pop a length, a source and a destination. Copy so many bytes. The two may overlap |
| 79 | Pop a length and two offsets. Push -1, 0 or 1 as an i64: how the bytes at the first compare with those at the second |

Offsets and lengths are i64 in v9, also for 30, 31, 74 and 75. One that is negative traps with status 3. 50 to 53 are refused, because no turn shares memory with another.

78 and 79 check both ranges before they touch a byte. They cost one step and, for the deadline, as much time as they take. A kill can land inside one.

## Tail

A message, the arguments of a start, a reply and the state each have words, as in v8, and may also have a tail: any number of bytes after the words. The header says for each of the four whether it has one.

- When a turn starts, the tail of its message is at offset 0 of its memory. M is its length, rounded up to a multiple of 8.
- Bit 17 of the shape word says that the message has a tail. A module that declares none refuses such a message, and one that declares a tail refuses a message without the bit, with status 4. The tail itself may be empty.

| Opcode | Effect |
| --- | --- |
| 4b | Push the length of the tail of the message, an i64 |
| 4c words | As 41, with a tail: pop a length and an offset first, then the words and the slot |
| 4d k words | As 45, with a tail, in the same way |
| 4e | Pop a length and an offset. They are the tail of the reply |

A word of a message can say where in the tail a string or an array is. The format does not know that, and neither does the host. Words come from another actor of the same tenant and may be wrong, and then the access is checked like any other.

An offset of 4c, 4d and 4e is relative to the memory of this turn, and the receiver sees the same bytes from offset 0. So a compiler writes what it sends into one block and uses offsets relative to that block.

## State with a tail

The header gives K, the fixed part, as before, and L, the most bytes that the tail of the state may have: a multiple of 8, at most 64 KiB. L above 0 needs turn mode 01, serial.

| Opcode | Effect |
| --- | --- |
| 56 | Push an offset, where the kept tail was copied to, and then its length. The first use in a turn takes memory for it, as 48 does |
| 57 | Pop a length and an offset. The tail of the state is this, once the turn commits. Trap with status 9 if the length is above L |

K no longer names a part of the memory, because the memory is not kept. 54 n pushes word n of the state and 55 n stores into it. They name a word by its number and need no check.

The stored bytes hold the version, two copies of the fixed part, and two copies of the tail. The fixed part has one more word, which the guest cannot name: the length of the tail and which of its two copies is valid. A turn that sets a tail writes it to the other copy and changes that word, and the commit makes both valid in one step. A turn that sets none writes nothing for it. So a large state costs something only when it changes.

The bytes of 57 are copied when the turn ends and not before. A turn that sets the tail twice keeps the last one.

## Limits

| What | Limit | When it is exceeded |
| --- | --- | --- |
| Memory of a turn | S, at most 1 MiB | Status 9, and the actor restarts |
| Tail of the state | L, at most 64 KiB | Status 9, and the actor restarts |
| Tail of a message | The tenant's `max_payload_bytes`, less the words | The send is refused |
| Tail of a reply | What the caller has room for | Status 5, before the turn commits |
| All memory of a tenant | The tenant's own limit | The actor does not start |

The memory of its turns is part of what an actor is charged for when it starts: S for a serial actor, and S for each turn that may run at once for an ordinary one. So a tenant cannot take more by running more turns, and no turn can fail because another tenant has much in use.

## What does not change

- The guest never sees an address, and a reference to an actor is never a number.
- Nothing in a tail is a reference. An array of actors is not possible in v9.
- No access leaves the memory of its turn, also when a check is mispredicted. 78 and 79 mask each of their two offsets and limit the length to what is left of S behind it.

## Not in v9

References in arrays and in state, recursion, turns that wait, and memory that two turns share.
